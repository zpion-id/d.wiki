# Instalasi Orange
https://github.com/biolab/orange3/blob/stable/README.md
## Persiapan
Jika Anda menggunakan python yang disediakan oleh Anaconda , Anda hampir siap. Tambahkan `conda-forge` ke daftar channel tempat Anda dapat menginstal paket (dan menjadikannya default)

```
# Add conda-forge to your channels for access to the latest release
conda config --add channels conda-forge

# Perhaps enforce strict conda-forge priority
conda config --set channel_priority strict
```

## Membuat lingkungan baru (opsional)

```
# Create and activate an environment for Orange
conda create python=3 --yes --name orange3
conda activate orange3
```

## Install orange
```
# Install Orange
conda install orange3
```

# Menjalakankan Aplikasi Orange

Ketik

```
orange-canvas
```
atau

```
python3 -m Orange.canvas
```