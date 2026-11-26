
# Event & Email Microservices

[![Java](https://img.shields.io/badge/Java-17%2B-orange)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Framework-Spring%20Boot-brightgreen)](https://spring.io/projects/spring-boot)
[![Spring Data JPA](https://img.shields.io/badge/Persistence-Spring%20Data%20JPA-blue)](https://spring.io/projects/spring-data-jpa)
[![AWS SES](https://img.shields.io/badge/Cloud-Amazon%20SES-orange)](https://aws.amazon.com/ses/)
[![H2 Database](https://img.shields.io/badge/Database-H2-blue)](https://www.h2database.com/)
[![Maven](https://img.shields.io/badge/Build-Maven-red)](https://maven.apache.org/)

Plataforma de microsserviços desenvolvida com **Java e Spring Boot**, com foco no gerenciamento de eventos, inscrição de participantes, comunicação entre serviços e envio de e-mails utilizando o Amazon Simple Email Service (AWS SES).

---

## Sobre o projeto

O **Event & Email Microservices** é uma aplicação backend baseada em arquitetura de microsserviços, desenvolvida para demonstrar a construção de serviços independentes e a integração entre aplicações utilizando APIs REST.

A plataforma é composta por dois microsserviços com responsabilidades distintas:

- **Event Microservice:** responsável pelo gerenciamento de eventos, consulta de eventos futuros e inscrição de participantes.
- **Email Microservice:** responsável pelo processamento de solicitações de envio de e-mails, utilizando a integração com o Amazon SES.

A comunicação entre os serviços acontece por meio de requisições HTTP, permitindo que o microsserviço de eventos utilize as funcionalidades de envio de e-mails disponibilizadas pelo serviço especializado.

O projeto explora conceitos de arquitetura distribuída, integração entre aplicações, persistência de dados, gerenciamento de dependências e utilização de serviços em nuvem.

## Arquitetura da aplicação

A solução utiliza uma arquitetura baseada em microsserviços, na qual cada aplicação possui responsabilidades independentes.

```text
                  Cliente
                     |
                     v
            Event Microservice
             Spring Boot :8080
                     |
                     | HTTP / REST
                     v
            Email Microservice
             Spring Boot :8090
                     |
                     | AWS SDK
                     v
              Amazon SES (AWS)
                     |
                     v
                 Destinatário
```

### Fluxo de comunicação

1. O cliente realiza uma requisição ao Event Microservice.
2. O microsserviço processa a operação solicitada.
3. Quando necessário, realiza uma chamada HTTP ao Email Microservice.
4. O serviço de e-mail processa a solicitação e integra-se ao Amazon SES.
5. O Amazon SES realiza o processamento e o envio da mensagem ao destinatário.

## Microsserviços

### Event Microservice

Responsável pelo gerenciamento de eventos e inscrições de participantes.

Principais funcionalidades:

- Consulta de todos os eventos cadastrados.
- Listagem de eventos futuros com base nas datas.
- Cadastro de novos eventos.
- Registro de participantes em eventos.
- Validação da capacidade máxima de participantes.
- Persistência de dados utilizando H2 Database.
- Integração com o Email Microservice para solicitações de envio de e-mails.

### Email Microservice

Responsável pelo processamento e envio de mensagens eletrônicas.

Principais funcionalidades:

- Disponibilização de endpoint REST para envio de e-mails.
- Recebimento de destinatário, assunto e conteúdo da mensagem.
- Integração com Amazon SES utilizando AWS SDK for Java.
- Processamento de solicitações de envio de mensagens.
- Tratamento de exceções e falhas durante a integração com a AWS.

## Tecnologias utilizadas

| Tecnologia | Descrição |
|---|---|
| Java | Linguagem principal de desenvolvimento |
| Spring Boot | Framework para desenvolvimento das aplicações |
| Spring Web | Construção de APIs REST |
| Spring Data JPA | Abstração da camada de persistência |
| Hibernate | Mapeamento objeto-relacional (ORM) |
| H2 Database | Banco de dados relacional utilizado pelo Event Microservice |
| Spring Cloud OpenFeign | Comunicação HTTP declarativa, quando configurado |
| AWS SDK for Java | Integração com serviços da AWS |
| Amazon SES | Serviço de envio de e-mails |
| Maven | Gerenciamento de dependências e build |
| Lombok | Redução de código repetitivo |

## Arquitetura e conceitos aplicados

O projeto contempla a aplicação de conceitos importantes para o desenvolvimento de sistemas distribuídos:

- Arquitetura de microsserviços.
- Separação de responsabilidades entre aplicações.
- Comunicação entre serviços utilizando HTTP/REST.
- Desenvolvimento de APIs RESTful.
- Integração com serviços externos.
- Persistência de dados com Spring Data JPA.
- Mapeamento objeto-relacional com Hibernate.
- Gerenciamento de eventos e inscrições.
- Integração com serviços de nuvem utilizando AWS SDK.
- Tratamento de exceções e falhas de comunicação.
- Gerenciamento de dependências com Maven.

## Estrutura do projeto

A aplicação está organizada em dois projetos independentes, cada um com sua própria estrutura Spring Boot:

```text
email-platform/
├── event-microservice/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   └── resources/
│   │   └── test/
│   └── pom.xml
│
├── email-microservice/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   └── resources/
│   │   └── test/
│   └── pom.xml
│
├── .gitignore
└── README.md
```

*Observação: a estrutura apresentada é ilustrativa e pode variar conforme a organização atual do repositório.*

## Executando a aplicação

### Pré-requisitos

Antes de executar os microsserviços, certifique-se de possuir:

- JDK compatível com a versão Java configurada nos projetos.
- Maven.
- Conta AWS com acesso ao Amazon SES.
- Credenciais AWS válidas.
- Permissões IAM adequadas para envio de e-mails.

### 1. Clonando o repositório

```bash
git clone https://github.com/ghsantos-software/email-platform.git
```

Acesse o diretório principal:

```bash
cd email-platform
```

### 2. Configurando o Amazon SES

O Email Microservice utiliza o Amazon Simple Email Service para realizar o envio de mensagens.

Antes de executar a aplicação, configure:

- Credenciais de acesso à AWS.
- Região AWS utilizada pelo serviço.
- Remetente verificado no Amazon SES.
- Permissões IAM necessárias para realizar o envio de mensagens.

As credenciais podem ser disponibilizadas por meio da AWS CLI, de um perfil de credenciais ou de variáveis de ambiente, conforme a configuração do projeto.

**Importante:** nunca versione chaves de acesso, senhas ou tokens de sessão da AWS no GitHub.

Caso a conta esteja em ambiente de sandbox do SES, os destinatários também precisam atender às restrições de verificação do serviço.

### 3. Executando o Email Microservice

Acesse o diretório do microsserviço de e-mail:

```bash
cd email-microservice
```

Execute a aplicação:

```bash
mvn spring-boot:run
```

O serviço está configurado para utilizar a porta `8090`.

URL base:

```text
http://localhost:8090
```

### 4. Executando o Event Microservice

Em outro terminal, acesse o diretório do microsserviço de eventos:

```bash
cd event-microservice
```

Execute a aplicação:

```bash
mvn spring-boot:run
```

O serviço está configurado para utilizar a porta `8080`.

URL base:

```text
http://localhost:8080
```

**Importante:** verifique se a URL configurada no cliente HTTP do Event Microservice corresponde ao endereço e à porta utilizados pelo Email Microservice.

## Endpoints da API

### Event Microservice

<text>URL base: `http://localhost:8080`</text>

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/events` | Consulta todos os eventos cadastrados |
| GET | `/events/upcoming` | Consulta os eventos futuros |
| POST | `/events` | Cadastra um novo evento |
| POST | `/events/{id}` | Registra um participante em um evento |

### Cadastro de evento

**POST** `/events`

Exemplo de requisição:

```json
{
  "maxParticipants": 20,
  "registeredParticipants": 0,
  "date": "28/11/2026",
  "title": "Java Developer Meetup",
  "description": "Evento de tecnologia para desenvolvedores Java."
}
```

### Inscrição de participante

**POST** `/events/{id}`

Exemplo de requisição:

```json
{
  "participantEmail": "participante@exemplo.com"
}
```

A aplicação realiza a verificação da capacidade disponível antes de registrar o participante.

### Email Microservice

<text>URL base: `http://localhost:8090`</text>

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/api/email/send` | Solicita o envio de um e-mail por meio do Amazon SES |

### Envio de e-mail

**POST** `/api/email/send`

Exemplo de requisição:

```json
{
  "to": "destinatario@exemplo.com",
  "subject": "Inscrição em evento",
  "body": "Sua inscrição foi recebida."
}
```

O processamento da solicitação depende de credenciais AWS válidas, permissões adequadas e configuração correta do Amazon SES.

## Banco de dados

O **Event Microservice** utiliza o H2 Database como mecanismo de persistência dos dados relacionados aos eventos e às inscrições dos participantes.

O H2 é um banco de dados relacional escrito em Java, utilizado neste projeto como solução de armazenamento para o ambiente de desenvolvimento e aprendizado.

A camada de persistência utiliza Spring Data JPA e Hibernate para o mapeamento e gerenciamento das entidades.

## Tratamento de erros

O Email Microservice utiliza a exceção personalizada `EmailServiceException` para representar falhas durante o processamento das solicitações de envio de e-mails.

Entre os possíveis cenários de falha estão:

- Credenciais AWS inválidas.
- Permissões IAM insuficientes.
- Remetentes ou destinatários não verificados, conforme as regras do Amazon SES.
- Problemas de comunicação com os serviços da AWS.
- Rejeição de mensagens pelo serviço de e-mail.

O tratamento adequado dessas situações contribui para a confiabilidade e manutenção da aplicação.

## Objetivos de aprendizado

Este projeto foi desenvolvido com foco na prática de conceitos importantes do desenvolvimento backend e da arquitetura de microsserviços.

Durante sua implementação, são explorados:

- Desenvolvimento backend com Java e Spring Boot.
- Arquitetura de microsserviços.
- Comunicação entre aplicações independentes.
- Construção e integração de APIs REST.
- Gerenciamento de eventos e inscrições.
- Persistência de dados com Spring Data JPA.
- Utilização do H2 Database.
- Integração com serviços externos.
- Consumo de serviços da AWS utilizando AWS SDK.
- Envio de e-mails com Amazon SES.
- Tratamento de exceções.
- Gerenciamento de dependências com Maven.

## Melhorias futuras

Algumas melhorias que podem ser incorporadas à solução:

- Implementação de testes unitários e de integração.
- Documentação das APIs utilizando OpenAPI/Swagger.
- Containerização dos microsserviços com Docker.
- Configuração de ambiente local utilizando Docker Compose.
- Implementação de pipelines de CI/CD.
- Centralização e padronização de logs.
- Implementação de métricas e monitoramento.
- Estratégias de resiliência para comunicação entre serviços.
- Implementação de mensageria para processamento assíncrono.

## Documentação oficial

Documentações utilizadas como referência durante o desenvolvimento:

- [Java](https://docs.oracle.com/en/java/)
- [Spring Boot](https://docs.spring.io/spring-boot/index.html)
- [Spring Web](https://docs.spring.io/spring-framework/reference/web/webmvc.html)
- [Spring Data JPA](https://docs.spring.io/spring-data/jpa/reference/)
- [Spring Cloud OpenFeign](https://docs.spring.io/spring-cloud-openfeign/reference/)
- [Hibernate ORM](https://hibernate.org/orm/documentation/)
- [H2 Database](https://www.h2database.com/html/main.html)
- [AWS SDK for Java](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/home.html)
- [Amazon SES](https://docs.aws.amazon.com/ses/)

## Autor

**ghsantos-software**

Projeto desenvolvido com foco no aprendizado e aperfeiçoamento de conhecimentos em desenvolvimento backend com Java e Spring Boot, arquitetura de microsserviços, integração entre aplicações e utilização de serviços em nuvem da AWS.

---

**Desenvolvido com Java, Spring Boot e Amazon SES.**

🔗 **Repositório:** [github.com/ghsantos-software/email-platform](https://github.com/ghsantos-software/email-platform)
