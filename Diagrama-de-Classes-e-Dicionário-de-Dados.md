```mermaid
classDiagram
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

AgendamentoService --> AgendamentoRepository
    ColaboradorService --> ColaboradorRepository
    ServicoService --> ServicoRepository

    AgendamentoRepository "1" -- "*" ServicoRepository : Vincula
    AgendamentoRepository "1" -- "*" ColaboradorRepository : Vincula

```