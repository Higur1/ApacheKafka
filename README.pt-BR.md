# Estudos de Apache Kafka

[English](README.md) | Português

![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3-6DB33F?logo=springboot&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?logo=apachekafka&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

Projeto de estudo de Apache Kafka com Spring Boot, feito durante um curso de Kafka. Tem dois fluxos independentes: mensagens de texto e eventos de pagamento em JSON, cada um com seu produtor e consumidor, mais um Docker Compose com Zookeeper, Kafka e Kafdrop para inspecionar os tópicos.

## Como funciona

### Mensagens de texto

- `str-producer` expõe um endpoint REST que publica mensagens de texto no `str-topic`, criado com 2 partições
- `str-consumer` escuta o `str-topic` com dois grupos de consumidores, anotação de listener customizada, container factory que valida as mensagens e tratamento de erro customizado

### Eventos de pagamento

- `payment-service` recebe um pagamento por `POST /payments` e publica como JSON no `payment-topic`
- `json-consumer` consome os eventos de pagamento em JSON do `payment-topic`

## Módulos

| Módulo | O que faz |
|---|---|
| `str-producer` | Publica mensagens de texto no `str-topic` |
| `str-consumer` | Consome mensagens de texto com validação e tratamento de erro |
| `payment-service` | Recebe pagamentos por REST e publica eventos JSON |
| `json-consumer` | Consome eventos de pagamento em JSON |

## Tecnologias

| Tecnologia | O que faz aqui |
|---|---|
| Apache Kafka | Broker de mensagens, tópicos e partições |
| Spring Kafka | Configuração de produtor e consumidor, `KafkaTemplate` e `@KafkaListener` |
| Spring Boot 3 e Java 17 | Os quatro serviços |
| Lombok | Menos código repetitivo nos modelos |
| Docker Compose | Zookeeper, Kafka e Kafdrop rodando localmente |
| Kafdrop | Interface web para inspecionar tópicos e mensagens |

## Como rodar

Suba o Kafka primeiro:

```bash
docker compose up -d
```

O Kafdrop fica em `http://localhost:19000`.

Depois rode cada módulo da sua pasta:

```bash
cd str-producer
./mvnw spring-boot:run
```

Repita para `str-consumer`, `payment-service` e `json-consumer`, cada um no seu terminal.

## Autor

**Higor Amaral Hungria**, desenvolvedor backend com foco em Java e Spring Boot, também trabalhando com TypeScript e Node.js.

- GitHub: [github.com/Higur1](https://github.com/Higur1)
- LinkedIn: [linkedin.com/in/higorhungria](https://www.linkedin.com/in/higorhungria)
