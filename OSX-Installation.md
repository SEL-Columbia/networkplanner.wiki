## Dependencies
- virtualenv: `pip install virtualenv`
- Postgres: `brew install postgres`
- libspatialindex: http://libspatialindex.github.io/

## Install in venv
- `pip install -r requirements.txt`
- `pip install -r requirements_network.txt`
- `pip install paste`
- `pip install pastescript`
- `pip install sqlalchemy`
- `pip install recaptcha-client`
- `pip install pylons`
- `pip install psutil`
- `pip install numpy`
- `pip install geojson`
- `pip install nose`
- `pip install shapely`

## Scipy
http://www.lowindata.com/2013/installing-scientific-python-on-mac-os-x/

Copy your brew installed scipy to your venv folder:
`cp -R /usr/local/Cellar/python/2.7.6/Frameworks/Python.framework/Versions/2.7/lib/python2.7/site-packages/scipy venv/lib/python2.7/site-packages/`

## GDAL
- `brew install gdal`
- then in your venv `pip install gdal`

## Matplotlib
http://stackoverflow.com/questions/12910126/errors-installing-matplotlib-clang

