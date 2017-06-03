# API Friends v1

## Introdução
API Friends foi criada seguindo as orientações de Design RESTful e JSON API e está disponível somente via HTTP, pois não consegui implementar o HTTPS a tempo. A URL base é http://localhost:8080/FriendsServer/api/v1. Todos os dados devem ser recebidos e enviados em JSON. Os campos de data estarão no formato ISO 8601: YYYY-MM-DD .

## ERROS
Utilizei os status code do protocolo HTTP, disponíveis no header de cada response.

**200 OK** Tudo funcionou como esperado.
**201 OK** O Recurso foi criado com sucesso.
**400 Bad Request** Geralmente, um problema com os parâmetros.
**404 Not Found** O recurso acessado não existe.
**50X Server errors** Falha minha, algum erro no servidor.

## Friends
Permite acessar a lista de amigos e incluir, editar ou deletar um registro.

### Listagem de Amigos

Resource URL
`GET http://localhost:8080/api/v1/friends`



