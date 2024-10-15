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

# Descrição Detalhada do Diagrama de Classes
## 1. Classes Principais

### Agendamento

#### Atributos:

- id (Integer): Identificador único do agendamento.
- nome (String): Nome do cliente.
- telefone (String): Telefone de contato do cliente.
- data (Date): Data do agendamento.
- hora (Time): Horário do agendamento.
- finalizado (Boolean): Status do agendamento, indicando se foi concluído.

#### Métodos:

- CriarAgendamento(): Cria um novo agendamento.
- RealizarAtendimento(): Inicia o atendimento para o agendamento.
- ObterAgendamentos(): Obtém todos os agendamentos.
- RemoverAgendamento(): Remove um agendamento existente.
- AtualizarAgendamento(): Atualiza os detalhes de um agendamento.
- ObterAgendamentosPaginado(): Obtém agendamentos com paginação.
- VerificarDuplicados(): Verifica se há agendamentos duplicados para a mesma data e hora.

### Serviço

#### Atributos:

- id (Integer): Identificador único do serviço.
- nome (String): Nome do serviço.
- descricao (String): Descrição detalhada do serviço.
- favorito (Boolean): Indica se o serviço é favorito.

#### Métodos:

- CriarServico(): Cria um novo serviço.
- AtualizarServico(): Atualiza os detalhes de um serviço existente.
- RemoverServico(): Remove um serviço.
- ObterServicosPorFavorito(): Obtém serviços marcados como favoritos.
- ExisteAtendimentoComServico(): Verifica se há atendimentos vinculados a um serviço.
- VincularServicoColaborador(): Associa um serviço a um colaborador com afinidade.

### Colaborador

#### Atributos:

- id (Integer): Identificador único do colaborador.
- nome (String): Nome do colaborador.

#### Métodos:

- CriarColaborador(): Cria um novo colaborador.
- AtualizarColaborador(servicoId: Integer, afinidade: Integer): Atualiza os detalhes de um colaborador, incluindo a associação a um serviço com afinidade.
- RemoverColaborador(): Remove um colaborador.
- ObterColaboradores(): Obtém todos os colaboradores.

### Atendimento

#### Atributos:

- id (Integer): Identificador único do atendimento.
- agendamentoId (Integer): Referência ao agendamento relacionado.
- dataAtendimento (Date): Data do atendimento.
- horaAtendimento (Time): Horário do atendimento.
- concluido (Boolean): Status do atendimento.

#### Métodos:

- RealizarAtendimento(): Marca o atendimento como realizado.
- VincularColaboradores(): Associa colaboradores ao atendimento.
- AtualizarStatus(): Atualiza o status do atendimento.

## Classes de Relacionamento

### AgendamentoServicos

#### Atributos:

- id (Integer): Identificador único da associação.
- agendamentoId (Integer): Referência ao agendamento.
- servicoId (Integer): Referência ao serviço.

#### Métodos:

- VincularAgendamentoServicos(agendamentoId: Integer, servicoId: Integer): Associa um serviço a um agendamento.
- DesassociarServico(agendamentoId: Integer, servicoId: Integer): Remove a associação de um serviço a um agendamento.

### AgendamentoColaborador

#### Atributos:

- id (Integer): Identificador único da associação.
- agendamentoId (Integer): Referência ao agendamento.
- colaboradorId (Integer): Referência ao colaborador.

#### Métodos:

- VincularAtendimentoColaboradores(agendamentoId: Integer, colaboradorId: Integer): Associa um colaborador a um atendimento específico.

### ServicosPorColaborador

#### Atributos:

- id (Integer): Identificador único da associação.
- servicoId (Integer): Referência ao serviço.
- colaboradorId (Integer): Referência ao colaborador.
- afinidade (Integer): Nível de afinidade do colaborador com o serviço.

#### Métodos:

- ObterServicosPorColaborador(servicoId: Integer, colaboradorId: Integer, afinidade: Integer): Obtém serviços associados a um colaborador com um nível de 
afinidade específico.

## Relacionamentos
- Agendamento possui múltiplos AgendamentoServicos (inclui).
- Servico está incluído em múltiplos AgendamentoServicos (incluído em).
- Agendamento envolve múltiplos AgendamentoColaborador (envolve).
- Colaborador participa de múltiplos AgendamentoColaborador (participa de).
- Servico está associado a múltiplos ServicosPorColaborador (associado a).
- Colaborador está associado a múltiplos ServicosPorColaborador (associado a).
- Agendamento possui múltiplos Atendimento (possui).
- Atendimento vincula múltiplos AgendamentoColaborador (vincula).
- Atendimento é realizado por múltiplos Colaborador (realizado por).

### Tabela Agendamento
Campo | Tipo | Restrição
-- | -- | --
id | INTEGER | PRIMARY KEY
nome | VARCHAR | NOT NULL (100)
telefone | VARCHAR | NOT NULL (15)
data | DATE | NOT NULL
hora | TIME | NOT NULL
finalizado | BOOLEAN | DEFAULT FALSE

### Tabela Servico
Campo | Tipo | Restrição
-- | -- | --
id | INTEGER | PRIMARY KEY
nome | VARCHAR | NOT NULL (100)
descricao | TEXT | NOT NULL
favorito | BOOLEAN | DEFAULT FALSE


### Tabela Colaborador
Campo | Tipo | Restrição
-- | -- | --
id | INTEGER | PRIMARY KEY
nome | VARCHAR | NOT NULL (100)

### Tabela AgendamentoServicos
Campo | Tipo | Restrição
-- | -- | --
id | INTEGER | PRIMARY KEY
agendamentoId | INTEGER | FOREIGN KEY (Agendamento.id)
servicoId | INTEGER | FOREIGN KEY (Servico.id)

### Tabela AgendamentoColaborador
Campo | Tipo | Restrição
-- | -- | --
id | INTEGER | PRIMARY KEY
agendamentoId | INTEGER | FOREIGN KEY (Agendamento.id)
colaboradorId | INTEGER | FOREIGN KEY (Colaborador.id)

### Tabela ServicosPorColaborador
Campo | Tipo | Restrição
-- | -- | --
id | INTEGER | PRIMARY KEY
servicoId | INTEGER | FOREIGN KEY (Servico.id)
colaboradorId | INTEGER | FOREIGN KEY (Colaborador.id)
afinidade | INTEGER | NOT NULL
