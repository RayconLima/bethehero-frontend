# Be The Hero - Frontend

Aplicação web para login e gerenciamento das ONGs no projeto Be The Hero.

As ONGs podem acessar o sistema pelo ID gerado no cadastro, consultar seus casos, cadastrar novos incidentes e removê-los.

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

- [Backend](../bethehero-backend/README.md)
- [Mobile](../bethehero-mobile/README.md)
