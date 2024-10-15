## Atendimentos

```mermaid
sequenceDiagram
    participant Usuario
    participant Sistema
    participant Agendamento
    participant AgendamentoColaborador
    participant ColaboradorRepository

    Usuario->>Sistema: Solicita realizar Atendimento (agendamentoId, colaboradores)
    Sistema->>Agendamento: RealizarAtendimento(agendamentoId)
    Agendamento->>Agendamento: Atualizar status finalizado
    Agendamento-->>Sistema: Confirmação de atualização
    Sistema->>AgendamentoColaborador: VincularAtendimentoColaboradores(agendamentoId, colaboradorId) [para cada colaborador]
    AgendamentoColaborador->>ColaboradorRepository: Verificar colaboradorId
    ColaboradorRepository-->>AgendamentoColaborador: Retorna colaborador válido
    AgendamentoColaborador-->>Sistema: Colaborador vinculado ao atendimento
    Sistema-->>Usuario: Confirmação de atendimento realizado
```