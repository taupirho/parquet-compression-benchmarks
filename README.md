# Parquet compression benchmarks

Companion Jupyter notebook for the article **Should You Always Compress Your Parquet Files?**

[Open the notebook on GitHub](https://github.com/taupirho/parquet-compression-benchmarks/blob/main/Parquet_Compression_Windows_v2.ipynb). Click **Download raw file** to download the `.ipynb` file.

## Running the experiments

From the directory containing the downloaded notebook, launch JupyterLab using [uv](https://docs.astral.sh/uv/):

```powershell
uv run --no-project --python 3.14.7 --with pyarrow==27.0.0 --with numpy==2.5.5 --with duckdb==2.0.1 --with jupyterlab jupyter lab Parquet_Compression_Windows_v2.ipynb
```

In JupyterLab, select the appropriate Python kernel and choose **Run → Run All Cells**. The setup verifies both the kernel and subprocess package versions. If you're already running JupyterLab with the dependencies installed, upload the notebook using its file browser instead.

The notebook tests five one-million-row datasets: sequential integers, random integers, transactions, sensor readings and random binary data. Each measured operation runs in a fresh Python process, with three repetitions per configuration. Filesystem caching is OS-managed; the notebook does not claim to measure verified cold-file-cache performance.

The final cell exports median and raw timings to timestamped CSV files. To compare with PyArrow 26.0.1, repeat with that version in a separate environment and retain the same versions of Python, NumPy and DuckDB.
