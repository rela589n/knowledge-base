This will lint the api docs:

```shell
bin/console debug:config nelmio_api_doc areas --format=json \
  | sed -n '/^{/,$p' \
  | jq -r 'keys_unsorted[]' \
  | xargs -I{} bin/console nelmio:apidoc:dump --quiet --area {}
```
