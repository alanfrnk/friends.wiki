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

  - **id** Obrigatório.

           id usado para busca do Amigo no banco de dados.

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

  - **id** Obrigatório.

           id usado para busca do Amigo no banco de dados.
  - **name** Obrigatório.

           Nome do amigo.
  - **email** Opcional.

           Email do amigo.
  - **birthDate** Obrigatório.

           Data de nascimento do amigo.
  - **profileLink** Opcional.
             
           URL do perfil do Facebook do amigo.
  - **profileImage** Opcional.
             
           URL da foto do perfil do Facebook do amigo.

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

  - **id** Obrigatório.
           id usado para busca do Amigo no banco de dados.
  - **name** Obrigatório.
           Nome do amigo.
  - **email** Opcional.
           Email do amigo.
  - **birthDate** Obrigatório.
           Data de nascimento do amigo.
  - **profileLink** Opcional.
            
           URL do perfil do Facebook do amigo.
  - **profileImage** Opcional.
             
           URL da foto do perfil do Facebook do amigo.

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
