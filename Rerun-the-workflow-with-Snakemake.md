Once you are inside the Binder environment, start a new terminal. Then run the following commands:

```
cd code-data
snakemake
snakemake --forceall --dag | dot -Tpng > workflow.png
```
