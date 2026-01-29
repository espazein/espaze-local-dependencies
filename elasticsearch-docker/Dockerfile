# Elasticsearch Docker image for local development
FROM docker.elastic.co/elasticsearch/elasticsearch:9.2.4-arm64

# Single-node setup (no cluster discovery needed for dev)
ENV discovery.type=single-node

# Enable security (username/password authentication)
ENV xpack.security.enabled=true

# Default credentials: username 'elastic', password below (override with -e ELASTIC_PASSWORD=... at run time)
ENV ELASTIC_PASSWORD=elasticpassword

# Increase heap size for better performance (optional, adjust as needed)
ENV ES_JAVA_OPTS="-Xms512m -Xmx512m"

# Expose Elasticsearch HTTP and transport ports
EXPOSE 9200 9300
