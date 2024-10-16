## Diagrama Relacional

```mermaid
classDiagram
    %% Classes

    class Agendamento {
        +Integer id
        +String nome
        +String telefone
        +Date data
        +Time hora
        +Boolean finalizado
        +CriarAgendamento()
        +RealizarAtendimento()
        +ObterAgendamentos()
        +RemoverAgendamento()
        +AtualizarAgendamento()
        +ObterAgendamentosPaginado()
        +VerificarDuplicados()
    }

    class Servico {
        +Integer id
        +String nome
        +String descricao
        +Boolean favorito
        +CriarServico()
        +ObterServicosPorFavorito()
        +ExisteAtendimentoComServico()
        +RemoverServico()
        +AtualizarServico()
        +VincularServicoColaborador()
    }

    class Colaborador {
        +Integer id
        +String nome
        +adicionar()
        +ObterColaboradores()
        +RemoverColaborador()
        +AtualizarColaborador(servicoId: Integer, afinidade: Integer)
    }

    class AgendamentoServicos {
        +Integer id
        +Integer agendamentoId
        +Integer servicoId
        +VincularAgendamentoServicos(agendamentoId: Integer, servicoId: Integer)
        +desassociarServico(agendamentoId: Integer, servicoId: Integer)
    }

    class AgendamentoColaborador {
        +Integer id
        +Integer agendamentoId
        +Integer colaboradorId
        +VincularAtendimentoColaboradores()
    }

    class ServicosPorColaborador {
        +Integer id
        +Integer servicoId
        +Integer colaboradorId
        +Integer afinidade
        +ObterServicosPorColaborador(servicoId: Integer, colaboradorId: Integer, afinidade: Integer)
    }

    %% Relacionamentos

    Agendamento "1" -- "*" AgendamentoServicos : inclui
    Servico "1" -- "*" AgendamentoServicos : incluído em
    Agendamento "1" -- "*" AgendamentoColaborador : envolve
    Colaborador "1" -- "*" AgendamentoColaborador : participa de
    Servico "1" -- "*" ServicosPorColaborador : associado a
    Colaborador "1" -- "*" ServicosPorColaborador : associado a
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
