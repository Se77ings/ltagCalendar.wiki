## Diagrama Relacional

```mermaid
classDiagram
    class Agendamento {
        +id: int
        +nome: string
        +telefone: string
        +data: string
        +hora: string
        +servicos: Servico[]
        +colaboradores: Colaborador[]
    }

    class Servico {
        +id: int
        +nome: string
        +descricao: string
    }

    class Colaborador {
        +id: int
        +nome: string
        +servicos: Servico[]
    }

    class AgendamentoService {
        +adicionarAgendamento(agendamento)
        +RealizarAtendimentoAsync(agendamento)
        +VerificarDuplicadosAsync(data, hora)
        +AtualizarAgendamentoAsync(agendamento)
        +obterAgendamentos()
        +obterServicosColaboradoresPorAgendamentoAsync(id)
        +ObterAgendamentosPaginadoAsync(limit, offset)
        +RemoverAgendamentoAsync(id)
    }

    class ColaboradorService {
        +adicionarColaborador(colaborador)
        +AtualizarColaboradorAsync(colaborador)
        +RemoverColaboradorAsync(id)
        +ObterColaboradoresPorServicoAsync(servicoId)
        +ObterTodosColaboradoresAsync()
        +ObterTodosColaboradoresComServicosAsync()
    }

    class ServicoService {
        +adicionarServico(servico)
        +AtualizarServicoAsync(servico)
        +DesabilitarServicoAsync(id)
        +VincularServicoColaboradorAsync(servicoId, colaboradorId, afinidade)
        +ObterServicosPorColaboradorAsync(colaboradorId)
        +ObterTodosServicosAsync()
        +ObterTodosServicosAtivosAsync()
        +ExisteAtendimentoComServicoAsync(servicoId)
        +ExisteServicoComColaboradorAsync(servicoId)
    }

    class AgendamentoRepository {
        +CriarAgendamento(agendamento)
        +AtualizarAgendamento(agendamento)
        +DesvincularAgendamentoServicos(agendamentoId)
        +DesvincularAtendimentoColaboradores(agendamentoId)
        +ObterAgendamentos()
        +ObterAgendamentosPaginado(pagina, limite)
        +RealizarAtendimento(request)
        +RemoverAgendamento(id)
        +VerificarDuplicados(data, hora, id)
        +VincularAgendamentoServicos(agendamentoId, servicoId)
        +VincularAtendimentoColaboradores(agendamentoId, colaboradorId)
        +obterServicosColaboradoresPorAgendamento(agendamentoId)
    }

    class ColaboradorRepository {
        +CriarColaborador(colaborador)
        +AtualizarColaborador(colaborador)
        +ObterColaboradoresPorServico(servicoId)
        +ObterColaboradores()
        +RemoverColaborador(id)
    }

    class ServicoRepository {
        +CriarServico(servico)
        +AtualizarServico(servico)
        +DesabilitarServico(id)
        +ObterServicosFavoritosAtivos()
        +ObterServicosPorColaborador(colaboradorId)
        +ObterServicosPorFavorito()
        +VincularServicoColaborador(request)
        +DesvincularServicoColaborador(request)
        +DesvincularTodosServicosColaborador(request)
        +ExisteAtendimentoComServico(servicoId)
        +ExisteServicoComColaborador(servicoId)
    }

    Agendamento "1" -- "*" Servico : contém >
    Agendamento "1" -- "*" Colaborador : vincula >
    Colaborador "*" -- "*" Servico : vincula >
    AgendamentoService "1" -- "*" Agendamento : gerencia >
    ColaboradorService "1" -- "*" Colaborador : gerencia >
    ServicoService "1" -- "*" Servico : gerencia >
    AgendamentoService "1" --> AgendamentoRepository : usa >
    ColaboradorService "1" --> ColaboradorRepository : usa >
    ServicoService "1" --> ServicoRepository : usa >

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
