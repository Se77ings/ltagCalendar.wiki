```mermaid
classDiagram
    %% Classes Principais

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
        +AtualizarServico()
        +RemoverServico()
        +ObterServicosPorFavorito()
        +ExisteAtendimentoComServico()
        +VincularServicoColaborador()
    }

    class Colaborador {
        +Integer id
        +String nome
        +CriarColaborador()
        +AtualizarColaborador(servicoId: Integer, afinidade: Integer)
        +RemoverColaborador()
        +ObterColaboradores()
    }

    class Atendimento {
        +Integer id
        +Integer agendamentoId
        +Date dataAtendimento
        +Time horaAtendimento
        +Boolean concluido
        +RealizarAtendimento()
        +VincularColaboradores()
        +AtualizarStatus()
    }

    %% Classes de Relacionamento

    class AgendamentoServicos {
        +Integer id
        +Integer agendamentoId
        +Integer servicoId
        +VincularAgendamentoServicos(agendamentoId: Integer, servicoId: Integer)
        +DesassociarServico(agendamentoId: Integer, servicoId: Integer)
    }

    class AgendamentoColaborador {
        +Integer id
        +Integer agendamentoId
        +Integer colaboradorId
        +VincularAtendimentoColaboradores(agendamentoId: Integer, colaboradorId: Integer)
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
    Agendamento "1" -- "*" Atendimento : possui
    Atendimento "1" -- "*" AgendamentoColaborador : vincula
    Atendimento "1" -- "*" Colaborador : realizado por
```
