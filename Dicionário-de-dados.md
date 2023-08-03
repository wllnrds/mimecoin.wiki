# Usuário

Usuários são os gestores de sistemas monetários.

```
Table user{
  id INT PRIMARY KEY
  name VARCHAR NOT NULL
  lastName VARCHAR NOT NULL
  birthdate DATE
  email VARCHAR NOT NULL
  password VARCHAR NOT NULL 
}
```
## Token de acesso

Tokens de acesso permitem o uso da API por terceiros.

```
Table access_token{
  id INT PRIMARY KEY
  user INT NOT NULL [Ref: > user.id]
  key VARCHAR NOT NULL
  hash VARCHAR NOT NULL
  expiresAt DATETIME
}
```
