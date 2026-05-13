# 📐 C4 Model — Diagramas de Arquitetura de Software

> Uma abordagem simples e eficaz para visualizar a arquitetura de sistemas de software em diferentes níveis de abstração.

---

## 🧭 O que é o C4 Model?

O **C4 Model** foi criado por [Simon Brown](https://simonbrown.je/) como uma forma de descrever a arquitetura de software usando um conjunto de diagramas hierárquicos. O nome **C4** vem dos quatro níveis de abstração que o modelo define:

| Nível | Nome | Foco |
|-------|------|-------|
| 1 | **Context** (Contexto) | Visão geral do sistema e seus usuários/sistemas externos |
| 2 | **Container** (Contêiner) | Aplicações, serviços, bancos de dados que compõem o sistema |
| 3 | **Component** (Componente) | Módulos e componentes internos de um contêiner |
| 4 | **Code** (Código) | Classes, interfaces e implementação (geralmente UML) |

> 💡 **Analogia:** Pense como um mapa — você começa com uma visão do país (Context), depois da cidade (Container), depois do bairro (Component) e, por fim, do endereço específico (Code).

---

## 🔍 Os 4 Níveis em Detalhe

### 🌍 Nível 1 — Context Diagram

O diagrama de **contexto** é o mais alto nível de abstração. Ele responde à pergunta:

> *"Qual é o sistema e quem interage com ele?"*

**O que aparece nesse diagrama:**
- 👤 **Pessoas** (usuários, atores)
- 📦 **O próprio sistema** (como uma caixa preta)
- 🌐 **Sistemas externos** com os quais ele se integra

**Ideal para:** apresentar o sistema para stakeholders não técnicos, gerentes e novos membros do time.

---

### 📦 Nível 2 — Container Diagram

O diagrama de **contêiner** abre a caixa do sistema e mostra suas peças principais. Ele responde:

> *"Como o sistema é composto tecnicamente?"*

**O que aparece nesse diagrama:**
- 🖥️ **Aplicações web/mobile** (frontends)
- ⚙️ **APIs e serviços** (backends)
- 🗄️ **Bancos de dados**
- 📨 **Filas de mensagens**
- ☁️ **Serviços externos integrados**


**Ideal para:** devs, arquitetos e times técnicos que precisam entender a infraestrutura geral.

---

### 🧩 Nível 3 — Component Diagram

O diagrama de **componente** detalha o interior de um contêiner específico. Ele responde:

> *"Como esse serviço/aplicação é organizado internamente?"*

**O que aparece nesse diagrama:**
- Módulos, controladores, serviços, repositórios
- Dependências internas entre componentes
- Responsabilidades de cada parte

**Ideal para:** devs que precisam entender a estrutura interna de um microsserviço ou aplicação.

---

### 💻 Nível 4 — Code Diagram

O diagrama de **código** é o mais granular. Ele mostra a implementação real usando UML ou diagramas de classe. Esse nível é **raramente documentado manualmente** — ferramentas de IDE geralmente o geram automaticamente.

---

## 📁 Estrutura do Repositório

```
c4model/
├── 📂 context/          → Diagramas de Contexto (Nível 1)
│   ├── app-weather.puml
│   ├── blog.puml
│   ├── ecommerce.puml
│   ├── login-google.puml
│   └── images/
├── 📂 container/        → Diagramas de Contêiner (Nível 2)
│   ├── blog.puml
│   ├── citizen-report-app..puml
│   ├── jwt.puml
│   ├── spa-ecommerce.puml
│   └── images/
├── 📂 component/        → Diagramas de Componente (Nível 3)
│   ├── auth.puml
│   └── images/
└── 📄 README.md
```

---

## 🌍 Exemplos — Context Diagrams

### 🌤️ App Weather

> Sistema de previsão do tempo que consome uma API externa de clima.

**Atores:** Usuário final  
**Sistemas externos:** Open Weather Map API  

| Diagrama |
|----------|
| ![App Weather Context](context/images/app-weather.png) |

📄 [Ver código fonte](context/app-weather.puml)

---

### ✍️ Blog Pessoal

> Plataforma de blog com dois tipos de usuários: leitores e autores.

**Atores:** Reader, Author  
**Sistemas externos:** —  

| Diagrama |
|----------|
| ![Blog Context](context/images/blog.png) |

📄 [Ver código fonte](context/blog.puml)

---

### 🛒 Ecommerce

> Loja virtual com integração a gateway de pagamento e serviço de e-mail.

**Atores:** Customer, Administrator  
**Sistemas externos:** PayPal Gateway, SendGrid  

| Diagrama |
|----------|
| ![Ecommerce Context](context/images/ecommerce.png) |

📄 [Ver código fonte](context/ecommerce.puml)

---

### 🔐 Login com Google (SaaS App)

> Aplicação SaaS que delega autenticação ao Google Identity Platform via OAuth 2.0.

**Atores:** Usuário  
**Sistemas externos:** Google Identity Platform  

| Diagrama |
|----------|
| ![Login Google Context](context/images/login-google.png) |

📄 [Ver código fonte](context/login-google.puml)

---

## 📦 Exemplos — Container Diagrams

### ✍️ Blog Platform

> Detalhamento interno da plataforma de blog com frontend Vue.js, API PHP/Symfony, banco PostgreSQL, CDN Cloudflare e armazenamento S3.

**Tecnologias:** Vue.js · PHP/Symfony · PostgreSQL · Amazon S3 · Cloudflare · SendGrid  

| Diagrama |
|----------|
| ![Blog Platform Container](container/images/blog-plataform.png) |

📄 [Ver código fonte](container/blog.puml)

<details>
<summary>📋 Contêineres do sistema</summary>

| Contêiner | Tecnologia | Função |
|-----------|-----------|--------|
| Frontend SPA | Vue.js | Interface pública para leitores |
| CMS Admin | Vue.js / Nuxt | Painel de administração para autores |
| API Service | PHP / Symfony | Endpoints RESTful |
| CDN | Cloudflare | Servir assets estáticos e mídia |
| Content Database | PostgreSQL | Artigos, posts, categorias e comentários |
| File Storage | Amazon S3 | Imagens e arquivos de mídia |

</details>

---

### 📱 Citizen Report App

> Aplicativo mobile para reporte de incidentes urbanos com notificações push em tempo real.

**Tecnologias:** React Native · Node.js/Express · MySQL · Firebase Cloud Messaging  

| Diagrama |
|----------|
| ![Citizen Report App Container](container/images/citizen-report-app.png) |

📄 [Ver código fonte](container/citizen-report-app..puml)

<details>
<summary>📋 Contêineres do sistema</summary>

| Contêiner | Tecnologia | Função |
|-----------|-----------|--------|
| Mobile App | React Native | Interface para reporte de incidentes |
| API | Node.js / Express | Lógica de negócio e despacho |
| Database | MySQL | Dados de incidentes e despacho |

</details>

---

### 🔑 Autenticação JWT (Ecommerce)

> Detalha o fluxo de autenticação com JWT em um e-commerce, com serviço de auth dedicado, cache Redis e banco separado.

**Tecnologias:** React · Java/Spring · PHP/Symfony · MySQL · PostgreSQL · Redis  

| Diagrama |
|----------|
| ![JWT Container](container/images/jwt.png) |

📄 [Ver código fonte](container/jwt.puml)

<details>
<summary>📋 Contêineres do sistema</summary>

| Contêiner | Tecnologia | Função |
|-----------|-----------|--------|
| Frontend SPA | React | Interface da loja |
| Auth Service | Java / Spring | Emissão e validação de JWTs |
| API Service | PHP / Symfony | Produtos, pedidos e faturas |
| Auth Database | MySQL | Credenciais e refresh tokens |
| API Database | PostgreSQL | Dados de produtos e pedidos |
| Token Cache | Redis | Blacklist de tokens e sessões |

</details>

---

### 🛒 SPA Ecommerce

> Arquitetura clássica de e-commerce com SPA React, API Node.js, banco MySQL e cache Redis.

**Tecnologias:** React · Node.js/Express · MySQL · Redis  

| Diagrama |
|----------|
| ![SPA Ecommerce Container](container/images/spa-ecommerce.png) |

📄 [Ver código fonte](container/spa-ecommerce.puml)

<details>
<summary>📋 Contêineres do sistema</summary>

| Contêiner | Tecnologia | Função |
|-----------|-----------|--------|
| SPA | React | Interface do cliente |
| API | Node.js / Express | Lógica de negócio e pedidos |
| Database | MySQL | Produtos, pedidos e faturas |
| Cache | Redis | Sessões e dados de produtos |

</details>

---

## 🧩 Exemplos — Component Diagrams

### 🔐 Auth Service

> Arquitetura interna do serviço de autenticação com detalhamento dos componentes, fluxos de autenticação e integração com cache de tokens e banco de dados de credenciais.

**Tecnologias:** React · Java/Spring · PostgreSQL · Redis  

| Diagrama |
|----------|
| ![Auth Service Component](component/images/auth.png) |

📄 [Ver código fonte](component/auth.puml)

<details>
<summary>📋 Componentes do serviço</summary>

| Componente | Tecnologia | Função |
|------------|-------------|--------|
| Auth Controller | Spring MVC | Recebe e roteia requisições HTTP de autenticação |
| Auth Service | Spring Service | Orquestra fluxos de login, logout e renovação de tokens |
| Token Service | Spring Service | Emite e valida tokens JWT de acesso e refresh |
| Password Service | Spring Service | Hash e verificação de senhas de usuários |
| User Repository | Spring Data JPA | Abstrai acesso de leitura e escrita de dados de usuários |
| Token Repository | Spring Data Redis | Abstrai acesso ao cache de tokens (blacklist e refresh tokens) |

**Dependências Externas:**
- **Auth Database** (PostgreSQL): Armazena contas de usuários e senhas hashadas
- **Auth Cache** (Redis): Armazena blacklist de tokens e refresh tokens
- **Frontend SPA** (React): Consome endpoints do serviço de autenticação

</details>

---

### 🛒 Ecommerce System

> Arquitetura interna do sistema de e-commerce detalhando a organização de três domínios principais: pedidos, produtos e carrinho de compras, com integração a sistemas externos de pagamento e e-mail.

**Tecnologias:** React · Java/Spring · PostgreSQL · Stripe · SendGrid  

| Diagrama |
|----------|
| ![Ecommerce Component](component/images/ecommerce.png) |

📄 [Ver código fonte](component/ecommerce.puml)

<details>
<summary>📋 Componentes do sistema</summary>

| Componente | Tecnologia | Função |
|------------|-------------|--------|
| Orders Controller | Spring MVC | Recebe e roteia requisições HTTP relacionadas a pedidos |
| Order Service | Spring Service | Contém lógica de negócio para processamento de pedidos |
| Order Repository | Spring Data JPA | Abstrai acesso de leitura e escrita de dados de pedidos |
| Products Controller | Spring MVC | Recebe e roteia requisições HTTP relacionadas a produtos |
| Product Service | Spring Service | Contém lógica de negócio para gerenciamento de produtos |
| Product Repository | Spring Data JPA | Abstrai acesso de leitura e escrita de dados de produtos |
| Cart Controller | Spring MVC | Recebe e roteia requisições HTTP relacionadas ao carrinho |
| Cart Service | Spring Service | Contém lógica de negócio para gerenciamento do carrinho |
| Cart Repository | Spring Data JPA | Abstrai acesso de leitura e escrita de dados do carrinho |
| Payment Processor | Spring Service | Valida e submete requisições de pagamento ao Stripe |
| Email Notifier | Spring Service | Envia e-mails de confirmação e status de pedidos via SendGrid |

**Dependências Externas:**
- **Frontend SPA** (React): Consome endpoints da API de e-commerce
- **Database** (PostgreSQL): Armazena todos os dados de pedidos, produtos e carrinho
- **Stripe**: Processa transações de pagamento
- **SendGrid**: Envia e-mails transacionais de confirmação de pedidos

</details>

---

## 🎯 Boas Práticas com C4

- ✅ **Comece pelo Context** — ele facilita o entendimento para todos os envolvidos
- ✅ **Container é suficiente** para a maioria das conversas técnicas
- ✅ **Mantenha os diagramas simples** — evite excesso de detalhes em cada nível
- ✅ **Use títulos descritivos** em cada diagrama
- ✅ **Documente as tecnologias** usadas nos contêineres
- ❌ **Não misture níveis** no mesmo diagrama
- ❌ **Não documente o óbvio** — foque nas decisões arquiteturais importantes

---

## 📚 Referências

- 🌐 [c4model.com](https://c4model.com) — Site oficial do C4 Model
- 📖 [C4-PlantUML no GitHub](https://github.com/plantuml-stdlib/C4-PlantUML) — Biblioteca para PlantUML
- 🎥 [Palestra do Simon Brown](https://www.youtube.com/watch?v=x2-rSnhpw0g) — Apresentação do criador do C4
- 🛠️ [PlantUML](https://plantuml.com/) — Ferramenta para criação dos diagramas

---
