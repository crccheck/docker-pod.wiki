Welcome to the docker-pod wiki!

## Base boxes
```
# latest lts ubuntu
FROM ubuntu:14:04
# latest debian stable
FROM debian:wheezy
```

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
RUN apt-get update -qq
RUN apt get install <package> > /dev/null
RUN pip install --quiet -r /app/requirements.txt
RUN npm config set color false; \
  npm config set loglevel warn
```