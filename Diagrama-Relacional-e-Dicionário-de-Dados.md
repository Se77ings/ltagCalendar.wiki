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
        Theme String
    }


    MENSAGEMAGENDAMENTO{
        int id PK
        text Mensagem
    }

    AGENDAMENTO_COLABORADOR {
        int AgendamentoId FK
        int ColaboradorId FK
    }

    "Alteração do Tema utilizando toggleTheme para pegar o tema atual e realizar a alteração para o novo tema"
    "Armazenamento dos serviços dos ramos selecionados dentro de um vetor estático"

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

```

O dicionário de dados a seguir detalha cada entidade presente no banco de dados, seus atributos, tipos e descrições.

# Dicionário de Dados

## 1. AGENDAMENTO
- **Descrição**: Representa um agendamento feito pelo usuário.
- **Atributos**:
  - **id** (int, PK, NOT NULL): Identificador único do agendamento.
  - **Nome** (string, NOT NULL): Nome do cliente que fez o agendamento.
  - **Telefone** (string, NOT NULL): Telefone de contato do cliente.
  - **Data** (date, NOT NULL): Data do agendamento.
  - **Hora** (time, NOT NULL): Hora do agendamento.
  - **Finalizado** (boolean, NOT NULL): Indica se o agendamento foi concluído (1) ou não (0).

## 2. COLABORADOR
- **Descrição**: Representa um colaborador que pode atender os agendamentos.
- **Atributos**:
  - **id** (int, PK, NOT NULL): Identificador único do colaborador.
  - **Nome** (string, NOT NULL): Nome do colaborador.

## 3. SERVICO
- **Descrição**: Representa os serviços que podem ser agendados.
- **Atributos**:
  - **id** (int, PK, NOT NULL): Identificador único do serviço.
  - **Nome** (string, NOT NULL): Nome do serviço.
  - **Descricao** (string, NOT NULL): Descrição detalhada do serviço.
  - **Favorito** (boolean, NOT NULL): Indica se o serviço é marcado como favorito (1) ou não (0).
  - **Desabilitado** (boolean, NOT NULL): Indica se o serviço está desabilitado (1) ou ativo (0).

## 4. AGENDAMENTO_COLABORADOR
- **Descrição**: Relação entre agendamentos e colaboradores, indicando qual colaborador atende um agendamento específico.
- **Atributos**:
  - **AgendamentoId** (int, FK, NOT NULL): Identificador do agendamento (referencia o id em AGENDAMENTO).
  - **ColaboradorId** (int, FK, NOT NULL): Identificador do colaborador (referencia o id em COLABORADOR).

## 5. AGENDAMENTO_SERVIÇOS
- **Descrição**: Relação entre agendamentos e serviços, indicando quais serviços estão incluídos em um agendamento.
- **Atributos**:
  - **AgendamentoId** (int, FK): Identificador do agendamento (referencia o id em AGENDAMENTO).
  - **ServicoId** (int, FK): Identificador do serviço (referencia o id em SERVICO).

## 6. SERVIÇOS_POR_COLABORADOR
- **Descrição**: Relação entre serviços e colaboradores, indicando quais serviços cada colaborador pode oferecer e sua afinidade.
- **Atributos**:
  - **ServicoId** (int, FK, NOT NULL): Identificador do serviço (referencia o id em SERVICO).
  - **ColaboradorId** (int, FK, NOT NULL): Identificador do colaborador (referencia o id em COLABORADOR).
  - **Afinidade** (int, NOT NULL): Indica a afinidade do colaborador com o serviço (valor que pode ser usado para determinar a preferência de alocação).

## 7. ESTABELECIMENTO
- **Descrição**: Contém os dados do estabelecimento, que será obrigatório serem cadastrados logo no primeiro acesso.
- **Atributos**:
  - **id** (int, PK, NOT NULL): Identificador único do estabelecimento. É a chave primária da tabela e serve para diferenciar cada estabelecimento de forma única no sistema.
  - **Nome** (string, NOT NULL): Nome do estabelecimento, utilizado para identificar o local na interface do usuário e em outras operações.
  - **Telefone** (string, NOT NULL): Número de telefone de contato do estabelecimento, que pode ser usado para comunicação direta com o local.
  - **Endereco** (string, opcional): Endereço físico do estabelecimento, útil para fornecer a localização exata onde os serviços são realizados.
  - **Logo** (blob, opcional): Imagem de logo do estabelecimento em formato binário, que pode ser exibida na interface para representação visual da marca do local.
- **Theme** (string, opcional): Para guardar o tema que o usuário selecionar e sempre que ele entrar no estabelecimento, estar no mesmo tema.

# Restrições

### 1. AGENDAMENTO
- **id** (int, PK): Identificador único do Agendamento. É a chave primária da tabela e serve para diferenciar cada Agendamento de forma única no sistema.
- *Nome** (string): Deve ter um limite de caracteres, por exemplo, até 100 caracteres, e não deve permitir valores nulos.
- **Telefone** (string): Deve seguir um formato válido para números de telefone, com validação de formato específico (ex.: "(XX) XXXXX-XXXX").
- **Data** (date): Devem ser restritas para aceitar apenas datas e horários futuros ao momento de criação do agendamento. O par Data/Hora deve ser único para cada agendamento, para evitar duplicidade.
- **Finalizado** (Boolean): Valor padrão `0` (não finalizado) e aceitar apenas `1` ou `0` (1 ou 0, conforme o sistema de banco de dados).
- **Relação com ESTABELECIMENTO**: Agendamento só pode ser realizado se houver um estabelecimento cadastrado.

### 2. COLABORADOR
  - **id** (int, PK): Identificador único do Colaborador. É a chave primária da tabela e serve para diferenciar cada Colaboradorde forma única no sistema.
- *Nome** (string): Deve ter limite de caracteres, como 100 caracteres, e não deve permitir valores nulos.
- **Relação com ESTABELECIMENTO**: O colaborador só pode ser cadastrado se houver um estabelecimento vinculado. Cada colaborador deve estar atrelado a um único estabelecimento.

### 3. SERVICO
- **Nome** (string): Deve ser único para evitar duplicidade de serviços e ter um limite, por exemplo, de 100 caracteres.
- **Descrição** (string): Deve ter um limite de caracteres (por exemplo, até 500 caracteres).
- **Favorito** (Boolean): Valor padrão `0`, aceitando apenas `1` ou `0`.
- **Desabilitato** (Boolean): Valor padrão `false`, aceitando apenas `true` ou `false`. Um serviço desabilitado não deve ser exibido para agendamentos.

### 4. AGENDAMENTO_COLABORADOR
- **AgendamentoId** e **ColaboradorId**: Chave composta única para garantir que um colaborador não possa ser associado ao mesmo agendamento mais de uma vez.
- **FK AgendamentoId**: Deve referenciar um agendamento existente e não permitir exclusão se houver registros dependentes nesta tabela.
- **FK ColaboradorId**: Deve referenciar um colaborador existente e não permitir exclusão se houver registros dependentes nesta tabela.

### 5. AGENDAMENTO_SERVICOS
- **AgendamentoId** e **ServicoId**: Chave composta única para evitar que um mesmo serviço seja associado ao mesmo agendamento mais de uma vez.
- **FK AgendamentoId**: Deve referenciar um agendamento existente e não permitir exclusão se houver registros dependentes nesta tabela.
- **FK ServicoId**: Deve referenciar um serviço existente e não permitir exclusão se houver registros dependentes nesta tabela.

### 6. SERVICOS_POR_COLABORADOR
- **ServicoId** e **ColaboradorId**: Chave composta única para garantir que um colaborador não possa ser associado ao mesmo serviço mais de uma vez.
- **Afinidade**: Deve ter valores numéricos positivos e limitar entre 0 a 1, por exemplo, para indicar um percentual ou uma escala de afinidade.
- **FK ServicoId**: Deve referenciar um serviço existente, e o serviço precisa estar habilitado para ser associado ao colaborador.
- **FK ColaboradorId**: Deve referenciar um colaborador existente.

### 7. ESTABELECIMENTO
- **Nome** (string): Deve ser único para evitar duplicidade de estabelecimentos, e ter um limite de caracteres, por exemplo, 100 caracteres.
- **Telefone** (string): Deve seguir um formato válido para números de telefone e não deve permitir valores nulos.
- **Endereço** (string): Opcional, mas limitado a um máximo de 255 caracteres.
- **Logo** (Blob): Opcional, mas deve seguir um limite de tamanho em bytes para evitar consumo excessivo de armazenamento.

### 8. MENSAGEM AGENDAMENTO
- **id** (int, PK): Chave composta única para garantir que a minha mensagem seja encontrada.
- **Mensagem** (text): Deve ter um limite de caracteres (por exemplo, até 500 caracteres).

### 9. SERVIÇOS DOS RAMOS DE ATIVIDADE
- Estamos guardando os serviços relacionados a um ramo de atividade em um vetor estático dentro do código para serem selecionados no primeiro cadastro do estabelecimento.

### 10. TEMA
- Utilizamos uma biblioteca chamada  React Context ( Teme Provider do React ) para guardar o tema que o aplicativo está utilizando e guardar o escolhido quando o usuário alterar.

Essas restrições asseguram a integridade dos dados e previnem erros comuns na manipulação e operação das entidades do sistema.
