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

## Estrutura de Pastas
    src/
    ├── components/
    │   ├── PessoaScreen.js       # Cadastro e listagem de pessoas
    │   ├── CasaScreen.js         # Gerenciamento de casas
    │   ├── AssistenciaScreen.js  # Controle de assistências
    │   ├── TipoAssistenciaScreen.js # Tipos de recursos
    │   └── PessoaSearch.js       # Busca de pessoas (autocomplete)
    ├── services/
    │   └── api.js                # Configuração axios
    └── App.js                    # Rotas principais

## Como Usar a API
### Exemplo: Buscar Pessoas
    import api from './services/api';
    
    // Listar todas as pessoas
    const response = await api.get('/pessoas');
    console.log(response.data);
    
    // Buscar pessoa específica
    const pessoa = await api.get(`/pessoas/12345678901`);

### Exemplo: Cadastrar Pessoa
    const novaPessoa = {
      cpf: "12345678901",
      nome: "Maria Silva",
      sexo: "F",
      dtNascimento: "1990-01-01",
      cpfMae: "98765432100",
      numSapato: 35,
      tamCamisa: "M"
    };
    
    await api.post('/pessoas', novaPessoa);

## Tecnologias Utilizadas
* React 19 - Framework principal
* React Router 7 - Roteamento
* Material-UI (MUI) - Componentes UI
* Axios - Cliente HTTP para API
* Zod - Validação de formulários

## Funcionalidades por Tela
`PessoaScreen.js`
* Cadastro com validação de CPF (11 dígitos)
* Validação de relacionamentos familiares
* Busca integrada de mãe/pai/cônjuge
* Listagem paginada de pessoas
* Campos: nome, sexo, data nascimento, tamanho roupa/calçado

`AssistenciaScreen.js`
* Registro de diferentes tipos de assistência
* Controle de alimentos (validade)
* Controle de roupas (tamanhos P-M-G-GG-XGG)
* Controle de calçados (numeração 20-50)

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
