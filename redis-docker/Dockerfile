# Redis Docker image for local development
FROM redis:7

# Default password (override with -e REDIS_PASSWORD=... at run time)
# Redis uses password-only auth; no username for the default connection
ENV REDIS_PASSWORD=redispassword

# Expose Redis port
EXPOSE 6379
