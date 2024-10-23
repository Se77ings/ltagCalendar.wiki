## Diagrama Relacional

```mermaid
erDiagram
    AGENDAMENTO {
        int id PK
        string Nome
        string Telefone
        date Data
        time Hora
        boolean Finalizado
    }

    COLABORADOR {
        int id PK
        string Nome
    }

    SERVICO {
        int id PK
        string Nome
        string Descricao
        boolean Favorito
        boolean Desabilitado
    }

    AGENDAMENTO_COLABORADOR {
        int AgendamentoId FK
        int ColaboradorId FK
    }

    AGENDAMENTO_SERVIÇOS {
        int AgendamentoId FK
        int ServicoId FK
    }

    SERVIÇOS_POR_COLABORADOR {
        int ServicoId FK
        int ColaboradorId FK
        int Afinidade
    }

    ATENDIMENTO {
        int id PK
        int AgendamentoId FK
        date DataAtendimento
        time HoraAtendimento
        boolean Concluido
    }

    AGENDAMENTO ||--o{ AGENDAMENTO_COLABORADOR : "tem"
    COLABORADOR ||--o{ AGENDAMENTO_COLABORADOR : "participa"
    
    AGENDAMENTO ||--o{ AGENDAMENTO_SERVIÇOS : "inclui"
    SERVICO ||--o{ AGENDAMENTO_SERVIÇOS : "oferecido"
    
    SERVICO ||--o{ SERVIÇOS_POR_COLABORADOR : "associado"
    COLABORADOR ||--o{ SERVIÇOS_POR_COLABORADOR : "associado"
    
    AGENDAMENTO ||--o{ ATENDIMENTO : "gerado"

```


O dicionário de dados a seguir detalha cada entidade presente no banco de dados, seus atributos, tipos e descrições.

## Agendamento
Nome da Coluna | Tipo | Descrição
-- | -- | --
id | Integer | Identificador único do agendamento PRIMARY KEY
nome | Text | Nome do cliente que realizou o agendamento NOT NULL ( 100 ) AND REQUIRED
telefone | Text | Telefone do cliente NOT NULL ( 10 OR 11 ) AND REQUIRED
data | Text | Data do agendamento ( formato YYYY-MM-DD )
hora | Text | Hora do agendamento ( formato HH )
finalizado | Integer | Status do agendamento ( 0 = Não Finalizado, 1 = Finalizado )


## AgendamentoColaborador 

Nome da Coluna | Tipo | Descrição
-- | -- | -- 
id | Integer | Identificador único da associação agendamento-colaborador PRIMARY KEY
agendamentoId | Integer | Chave estrangeira referenciando Agendamento( id )
colaboradorId | Integer | Chave estrangeira referenciando Colaborador( id )

## AgendamentoServicos
Nome da Coluna | Tipo | Descrição
-- | -- | -- 
id | Integer | Identificador único da associação agendamento-serviço PRIMARY KEY
agendamentoId | Integer | Chave estrangeira referenciando Agendamento( id )
servicoId | Integer | Chave estrangeira referenciando Servico( id )

## Serviço
Nome da Coluna | Tipo | Descrição
-- | -- | -- 
id | Integer | Identificador único do serviço PRIMARY KEY
nome | Text | Nome do serviço NOT NULL ( 100 ) AND REQUIRED
descricao | Text | Descrição detalhada do serviço NOT NULL ( 100 ) AND REQUIRED
favorito | Integer | Indica se o serviço é favorito ( 0 = Não, 1 = Sim )

## Colaborador
Nome da Coluna | Tipo | Descrição
-- | -- | --
id | Integer | Identificador único do colaborador PRIMARY KEY
nome | Text | Nome do colaborador NOT NULL ( 100 ) AND REQUIRED

## ServicosPorColaborador
Nome da Coluna | Tipo | Descrição
-- | -- | --
id | Integer | Identificador único da associação serviço-colaborador PRIMARY KEY
servicoId | Integer | Chave estrangeira referenciando Servico( id )
colaboradorId | Integer | Chave estrangeira referenciando Colaborador( id )
afinidade | Integer | Afinidade do colaborador com o serviço ( 0 = Baixa, 1 = Alta )

### Dicionário de dados:
 - **INTEGER:** Tipo de dado que armazena números inteiros. 
 - **TEXT:** Tipo de dado que armazena cadeias de caracteres (texto).
 - **PRIMARY KEY:** Constrangimento que identifica de forma única cada registro em uma tabela. Não permite valores nulos e deve ser único.
 - **AUTOINCREMENT:** Propriedade que faz com que o valor de uma coluna seja incrementado automaticamente a cada nova inserção. Geralmente usado com chaves primárias.
