
## Endpoints da API

### Gêneros
- **Criar um Gênero:**
  ```
  POST http://localhost/api/generos/create
  ```
- **Deletar um Gênero:**
  ```
  DELETE http://localhost/api/generos/delete/{id}
  ```
- **Obter um Gênero:**
  ```
  GET http://localhost/api/generos/get/{id}
  ```
- **Listar todos os Gêneros:**
  ```
  GET http://localhost/api/generos/list
  ```
- **Atualizar um Gênero:**
  ```
  PUT http://localhost/api/generos/update/{id}
  ```

### Jogos
- **Criar um Jogo:**
  ```
  POST http://localhost/api/jogos/create
  ```
- **Deletar um Jogo:**
  ```
  DELETE http://localhost/api/jogos/delete/{id}
  ```
- **Obter um Jogo:**
  ```
  GET http://localhost/api/jogos/get/{id}
  ```
- **Listar todos os Jogos:**
  ```
  GET http://localhost/api/jogos/list
  ```
- **Atualizar um Jogo:**
  ```
  PUT http://localhost/api/jogos/update/{id}
  ```

### Usuários
- **Criar um Usuário:**
  ```
  POST http://localhost/api/user/create
  ```
  **Modelo de Envio:**
  ```json
  {
      "name": "bianca",
      "email": "bianca@gmail.com",
      "password": "91241506",
      "password_confirmation": "91241506"
  }
  ```
  **Retorno:**
  ```json
  {
      "message": "Usuario Criado Com sucesso",
      "user": {
          "name": "bianca",
          "id_user": 3,
          "token": "2|lqJ3VT14zV1VB2INkMNKBTk3Zu5mk9UalmKLdG5U7239b10c"
      }
  }
  ```

- **Login do Usuário:**
  ```
  POST http://localhost/api/user/login
  ```

- **Logout do Usuário:**
  ```
  POST http://localhost/api/user/logout
  ```

### Listar Jogos
- **Listar todos os Jogos:**
  ```
  GET http://localhost/api/jogos/list
  ```
  **Exemplo de Retorno:**
  ```json
  [
      {
          "id": 1,
          "nome": "DOKI DOKI",
          "id_genero": 1,
          "created_at": null,
          "updated_at": null
      },
      {
          "id": 2,
          "nome": "GOF OF WAR",
          "id_genero": 2,
          "created_at": null,
          "updated_at": null
      },
      {
          "id": 3,
          "nome": "DOTA 2",
          "id_genero": 3,
          "created_at": null,
          "updated_at": null
      },
      {
          "id": 4,
          "nome": "DOKI DOKI",
          "id_genero": 8,
          "created_at": null,
          "updated_at": null
      }
  ]
  ```

---

### Observações:
- Caso encontre problemas, certifique-se de que todos os passos acima foram seguidos corretamente.
- Consulte a documentação oficial do Laravel e do Laravel Sail para solução de problemas.

---

**Divirta-se explorando o projeto Jogos!**