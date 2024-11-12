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

## 1. AGENDAMENTO
- **Descrição**: Representa um agendamento feito pelo usuário.
- **Atributos**:
  - **id** (int, PK): Identificador único do agendamento.
  - **Nome** (string): Nome do cliente que fez o agendamento.
  - **Telefone** (string): Telefone de contato do cliente.
  - **Data** (date): Data do agendamento.
  - **Hora** (time): Hora do agendamento.
  - **Finalizado** (boolean): Indica se o agendamento foi concluído (1) ou não (0).
  - **Relação com o Estabelecimento**: Não tem um identificador como chave estrangeira pois só temos 1 estabelecimento, porém existe uma relação.

## 2. COLABORADOR
- **Descrição**: Representa um colaborador que pode atender os agendamentos.
- **Atributos**:
  - **id** (int, PK): Identificador único do colaborador.
  - **Nome** (string): Nome do colaborador.
  - **Relação com o Estabelecimento**: Não tem um identificador como chave estrangeira pois só temos 1 estabelecimento, porém existe uma relação.


## 3. SERVICO
- **Descrição**: Representa os serviços que podem ser agendados.
- **Atributos**:
  - **id** (int, PK): Identificador único do serviço.
  - **Nome** (string): Nome do serviço.
  - **Descricao** (string): Descrição detalhada do serviço.
  - **Favorito** (boolean): Indica se o serviço é marcado como favorito (1) ou não (0).
  - **Desabilitado** (boolean): Indica se o serviço está desabilitado (1) ou ativo (0).

## 4. AGENDAMENTO_COLABORADOR
- **Descrição**: Relação entre agendamentos e colaboradores, indicando qual colaborador atende um agendamento específico.
- **Atributos**:
  - **AgendamentoId** (int, FK): Identificador do agendamento (referencia o id em AGENDAMENTO).
  - **ColaboradorId** (int, FK): Identificador do colaborador (referencia o id em COLABORADOR).

## 5. AGENDAMENTO_SERVIÇOS
- **Descrição**: Relação entre agendamentos e serviços, indicando quais serviços estão incluídos em um agendamento.
- **Atributos**:
  - **AgendamentoId** (int, FK): Identificador do agendamento (referencia o id em AGENDAMENTO).
  - **ServicoId** (int, FK): Identificador do serviço (referencia o id em SERVICO).

## 6. SERVIÇOS_POR_COLABORADOR
- **Descrição**: Relação entre serviços e colaboradores, indicando quais serviços cada colaborador pode oferecer e sua afinidade.
- **Atributos**:
  - **ServicoId** (int, FK): Identificador do serviço (referencia o id em SERVICO).
  - **ColaboradorId** (int, FK): Identificador do colaborador (referencia o id em COLABORADOR).
  - **Afinidade** (int): Indica a afinidade do colaborador com o serviço (valor que pode ser usado para determinar a preferência de alocação).

## 7. ESTABELECIMENTO
- **Descrição**: Contém os dados do estabelecimento, que será obrigatório serem cadastrados logo no primeiro acesso.
- **Atributos**:
  - **id** (int, PK): Identificador único do estabelecimento. É a chave primária da tabela e serve para diferenciar cada estabelecimento de forma única no sistema.
  - **Nome** (string): Nome do estabelecimento, utilizado para identificar o local na interface do usuário e em outras operações.
  - **Telefone** (string): Número de telefone de contato do estabelecimento, que pode ser usado para comunicação direta com o local.
  - **Endereco** (string, opcional): Endereço físico do estabelecimento, útil para fornecer a localização exata onde os serviços são realizados.
  - **Logo** (blob, opcional): Imagem de logo do estabelecimento em formato binário, que pode ser exibida na interface para representação visual da marca do local.


