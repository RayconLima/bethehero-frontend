# Be The Hero - Frontend

<p align="center">
  <img src="images/logo.svg" alt="Logo Be The Hero" width="180">
</p>

## Sobre o projeto

Participei da 11ª edição da Semana OmniStack, evento da Rocketseat conduzido por Diego Fernandes e realizado entre 23 e 27 de março de 2020. Durante a semana, conheci o desenvolvimento do Be The Hero, uma aplicação web e mobile criada para aproximar pessoas dispostas a ajudar de ONGs que precisam de apoio.

O projeto percorreu backend, frontend e mobile usando JavaScript e o ecossistema React. Depois de ficar um período sem atualizações, este repositório está sendo retomado para revisar e atualizar o frontend, preservando a proposta original.

O layout de referência está disponível no [Figma](https://www.figma.com/file/2C2yvw7jsCOGmaNUDftX9n/Be-The-Hero---OmniStack-11?node-id=0%3A1).

## Telas da aplicação

### Login da ONG

![Tela de login da ONG](images/betheero_login.png)

### Cadastro de uma ONG

![Tela de cadastro da ONG](images/bethehero_cadastro_ong.png)

### Lista de casos

![Tela com os casos cadastrados pela ONG](images/bethehero_incidentes.png)

### Cadastro de um caso

![Formulário para cadastrar um novo caso](images/bethehero_cadastro_incidentes.png)

## Tecnologias

- React 17
- React Router DOM
- Axios

## Pré-requisitos

- Node.js e npm
- Backend em execução em `http://localhost:3333`

## Configuração

Confira o arquivo `env` na raiz de `bethehero-frontend` antes de iniciar o projeto. Ele deve definir a URL da API:

```env
REACT_APP_API_URL=http://localhost:3333
```

Crie o arquivo de ambiente utilizado pelo React a partir desse arquivo:

```bash
cp env .env.local
```

## Instalação e execução

```bash
cd bethehero-frontend
npm install
npm start
```

A aplicação inicia em `http://localhost:3000`.

## Projetos relacionados

- [Backend](https://github.com/RayconLima/bethehero-backend)
- [Mobile](https://github.com/RayconLima/bethehero-mobile)
