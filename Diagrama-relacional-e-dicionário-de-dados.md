+---------------------+          +---------------------+
|     Agendamento     |          |        Servico      |
+---------------------+          +---------------------+
| - id: Integer       |          | - id: Integer       |
| - nome: String      |          | - nome: String      |
| - telefone: String  |          | - descricao: String |
| - data: Date        |          | - favorito: Boolean |
| - hora: Time        |          +---------------------+
| - finalizado: Bool  |                    ^
+---------------------+                    |
         ^    ^                             |
         |    |                             |
         |    |                             |
+---------------------+          +--------------------------+
|AgendamentoServicos  |          |   ServicosPorColaborador |
+---------------------+          +--------------------------+
| - id: Integer       |          | - id: Integer            |
| - agendamentoId: Int|          | - servicoId: Integer     |
| - servicoId: Integer|          | - colaboradorId: Integer |
+---------------------+          | - afinidade: Integer     |
                                   +--------------------------+
                                             ^
                                             |
                                             |
                                   +---------------------+
                                   |    Colaborador      |
                                   +---------------------+
                                   | - id: Integer       |
                                   | - nome: String      |
                                   +---------------------+


O dicionário de dados a seguir detalha cada entidade presente no banco de dados, seus atributos, tipos e descrições.

## Agendamento
Nome da Coluna | Tipo | Descrição
-- | -- | --
id | Integer | Identificador único do agendamento
nome | Text | Nome do cliente que realizou o agendamento
telefone | Text | Telefone do cliente
data | Text | Data do agendamento (formato YYYY-MM-DD)
hora | Text | Hora do agendamento (formato HH)
finalizado | Integer | Status do agendamento (0 = Não Finalizado, 1 = Finalizado)


## AgendamentoColaborador 

Nome da Coluna | Tipo | Descrição
-- | -- | -- 
id | Integer | Identificador único da associação agendamento-colaborador
agendamentoId | Integer | Chave estrangeira referenciando Agendamento(id)
colaboradorId | Integer | Chave estrangeira referenciando Colaborador(id)

## AgendamentoServicos
Nome da Coluna | Tipo | Descrição
-- | -- | -- 
id | Integer | Identificador único da associação agendamento-serviço
agendamentoId | Integer | Chave estrangeira referenciando Agendamento(id)
servicoId | Integer | Chave estrangeira referenciando Servico(id)

## Serviço
Nome da Coluna | Tipo | Descrição
-- | -- | -- 
id | Integer | Identificador único do serviço
nome | Text | Nome do serviço
descricao | Text | Descrição detalhada do serviço
favorito | Integer | Indica se o serviço é favorito (0 = Não, 1 = Sim)

## Colaborador
Nome da Coluna | Tipo | Descrição
-- | -- | --
id | Integer | Identificador único do colaborador
nome | Text | Nome do colaborador

## ServicosPorColaborador
Nome da Coluna | Tipo | Descrição
-- | -- | --
id | Integer | Identificador único da associação serviço-colaborador
servicoId | Integer | Chave estrangeira referenciando Servico(id)
colaboradorId | Integer | Chave estrangeira referenciando Colaborador(id)
afinidade | Integer | Afinidade do colaborador com o serviço (0 = Baixa, 1 = Alta)

### Dicionário de dados:
 - **INTEGER:** Tipo de dado que armazena números inteiros. 
 - **TEXT:** Tipo de dado que armazena cadeias de caracteres (texto).
 - **PRIMARY KEY:** Constrangimento que identifica de forma única cada registro em uma tabela. Não permite valores nulos e deve ser único.
 - **AUTOINCREMENT:** Propriedade que faz com que o valor de uma coluna seja incrementado automaticamente a cada nova inserção. Geralmente usado com chaves primárias.
