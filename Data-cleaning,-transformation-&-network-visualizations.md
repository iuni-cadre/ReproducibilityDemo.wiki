Once you are inside the Binder environment, start a new Jupyter lab session. Navigate to the code-data folder and open the "dataIngestion.ipynb" notebook.

The first 5 cells of the notebook will not run because it requires Azure Blob credentials. But we already have the files downloaded in "Open-old.csv" and "Reproduce-old.csv".

Running cells 6-11 will produce output files "Open.csv" and "Reproduce.csv".

How open the "dataTransformation.ipynb" notebook, which will use these two files are inputs. Running the first 2 cells will produce a histogram breakdown by year.



