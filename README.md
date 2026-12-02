# 🚀 AppProject – .NET Enterprise Template

<p align="center">
  <img src="https://img.shields.io/badge/.NET-10.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/C%23-Language-239120?style=for-the-badge&logo=csharp&logoColor=white" />
  <img src="https://img.shields.io/badge/ASP.NET_Core-API-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/Blazor-Frontend-512BD4?style=for-the-badge&logo=blazor&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL_Server-Database-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" />
</p>

# 🇧🇷 Português

## 📌 Sobre o Projeto

Este projeto é um template corporativo moderno em **.NET**, estruturado com separação clara entre camadas e foco em escalabilidade, organização e testabilidade.

Foi projetado como base reutilizável para aplicações empresariais robustas.

## 🏗 Visão Geral da Arquitetura

```
Cliente (Browser/Mobile)
        ↓
Frontend (Blazor)
        ↓
Refit (DTOs)
        ↓
Controllers (API)
        ↓
Services (Regras de Negócio)
        ↓
Infrastructure (Banco, Email, Jobs, IA)
        ↓
Resposta
```

## 🔹 Frontend

- Blazor
- Auth0
- Radzen
- Refit
- Internacionalização (.resx)
- Estrutura modular

## 🔹 Backend

- ASP.NET Core Web API
- Controllers REST
- Camada de Services
- Validações centralizadas
- Tratamento global de exceções
- Cache híbrido
- Swagger

# 🧱 Estrutura da Solução

## 🌍 Projetos Globais

- `AppProject.Exceptions`
- `AppProject.Models`
- `AppProject.Resources`
- `AppProject.Utils`

## 🟢 Backend

- `AppProject.Core.API`
- `AppProject.Core.Services.<Module>`
- `AppProject.Core.Contracts`
- `AppProject.Core.Controllers.<Module>`
- `AppProject.Core.Infrastructure.Database`
- `AppProject.Core.Infrastructure.Email`
- `AppProject.Core.Infrastructure.Jobs`
- `AppProject.Core.Infrastructure.AI`
- `AppProject.Core.Models.<Module>`

## 🟣 Frontend

- `AppProject.Web`
- `AppProject.Web.Framework`
- `AppProject.Web.ApiClient.<Module>`
- `AppProject.Web.Models.<Module>`
- `AppProject.Web.Shared`
- `AppProject.Web.<Module>`

## 🧪 Testes

- `AppProject.Core.Tests.<Module>`
- `AppProject.Web.Tests.<Module>`

# 🛠 Tecnologias

## 🔷 Core

<p>
  <img src="https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white"/>
  <img src="https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/Blazor-512BD4?style=flat-square&logo=blazor&logoColor=white"/>
</p>

## 🗄 Banco de Dados

<p>
  <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white"/>
  <img src="https://img.shields.io/badge/Entity_Framework_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>
</p>

## 🔐 Autenticação

<p>
  <img src="https://img.shields.io/badge/Auth0-EB5424?style=flat-square&logo=auth0&logoColor=white"/>
</p>

## 🔄 Comunicação com a API

<p>
  <img src="https://img.shields.io/badge/Refit-00ADD8?style=flat-square"/>
  <img src="https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black"/>
</p>

## 📊 Logs e Qualidade de Código

<p>
  <img src="https://img.shields.io/badge/Serilog-0E9BA4?style=flat-square"/>
  <img src="https://img.shields.io/badge/StyleCop-000000?style=flat-square"/>
</p>

## 📬 Serviços Externos

<p>
  <img src="https://img.shields.io/badge/SendGrid-00B3E3?style=flat-square&logo=sendgrid&logoColor=white"/>
  <img src="https://img.shields.io/badge/Hangfire-FF6C37?style=flat-square"/>
  <img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white"/>
</p>

## 🧪 Testes Automatizados

<p>
  <img src="https://img.shields.io/badge/NUnit-25A162?style=flat-square"/>
  <img src="https://img.shields.io/badge/Moq-000000?style=flat-square"/>
  <img src="https://img.shields.io/badge/Bogus-FF6F00?style=flat-square"/>
  <img src="https://img.shields.io/badge/Shouldly-512BD4?style=flat-square"/>
</p>

## 🧠 Princípios Arquiteturais

- Separação de responsabilidades
- Inversão de dependência
- Modularização por domínio
- Abstração de infraestrutura
- DTOs isolados por camada
- Estratégia de cache híbrido
- Internacionalização
- Alta testabilidade

## 📦 Módulo de Estoque (Inventory)

Sistema de exemplo construído a partir do template:

- Cadastro de **produtos** (nome, código e estoque mínimo)
- Registro de **movimentações de estoque** (entradas e saídas) com validação de saldo
- Bloqueio de exclusão de produtos que já possuem movimentações
- **Job diário (Hangfire)** que analisa os itens com estoque abaixo do mínimo
- Telas de listagem e cadastro em Blazor + Radzen, com carregamento *lazy* do módulo

Também acompanha o CRUD de **países, estados, cidades e bairros** do módulo `General`.

## 🌐 Idiomas

A API e o frontend suportam **15 idiomas** (padrão `pt-BR`):

`pt-BR` · `en-US` · `es-ES` · `fr-FR` · `de-DE` · `it-IT` · `ru-RU` · `zh-CN` · `ja-JP` · `ko-KR` · `hi-IN` · `bn-BD` · `id-ID` · `ar-SA` · `he-IL`

## ⚙️ Como executar

### Pré-requisitos

- .NET SDK 10
- SQL Server (Express serve)
- Conta no Auth0 (autenticação), SendGrid (emails) e um endpoint compatível com a API da OpenAI (IA)

### Configuração

Os arquivos de configuração usam marcadores `<<SET_...>>`. Substitua-os pelos seus valores (de preferência em `appsettings.Development.json`, que está no `.gitignore`):

- `src/AppProject.Core.API/appsettings.json`: `ConnectionStrings`, `Auth0`, `SystemAdminUser`, `Cors`, `AllowedHosts`, `SendEmail` e `AI`
- `src/AppProject.Web/wwwroot/appsettings.json`: `Auth0` e `Api:BaseUrl`

### Rodando

```bash
cd src
dotnet build AppProject.slnx
dotnet run --project AppProject.Core.API   # API (aplica os migrations ao iniciar)
dotnet run --project AppProject.Web        # Frontend Blazor WebAssembly
dotnet test AppProject.Core.Tests.General  # Testes automatizados
```

Em ambiente de desenvolvimento o Swagger fica em `/swagger` e o painel do Hangfire em `/hangfire`.

## 🚧 Status

✅ Template concluído
✅ Módulo de estoque concluído

## 🙏 Créditos

Projeto desenvolvido durante o curso **Arquitetura .NET: Crie Sistemas com Backend e Frontend em C#** (Udemy), com base no repositório do instrutor: [Develop4Us-Company/dotnet-sample-inventory](https://github.com/Develop4Us-Company/dotnet-sample-inventory), licenciado sob Apache 2.0. Diferencial desta versão: suporte a 15 idiomas.

---

# 🇺🇸 English

## 📌 About

This project is a modern enterprise **.NET template**, designed with clear layer separation, scalability and maintainability in mind.

It serves as a reusable foundation for robust business applications.

## 🏗 Architecture Overview

```
Client (Browser/Mobile)
        ↓
Frontend (Blazor)
        ↓
Refit (DTO Contracts)
        ↓
Controllers (API Layer)
        ↓
Services (Business Rules)
        ↓
Infrastructure (Database, Email, Jobs, AI)
        ↓
Response
```

## 🔹 Frontend

- Blazor
- Auth0
- Radzen UI Components
- Refit
- Internationalization (.resx)
- Modular structure

## 🔹 Backend

- ASP.NET Core Web API
- REST Controllers
- Service Layer
- Centralized validations
- Global exception handling
- Hybrid cache strategy
- Swagger documentation

# 🧱 Solution Structure

## 🌍 Global Projects

- `AppProject.Exceptions`
- `AppProject.Models`
- `AppProject.Resources`
- `AppProject.Utils`

## 🟢 Backend

- `AppProject.Core.API`
- `AppProject.Core.Services.<Module>`
- `AppProject.Core.Contracts`
- `AppProject.Core.Controllers.<Module>`
- `AppProject.Core.Infrastructure.Database`
- `AppProject.Core.Infrastructure.Email`
- `AppProject.Core.Infrastructure.Jobs`
- `AppProject.Core.Infrastructure.AI`
- `AppProject.Core.Models.<Module>`

## 🟣 Frontend

- `AppProject.Web`
- `AppProject.Web.Framework`
- `AppProject.Web.ApiClient.<Module>`
- `AppProject.Web.Models.<Module>`
- `AppProject.Web.Shared`
- `AppProject.Web.<Module>`

## 🧪 Tests

- `AppProject.Core.Tests.<Module>`
- `AppProject.Web.Tests.<Module>`

# 🛠 Technologies

## 🔷 Core

<p>
  <img src="https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white"/>
  <img src="https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/Blazor-512BD4?style=flat-square&logo=blazor&logoColor=white"/>
</p>

## 🗄 Database

<p>
  <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white"/>
  <img src="https://img.shields.io/badge/Entity_Framework-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>
</p>

## 🔐 Authentication

<p>
  <img src="https://img.shields.io/badge/Auth0-EB5424?style=flat-square&logo=auth0&logoColor=white"/>
</p>

## 🔄 API Communication

<p>
  <img src="https://img.shields.io/badge/Refit-00ADD8?style=flat-square"/>
  <img src="https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black"/>
</p>

## 📊 Logging & Code Quality

<p>
  <img src="https://img.shields.io/badge/Serilog-0E9BA4?style=flat-square"/>
  <img src="https://img.shields.io/badge/StyleCop-000000?style=flat-square"/>
</p>

## 📬 External Services

<p>
  <img src="https://img.shields.io/badge/SendGrid-00B3E3?style=flat-square&logo=sendgrid&logoColor=white"/>
  <img src="https://img.shields.io/badge/Hangfire-FF6C37?style=flat-square"/>
  <img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white"/>
</p>

## 🧪 Testing Stack

<p>
  <img src="https://img.shields.io/badge/NUnit-25A162?style=flat-square"/>
  <img src="https://img.shields.io/badge/Moq-000000?style=flat-square"/>
  <img src="https://img.shields.io/badge/Bogus-FF6F00?style=flat-square"/>
  <img src="https://img.shields.io/badge/Shouldly-512BD4?style=flat-square"/>
</p>

## 🧠 Architectural Principles

- Separation of concerns
- Dependency inversion
- Modular domain organization
- Infrastructure abstraction
- Layer-isolated DTOs
- Hybrid caching
- Internationalization
- High testability

---

## 📦 Inventory Module

Sample system built on top of the template:

- **Products** registration (name, code and minimum stock)
- **Stock movements** (inbound and outbound) with balance validation
- Products that already have movements cannot be deleted
- **Daily Hangfire job** that checks items below the minimum stock
- Blazor + Radzen list and form pages, with *lazy loaded* module assemblies

It also ships the **countries, states, cities and neighborhoods** CRUD from the `General` module.

## 🌐 Languages

Both the API and the frontend support **15 languages** (default `pt-BR`):

`pt-BR` · `en-US` · `es-ES` · `fr-FR` · `de-DE` · `it-IT` · `ru-RU` · `zh-CN` · `ja-JP` · `ko-KR` · `hi-IN` · `bn-BD` · `id-ID` · `ar-SA` · `he-IL`

## ⚙️ Getting Started

### Prerequisites

- .NET 10 SDK
- SQL Server (Express is fine)
- Auth0 (authentication), SendGrid (emails) and an OpenAI-compatible endpoint (AI)

### Configuration

Configuration files use `<<SET_...>>` placeholders. Replace them with your own values (preferably in `appsettings.Development.json`, which is git-ignored):

- `src/AppProject.Core.API/appsettings.json`: `ConnectionStrings`, `Auth0`, `SystemAdminUser`, `Cors`, `AllowedHosts`, `SendEmail` and `AI`
- `src/AppProject.Web/wwwroot/appsettings.json`: `Auth0` and `Api:BaseUrl`

### Running

```bash
cd src
dotnet build AppProject.slnx
dotnet run --project AppProject.Core.API   # API (applies migrations on startup)
dotnet run --project AppProject.Web        # Blazor WebAssembly frontend
dotnet test AppProject.Core.Tests.General  # Automated tests
```

In development, Swagger is available at `/swagger` and the Hangfire dashboard at `/hangfire`.

## 🚧 Status

✅ Template completed
✅ Inventory module completed

## 🙏 Credits

Built while taking the course **Arquitetura .NET: Crie Sistemas com Backend e Frontend em C#** (Udemy), based on the instructor's repository: [Develop4Us-Company/dotnet-sample-inventory](https://github.com/Develop4Us-Company/dotnet-sample-inventory), licensed under Apache 2.0. What this version adds: support for 15 languages.

---

# 👨‍💻 Author

Lucas Silva  
FullStack Developer  
.NET • Blazor • ASP.NET Core • SQL Server
