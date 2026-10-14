`git-patch-src.sh:`

```sh
#!/bin/sh
# Same as composer-patches' GitInitPatcher, except that only src/ is applied:
# dist packages ship without tests/ and psalm-baseline.xml.

package_dir=$1
depth=$2
patch=$3

git -C "$package_dir" init -q \
&& git -C "$package_dir" apply -p"$depth" --include='src/*' "$patch"

status=$?

rm -rf "$package_dir/.git"

exit $status
```

`composer.json:`

```json
"extra": {
    "patches": {
        "vimeo/psalm": [
            {
                "description": "Fix class-string configuration constants",
                "url": "https://patch-diff.githubusercontent.com/raw/vimeo/psalm/pull/12364.diff",
                "extra": {
                    "freeform": {
                        "executable": "./git-patch-src.sh",
                        "args": "%3$s %2$s %4$s"
                    }
                }
            }
        ]
    }
}
```
