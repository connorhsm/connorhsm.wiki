Helpful bash snippets

[Devhints.io/bash](https://devhints.io/bash)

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