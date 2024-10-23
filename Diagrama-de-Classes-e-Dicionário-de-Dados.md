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

# Dicionário de Dados

## Classes e Métodos

### AgendamentoService
- **adicionarAgendamento(agendamento)**: Adiciona um novo agendamento ao sistema.
- **RealizarAtendimentoAsync(agendamento)**: Realiza um atendimento de forma assíncrona para um agendamento específico.
- **VerificarDuplicadosAsync(data, hora)**: Verifica se já existe um agendamento para a data e hora especificadas.
- **AtualizarAgendamentoAsync(agendamento)**: Atualiza os detalhes de um agendamento existente.
- **obterAgendamentos()**: Retorna a lista de todos os agendamentos.
- **obterServicosColaboradoresPorAgendamentoAsync(id)**: Obtém os serviços e colaboradores relacionados a um agendamento específico.
- **ObterAgendamentosPaginadoAsync(limit, offset)**: Retorna uma lista paginada de agendamentos.
- **RemoverAgendamentoAsync(id)**: Remove um agendamento pelo seu ID.

### ColaboradorService
- **adicionarColaborador(colaborador)**: Adiciona um novo colaborador ao sistema.
- **AtualizarColaboradorAsync(colaborador)**: Atualiza os detalhes de um colaborador existente.
- **RemoverColaboradorAsync(id)**: Remove um colaborador pelo seu ID.
- **ObterColaboradoresPorServicoAsync(servicoId)**: Obtém colaboradores associados a um serviço específico.
- **ObterTodosColaboradoresAsync()**: Retorna a lista de todos os colaboradores.
- **ObterTodosColaboradoresComServicosAsync()**: Retorna todos os colaboradores junto com seus serviços.

### ServicoService
- **adicionarServico(servico)**: Adiciona um novo serviço ao sistema.
- **AtualizarServicoAsync(servico)**: Atualiza os detalhes de um serviço existente.
- **DesabilitarServicoAsync(id)**: Desabilita um serviço pelo seu ID.
- **VincularServicoColaboradorAsync(servicoId, colaboradorId, afinidade)**: Vincula um serviço a um colaborador com um nível de afinidade.
- **ObterServicosPorColaboradorAsync(colaboradorId)**: Obtém serviços associados a um colaborador específico.
- **ObterTodosServicosAsync()**: Retorna a lista de todos os serviços.
- **ObterTodosServicosAtivosAsync()**: Retorna apenas os serviços ativos.
- **ExisteAtendimentoComServicoAsync(servicoId)**: Verifica se há atendimentos associados a um serviço.
- **ExisteServicoComColaboradorAsync(servicoId)**: Verifica se um serviço está associado a algum colaborador.

### AgendamentoRepository
- **CriarAgendamento(agendamento)**: Cria um novo agendamento no repositório.
- **AtualizarAgendamento(agendamento)**: Atualiza um agendamento existente no repositório.
- **DesvincularAgendamentoServicos(agendamentoId)**: Desvincula serviços de um agendamento.
- **DesvincularAtendimentoColaboradores(agendamentoId)**: Desvincula colaboradores de um agendamento.
- **ObterAgendamentos()**: Retorna todos os agendamentos do repositório.
- **ObterAgendamentosPaginado(pagina, limite)**: Retorna agendamentos em formato paginado.
- **RealizarAtendimento(request)**: Registra um atendimento no repositório.
- **RemoverAgendamento(id)**: Remove um agendamento pelo ID.
- **VerificarDuplicados(data, hora, id)**: Verifica duplicidade de agendamentos no repositório.
- **VincularAgendamentoServicos(agendamentoId, servicoId)**: Vincula serviços a um agendamento.
- **VincularAtendimentoColaboradores(agendamentoId, colaboradorId)**: Vincula colaboradores a um agendamento.
- **obterServicosColaboradoresPorAgendamento(agendamentoId)**: Obtém serviços e colaboradores associados a um agendamento.

### ColaboradorRepository
- **CriarColaborador(colaborador)**: Cria um novo colaborador no repositório.
- **AtualizarColaborador(colaborador)**: Atualiza um colaborador existente no repositório.
- **ObterColaboradoresPorServico(servicoId)**: Obtém colaboradores associados a um serviço.
- **ObterColaboradores()**: Retorna todos os colaboradores do repositório.
- **RemoverColaborador(id)**: Remove um colaborador pelo ID.

### ServicoRepository
- **CriarServico(servico)**: Cria um novo serviço no repositório.
- **AtualizarServico(servico)**: Atualiza um serviço existente no repositório.
- **DesabilitarServico(id)**: Desabilita um serviço pelo ID.
- **ObterServicosFavoritosAtivos()**: Obtém serviços favoritos que estão ativos.
- **ObterServicosPorColaborador(colaboradorId)**: Obtém serviços associados a um colaborador.
- **ObterServicosPorFavorito()**: Obtém serviços marcados como favoritos.
- **VincularServicoColaborador(request)**: Vincula um serviço a um colaborador.
- **DesvincularServicoColaborador(request)**: Desvincula um serviço de um colaborador.
- **DesvincularTodosServicosColaborador(request)**: Desvincula todos os serviços de um colaborador.
- **ExisteAtendimentoComServico(servicoId)**: Verifica se há atendimentos associados a um serviço.
- **ExisteServicoComColaborador(servicoId)**: Verifica se um serviço está associado a um colaborador.

## Relacionamentos
- **AgendamentoService** usa **AgendamentoRepository**.
- **ColaboradorService** usa **ColaboradorRepository**.
- **ServicoService** usa **ServicoRepository**.
- **AgendamentoRepository** tem uma relação de vinculação com múltiplos **ServicoRepository** e **ColaboradorRepository**.
