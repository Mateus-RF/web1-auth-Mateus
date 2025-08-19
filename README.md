# Autenticação + Gerenciamento de Usuários (Flask)
## Visão Geral

Este projeto é um sistema web desenvolvido em Flask que oferece múltiplas formas de autenticação e gerenciamento de usuários. Ele inclui:
- Login por Sessão, JWT e Basic Auth.
- Controle de acesso baseado em roles (usuário e admin).
- Gerenciamento de usuários através de um arquivo users.json.
- Páginas protegidas que requerem autenticação para acesso.

## Funcionalidades

- Login Session: Armazena informações do usuário na sessão do Flask.
- Login JWT: Gera um token JWT para autenticação e mantém o usuário logado.
- Login Basic Auth: Autenticação HTTP básica com verificação de usuário e senha.
- Admin CRUD: Usuários com role admin podem criar e excluir usuários.
- Logout: Limpa a sessão do usuário.
- Logs detalhados: Todas as tentativas de login, acessos protegidos e emissão de tokens são registrados.

## Estrutura do Projeto
```
  web1-auth-seunome/
      ├─ src/                   # Código principal
      │  ├─ app.py              # Rotas e lógica Flask
      │  ├─ helper.py           # Funções de CRUD de usuários
      │  ├─ config.py           # Configurações do projeto
      │  ├─ logs.py             # Funções de logging
      │  └─ users.json          # Armazena usuários e roles
      ├─ templates/             # HTML das páginas
      ├─ static/                # CSS, JS e imagens
      ├─ requirements.txt       # Dependências do Python
      └─ README.md              # Documentação do projeto
```
## Requisitos
- Python 3.10 ou superior
- Pip instalado
- Virtualenv (recomendado)

## Clonar o repositório
```
git clone https://github.com/Mateus-RF/web1-auth-Mateus.git
```

```
cd web1-auth-Mateus
```
## Criar e ativar ambiente virtual
```
python -m venv venv
```
### Linux/Mac
```
source venv/bin/activate
```
### Windows
```
venv\Scripts\activate
```
## Instalar dependências
```
pip install -r requirements.txt
```

## Rodar o servidor Flask
- Windows Powershell
```
$env:LOG_LEVEL="DEBUG"
```
- Linux/MacOS
```
export LOG_LEVEL=DEBUG
```
```
python src/app.py
```

O sistema estará disponível em `http://127.0.0.1:5000`.
