# 🍕 Pizzaria Italiana

> **Um sistema web moderno para centralizar pedidos, facilitar a experiência de compra e otimizar a operação da Pizzaria Italiana.**

**Status:** 🚧 Em desenvolvimento

---

## 🚀 Funcionalidades principais

* 🛒 **Sistema de pedidos online**

  * Navegação pelo cardápio.
  * Seleção e personalização de produtos.
  * Gerenciamento do carrinho.
  * Finalização de pedidos.

* 💳 **Pagamentos online**

  * Integração com Mercado Pago.
  * Processamento seguro das transações.

* 📍 **Localização e entrega**

  * Geolocalização do cliente.
  * Integração com mapas através do Leaflet.
  * OpenStreetMap como provedor de dados cartográficos.

* 🔔 **Notificações**

  * WhatsApp Business API.
  * E-mail.
  * Push Notifications.
  * Atualizações em tempo real através de WebSocket.

* 🔐 **Segurança**

  * Autenticação e autorização.
  * Spring Security.
  * JWT para autenticação baseada em tokens.
  * Validação de dados com Bean Validation.

* 📊 **Gestão e organização dos pedidos**

  * Centralização das informações.
  * Acompanhamento do status dos pedidos.
  * Redução de erros e retrabalho na operação.

* 📖 **API documentada**

  * Documentação dos endpoints utilizando OpenAPI / Swagger.

* 🧪 **Testes**

  * Testes unitários.
  * Testes de integração.
  * Validação dos endpoints.

---

## 🛠️ Tecnologias, linguagens e ferramentas

### Front-end

* HTML5
* CSS3
* JavaScript
* TypeScript
* React
* Vite

### Back-end

* Java 21+
* Spring Boot
* Spring Web
* Spring Data JPA
* Spring Security
* Bean Validation
* WebSocket

### Banco de dados

* PostgreSQL

### Segurança

* Spring Security
* JWT

### Mapas e localização

* Geolocation API
* Leaflet
* OpenStreetMap

### Pagamentos

* Mercado Pago

### Notificações

* WhatsApp Business API
* E-mail
* Push Notifications
* WebSocket

### Testes

* JUnit
* Mockito
* Spring Boot Test
* Postman

### Documentação

* OpenAPI
* Swagger

### DevOps

* Git
* GitHub
* GitHub Actions
* Docker

### Deploy

* Hospedagem do Front-end
* Hospedagem do Back-end
* Hospedagem do PostgreSQL

---

## ⚙️ Pré-requisitos e instalação

Antes de executar o projeto, certifique-se de possuir instalado:

* [Node.js](https://nodejs.org/)
* Java 21 ou superior
* Maven
* PostgreSQL
* Git
* Docker e Docker Compose, caso opte pela execução via containers

### 1. Clone o repositório

```bash
git clone https://github.com/SEU-USUARIO/pizzaria-italiana.git
cd pizzaria-italiana
```

### 2. Configure o banco de dados

Crie um banco PostgreSQL para a aplicação:

```sql
CREATE DATABASE pizzaria_italiana;
```

Configure as credenciais do banco no arquivo de configuração do back-end.

Exemplo:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/pizzaria_italiana
spring.datasource.username=seu_usuario
spring.datasource.password=sua_senha
```

> **Importante:** não versionar senhas, tokens, chaves de API ou outras credenciais no repositório. O Git já tem problemas suficientes para administrar sem receber suas senhas de brinde.

### 3. Execute o back-end

Entre no diretório do back-end:

```bash
cd backend
```

Execute a aplicação com Maven:

```bash
./mvnw spring-boot:run
```

No Windows:

```bash
mvnw.cmd spring-boot:run
```

### 4. Execute o front-end

Em outro terminal:

```bash
cd frontend
```

Instale as dependências:

```bash
npm install
```

Execute o servidor de desenvolvimento:

```bash
npm run dev
```

A aplicação estará disponível no endereço informado pelo Vite no terminal.

### 5. Execução com Docker

Caso o projeto disponibilize um `docker-compose.yml`, os serviços poderão ser inicializados com:

```bash
docker compose up --build
```

Para executar os containers em segundo plano:

```bash
docker compose up -d --build
```

---

## 🎲 Como usar a aplicação

### Fluxo principal

1. Acesse a aplicação pelo navegador.
2. Consulte o cardápio disponível.
3. Escolha os produtos desejados.
4. Adicione os produtos ao carrinho.
5. Revise o pedido.
6. Informe os dados necessários para entrega.
7. Escolha a forma de pagamento.
8. Finalize o pedido.
9. Acompanhe as atualizações do pedido através das notificações disponíveis.

### Consumo da API

A API REST do back-end será disponibilizada através do Spring Web.

Durante o desenvolvimento, a documentação dos endpoints poderá ser acessada através do **Swagger / OpenAPI**.

Exemplo de requisição:

```http
GET /api/products
```

Exemplo utilizando `curl`:

```bash
curl http://localhost:8080/api/products
```

Para endpoints protegidos, será necessário enviar o token JWT:

```http
Authorization: Bearer SEU_TOKEN_JWT
```

> Os endpoints, métodos HTTP, parâmetros e payloads definitivos serão documentados conforme a API evoluir durante o desenvolvimento.

---

## 🤝 Como contribuir

Contribuições são bem-vindas e ajudam a melhorar o projeto.

### Fluxo recomendado

1. Faça um **fork** do projeto.
2. Crie uma branch para sua alteração:

```bash
git checkout -b feature/nova-funcionalidade
```

3. Implemente as alterações.
4. Execute os testes:

```bash
./mvnw test
```

5. Verifique se o projeto continua funcionando corretamente.
6. Faça o commit:

```bash
git commit -m "feat: adiciona nova funcionalidade"
```

7. Envie a branch:

```bash
git push origin feature/nova-funcionalidade
```

8. Abra um **Pull Request** descrevendo claramente as alterações realizadas.

Procure manter o código organizado, documentado e seguindo os padrões já utilizados no projeto.

---

## 📝 Licença

Este projeto está licenciado sob a **MIT License**.

Você pode utilizar, modificar e distribuir o projeto, desde que mantenha os avisos de copyright e licença aplicáveis.

Consulte o arquivo [`LICENSE`](LICENSE) para obter o texto completo da licença.
