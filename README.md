# Geospatial_Representation_Learning_assignment_Bonn

## locationencoder (upstream: MarcCoru/locationencoder)

`locationencoder/` holds [MarcCoru/locationencoder](https://github.com/MarcCoru/locationencoder), imported with `git subtree`.
To pull upstream updates later: `git subtree pull --prefix=locationencoder upstream main`.
(`git remote add upstream https://github.com/MarcCoru/locationencoder.git` first on a fresh clone.)

### Local environment (macOS / Python 3.10)

```bash
uv venv --python 3.10 .venv
uv pip install --python .venv/bin/python -r requirements-local.txt
.venv/bin/python -m ipykernel install --user --name locationencoder --display-name "Python (locationencoder)"
.venv/bin/jupyter lab locationencoder_test.ipynb
```

`requirements-local.txt` is the upstream `requirements.txt` plus fixes for running it today:
`lightning-cloud==0.5.37`, `setuptools<70` (pkg_resources), and `fiona<1.10` (geopandas 0.13).
