In order to add memcached to your application follow this steps:

Add this into the _Dockerfile_ with the following on the apt-get install step `imagemagick`, for e.g.

```
...
RUN apt-get update && apt-get install -y nano libfreetype6-dev \
        imagemagick zlib1g-dev libmagickwand-dev libjpeg-dev \
...
```

And this into your _docker-compose.yml_ file:

```
memcached:
    image: memcached:1.5-alpine
    container_name: "${APP_SLUG}_memcached"
    restart: always
```

Finally run `make rebuild` to rebuild everything.