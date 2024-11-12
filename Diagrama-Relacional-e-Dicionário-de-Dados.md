## Diagrama Relacional

```mermaid
erDiagram
    AGENDAMENTO {
        int id PK
        string Nome
        string Telefone
        date Data
        time Hora
        boolean Finalizado
    }

    COLABORADOR {
        int id PK
        string Nome
    }

    SERVICO {
        int id PK
        string Nome
        string Descricao
        boolean Favorito
        boolean Desabilitado
    }

    ESTABELECIMENTO {
        int id PK
        string Nome
        string Telefone
        string Endereco
        blob Logo
    }

    AGENDAMENTO_COLABORADOR {
        int AgendamentoId FK
        int ColaboradorId FK
    }

    AGENDAMENTO_SERVICOS {
        int AgendamentoId FK
        int ServicoId FK
    }

    SERVICOS_POR_COLABORADOR {
        int ServicoId FK
        int ColaboradorId FK
        int Afinidade
    }

    AGENDAMENTO ||--o{ AGENDAMENTO_COLABORADOR : "tem"
    COLABORADOR ||--o{ AGENDAMENTO_COLABORADOR : "trabalha em"

    AGENDAMENTO ||--o{ AGENDAMENTO_SERVICOS : "inclui"
    SERVICO ||--o{ AGENDAMENTO_SERVICOS : "é parte de"

    SERVICO ||--o{ SERVICOS_POR_COLABORADOR : "disponível para"
    COLABORADOR ||--o{ SERVICOS_POR_COLABORADOR : "oferece"

    ESTABELECIMENTO ||--o{ AGENDAMENTO : "realizado em"
    ESTABELECIMENTO ||--o{ COLABORADOR : "tem"
```

O dicionário de dados a seguir detalha cada entidade presente no banco de dados, seus atributos, tipos e descrições.

# Dicionário de Dados

## Tabelas e Restrições

### 1. AGENDAMENTO
- **Descrição**: Representa um agendamento feito pelo usuário.
- **Atributos**:
  - **id** (INTEGER, PK, AUTOINCREMENT): Identificador único do agendamento.
  - **Nome** (TEXT, NOT NULL): Nome do cliente que fez o agendamento. Deve ter até 100 caracteres.
  - **Telefone** (TEXT, NOT NULL): Número de telefone de contato do cliente, deve seguir um formato válido.
  - **Data** (TEXT, NOT NULL): Data do agendamento, deve aceitar apenas datas futuras.
  - **Hora** (TEXT, NOT NULL): Hora do agendamento, deve aceitar apenas horários futuros.
  - **Finalizado** (INTEGER, NOT NULL): Indica se o agendamento foi concluído (0 ou 1), com valor padrão `0`.

### 2. AGENDAMENTO_COLABORADOR
- **Descrição**: Relação entre agendamentos e colaboradores, indicando qual colaborador atende um agendamento específico.
- **Atributos**:
  - **id** (INTEGER, PK, AUTOINCREMENT): Identificador único da relação.
  - **AgendamentoId** (INTEGER, NOT NULL, FK): Referência para o agendamento.
  - **ColaboradorId** (INTEGER, NOT NULL, FK): Referência para o colaborador.

### 3. AGENDAMENTO_SERVICOS
- **Descrição**: Relação entre agendamentos e serviços, indicando quais serviços estão incluídos em um agendamento.
- **Atributos**:
  - **id** (INTEGER, PK, AUTOINCREMENT): Identificador único da relação.
  - **AgendamentoId** (INTEGER, FK): Referência para o agendamento.
  - **ServicoId** (INTEGER, FK): Referência para o serviço.

### 4. SERVICO
- **Descrição**: Representa os serviços que podem ser agendados.
- **Atributos**:
  - **id** (INTEGER, PK, AUTOINCREMENT): Identificador único do serviço.
  - **Nome** (TEXT, NOT NULL): Nome do serviço, deve ser único para evitar duplicidade.
  - **Descricao** (TEXT, NOT NULL): Descrição do serviço.
  - **Desabilitado** (INTEGER, NOT NULL): Indica se o serviço está desabilitado (0 ou 1), com valor padrão `0`.
  - **Favorito** (INTEGER, NOT NULL): Indica se o serviço é favorito (0 ou 1), com valor padrão `0`.

### 5. COLABORADOR
- **Descrição**: Representa um colaborador que pode atender os agendamentos.
- **Atributos**:
  - **id** (INTEGER, PK, AUTOINCREMENT): Identificador único do colaborador.
  - **Nome** (TEXT, NOT NULL): Nome do colaborador, deve ter até 100 caracteres.

### 6. SERVICOS_POR_COLABORADOR
- **Descrição**: Relação entre serviços e colaboradores, indicando quais serviços cada colaborador pode oferecer.
- **Atributos**:
  - **id** (INTEGER, PK, AUTOINCREMENT): Identificador único da relação.
  - **ServicoId** (INTEGER, FK, UNIQUE): Referência para o serviço, deve ser único com o ColaboradorId.
  - **ColaboradorId** (INTEGER, FK, UNIQUE): Referência para o colaborador.
  - **Afinidade** (INTEGER, NOT NULL): Indica afinidade do colaborador com o serviço, valor restrito a `0` ou `1`.

### 7. ESTABELECIMENTO
- **Descrição**: Contém os dados do estabelecimento.
- **Atributos**:
  - **id** (INTEGER, PK, AUTOINCREMENT): Identificador único do estabelecimento.
  - **Nome** (TEXT, NOT NULL): Nome do estabelecimento, deve ser único.
  - **Telefone** (TEXT, NOT NULL): Número de telefone do estabelecimento.
  - **Endereco** (TEXT, opcional): Endereço físico do estabelecimento.
  - **Logo** (BLOB, opcional): Logo do estabelecimento, em formato binário.

### Observações
- **Chaves Estrangeiras**: Cada chave estrangeira (`FK`) refere-se à integridade referencial com a tabela pai e impede exclusão se houver dependência.
- **Restrições de Unicidade e Integridade**: `UNIQUE` nos relacionamentos assegura que não haja duplicidade de associações onde não é desejado.
- **Tipos de Dados**: Utilização de tipos coerentes com a implementação, como `TEXT` para strings e `INTEGER` para booleanos (0 ou 1).
