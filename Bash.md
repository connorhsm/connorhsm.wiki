Helpful bash snippets

[Devhints.io/bash](https://devhints.io/bash)

### Preferred script header
```bash
#!/bin/bash
set -euo pipefail
```
[Reference](https://gist.github.com/mohanpedala/1e2ff5661761d3abd0385e8223e16425)

### Log timestamps
Originally sourced from [here](https://stackoverflow.com/questions/17066250/create-timestamp-variable-in-bash-script).
```bash
timestamp() {
   echo "[$(date +%F_%T)]"
}

echo "$(timestamp) Hello World"
```

Output:
`[2022-05-05_00:41:45] Hello World`

### Check upstream repo for changes
```bash
#!/bin/bash

repo="${1:-.}"

git -C "$repo" fetch
test "$(git -C "$repo" rev-parse HEAD)" != "$(git -C "$repo" rev-parse @{upstream})"
exit $?
```

Usage:
If no path is provided, it will default to the cwd.
```bash
if ./changes_upstream.sh "./relative/path/to/repo"; then
  git pull
fi
```


