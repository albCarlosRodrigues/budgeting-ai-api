# Budgeting — API Inteligente com Reconhecimento de Fala e Spring Boot

API REST desenvolvida com **Spring Boot** e **Spring AI** para registrar e consultar despesas, além de interagir por texto e por voz com modelos da OpenAI.

O projeto aceita comandos em áudio, transcreve a fala, interpreta a intenção do usuário, executa operações reais de cadastro ou consulta no banco de dados e devolve uma resposta em áudio.

## Visão geral

Exemplo de fluxo principal:

```text
Usuário envia áudio
        ↓
OpenAI Transcription API transforma áudio em texto
        ↓
ChatClient interpreta a solicitação
        ↓
Tool Calling executa o caso de uso adequado
        ↓
MySQL persiste ou consulta as transações
        ↓
OpenAI Speech API gera uma resposta em áudio
        ↓
API retorna um arquivo MP3
```

Exemplo de comando por voz:

> "Gastei 80 reais na farmácia."

A aplicação transcreve a fala, identifica o valor e a categoria, registra a transação no banco e gera uma confirmação em áudio.

## Tecnologias utilizadas

| Tecnologia | Finalidade |
| --- | --- |
| Java 25 | Linguagem e runtime da aplicação |
| Spring Boot 4.0.6 | Estrutura da aplicação web |
| Spring AI 2.0.0-M4 | Integração com modelos da OpenAI |
| OpenAI Chat Model | Interpretação de prompts e decisões |
| OpenAI Whisper (`whisper-1`) | Transcrição de áudio |
| OpenAI Text-to-Speech (`gpt-4o-mini-tts`) | Geração de resposta em áudio |
| Tool Calling | Execução de funções Java pelo assistente |
| Spring Data JPA | Persistência dos dados |
| MySQL 9.6 | Banco de dados |
| Docker Compose | Execução local do banco |
| Lombok | Redução de código repetitivo |
| Gradle | Gerenciamento de dependências e build |

## Funcionalidades

- Chat simples utilizando o modelo da OpenAI.
- Transcrição de áudio em português brasileiro.
- Conversão de texto em áudio MP3.
- Registro de transações financeiras.
- Consulta de transações por categoria.
- Registro inteligente de gastos a partir de comandos em áudio.
- Resposta falada gerada automaticamente após o processamento.
- Persistência em banco MySQL executado com Docker Compose.

## Categorias disponíveis

As categorias disponíveis no domínio da aplicação são:

```java
GROCERIES
PHARMA
AUTO
```

## Arquitetura

O projeto segue uma separação em camadas:

```text
src/main/java/com/example/budgeting
├── application
│   ├── input
│   │   └── PersistTransactionInput.java
│   ├── output
│   │   └── TransactionOutput.java
│   ├── ListTransactionsByCategoryUseCase.java
│   └── PersistTransactionUseCase.java
│
├── domain
│   ├── Category.java
│   ├── Transaction.java
│   ├── TransactionId.java
│   └── TransactionRepository.java
│
├── infrastructure
│   ├── http
│   │   ├── request
│   │   │   └── TransactionRequest.java
│   │   ├── response
│   │   │   └── TransactionResponse.java
│   │   └── TransactionController.java
│   │
│   └── persistence
│       ├── entity
│       │   └── TransactionEntity.java
│       └── repository
│           ├── JpaTransactionRepository.java
│           └── TransactionEntityRepository.java
│
├── BudgetingApplication.java
├── ChatClientController.java
├── ChatModelController.java
├── TextToSpeechController.java
└── TranscriptionController.java
```

Os prompts do assistente ficam em:

```text
src/main/resources/prompts/system-message.st
```

## Pré-requisitos

Antes de executar o projeto, instale:

- **JDK 25** padrão, como Eclipse Temurin 25.
- **Docker Desktop** em execução.
- Uma **API Key da OpenAI Platform** com créditos disponíveis.
- IntelliJ IDEA ou terminal com suporte ao Gradle Wrapper.

> Evite utilizar builds experimentais do Java, como `loom-ea`, pois eles podem causar falhas SSL durante as requisições à OpenAI.

## Configuração da chave da OpenAI

A aplicação utiliza a variável de ambiente:

```text
OPENAI_API_KEY
```

No Windows PowerShell, para configurar apenas no terminal atual:

```powershell
$env:OPENAI_API_KEY="sk-proj-sua-chave-aqui"
```

Para configurar de forma persistente no Windows:

```powershell
setx OPENAI_API_KEY "sk-proj-sua-chave-aqui"
```

Após utilizar `setx`, reinicie o IntelliJ ou abra um novo terminal.

No IntelliJ, também é possível configurar em:

```text
Run > Edit Configurations > BudgetingApplication > Environment variables
```

Adicione:

```text
OPENAI_API_KEY=sk-proj-sua-chave-aqui
```

> Nunca salve a chave real no Git, no `application.properties` ou em arquivos versionados.

## Configuração da aplicação

Arquivo:

```text
src/main/resources/application.properties
```

Configuração utilizada no projeto:

```properties
spring.application.name=budgeting

spring.jpa.hibernate.ddl-auto=create

spring.ai.openai.api-key=${OPENAI_API_KEY}

spring.ai.openai.chat.options.model=gpt-4o-mini
spring.ai.openai.chat.options.response-format.type=TEXT

spring.ai.model.audio.transcription=openai
spring.ai.openai.audio.transcription.options.model=whisper-1
spring.ai.openai.audio.transcription.options.language=pt
spring.ai.openai.audio.transcription.options.temperature=0
spring.ai.openai.audio.transcription.options.response-format=text
spring.ai.openai.audio.transcription.options.prompt=Áudio em português brasileiro.\
  Áudio contém descrição de gastos financeiros. \
  As frases geralmente contêm: \
    - um valor em reais (número + "reais"); \
    - uma ação (gastei, paguei, comprei); \
    - um local ou estabelecimento (mercado, farmácia, restaurante, loja, etc.).

spring.ai.model.audio.speech=openai
spring.ai.openai.audio.speech.options.model=gpt-4o-mini-tts
spring.ai.openai.audio.speech.options.voice=nova
spring.ai.openai.audio.speech.options.speed=1.2

logging.level.org.springframework.ai=DEBUG
```

## Banco de dados com Docker

O arquivo `compose.yml` cria um container MySQL para desenvolvimento local:

```yaml
services:
  database:
    image: mysql:9.6
    environment:
      MYSQL_DATABASE: transaction
      MYSQL_ROOT_PASSWORD: root
      MYSQL_USER: app
      MYSQL_PASSWORD: app
    ports:
      - "3307:3306"
    volumes:
      - transaction_data:/var/lib/mysql
    healthcheck:
      test: [ "CMD", "mysqladmin", "ping", "-h", "localhost", "-uapp", "-papp" ]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  transaction_data:
```

Com o Docker Desktop aberto, o Spring Boot pode iniciar o serviço definido no Compose ao executar a aplicação.

## Executando o projeto

Pelo Windows PowerShell, na raiz do projeto:

```powershell
.\gradlew bootRun
```

Ou execute a classe:

```text
BudgetingApplication.java
```

A aplicação ficará disponível em:

```text
http://localhost:8080
```

## Endpoints

### Chat utilizando `OpenAiChatModel`

```http
GET /api/chat-model?prompt=Bom%20dia
```

### Chat utilizando `ChatClient`

```http
GET /api/chat?prompt=Bom%20dia
```

### Transcrever um áudio

```http
POST /api/transcribe
Content-Type: multipart/form-data
```

Campo esperado:

```text
file
```

### Gerar áudio a partir de texto

```http
POST /api/sinthesize
Content-Type: application/json

{
  "text": "O valor total do serviço ficou em 80 reais."
}
```

Resposta:

```text
audio.mp3
```

### Cadastrar uma transação

```http
POST /transactions
Content-Type: application/json

{
  "description": "Compra no mercadinho da esquina",
  "category": "GROCERIES",
  "amount": 12533
}
```

Exemplo de resposta:

```json
{
  "id": "6e498720-d182-4526-ab6b-000000000000",
  "category": "GROCERIES",
  "description": "Compra no mercadinho da esquina",
  "amount": 12533.0
}
```

### Consultar transações por categoria

```http
GET /transactions/GROCERIES
```

### Processar uma transação por áudio com IA

```http
POST /transactions/ai
Content-Type: multipart/form-data
```

Campo esperado:

```text
file
```

Esse endpoint transcreve o áudio, executa o cadastro ou consulta identificada pela IA e devolve uma resposta em formato MP3.

## Exemplos com o HTTP Client do IntelliJ

### Cadastro manual

```http
###
POST http://localhost:8080/transactions
Content-Type: application/json

{
  "description": "Compra no mercadinho da esquina",
  "category": "GROCERIES",
  "amount": 12533
}
```

### Consulta por categoria

```http
###
GET http://localhost:8080/transactions/GROCERIES
```

### Transcrição de áudio

```http
###
POST http://localhost:8080/api/transcribe
Content-Type: multipart/form-data; boundary=boundary

--boundary
Content-Disposition: form-data; name="file"; filename="recording-1.m4a"

< ./src/test/resources/audio/recording-1.m4a
--boundary--
```

### Fluxo inteligente completo

```http
###
POST http://localhost:8080/transactions/ai HTTP/1.1
Content-Type: multipart/form-data; boundary=boundary

--boundary
Content-Disposition: form-data; name="file"; filename="recording-1.m4a"

< ./src/test/resources/audio/recording-1.m4a
--boundary--
```

## Testes de integração

Os testes criados durante o desenvolvimento ficam em:

```text
src/test/java/com/example/budgeting
├── OpenAiChatModelIT.java
├── OpenAiChatClientIT.java
├── ToolCallingIT.java
├── OpenAiTranscriptionModelIT.java
└── OpenAiSpeechModelIT.java
```

Para os testes de transcrição, adicione seus áudios em:

```text
src/test/resources/audio
```

Exemplo:

```text
recording-1.m4a
recording-2.m4a
recording-3.m4a
recording-4.m4a
recording-5.m4a
recording-6.m4a
```

Execute os testes pelo IntelliJ ou com:

```powershell
.\gradlew test
```

## Tool Calling

A aplicação disponibiliza os casos de uso para a IA por meio de ferramentas:

- `persist-transaction`: registra uma nova transação financeira.
- `list-transactions-by-category`: consulta transações por categoria.

O prompt de sistema orienta o modelo a extrair informações financeiras e selecionar a categoria mais adequada:

```text
Você é um assistente financeiro.
Sua tarefa é extrair dados de transações e usar as ferramentas disponíveis para manipular transações.
Ao registrar uma transação, escolha a categoria que melhor se adapta ao contexto.
```

## Observações importantes

- A API da OpenAI é cobrada separadamente do ChatGPT e requer créditos disponíveis na OpenAI Platform.
- O endpoint de síntese está nomeado como `/api/sinthesize` para refletir o código desenvolvido nas aulas.
- A configuração `spring.jpa.hibernate.ddl-auto=create` recria a estrutura do banco ao iniciar a aplicação; em ambiente real, utilize uma estratégia de migração apropriada.
- Com `logging.level.org.springframework.ai=DEBUG`, detalhes das chamadas de IA e ferramentas podem aparecer no console durante o desenvolvimento.
- Não versionar credenciais, chaves de API ou arquivos de configuração contendo segredos.

## Possíveis evoluções

- Criar novas categorias de transações.
- Implementar autenticação e separação de dados por usuário.
- Criar relatórios mensais e totais por categoria.
- Adicionar validações de entrada e tratamento global de erros.
- Persistir histórico da conversa com o assistente.
- Desenvolver uma interface web ou aplicativo mobile para gravação e consulta de gastos.

## Autor

Projeto desenvolvido durante o curso de Spring Boot e Inteligência Artificial da DIO.
