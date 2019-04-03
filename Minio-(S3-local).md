If the application need some S3 tests for integration, use minio adding these lines on your `docker-compose.yml` file **in the services block**:

```yaml
  minio:
    image: minio/minio
    container_name: "${APP_SLUG}_minio"
    command: server /data
    ports:
      - "${MINIO_PORT}:9000"
    environment:
      MINIO_ACCESS_KEY: ${AWS_ACCESS_KEY_ID}
      MINIO_SECRET_KEY: ${AWS_SECRET_ACCESS_KEY}}
```

And run `make up` in your console