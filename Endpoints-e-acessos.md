### Gestão

| Ação | Interface | Admin | Usuário | Notas
| -- | :--: | :--: | :--: | :-- | 
| Cadastro | web | ➖ | ✔️ | Acesso público
| Editar informações | web | ➖ | ✔️ | Para o usuário logado
||
| Criar sistema monetário | web | ➖ | ✔️ | Para o usuário logado, limitado a 1 sistema por usuário inicialmente
| Editar sistema monetário | web | ➖ | ✔️ | 
| Consultar oferta atual do sistema | web | ➖ | ✔️ | 
||
| Listar chaves de acesso | web | ➖ | ✔️ |
| Gerar chave de acesso | web | ➖ | ✔️ | A chave é usada para autenticar via API
| Remover chave de acesso | web | ➖ | ✔️ | 
||
| Definir limite de sistemas monetários | web | ✔️ | ❌ | Define o limite de sistemas que um usuário pode criar |
| Definir oferta máxima de sistema | web | ✔️ | ❌ | A oferta se refere ao máximo de moeda que o sistema pode circular. O padrão é 10 mil. |
| Definir precisão decimal | web | ✔️ | ❌ | Usar 2 opções: 0 onde o token não pode ser fracionado; e 2 para tokens monetários. |

### API

| Ação | Interface | Admin | Usuário | Notas
| -- | :--: | :--: | :--: | :-- | 
| Criar conta | api | ❌ | ✔️ | Para o sistema monetário da chave de acesso |
| Editar conta no sistema | api | ❌ | ✔️ | No sistema monetário da chave de acesso |
| Bloquear conta no sistema  | api | ❌ | ✔️ | No sistema monetário da chave de acesso |
||
| Ver beneficiário | api | ❌ | ✔️ | Verifica quem é o titular da conta
| Ver ordem de pagamento | api | ❌ | ✔️ | Retorna as informações da ordem
| Depositar saldo em conta  | api | ❌ | ✔️ | No sistema monetário da chave de acesso |
| Depositar saldo de bonus | api | ❌ | ✔️ | No sistema monetário da chave de acesso |
||
| Editar informações | api | ❌ | ✔️ | Quando logado com uma conta do sistema
| Ver saldo | api | ❌ | ✔️ | Quando logado com uma conta do sistema
| Ver extrato | api | ❌ | ✔️ | Quando logado com uma conta do sistema
| Fazer transferencia | api | ❌ | ✔️ | Quando logado com uma conta do sistema
| Fazer pagemento | api | ❌ | ✔️ | Quando logado com uma conta do sistema
| Gerar cobrança | api | ❌ | ✔️ | Quando logado com uma conta do sistema
| Configurar pin de segurança | api | ❌ | ✔️ | Quando logado com uma conta do sistema

## Autenticação

As ações que envolvem conta de um usuário as requisições preciam atender aos requisitos abaixo.

```
    // No header da requisição
    {
        "account": "número da conta",
        "bank": "código do sistema monetário",
        "expiresAt": "",
    }

    // No body da requisição
    {
        ...,
        "signature" : SHA( JSON.stringfy( req.body ) + { NÚMERO DA CONTA } + { PIN DO USUÀRIO } )
    }
```

## Erros previstos

```
    [
        {
            code: 401,
            message: "Token de sistema de acesso inválido."
        },
        {
            code: 403,
            message: "Token de sistema de acesso sem permissão."
        },
        {
            code: 701,
            message: "Usuário não tem um pin cadastrado"
        },
        {
            code: 702,
            message: "Assinatura não reconhecida",
        },
    ]
```