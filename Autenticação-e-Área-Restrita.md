### 👷‍♂️ Autenticação e Área Restrita

#### Informações

- Criação da página de login e página de eventos para usuários.
- Proteção da rota de eventos somente para usuários logados.
- Autenticação do usuário (login).
- Área restrita da aplicação (admin).
- Testes das funcionalidades implementadas.

#### Pull Requests Relacionados:

- **Autenticação De Usuários** :  https://github.com/GabrielKuiawa/Outdated/pull/9

---

#### Dados dos Usuários

Para os dados de usuários foi criado um *populate*. Neste *populate*, são criados **4 usuários**, sendo **1 usuário padrão** e os demais como administradores.  
Para popular o banco de dados, execute o seguinte comando:

```bash
./run db:reset

Dados de Login - Usuário Padrão:

    Email: teste@email

    Senha: 12345

Usuários Criados

John Doe | Email: teste@email | Senha: 12345 | É Admin? Não | Foto: https://example.com/profile1.jpg
User 1 | Email: user1@email | Senha: 12345 | É Admin? Sim | Foto: https://example.com/profile2.jpg
User 2 | Email: user2@email | Senha: 12345 | É Admin? Sim | Foto: https://example.com/profile3.jpg
User 3 | Email: user3@email | Senha: 12345 | É Admin? Sim | Foto: https://example.com/profile4.jpg