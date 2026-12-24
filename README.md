# Apache Kafka Studies

English | [Português](README.pt-BR.md)

![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3-6DB33F?logo=springboot&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?logo=apachekafka&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

Study project on Apache Kafka with Spring Boot, built while taking a Kafka course. It has two independent flows: plain text messages and JSON payment events, each with its own producer and consumer, plus a Docker Compose setup with Zookeeper, Kafka and Kafdrop to inspect the topics.

## How it works

### Text messages

- `str-producer` exposes a REST endpoint that publishes text messages to `str-topic`, created with 2 partitions
- `str-consumer` listens to `str-topic` with two consumer groups, a custom listener annotation, a container factory that validates messages and a custom error handler

### Payment events

- `payment-service` receives a payment through `POST /payments` and publishes it as JSON to `payment-topic`
- `json-consumer` consumes the JSON payment events from `payment-topic`

## Modules

| Module | What it does |
|---|---|
| `str-producer` | Publishes text messages to `str-topic` |
| `str-consumer` | Consumes text messages with validation and error handling |
| `payment-service` | Receives payments by REST and publishes JSON events |
| `json-consumer` | Consumes JSON payment events |

## Tech stack

| Technology | What it does here |
|---|---|
| Apache Kafka | Message broker, topics and partitions |
| Spring Kafka | Producer and consumer configuration, `KafkaTemplate` and `@KafkaListener` |
| Spring Boot 3 and Java 17 | The four services |
| Lombok | Less boilerplate in the models |
| Docker Compose | Zookeeper, Kafka and Kafdrop running locally |
| Kafdrop | Web UI to inspect topics and messages |

## How to run

Start Kafka first:

```bash
docker compose up -d
```

Kafdrop is available at `http://localhost:19000`.

Then run each module from its folder:

```bash
cd str-producer
./mvnw spring-boot:run
```

Repeat for `str-consumer`, `payment-service` and `json-consumer`, each in its own terminal.

## Author

**Higor Amaral Hungria**, backend developer focused on Java and Spring Boot, also working with TypeScript and Node.js.

- GitHub: [github.com/Higur1](https://github.com/Higur1)
- LinkedIn: [linkedin.com/in/higorhungria](https://www.linkedin.com/in/higorhungria)
