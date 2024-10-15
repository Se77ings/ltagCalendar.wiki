## Agendamentos

```mermaid
sequenceDiagram
    participant Usuario
    participant Sistema
    participant Agendamento
    participant AgendamentoServicos
    participant ServicoRepository

    Usuario->>Sistema: Solicita criar Agendamento(nome, telefone, data, hora, servicos)
    Sistema->>Agendamento: validarAgendamento()
    Agendamento-->>Sistema: Dados Validados
    Sistema->>Agendamento: CriarAgendamento()
    Agendamento-->>Sistema: Retorna agendamentoId
    Sistema->>AgendamentoServicos: VincularAgendamentoServicos(agendamentoId, servicoId) [para cada servico]
    AgendamentoServicos->>ServicoRepository: VerificarServico(servicoId)
    ServicoRepository-->>AgendamentoServicos: Serviço válido
    AgendamentoServicos-->>Sistema: Serviço vinculado
    Sistema-->>Usuario: Confirmação de criação com agendamentoId
```