## Diagrama de Sequencia

```mermaid
sequenceDiagram
    participant Usuario
    participant Interface
    participant ControladorAgendamento
    participant ControladorServico
    participant ControladorColaborador
    participant ControladorAtendimento
    participant RepositorioAgendamento
    participant RepositorioServico
    participant RepositorioColaborador
    participant RepositorioAtendimento

    %% Exemplo: Criação de um Agendamento com Serviços e Colaboradores

    Usuario->>Interface: Solicita criar Agendamento(nome, telefone, data, hora, servicos)
    Interface->>ControladorAgendamento: criarAgendamento(dados)
    ControladorAgendamento->>ControladorAgendamento: validarAgendamento(dados)
    ControladorAgendamento-->>Interface: Validação bem-sucedida
    ControladorAgendamento->>RepositorioAgendamento: CriarAgendamento(dados)
    RepositorioAgendamento-->>ControladorAgendamento: Retorna agendamentoId
    ControladorAgendamento->>ControladorAgendamento: VincularServicos(agendamentoId, servicos)
    ControladorAgendamento->>RepositorioServico: VincularAgendamentoServicos(agendamentoId, servicoId)
    RepositorioServico-->>ControladorAgendamento: Serviço vinculado
    ControladorAgendamento-->>Interface: Agendamento criado com sucesso (agendamentoId)
    Interface-->>Usuario: Confirmação de criação do agendamento

    %% Exemplo: Realização de Atendimento

    Usuario->>Interface: Solicita realizar Atendimento(agendamentoId, colaboradores)
    Interface->>ControladorAtendimento: realizarAtendimento(dados)
    ControladorAtendimento->>RepositorioAgendamento: Atualizar status finalizado
    RepositorioAgendamento-->>ControladorAtendimento: Status atualizado
    ControladorAtendimento->>ControladorAtendimento: VincularColaboradoresAtendimento(agendamentoId, colaboradores)
    ControladorAtendimento->>RepositorioAtendimento: VincularAtendimentoColaboradores(agendamentoId, colaboradorId)
    RepositorioAtendimento-->>ControladorAtendimento: Colaborador vinculado
    ControladorAtendimento-->>Interface: Atendimento realizado com sucesso
    Interface-->>Usuario: Confirmação de atendimento realizado

    %% Exemplo: Listar Agendamentos no Calendário

    Usuario->>Interface: Solicita visualizar Agendamentos no Calendário (data específica)
    Interface->>ControladorAgendamento: obterAgendamentosPorData(data)
    ControladorAgendamento->>RepositorioAgendamento: ObterAgendamentosPaginado(data)
    RepositorioAgendamento-->>ControladorAgendamento: Retorna lista de agendamentos
    ControladorAgendamento->>ControladorAgendamento: Para cada agendamento, obter serviços e colaboradores
    ControladorAgendamento->>RepositorioServico: ObterServicosPorAgendamento(agendamentoId)
    RepositorioServico-->>ControladorAgendamento: Retorna serviços vinculados
    ControladorAgendamento->>RepositorioColaborador: ObterColaboradoresPorAgendamento(agendamentoId)
    RepositorioColaborador-->>ControladorAgendamento: Retorna colaboradores vinculados
    ControladorAgendamento-->>Interface: Retorna agendamentos com detalhes
    Interface-->>Usuario: Exibe agendamentos no Calendário

    %% Exemplo: Gerenciamento de Serviços

    Admin->>Interface: Solicita criar Serviço(nome, descricao, favorito)
    Interface->>ControladorServico: criarServico(dados)
    ControladorServico->>ControladorServico: validarServico(dados)
    ControladorServico-->>Interface: Validação bem-sucedida
    ControladorServico->>RepositorioServico: CriarServico(dados)
    RepositorioServico-->>ControladorServico: Retorna servicoId
    ControladorServico-->>Interface: Serviço criado com sucesso (servicoId)
    Interface-->>Admin: Confirmação de criação do serviço

    %% Exemplo: Gerenciamento de Colaboradores

    Admin->>Interface: Solicita criar Colaborador(nome)
    Interface->>ControladorColaborador: criarColaborador(dados)
    ControladorColaborador->>ControladorColaborador: validarColaborador(dados)
    ControladorColaborador-->>Interface: Validação bem-sucedida
    ControladorColaborador->>RepositorioColaborador: CriarColaborador(dados)
    RepositorioColaborador-->>ControladorColaborador: Retorna colaboradorId
    ControladorColaborador->>ControladorColaborador: VincularServicosColaborador(colaboradorId, servicos)
    ControladorColaborador->>RepositorioServico: VincularServicoColaborador(colaboradorId, servicoId, afinidade)
    RepositorioServico-->>ControladorColaborador: Serviço vinculado ao colaborador
    ControladorColaborador-->>Interface: Colaborador criado com sucesso (colaboradorId)
    Interface-->>Admin: Confirmação de criação do colaborador
```


