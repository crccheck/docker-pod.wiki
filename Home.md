My "best practices"
===================

Base boxes
----------
For Ubuntu machines, I always specify a version number. This is because it's more obvious 14.04 is newer than 12.04, over trusty is newer than precise.
```
# latest lts ubuntu: trusty
FROM ubuntu:14.04
# previous lts: precise
FROM ubuntu:12.04
# latest debian stable
FROM debian:wheezy
# Alpine is a nice minimal base image
FROM alpine:3.2
# phusion baseimage if you want runit
# phusion is based on ubuntu 14.04 trusty
FROM phusion/baseimage:0.9.16
```
* latest alpine https://registry.hub.docker.com/u/library/alpine/

Apt (Debian/Ubuntu)
-------------------
Always update, and always clean
```
RUN apt-get -qq update && \
      DEBIAN_FRONTEND=noninteractive apt-get -y install \
      # Comment
      <your packages> \
      > /dev/null && \
      apt-get clean && rm -rf /var/lib/apt/lists/*
```
You should **always** `apt-get update` in your `Dockerfile`. If you rely on the base image
to have updated information, you're going to have a bad time. And since any descendent boxes will need to `apt-get update`, there's no point keeping that information in the container. It also ends up saving about 20 megs.

Apk (Alpine)
------------
```
RUN apk add --update \
      <your packages> \
      && rm -rf /var/cache/apk/*
```
http://pkgs.alpinelinux.org/packages

Package Requirements
--------------------

### Python 2.7
```
  python2.7 python-dev python-pip
# the ubuntu/debian version of pip is buggy so install the latest sane pip
RUN pip install --upgrade pip
RUN pip install --upgrade "pip<6.0"
```

Pip v7 isn't bad, If you use it, make sure to add the `--disable-pip-version-check` flag like:
```
RUN pip install --quiet --disable-pip-version-check -r requirements.txt
```

### Postgresql/PostGIS Python client
```
libpq-dev libgeos-dev
```
### MySQL
```
libmysqlclient-dev
```
### LXML
```
libxml2-dev libxslt1-dev
```

### Node
I follow what the official node does since it give a modern `node` and `npm`:
https://github.com/nodejs/docker-node/blob/master/4.1/Dockerfile

Silence is golden
-----------------
Chatty output can make it difficult to see what's happening when you're debugging the Docker build process.

```
RUN apt-get update -qq
RUN DEBIAN_FRONTEND=noninteractive apt-get install -y <package> > /dev/null
RUN pip install --quiet -r /app/requirements.txt
RUN npm config set color false; \
  npm config set loglevel warn
RUN npm install > /dev/null && npm cache clear
```

Installing stuff
----------------

### Grunt
```
RUN npm install -g grunt-cli --no-color
```

### Bower
Silence the warning bower gives when installing as `root`.
```
bower install --allow-root
```

### Ruby gems

Don't install RI or RDoc output to speed up installation. You *could* have a `.gemrc` but that's an extra step.
```
gem install --no-ri --no-rdoc
```

Entrypoints
-----------
A common entrypoint pattern:
```
# fix permissions
chown -R mysql:mysql /data
# continue to execute CMD as if this entrypoint were not here
exec "$@"
```