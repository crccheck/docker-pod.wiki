Welcome to the docker-pod wiki!


## Python 2
```
RUN DEBIAN_FRONTEND=noninteractive apt-get install -y \
  python2.7 python-dev python-pip
# the ubuntu/debian version of pip is buggy
RUN pip install --upgrade pip
```

## Postgres/postgis python client
```
  libpq-dev libgeo-dev
```

## Silence

```
RUN pip install --quiet -r /app/requirements.txt
RUN npm config set color false; \
  npm config set loglevel warn
```