# 📚 Sistema de Gerenciamento de Biblioteca  
Projeto Final — 2ª Avaliação  
Disciplina: **Padrões de Projeto**  
Alunos: **Nathalia Leite, Thiago Aragão e Wellington Carneiro Nascimento**

---

## 🚀 Sobre o Projeto
Este projeto é um sistema completo para gerenciamento de **livros**, **usuários** e **empréstimos**, desenvolvido utilizando:

- **Backend em Python (FastAPI)**
- **Frontend em JavaScript/HTML/CSS**
- **Banco de Dados SQLite**
- Arquitetura organizada em **Camadas** (Controllers → Services → Repositories → Database)
- Aplicando **Padrões de Projeto (1ª e 2ª Unidade)**

O objetivo é demonstrar domínio de desenvolvimento web, integração entre camadas, aplicação de padrões de projeto e boas práticas.

---

# 🏗️ Arquitetura do Sistema


Divisão em camadas favorece organização, escalabilidade e desacoplamento.

---

# 📌 Funcionalidades Principais (CRUD Completo)

### 📚 Livros  
- Criar livro  
- Listar livros  
- Editar livro  
- Excluir livro  

### 👤 Usuários  
- Criar usuário  
- Listar usuários  
- Excluir usuário  

### 🔄 Empréstimos  
- Registrar empréstimo  
- Listar empréstimos  
- Finalizar devolução

---

# 🧠 Padrões de Projeto Utilizados

## **🎯 Primeira Unidade — Padrões Criacionais e Estruturais**

### 🔨 **Factory Method**
- Utilizado no módulo `factories/db_manager.py`
- Cria e gerencia a instância do banco de dados (engine) de forma padronizada.

### 🏭 **Singleton**
- O engine do SQLAlchemy é único no sistema.
- Garantimos apenas uma instância para evitar inconsistências.

### 🧱 **Repository Pattern (Arquitetural)**
- `repositories/`
- Cada entidade possui um repositório responsável pelas operações no banco (CRUD).
- Remove SQL direto do controlador e melhora organização.

### 🧩 **Facade**
- Camada de **service** atua como uma fachada entre controllers e repositories.

---

## **🎯 Segunda Unidade — Padrões Comportamentais**

### 📏 **Strategy**
Aplicado indiretamente:  
Cada service utiliza estratégias diferentes para gerenciar entidades (livro, usuário, empréstimo).

### 🎬 **Command** (conceito aplicado)
Cada controller executa comandos específicos enviados ao service, simulando execução de ações.

### 🔍 **Observer** *(opcional, se quiser mencionar)*  
O frontend fica “observando” mudanças na API através de requisições assíncronas.

---

# 🗄️ Banco de Dados
- Banco **SQLite**
- Geração automática das tabelas com SQLAlchemy
- Entidades:
  - Book
  - User
  - Loan

---

# ⚙️ Como Rodar o Projeto

### 1️⃣ Criar ambiente virtual
```bash
python -m venv venv
