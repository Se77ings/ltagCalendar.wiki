## Diagrama Relacional

```mermaid
classDiagram
    class Agendamento {
        +int id
        +string nome
        +string telefone
        +string data
        +string hora
        +List<Servico> servico
        +List<Colaborador> Colaboradores
        +validarAgendamento()
    }

    class Colaborador {
        +int id
        +string nome
        +List<Servico> servicos
        +validarColaborador()
    }

    class Servico {
        +int id
        +string nome
        +string descricao
        +validarServico()
    }

    class AgendamentoService {
        +adicionarAgendamento(agendamento: Agendamento)
        +RealizarAtendimentoAsync(agendamento: Agendamento)
        +AtualizarAgendamentoAsync(agendamento: Agendamento)
        +obterAgendamentos(): List<Agendamento>
        +RemoverAgendamentoAsync(id: int)
        +VerificarDuplicadosAsync(data: string, hora: string)
    }

    class ColaboradorService {
        +adicionarColaborador(colaborador: Colaborador)
        +AtualizarColaboradorAsync(colaborador: Colaborador)
        +RemoverColaboradorAsync(id: int)
        +ObterColaboradoresPorServicoAsync(servicoId: int): List<Colaborador>
    }

    class ServicoService {
        +adicionarServico(servico: Servico)
        +AtualizarServicoAsync(servico: Servico)
        +DesabilitarServicoAsync(id: int)
        +ObterServicosPorColaboradorAsync(colaboradorId: int): List<Servico>
    }

    Agendamento "1" --> "*" Colaborador : has
    Agendamento "1" --> "*" Servico : has
    Colaborador "1" --> "*" Servico : vinculado a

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
