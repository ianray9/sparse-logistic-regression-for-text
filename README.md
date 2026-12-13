Create a conda environment to run both notebooks
```
conda create -n text-log -c conda-forge python=3.11 numpy pandas scipy matplotlib "scikit-learn>=1.8" jupyterlab nbconvert ipykernel
conda activate text-log
```

To reproduce the data for `main.ipynb`. Open `data_processing.ipynb` with `jupyter lab` and run all cells. *(takes less than a minute)*
- This will produce all training, validation, and test sets for both easy and hard datasets in the data directory 

To reproduce tables and figures. Open `main.ipynb` with `jupyter lab` and run all cells. *(takes around 7 minutes)*
- The tables, metrics, and figures will be outputted inside the notebook, but the figures will also be saved as PNGs in the figs directory.
