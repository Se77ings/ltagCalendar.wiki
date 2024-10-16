| RF02          | Calendário |
|---------------|-----------------| 
| **Função**             | Visualizar os agendamentos disponíveis na data selecionada. |
| **Descrição**          | O sistema exibe os agendamentos existentes com base na data selecionada pelo usuário, caso não informe nenhuma data, por padrão deve exibir os agendamentos do dia. |
| **Entradas**           | Data |
| **Origem**             | Esse requisito já é exibido no menu principal. |
| **Saída**              | Uma lista de itens com os agendamentos existentes para a data selecionada. |
| **Destino**            | Essa lista é exibida no menu principal |
| **Ação**               | Assim que o aplicativo for aberto, o sistema exibe na tela inicial os agendamentos disponíveis para a data selecionada, caso o usuário não selecione nenhuma data, serão exibidos os agendamentos do dia |
| **Pré-condição**       | - O programa deve estar em execução. |
| **Pós-condição**       | - Nenhum. |
| **Efeitos colaterais** | Nenhum. |

## Diagrama de sequência

```mermaid
sequenceDiagram
    participant Usuario
    participant Sistema
    participant Agendamento
    participant Servico
    participant Colaborador

    Usuario->>Sistema: Solicita visualizar Agendamentos no Calendário (data específica)
    Sistema->>Agendamento: ObterAgendamentosPaginado(data)
    Agendamento->>Agendamento: Buscar agendamentos na data
    Agendamento-->>Sistema: Retorna lista de agendamentos
    Sistema->>Servico: ObterServicosPorAgendamento(agendamentoId)
    Servico-->>Sistema: Retorna serviços vinculados
    Sistema->>Colaborador: ObterColaboradoresPorAgendamento(agendamentoId)
    Colaborador-->>Sistema: Retorna colaboradores vinculados
    Sistema-->>Usuario: Exibe agendamentos com detalhes no Calendário

```

