A documentação abaixo deve ser seguida apenas como referência, já que a instância do banco de dados na AWS  foi feita apenas como teste e portanto deverá ser apagada em breve.

# Componentes Principais

## `PessoaScreen`
### Funcionalidades
- Cadastro completo de pessoas com validações
- Busca de relacionamentos (mãe, pai, cônjuge)
- Listagem de assistências por pessoa

### Validações Implementadas

**Validação de CPF**  

     if (!/^\d{11}$/.test(pessoa.cpf)) {
       throw new Error("CPF deve conter 11 dígitos");
     }

**Validação de conjugê**

    function validateConjuge(pessoa) {
      const idade = Math.floor((new Date() - new Date(pessoa.dtNascimento) / (1000 * 60 * 60 * 24 * 365));
      return idade >= 18; // + outras regras
    }

## Back-End (RDS MySQL)
**Instância**: database-as  
**Endpoint**: `database-as.c3gae0w68xh6.sa-east-1.rds.amazonaws.com`  
**Database**: `AssistenciaSocial` (via script.sql)  
**Engine**: MySQL 8.0.41  
**Classe**: db.t3.micro (2vCPU, 1GB RAM)  

### Estrutura Principal  

    -- Tabelas principais  
    Pessoa (CPF PK, Nome, Sexo, Dt_Nascimento, ...)  
    Casa (id PK, CEP, Endereco)  
    Assistencia (id PK, Tipo, Dt_Entrada, Descricao)  
    Pessoa_Assistencia (CPF PK, idAssistencia PK)  


## Lambda Functions (Node.js 22.x)
Função | Descrição | Método HTTP
-- | -- | --
`cadastrar-pessoa` | Cria nova pessoa | POST /pessoas
`listar-pessoas` | Lista todas pessoas | GET /pessoas
`buscar-pessoa` | Busca por CPF | GET /pessoas/{cpf}
`atualizar-pessoa` | Atualiza dados | PUT /pessoas/{cpf}
`registrar-assistencia` | Registra assistência | POST /assistencias

## Variáveis de Ambiente

    DB_HOST=database-as.c3gae0w68xh6.sa-east-1.rds.amazonaws.com
    DB_NAME=database-as
    DB_USER=admin
    DB_PASSWORD=********

## API Gateway
**Endpoints:**  
* `GET /pessoas` → listar-pessoas
* `POST /pessoas` → cadastrar-pessoa
* `GET /pessoas/{cpf}` → buscar-pessoa
* `PUT /pessoas/{cpf}` → atualizar-pessoa
* `POST /assistencias` → registrar-assistencia

## Segurança
**Políticas IAM:**

    {
      "Effect": "Allow",
      "Action": [
        "rds-db:connect",
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "*"
    }
