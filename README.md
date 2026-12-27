# Confluent REST Proxy for Kafka for RESTgym

The integration of Confluent REST Proxy for Kafka in [RESTgym](https://github.com/restgym/restgym). It is a Git submodule of RESTgym (`apis/kafka-rest-proxy/`) and does not work on its own.

## The API

RESTful interface to an Apache Kafka cluster (REST Admin API v3).

- **Version:** 7.5.0
- **Original repository:** https://github.com/confluentinc/kafka-rest
- **License:** Confluent Community License 1.0
- **Domain:** Messaging
- **Technology:** Java 17, Confluent Platform 7.5.0
- **Original specification:** OpenAPI 3.0, written by the developers of the API
- **Operations:** 49
- **Authentication:** None (optional in the API, and disabled by default)
- **External services:** None

## How RESTgym runs it

The REST Proxy runs on port 8082. A Kafka broker (a single node in KRaft mode) and Schema Registry run in the same container. All of them come from the official Confluent images and use their default configuration, except for the authorizer of the broker.

RESTgym enables the authorizer of Kafka, because without it the 4 operations on ACLs always answer 400. Every client is a super user, so ACLs can be created, listed and deleted but never restrict a request.

## Changes to the API

None.

## Specifications

| Folder in `specifications/` | Content | Operations |
|---|---|---|
| `original/` | As provided by the API, unchanged | 49 |
| `standardized/` | The original adapted to RESTgym, given to the tools by default | 49 |
| `corrected/` | The standardized one, fixed to match the implementation | 49 |

### Original

OpenAPI 3.0.0 in YAML, written by hand by the developers of the API.

Source: [`api/v3/openapi.yaml`](https://github.com/confluentinc/kafka-rest/blob/534aabbfba81cd74b747dad8cce44280d718a50d/api/v3/openapi.yaml) in the original repository.

### Standardized

Changes from the original:

- **Server:** only `http://localhost:8082` is kept, of the three servers of the original. The other two are Confluent Server and Confluent Cloud, which RESTgym does not run.
- **Base path:** `/v3` is moved into the paths (e.g., `/v3/clusters` instead of `/clusters`), for the tools that do not handle base paths.

### Corrected

Changes from the standardized specification:

- **`ConsumerGroupData`:** the property `consumer` is renamed `consumers`, as the API writes it. The original also requires `consumers`, so it contradicts itself.
- **Request bodies:** they are required, except in `POST .../topics/{topic_name}/records`, which accepts an empty body.
- **`POST /v3/clusters/{cluster_id}/acls:batch`:** it answers 204, not 201.
- **Response 404:** it is added to the 32 operations on a cluster that did not declare it, because the cluster may not exist.
- **Response 422:** it is added to the 11 operations with a body that did not declare it. The API answers it to a body with unknown fields and, except in the 6 operations on configurations, to a missing body.
- **Responses 400 and 415:** 400 is added to `.../records:batch`. 415 is added to the two operations that produce records (`.../records` and `.../records:batch`), which accept only JSON.
- **`GET /v3/clusters/{cluster_id}/topics`:** the query parameter `includeAuthorizedOperations` is added.

### Differences in the Swagger 2.0 files

- `nullable` becomes `x-nullable`, since Swagger 2.0 does not support it.
- The schema `AnyValue` becomes `{}`, so it no longer states that the value can be null.

## Known behavior

These behaviors come from the original API, and RESTgym keeps them:

- There is only one broker, so creating a topic with a replication factor above 1 fails.
- The 6 operations that change configurations answer 500 to a missing body.

## Changes since RESTgym 2

- **ACLs:** the authorizer of Kafka is enabled, so the 4 operations on ACLs work. Before, they always answered 400.
- **Version of the specification:** the specification is that of version 7.5.0, the one that RESTgym runs. RESTgym 2 ran the same version of the API, but used the specification of version 8.0, which describes features that 7.5.0 does not have.
- **Operations:** 49 instead of 50. `GET /v3/clusters/{cluster_id}/topics/{topic_name}/partitions/{partition_id}/offset` is no longer in the specification, because it was added to the API in version 8.0. In RESTgym 2, no tool could cover it.

The results of this API in RESTgym 3 are not comparable with those in RESTgym 2.

Other changes, common to all the APIs, are in [the list of the APIs of RESTgym](https://github.com/restgym/restgym/blob/main/apis/README.md#changes-since-restgym-2).
