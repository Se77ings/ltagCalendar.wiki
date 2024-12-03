```mermaid
classDiagram
    class Agendamento {
        +id: int
        +nome: string
        +telefone: string
        +data: Date
        +hora: Time
        +servicos: List<Servico>
        +colaboradores: List<Colaborador>
    }

    class Servico {
        +id: int
        +nome: string
        +descricao: string
    }

    class Colaborador {
        +id: int
        +nome: string
        +servicos: List<Servico>
    }

    class AgendamentoService {
        +adicionarAgendamento(agendamento)
        +realizarAtendimento(agendamento)
        +verificarDuplicados(data, hora)
        +atualizarAgendamento(agendamento)
        +obterAgendamentos(): List<Agendamento>
        +obterServicosColaboradoresPorAgendamento(id): List<Servico>
        +obterAgendamentosPaginado(limit, offset): List<Agendamento>
        +removerAgendamento(id)
    }

    class ColaboradorService {
        +adicionarColaborador(colaborador)
        +atualizarColaborador(colaborador)
        +removerColaborador(id)
        +obterColaboradoresPorServico(servicoId): List<Colaborador>
        +obterTodosColaboradores(): List<Colaborador>
        +obterTodosColaboradoresComServicos(): List<Colaborador>
    }

    class ServicoService {
        +adicionarServico(servico)
        +atualizarServico(servico)
        +desabilitarServico(id)
        +vincularServicoColaborador(servicoId, colaboradorId, afinidade)
        +obterServicosPorColaborador(colaboradorId): List<Servico>
        +obterTodosServicos(): List<Servico>
        +obterTodosServicosAtivos(): List<Servico>
        +existeAtendimentoComServico(servicoId): bool
        +existeServicoComColaborador(servicoId): bool
    }

    class AgendamentoRepository {
        +criarAgendamento(agendamento)
        +atualizarAgendamento(agendamento)
        +desvincularAgendamentoServicos(agendamentoId)
        +desvincularAtendimentoColaboradores(agendamentoId)
        +obterAgendamentos(): List<Agendamento>
        +obterAgendamentosPaginado(pagina, limite): List<Agendamento>
        +realizarAtendimento(request)
        +removerAgendamento(id)
        +verificarDuplicados(data, hora, id): bool
        +vincularAgendamentoServicos(agendamentoId, servicoId)
        +vincularAtendimentoColaboradores(agendamentoId, colaboradorId)
        +obterServicosColaboradoresPorAgendamento(agendamentoId): List<Servico>
    }

    class ColaboradorRepository {
        +criarColaborador(colaborador)
        +atualizarColaborador(colaborador)
        +obterColaboradoresPorServico(servicoId): List<Colaborador>
        +obterColaboradores(): List<Colaborador>
        +removerColaborador(id)
    }

    class ServicoRepository {
        +criarServico(servico)
        +atualizarServico(servico)
        +desabilitarServico(id)
        +obterServicosFavoritosAtivos(): List<Servico>
        +obterServicosPorColaborador(colaboradorId): List<Servico>
        +obterServicosPorFavorito(): List<Servico>
        +vincularServicoColaborador(request)
        +desvincularServicoColaborador(request)
        +desvincularTodosServicosColaborador(request)
        +existeAtendimentoComServico(servicoId): bool
        +existeServicoComColaborador(servicoId): bool
    }

    class RamoService {
        +id: int
        +nome: string
        +servicos: List<Servico>
        +cadastrarServicosPorRamo(ramoId)
    }

    class MensagemRepository {
        +CriarMensagem(mensagem: String): Promise
        +EditarMensagem(mensagem: String): Promise
        +ObterMensagem(): Promise~String|null~
        +ExcluirMensagem(): Promise
        +GarantirMensagemPadrao(): Promise
    }

    class MensagemService {
        +adicionarMensagem(mensagem: String): Promise~Response~
        +AtualizarMensagemAsync(mensagem: String): Promise~Response~
        +ObterMensagemAsync(): Promise~Response~
        +ObterMensagemFormatadaAsync(atendimento: Atendimento): Promise~Response~
        +ExcluirMensagemAsync(): Promise~Response~
        +GarantirMensagemPadraoAsync(): Promise~Response~
    }

    class EstabelecimentoRepository {
        +CriarEstabelecimento(estabelecimento: Estabelecimento): Promise
        +ObterEstabelecimento(): Promise~Estabelecimento~
        +AtualizarEstabelecimento(estabelecimento: Estabelecimento): Promise
    }

    class EstabelecimentoService {
        +adicionarEstabelecimentoAsync(estabelecimento: Estabelecimento): Promise~Response~
        +ObterEstabelecimentoAsync(): Promise~Response~
        +AtualizarEstabelecimentoAsync(estabelecimento: Estabelecimento): Promise~Response~
        -validarEstabelecimento(estabelecimento: Estabelecimento): void
    }

    class Estabelecimento {
        +id: Integer
        +nome: String
        +telefone: String
        +endereco: String
        +logo: String
    }

    class CadastroInicial {
        +useState(formData)
        +useState(erro)
        +useState(image)
        +handleChange(name, value)
        +handleSendData()
        +pickImage()
        +render()
    }

    class Atendimento {
        +id: Integer
        +nome: String
        +servico: String
        +data: String
        +hora: String
    }

    class GerenciarMensagem {
        +texto: string
        +variaveis: List
        +exibirSugestoes: bool
        +modalVisible: bool
        +handleInputChange(input: string): void
        +inserirVariavel(variavel: string): void
        +atualizarMensagemBanco(): void
        +limparMensagem(): void
        +formatarMensagem(): void
        +useEffect(): void
    }

    class ListaClientes {
        -useState~Array~clientes
        -useState~String~filtroSelecionado
        -theme: String
        -textColor: String
        -renderCliente(item): JSX.Element
        -opcoes: Array
        -useEffect(): void
        +render(): JSX.Element
    }

    class Filtros {
        +filtroSelecionado: String
        +setFiltroSelecionado: Function
        +lista: Array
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
    ServicoRepository "1" --> RamoService : utiliza >
    EstabelecimentoService "1" --> EstabelecimentoRepository : utiliza >
    MensagemService "1" --> MensagemRepository : utiliza >
    Agendamento "1" --> Atendimento : gera >
    Estabelecimento "1" --> CadastroInicial : inicializa >
    GerenciarMensagem "1" --> MensagemRepository : utiliza >
    ListaClientes "1" --> Filtros : aplica >
```