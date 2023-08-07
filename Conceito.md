# Conceito base
Uma plataforma de *Token as a Service* onde o usuário pode criar seu próprio sistema monetário no formato whitelabel permitindo a criação de um sistema *bank-like* que envolve tokens fictícios. O serviço basico envolve a criação do sistema monetário via dashboard, a geração de chaves de API e então o uso do serviço via API.

Temos 3 atores principais nesse conceito:

 - **Mimecoin**: que age como uma entidade reguladora de todos os sistemas criados
 - **Sistema**: que é a entidade que consome o mimecoin
 - **Usuário**: que tem sua conta dentro de algum sistema

```mermaid
sequenceDiagram
	participant Mimecoin
	participant Sistema
	participant Usuário
	
	Sistema -->> Mimecoin : Cria um sistema monetário
	Usuário ->> Sistema : Cria uma conta
	Usuário --> Mimecoin : Interage com a conta criada no sistema
```
