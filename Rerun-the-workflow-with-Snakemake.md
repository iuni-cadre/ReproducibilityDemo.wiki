Once you are inside the Binder environment, start a new terminal. Then run the following commands:

```
cd code-data
snakemake
snakemake --forceall --dag | dot -Tpng > workflow.png
```
You should be able to reproduce the following DAG

![](https://github.com/iuni-cadre/ReproducibilityDemo/blob/master/code-data/workflow.png)