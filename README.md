# Java Bank 🏦

API RESTful de sistema bancário desenvolvida com Spring Boot, oferecendo funcionalidades completas de carteira digital, depósitos, transferências e extrato bancário.

## 📋 Sobre o Projeto

Java Bank é uma aplicação backend robusta que simula operações bancárias modernas. O sistema permite criar carteiras digitais, realizar depósitos, transferências entre contas e consultar extratos detalhados com paginação.  Implementa validações de negócio, controle transacional e rastreamento de operações.

## ✨ Funcionalidades

- 💳 **Gerenciamento de Carteiras** - Criar e deletar carteiras digitais
- 💰 **Depósitos** - Realizar depósitos com valor mínimo de R$ 10,00
- 🔄 **Transferências** - Transferir dinheiro entre carteiras
- 📊 **Extrato Bancário** - Consultar histórico de transações com paginação
- ✅ **Validações** - CPF, Email e valores monetários
- 🔒 **Controle Transacional** - Garantia de consistência nas operações
- 📍 **Rastreamento IP** - Registro do IP em cada depósito
- 🔐 **Versionamento Otimista** - Controle de concorrência em operações

## 🛠️ Tecnologias Utilizadas

- **Java 21** - Linguagem de programação
- **Spring Boot 3.3.3** - Framework principal
- **Spring Data JPA** - Persistência de dados
- **Spring Validation** - Validação de dados
- **MySQL** - Banco de dados relacional
- **Hibernate** - ORM (Object-Relational Mapping)
- **Maven** - Gerenciador de dependências
- **Docker** - Containerização do banco de dados
- **Bruno** - Cliente HTTP para testes de API (4. 4%)

## 🗄️ Modelo de Dados

### Entidades e Relacionamentos

```
Wallet (tb_wallets)
├── walletId:  UUID (PK)
├── cpf: String (unique)
├── email: String (unique)
├── name: String
├── balance: BigDecimal
└── version: Long (@Version)

Deposit (tb_deposits)
├── depositId: UUID (PK)
├── wallet: Wallet (ManyToOne)
├── depositValue: BigDecimal
├── depositDateTime: LocalDateTime
└── ipAddress: String

Transfer (tb_transfers)
├── transferId: UUID (PK)
├── sender: Wallet (ManyToOne)
├── receiver: Wallet (ManyToOne)
├── transferValue: BigDecimal
└── transferDateTime: LocalDateTime
```

### Relacionamentos

- **Wallet → Deposit**: `OneToMany` (Uma carteira pode ter múltiplos depósitos)
- **Wallet → Transfer (Sender)**: `OneToMany` (Uma carteira pode enviar múltiplas transferências)
- **Wallet → Transfer (Receiver)**: `OneToMany` (Uma carteira pode receber múltiplas transferências)

## 📦 Estrutura do Projeto

```
Java-Bank/
├── src/
│   └── main/
│       ├── java/
│       │   └── tech/
│       │       └── buildrun/
│       │           └── jbank/
│       │               ├── controller/
│       │               │   ├── dto/
│       │               │   ├── WalletController.java
│       │               │   └── TransferController.java
│       │               ├── entities/
│       │               │   ├── Wallet.java
│       │               │   ├── Deposit.java
│       │               │   └── Transfer.java
│       │               ├── repository/
│       │               │   ├── WalletRepository.java
│       │               │   ├── DepositRepository.java
│       │               │   └── TransferRepository.java
│       │               ├── service/
│       │               │   ├── WalletService.java
│       │               │   └── TransferService.java
│       │               ├── exception/
│       │               └── JbankApplication.java
│       └── resources/
│           └── application.properties
├── docker/
│   └── docker-compose.yml
├── collection/
│   └── [Bruno API Collection]
├── pom.xml
└── README. md
```

## 🚀 Como Executar

### Pré-requisitos

- Java 21 ou superior
- Maven 3.6+
- Docker e Docker Compose

### Passo 1: Clone o repositório

```bash
git clone https://github.com/matalvesdev/Java-Bank.git
cd Java-Bank
```

### Passo 2: Inicie o banco de dados MySQL com Docker

```bash
cd docker
docker-compose up -d
```

Isso irá criar um container MySQL com as seguintes configurações:
- **Database**: jbankdb
- **User**:  jbank
- **Password**: secret
- **Root Password**: 123
- **Port**: 3306

### Passo 3: Execute a aplicação

```bash
# Volte para o diretório raiz
cd ..

# Execute com Maven Wrapper
./mvnw spring-boot:run

# Ou compile e execute o JAR
./mvnw clean package
java -jar target/jbank-0.0.1-SNAPSHOT. jar
```

A aplicação estará disponível em:  `http://localhost:8080`

## 📡 API Endpoints

### Carteiras (Wallets)

#### Criar Carteira
```http
POST /wallets
Content-Type: application/json

{
  "cpf": "123. 456.789-00",
  "email": "usuario@example.com",
  "name":  "João Silva"
}
```

**Resposta**:  `201 Created` com header `Location: /wallets/{walletId}`

**Validações**:
- CPF válido
- Email válido
- CPF e Email únicos no sistema

#### Deletar Carteira
```http
DELETE /wallets/{walletId}
```

**Resposta**: `204 No Content` ou `404 Not Found`

**Regra de Negócio**: Só é possível deletar carteiras com saldo zero

#### Realizar Depósito
```http
POST /wallets/{walletId}/deposits
Content-Type: application/json

{
  "value": 100.00
}
```

**Resposta**: `200 OK`

**Validações**:
- Valor mínimo:  R$ 10,00
- Carteira deve existir

**Informações Capturadas**:
- IP do requisitante
- Data e hora do depósito

#### Consultar Extrato
```http
GET /wallets/{walletId}/statements? page=0&pageSize=10
```

**Parâmetros de Query**:
- `page` (opcional, padrão: 0) - Número da página
- `pageSize` (opcional, padrão: 10) - Tamanho da página

**Resposta**: `200 OK`
```json
{
  "wallet": {
    "walletId": "550e8400-e29b-41d4-a716-446655440000",
    "cpf": "123.456.789-00",
    "name": "João Silva",
    "email": "usuario@example.com",
    "balance": 500.00
  },
  "statements": [
    {
      "statementId": ".. .",
      "type": "deposit",
      "description": "money deposit",
      "statementValue": 100.00,
      "statementDateTime": "2025-12-27T10:30:00",
      "operation": "CREDIT"
    },
    {
      "statementId": "...",
      "type": "transfer",
      "description": "money sent to 660e8400-.. .",
      "statementValue":  50.00,
      "statementDateTime": "2025-12-27T11:00:00",
      "operation": "DEBIT"
    }
  ],
  "pagination": {
    "page":  0,
    "pageSize": 10,
    "totalElements": 25,
    "totalPages": 3
  }
}
```

### Transferências (Transfers)

#### Realizar Transferência
```http
POST /transfers
Content-Type: application/json

{
  "sender": "550e8400-e29b-41d4-a716-446655440000",
  "receiver": "660e8400-e29b-41d4-a716-446655440001",
  "value": 50.00
}
```

**Resposta**: `200 OK`

**Validações**:
- Valor mínimo:  R$ 0,01
- Remetente deve existir
- Destinatário deve existir
- Remetente deve ter saldo suficiente

## ⚙️ Configuração

### application.properties

```properties
spring.application.name=jbank

# MySQL Database Configuration
spring.datasource.url=jdbc:mysql://localhost:3306/jbankdb
spring.datasource.username=jbank
spring.datasource.password=secret
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# JPA/Hibernate Configuration
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

### Docker Compose

```yaml
services:
  mysql:
    image: mysql:latest
    environment:
      - MYSQL_USER=jbank
      - MYSQL_PASSWORD=secret
      - MYSQL_DATABASE=jbankdb
      - MYSQL_ROOT_PASSWORD=123
    ports: 
      - 3306:3306
```

## 🔑 Características Técnicas

### Controle Transacional
Operações de depósito e transferência utilizam `@Transactional` para garantir consistência:

```java
@Transactional
public void transferMoney(TransferMoneyDto dto) {
    // Atualiza saldo do remetente
    // Atualiza saldo do destinatário
    // Registra a transferência
}
```

### Versionamento Otimista
A entidade `Wallet` utiliza `@Version` para controle de concorrência:

```java
@Version
private Long version;
```

### Query Nativa para Extrato
Utiliza UNION para combinar depósitos e transferências em um único extrato:

```sql
SELECT ... FROM tb_transfers WHERE ... 
UNION ALL
SELECT ... FROM tb_deposits WHERE ...
```

### Validações com Bean Validation
- `@CPF` - Valida formato de CPF brasileiro
- `@Email` - Valida formato de email
- `@NotBlank` - Não permite valores vazios
- `@DecimalMin` - Valor mínimo para operações

### Tratamento de Exceções

O sistema possui exceções customizadas: 
- `WalletDataAlreadyExistsException` - CPF/Email já cadastrados
- `WalletNotFoundException` - Carteira não encontrada
- `DeleteWalletException` - Tentativa de deletar carteira com saldo
- `TransferException` - Saldo insuficiente
- `StatementException` - Erro ao processar extrato

## 🧪 Testes

```bash
./mvnw test
```

## 📝 Regras de Negócio

1. **Criação de Carteira**:
   - CPF e Email devem ser únicos
   - Saldo inicial é sempre R$ 0,00

2. **Depósito**: 
   - Valor mínimo:  R$ 10,00
   - Registra IP do requisitante

3. **Transferência**:
   - Valor mínimo: R$ 0,01
   - Remetente deve ter saldo suficiente
   - Ambas as carteiras devem existir

4. **Deleção de Carteira**: 
   - Somente permitido se saldo for R$ 0,00

5. **Extrato**:
   - Operações CREDIT:  depósitos e transferências recebidas
   - Operações DEBIT: transferências enviadas
   - Ordenado por data/hora decrescente

## 🎯 Collection Bruno

O projeto inclui uma coleção Bruno (4.4% do código) para testar todos os endpoints da API.  Importe a pasta `collection/` no Bruno para ter acesso a requisições pré-configuradas.

## 👨‍💻 Autor

Desenvolvido por [matalvesdev](https://github.com/matalvesdev)

## 📄 Licença

Este projeto está sob a licença MIT.  Veja o arquivo LICENSE para mais detalhes.

---

💰 *"Seu banco digital na palma da mão!"* 💰

⭐ Se este projeto foi útil para você, considere dar uma estrela! 
