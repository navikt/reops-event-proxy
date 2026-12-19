# reops-event-proxy
Receives insight events over HTTP and publishes them to Kafka.

## Redaction opt-outs
The optional `X-Opt-Out-Filters` HTTP header accepts the comma-separated tokens
`uuid` and `name`, for example `uuid,name`. The proxy forwards recognized tokens
as a JSON array in the `x-opt-out-filters` Kafka header. The `name` token disables
the downstream `PROXY-NAME` rule for the event, not just its `name` field.
Other redaction rules still apply; assess whether retaining names is appropriate.

## Prerequisites
- Java 25

## Build
`./gradlew build`

### Run locally
Start only Kafka and its browser UI (no database or observability stack needed):

```bash
docker compose -f .compose/docker-compose.yaml up -d controller-1 broker-1 kafka-ui
./gradlew bootRun --args='--spring.profiles.active=local --management.tracing.enabled=false'
```

The local profile uses HTTP port `8082`, Kafka at `localhost:9094` without SSL,
and the output topic `raw`. Kafka UI runs at http://localhost:18950.

See [local testing with Bruno and Kafka UI](docs/local-testing.md) for requests,
expected Kafka headers, CLI inspection, and an optional redaction comparison.

### Native image (optional, requires GraalVM JDK 25)
`./gradlew nativeCompile`

Or via Docker:

`docker build -t reops-event-proxy .`

`docker run --network host -e SPRING_PROFILES_ACTIVE=local reops-event-proxy`

## Deployments

The app workflows call shared workflows in [navikt/reops-workflows](https://github.com/navikt/reops-workflows).

| Workflow | Trigger | Behaviour |
|---|---|---|
| `CI` | Pull requests | Build and test. |
| `Release` | Push to `main` | CI, build the image once, deploy it to dev and then prod, and tag the commit as `release-*` with the image reference as tag message. |
| `Refresh` | Daily at 03:57 UTC, or manually | Rebuild the newest `release-*` tag with fresh base images and no build cache, and deploy it to dev and then prod. Creates no tag. Does nothing until the first release. |
| `Roll back` | Manually, with a `release-*` tag | Deploy the image recorded in the tag to dev and prod, and create a new release tag so refresh keeps the rolled-back code. |
| `Deploy to test` | Manually, choose the branch in "Use workflow from" | CI, build and deploy to the test app (`reops-event-proxy-test`). |
| `Deploy topics and alerts` | Push to `main` that changes `.nais/topics` or `.nais/alerts`, or manually | Deploy dev and test topics and alerts to dev-gcp, and then prod topics and alerts to prod-gcp. |
| `Deploy kafka-manager` | Daily at 05:00 UTC, push to `main` that changes `.nais/ui`, or manually | Deploy the newest `navikt/kafka-manager` release to dev and then prod. |

Dev and prod only get code from `main`. Release, refresh and rollback share one
concurrency group, so they run one at a time in order and are never cancelled.
A rollback lasts until the next merge to `main`, so revert the change in `main` as well.

Create the `reops-event-proxy-test` secret before the first deploy to test. Test
topics come from `main`, so merge new topics before deploying a branch that uses them.
