# 📘 Projeto Final – C# Avançado: Formação Arquiteto

Este projeto é o trabalho final do curso **C# Avançado – Formação Arquiteto** da **COTI Informática**.  
O objetivo é desenvolver uma **API ASP.NET** baseada em **Domain-Driven Design (DDD)**, utilizando boas práticas de arquitetura, testes automatizados e publicação em nuvem.

---

## 🚀 Tecnologias Utilizadas

- .NET SDK 10  
- ASP.NET Core Web API  
- Entity Framework Core (Code First + Migrations)  
- SQL Server (Azure)  
- MongoDB (Atlas)  
- Mensageria (Cloud AMQP)  
- XUnit + FluentAssertions + Bogus (Testes)  
- Swagger (Documentação da API)  
- Docker & Docker Compose  
- GitHub Actions (CI/CD Pipeline para Azure)  

---

## 🏗️ Estrutura do Projeto (DDD)

- **API** → Controladores e endpoints REST  
- **Application** → Casos de uso e DTOs  
- **Domain** → Entidades, serviços de domínio e regras de negócio  
- **Infrastructure** → Repositórios, DataContext, Migrations e integração com banco/mensageria  
- **Tests** → Testes unitários e de integração  

---

## 📦 Entidades de Domínio

### Fornecedor
- `Id : Guid`  
- `Nome : string`  

### Produto
- `Id : Guid`  
- `Nome : string`  
- `Preco : decimal`  
- `Quantidade : int`  
- `FornecedorId : Guid`  

**Relacionamento:**  
- Um **Fornecedor** possui vários **Produtos** (1:N).

---

## 🔗 Endpoints da API

### FornecedoresController
- `POST /api/fornecedores` → Criar fornecedor  
- `PUT /api/fornecedores` → Atualizar fornecedor  

### ProdutosController
- `POST /api/produtos` → Criar produto  
- `PUT /api/produtos` → Atualizar produto  
- `DELETE /api/produtos/{id}` → Excluir produto  
- `GET /api/produtos` → Listar todos os produtos  
- `GET /api/produtos/{id}` → Consultar produto por ID  

---

## 🧪 Testes

- Framework: **XUnit**  
- Asserts: **FluentAssertions**  
- Dados fake: **Bogus**  

---

## ⚙️ Configurações

- **Swagger** → Documentação interativa da API  
- **Injeção de Dependência** → Configuração via `Program.cs`  
- **CORS** → Configuração para permitir acesso externo  

---

## 📧 Mensageria & Logs

- Ao cadastrar um produto, o sistema envia um **email automático** para um endereço padrão.  
- Cada email enviado é registrado em um **log no MongoDB (Atlas)**.  

---

## 🐳 Docker Compose

O projeto inclui um arquivo `docker-compose.yml` para subir os serviços necessários:  
- SQL Server  
- MongoDB  
- Mensageria (Cloud AMQP)  

---

## ☁️ Publicação

- **Azure App Service** → Hospedagem da API  
- **SQL Server (Azure)** → Banco relacional  
- **MongoDB (Atlas)** → Banco NoSQL  
- **Cloud AMQP** → Serviço de mensageria  
- **GitHub Actions** → Pipeline de CI/CD para deploy automático  

---

## 📂 Como Executar Localmente

1. Clone o repositório:  
   ```bash
   git clone https://github.com/seuusuario/seuprojeto.git
   cd seuprojeto
