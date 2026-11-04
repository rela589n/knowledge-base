Producer:
```php
public function producer(string $id, string $name): void
{
    $this->em->getConnection()->transactional(function () use ($id, $name) {
        /** @var User $user */
        $user = $this->em->find(User::class, $id);

        $user->update($name);

        $this->em->flush(); // Locks FOR NO KEY UPDATE until the end of transaction

        $this->consumerBus->dispatch(new SendUserToCrmCommand($user->getId(), $user->getEditVersion()));
    });
}
```

Consumer uses [[SELECT FOR SHARE vs FOR UPDATE|LOCK FOR SHARE]] + edit version check:

```php
public function consumer(SendUserToCrmCommand $command): void
{
    $user = $this->em->getConnection()->transactional(function () use ($command) {
        /** @var User $user */// Lock FOR SHARE - it waits for NO KEY UPDATE
        $user = $this->em->find(User::class, $command->getId(), LockMode::PESSIMISTIC_READ);

        if ($user->getEditVersion() < $command->getEditVersion()) {
            // transaction did not commit (was rolled back)
            return null;
        }

        return $user;
    });

    // code from this line is guaranteed to only have $user after transaction commit
}
```
