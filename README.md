# Alura Kafka — Ecommerce

Projeto Java desenvolvido durante o curso **Kafka: Produtores, Consumidores e Streams** da Alura. A aplicação demonstra uma arquitetura orientada a eventos com Apache Kafka, separando a criação de pedidos de serviços consumidores responsáveis por fraude, email e log.

## Visão geral

O fluxo começa no serviço `service-neworder`, que envia um pedido para o tópico `ECOMMERCE_NEW_ORDER` e uma mensagem de email para `ECOMMERCE_SEND_EMAIL`. Os demais serviços ficam ouvindo tópicos Kafka e processam as mensagens de forma independente:

- **Detecção de fraude:** consome `ECOMMERCE_NEW_ORDER`.
- **Envio de email:** consome `ECOMMERCE_SEND_EMAIL`.
- **Log:** usa um padrão de assinatura para consumir todos os tópicos cujo nome começa com `ECOMMERCE`.

## Tecnologias

- Java 17
- Apache Maven
- Apache Kafka Clients 3.4.0
- Gson 2.10.1
- SLF4J Simple 1.7.29

## Estrutura do projeto

```text
.
├── pom.xml                  # Projeto Maven agregador
├── common-kafka/            # Classes compartilhadas de produtor, consumidor e serialização
├── service-neworder/        # Produtor que gera pedidos e mensagens de email
├── service-frauddetector/   # Consumidor de pedidos para simular análise de fraude
├── service-email/           # Consumidor que simula o envio de emails
└── service-log/             # Consumidor que registra mensagens de todos os tópicos ECOMMERCE.*
```

### Classes principais

- `KafkaDispatcher<T>`: cria um produtor Kafka e publica mensagens com chave, valor e callbacks.
- `KafkaService<T>`: cria consumidores Kafka, faz polling e executa a função de tratamento associada.
- `GsonSerializer<T>` e `GsonDeserializer<T>`: convertem objetos Java para JSON e vice-versa.
- `NewOrderMain`: gera cinco pedidos aleatórios e publica dois tipos de eventos.
- `FraudDetectorService`: processa registros de `ECOMMERCE_NEW_ORDER`.
- `EmailService`: processa registros de `ECOMMERCE_SEND_EMAIL`.
- `LogService`: assina tópicos que correspondem ao padrão `ECOMMERCE.*`.

## Pré-requisitos

- JDK 17
- Maven 3
- Apache Kafka acessível em `127.0.0.1:9092`

Para o Kafka local, a instalação precisa conter o broker em execução e o ZooKeeper ou o modo KRaft configurado conforme a versão utilizada. Os tópicos podem ser criados automaticamente pelo Kafka, dependendo da configuração do broker.

## Compilação

Na raiz do repositório:

```bash
mvn clean package
```

O projeto Maven agrega os seguintes módulos:

- `common-kafka`
- `service-email`
- `service-frauddetector`
- `service-log`
- `service-neworder`

## Executando os serviços

Inicie o Kafka na porta `127.0.0.1:9092` e execute cada consumidor em um terminal separado. É necessário instalar os artefatos Maven no repositório local antes de executar os módulos dependentes.

```bash
mvn -pl common-kafka install
```

Depois, execute os serviços:

```bash
mvn -pl service-log -q exec:java -Dexec.mainClass=br.com.alura.kafka.LogService

mvn -pl service-frauddetector -q exec:java -Dexec.mainClass=br.com.alura.kafka.FraudDetectorService

mvn -pl service-email -q exec:java -Dexec.mainClass=br.com.alura.kafka.EmailService

mvn -pl service-neworder -q exec:java -Dexec.mainClass=br.com.alura.kafka.NewOrderMain
```

Observação: o projeto não declara o plugin `exec-maven-plugin`. Os comandos acima podem exigir a adição desse plugin ao POM ou a execução das classes pela IDE. Como alternativa, carregue o projeto no IntelliJ IDEA e execute os métodos `main` diretamente.

## Fluxo das mensagens

```text
NewOrderMain
├── ECOMMERCE_NEW_ORDER -> FraudDetectorService
│                         └── simula análise de fraude
└── ECOMMERCE_SEND_EMAIL -> EmailService
                            └── simula envio de email

LogService
└── padrão ECOMMERCE.* -> imprime mensagens de todos os tópicos correspondentes
```

As mensagens usam o UUID do usuário como chave e objetos serializados em JSON como valor. Os consumidores exibem no console a chave, o valor, a partição e o offset de cada registro.
