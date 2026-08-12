# 🔐 Autenticação OAuth 2.0 com GitHub (`django-allauth`)

![Tela Inicial - Autenticação OAuth 2.0](templates/static/assets/readme1.jpg)
![Área Exclusiva para Membros](templates/static/assets/readme2.jpg)

Projeto desenvolvido em Django para demonstrar a implementação de login social seguro utilizando o protocolo **OAuth 2.0** integrado com o **GitHub** por meio da biblioteca `django-allauth`.

---

## 🎯 Objetivo do Projeto

Fornecer uma aplicação web funcional onde os usuários possam se autenticar sem a necessidade de criar senhas locais, delegando a gestão de identidade e autenticação para o **GitHub**.

---

## 🛡️ Por que OAuth 2.0 e Segurança?

Delegar a autenticação para um provedor externo traz diversos benefícios de arquitetura e segurança:

* **Zero Armazenamento de Senhas:** A aplicação não guarda e nem manipula senhas do usuário, eliminando o risco de vazamento de credenciais na nossa base de dados.
* **Redução da Superfície de Ataque:** Evita vulnerabilidades comuns como ataques de força bruta ou vazamento de hashes de senha.
* **Praticidade para o Usuário:** Autenticação rápida com *um clique*, sem necessidade de preencher formulários longos ou confirmar e-mails manualmente.

---

## 🛠️ Tecnologias Utilizadas

* **Python 3.12**
* **Django**
* **django-allauth** (Gerenciamento do fluxo OAuth 2.0)
* **SQLite** (Banco de dados)

---

## 🚀 Como Replicar este Projeto

### 1. Clonar o repositório e criar o ambiente virtual

```bash
git clone [https://github.com/seu-usuario/seu-repositorio.git](https://github.com/seu-usuario/seu-repositorio.git)
cd seu-repositorio

# Criar ambiente virtual
python -m venv venv

# Ativar o venv (Linux/macOS)
source venv/bin/activate
# Ativar o venv (Windows)
# venv\Scripts\activate
```

### 2. Instalar as dependências

```bash
pip install -r requirements.txt
```

### 3. Configurar a aplicação no GitHub (OAuth App)

1. Acesse o GitHub em **Settings** > **Developer Settings** > **OAuth Apps** > **New OAuth App**.
2. Preencha os campos com:
   * **Application name:** `Nome do seu Projeto`
   * **Homepage URL:** `http://127.0.0.1:8000/`
   * **Authorization callback URL:** `http://127.0.0.1:8000/accounts/github/login/callback/`
3. Copie o **Client ID** e gere um **Client Secret**.

### 4. Configurar as variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto contendo:

```env
SECRET_KEY=sua_secret_key_django
GITHUB_CLIENT_ID=seu_client_id_do_github
GITHUB_CLIENT_SECRET=seu_client_secret_do_github
```

### 5. Rodar as migrações do banco de dados

```bash
python manage.py migrate
```

### 6. Executar o servidor de desenvolvimento

```bash
python manage.py runserver
```

Acesse a aplicação no seu navegador: `http://127.0.0.1:8000/`

---

## 🔮 Próximos Passos (Upgrades)

* [ ] Implementação de novos provedores de autenticação (Google, LinkedIn).
* [ ] Customização completa dos templates da interface do `django-allauth`.
* [ ] Integração com banco de dados PostgreSQL em produção.