# API Friends v1

## Introdução
API Friends foi criada seguindo as orientações de Design RESTful e JSON API e está disponível somente via HTTP, pois não consegui implementar o HTTPS a tempo. A URL base é http://localhost:8080/FriendsServer/api/v1. Todos os dados devem ser recebidos e enviados em JSON. Os campos de data estarão no formato ISO 8601: `YYYY-MM-DD`.

## ERROS
Utilizei os status code do protocolo HTTP, disponíveis no header de cada response.

`200 OK` Tudo funcionou como esperado.

`201 OK` O Recurso foi criado com sucesso.

`400 Bad Request` Geralmente, um problema com os parâmetros.

`404 Not Found` O recurso acessado não existe.

`500 Server errors` Falha minha, algum erro no servidor.

## Friends
Permite acessar a lista de amigos e incluir, editar ou deletar um registro.

### Listagem de Todos os Amigos

**Resource URL**

`GET http://localhost:8080/api/v1/friends`

**Parâmetros**
  - nenhum

**Exemplo de Requisição**

`http://localhost:8080/api/v1/friends`

**Exemplo de Resposta**
```
[
      {
      "birthDate": "1900-01-01",
      "email": "alanfrnk@gmail.com",
      "id": 10,
      "name": "Alan Frank",
      "profileImage": "http://graph.facebook.com/1339571946121049/picture",
      "profileLink": "https://www.facebook.com/1339571946121049"
   },
      {
      "birthDate": "1900-01-01",
      "email": "null",
      "id": 11,
      "name": "Michelle Rocha",
      "profileImage": "http://graph.facebook.com/1398515030240646/picture",
      "profileLink": "https://www.facebook.com/1398515030240646"
   }
]
```
### Informação de um Amigo

**Resource URL**

`GET http://localhost:8080/api/v1/friends`

**Parâmetros**

  - **id** Obrigatório: Id usado para busca do Amigo no banco de dados.

**Exemplo de Requisição**

`http://localhost:8080/api/v1/friends/10`

**Exemplo de Resposta**
```
   {
      "birthDate": "1900-01-01",
      "email": "alanfrnk@gmail.com",
      "id": 10,
      "name": "Alan Frank",
      "profileImage": "http://graph.facebook.com/1339571946121049/picture",
      "profileLink": "https://www.facebook.com/1339571946121049"
   }
```
### Criar um Novo Amigo

**Resource URL**

`POST http://localhost:8080/api/v1/friends`

**Parâmetros**

  - **name** Obrigatório: Nome do amigo.

  - **email** Opcional: Email do amigo.

  - **birthDate** Obrigatório: Data de nascimento do amigo.

  - **profileLink** Opcional: URL do perfil do Facebook do amigo.

  - **profileImage** Opcional: URL da foto do perfil do Facebook do amigo.

**Exemplo de Requisição**

```
{
   "email": "alanfrnk@gmail.com",
   "birthDate": "1900-01-01",
   "name": "Alan Teixeira",
   "profileImage": "http://graph.facebook.com/1339571946121049/picture",
   "profileLink": "https://www.facebook.com/1339571946121049"
}
```
### Editar um Amigo

**Resource URL**

`PUT http://localhost:8080/api/v1/friends`

**Parâmetros**

  - **id** Obrigatório: id usado para busca do Amigo a ser editado.

  - **name** Obrigatório: Nome do amigo.

  - **email** Opcional: Email do amigo.

  - **birthDate** Obrigatório: Data de nascimento do amigo.

  - **profileLink** Opcional: URL do perfil do Facebook do amigo.

  - **profileImage** Opcional: URL da foto do perfil do Facebook do amigo.

**Exemplo de Requisição**

```
{
   "id": "10",
   "email": "alanfrnk@gmail.com",
   "birthDate": "1900-01-01",
   "name": "Alan Teixeira",
   "profileImage": "http://graph.facebook.com/1339571946121049/picture",
   "profileLink": "https://www.facebook.com/1339571946121049"
}
```
### Excluir um Amigo

**Resource URL**

`DELETE http://localhost:8080/api/v1/friends`

**Parâmetros**

  - **id** Obrigatório: Id usado para busca do Amigo a ser excluído.

**Exemplo de Requisição**

`http://localhost:8080/api/v1/friends/10`

## Posts
Permite acessar a lista de mensagens e incluir, editar ou deletar um registro.

### Listagem de Todos as Mensagens

**Resource URL**

`GET http://localhost:8080/api/v1/posts`

**Parâmetros**
  - nenhum

**Exemplo de Requisição**

`http://localhost:8080/api/v1/posts`

**Exemplo de Resposta**
```
[
      {
      "friendReceiver": 11,
      "friendSender": 10,
      "id": 1,
      "message": "Olá tudo bem? Como vai?",
      "sendDate": "2017-06-03"
   },
      {
      "friendReceiver": 12,
      "friendSender": 10,
      "id": 2,
      "message": "Oi, faz tempos que não nos vemos",
      "sendDate": "2017-06-03"
   }
]
```
### Informação de uma Mensagem

**Resource URL**

`GET http://localhost:8080/api/v1/posts`

**Parâmetros**

  - **id** Obrigatório: Id usado para busca da Mensagem no banco de dados.

**Exemplo de Requisição**

`http://localhost:8080/api/v1/posts/2`

**Exemplo de Resposta**
```
   {
      "friendReceiver": 12,
      "friendSender": 10,
      "id": 2,
      "message": "Oi, faz tempos que não nos vemos",
      "sendDate": "2017-06-03"
   }
```
### Criar uma Nova Mensagem

**Resource URL**

`POST http://localhost:8080/api/v1/posts`

**Parâmetros**

  - **message** Obrigatório: Texto da mensagem a ser enviada.

  - **sendDate** Obrigatório: Data em que a mensagem é enviada.

  - **friendSender** Obrigatório: Id do Amigo que está enviando a mensagem.

  - **friendReceiver** Opcional: Id do Amigo que está recebendo a mensagem.

**Exemplo de Requisição**

```
{
   "message": "Oi, faz tempos que não nos vemos",
   "sendDate": "2017-06-03",
   "friendSender": "10",
   "friendReceiver": "12"
}
```
### Editar uma Mensagem

**Resource URL**

`PUT http://localhost:8080/api/v1/posts`

**Parâmetros**

  - **id** Obrigatório: Id usado para busca da Mensagem a ser editada.

  - **message** Obrigatório: Texto da mensagem a ser enviada.

  - **sendDate** Obrigatório: Data em que a mensagem é enviada.

  - **friendSender** Obrigatório: Id do Amigo que está enviando a mensagem.

  - **friendReceiver** Opcional: Id do Amigo que está recebendo a mensagem.

**Exemplo de Requisição**

```
{
   "id": "1",
   "message": "Oi, faz tempos que não nos vemos",
   "sendDate": "2017-06-03",
   "friendSender": "10",
   "friendReceiver": "12"
}
```
### Excluir uma Mensagem

**Resource URL**

`DELETE http://localhost:8080/api/v1/posts`

**Parâmetros**

  - **id** Obrigatório: Id usado para busca da mensagem a ser deletada.

**Exemplo de Requisição**

`http://localhost:8080/api/v1/posts/2`