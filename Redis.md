In case that Redis is needed for the application, you just need to add the following **into your services block** in `docker-compose.yml`:

```yaml
  redis:
    image: redis:alpine
    container_name: "${APP_SLUG}_redis"
    restart: always
```

And execute `make up` again to just tell Docker to read the file and fire up the new services.