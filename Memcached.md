In order to add memcached to your application follow this steps:

Add this into the _Dockerfile_ with the following **on the apt-get install step** (`libmagickwand-dev` and `imagemagick`), for e.g.

```
...

RUN apt-get update && apt-get install -y nano \
        zlib1g-dev libfreetype6-dev libjpeg-dev \
        ...
        libmagickwand-dev imagemagick && \

...
```

And this into your **services block** in _docker-compose.yml_ file:

```yaml
  memcached:
    image: memcached:alpine
    container_name: "${APP_SLUG}_memcached"
    restart: always
```

Finally run `make rebuild` to rebuild everything.