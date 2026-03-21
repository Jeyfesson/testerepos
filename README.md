<<<<<<< HEAD
# Projeto Django – Sistema de Eventos

## Descrição
Este projeto foi criado como atividade para aplicar boas práticas na estruturação de um projeto Django.

O sistema simula o início de um sistema web de cadastro de eventos.
# Django Eventos

Projeto desenvolvido para a disciplina de desenvolvimento web utilizando Django.

## Tecnologias utilizadas

- Python
- Django
- Git
- GitHub

## Como executar o projeto

1. Clonar o repositório

git clone https://github.com/Jeyfesson/django-eventos

2. Criar ambiente virtual

python -m venv venv

3. Ativar ambiente virtual

venv\Scripts\activate

4. Instalar dependências

pip install -r requirements.txt

5. Rodar o servidor

python manage.py runserver
---

# Etapa 1 – Respostas

## 1. Por que o arquivo .env não deve ser versionado?

O arquivo .env contém informações sensíveis, como chaves secretas e credenciais do sistema. Se ele for enviado ao repositório, qualquer pessoa pode acessar essas informações, comprometendo a segurança da aplicação.

## 2. Qual a função do pip freeze no contexto de desenvolvimento em equipe?

O comando pip freeze lista todas as dependências instaladas no projeto e gera o arquivo requirements.txt. Isso permite que outros desenvolvedores instalem exatamente as mesmas versões das bibliotecas utilizadas.

## 3. O que pode acontecer se a SECRET_KEY for exposta?

Se a SECRET_KEY for exposta, um atacante pode comprometer a segurança da aplicação, podendo falsificar sessões de usuários, manipular cookies e acessar dados protegidos.

## 4. Qual o papel do .gitignore em projetos colaborativos?

O arquivo .gitignore define quais arquivos ou pastas não devem ser enviados ao repositório. Ele evita que arquivos sensíveis, temporários ou desnecessários sejam compartilhados.

---

# Estrutura do Projeto

eventos/
│
├── eventos/
├── venv/
├── .env
├── .gitignore
├── requirements.txt
├── manage.py
└── README.md
=======
# testerepos
>>>>>>> 2587b21355e614880d44b495885b95ea10207a19
