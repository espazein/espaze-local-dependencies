# Redpanda Docker

Run Redpanda locally as the Kafka API broker for atlas and dukaan-service
(production also runs Redpanda). Works with Docker or Podman.

## Addresses

| From | Bootstrap address |
|---|---|
| A container on `espaze-network` (atlas, dukaan) | `redpanda:9092` |
| The host (`rpk`, Kafka UIs, tests) | `localhost:19092` |

No SASL or TLS locally: services set `KAFKA_SECURITY_PROTOCOL=PLAINTEXT` and
leave `KAFKA_SASL_JAAS_CONFIG` empty.

## Start

```bash
podman network create espaze-network   # once, if it doesn't exist
podman compose up -d                   # or: docker compose up -d
```

`dev-container` mode auto-creates topics on first use, so the service
topics and their `<topic>.DLT` dead-letter topics appear on their own. To
create them up front:

```bash
podman exec redpanda rpk topic create dev.atlas.sku.created dev.atlas.sku.versioned dev.atlas.sku.changed dev.dukaan.seller.sku.sync
podman exec redpanda rpk topic create dev.atlas.sku.created.DLT dev.atlas.sku.versioned.DLT dev.atlas.sku.changed.DLT dev.dukaan.seller.sku.sync.DLT
```

## Inspect

```bash
podman exec redpanda rpk cluster info
podman exec redpanda rpk topic list
podman exec redpanda rpk topic consume dev.atlas.sku.changed.DLT -n 1
```

## Moving from the old hand-made container

The earlier local broker was a `redpanda` container on its own
`confluent-local-network`, advertised as `confluent-local-broker-1:53054`.
Remove it (its topics are local test data) before starting this one, since
the container name is the same:

```bash
podman rm -f redpanda
podman compose up -d
```

Branches whose `docker-compose.yml` still points at
`confluent-local-broker-1:53054` / `confluent-local-network` need the same
change as main: `KAFKA_BOOTSTRAP_SERVERS: redpanda:9092` on `espaze-network`.
