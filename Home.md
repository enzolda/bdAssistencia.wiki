A documentação abaixo deve ser seguida apenas como referência, já que a instância do banco de dados na AWS  foi feita apenas como teste e portanto deverá ser apagada em breve.

# Front-End
## Início
### Pré-requisitos
- Node.js 18+
- npm 9+

### Instalação
    npm install

### Configuração
Crie um arquivo `.env` na raiz

    REACT_APP_API_URL=https://seu-api-id.execute-api.sa-east-1.amazonaws.com/staging
    REACT_APP_REGION=sa-east-1

### Execução
    npm start
Acesse: http://localhost:3000/

## Integração com Back-End AWS
### Endpoints da API
Método | Rota | Descrição | Componente
-- | -- | -- | --
GET |`/pessoas`Lista todas as pessoas	PessoaScreen
POST | `/pessoas` | Cadastra nova pessoa | `PessoaScreen`
GET | `/pessoas/{cpf}` | Busca pessoa por CPF | `PessoaDetail`
PUT | `/pessoas/{cpf}` | Atualiza dados da pessoa | `PessoaEdit`
DELETE | `/pessoas/{cpf}` | Remove pessoa | `PessoaList`
GET | `/casas` | Lista todas as casas | `CasaScreen`
POST | `/casas` | Cadastra nova casa | `CasaScreen`
GET | `/assistencias` | Lista assistências | `AssistenciaScreen`
POST | `/assistencias` | Registra nova assistência | `AssistenciaScreen`
GET | `/tipos-assistencia` | Lista tipos de assistência | `TipoAssistenciaScreen`

# Back-End
## RDS MySQL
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
