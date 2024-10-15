## O dicionário de dados a seguir detalha cada entidade presente no banco de dados, seus atributos, tipos e descrições.

## Agendamento
Atributo | Tipo | Descrição
-- | -- | -- | --
Agendamento | id | Integer | Identificador único do agendamento
  | nome | Text | Nome do cliente que realizou o agendamento
  | telefone | Text | Telefone do cliente
  | data | Text | Data do agendamento (formato YYYY-MM-DD)
  | hora | Text | Hora do agendamento (formato HH)
  | finalizado | Integer | Status do agendamento (0 = Não Finalizado, 1 = Finalizado)

## AgendamentoColaborador 

Atributo | Tipo | Descrição
-- | -- | -- | --
id | Integer | Identificador único da associação agendamento-colaborador
agendamentoId | Integer | Chave estrangeira referenciando Agendamento(id)
colaboradorId | Integer | Chave estrangeira referenciando Colaborador(id)

## AgendamentoServicos
Atributo | Tipo | Descrição
-- | -- | -- | --
id | Integer | Identificador único da associação agendamento-serviço
agendamentoId | Integer | Chave estrangeira referenciando Agendamento(id)
servicoId | Integer | Chave estrangeira referenciando Servico(id)

## Serviço
Atributo | Tipo | Descrição
-- | -- | -- | --
id | Integer | Identificador único do serviço
nome | Text | Nome do serviço
descricao | Text | Descrição detalhada do serviço
favorito | Integer | Indica se o serviço é favorito (0 = Não, 1 = Sim)

## Colaborador
Atributo | Tipo | Descrição
-- | -- | -- | --
id | Integer | Identificador único do colaborador
nome | Text | Nome do colaborador

## ServicosPorColaborador
Atributo | Tipo | Descrição
-- | -- | -- | --
id | Integer | Identificador único da associação serviço-colaborador
servicoId | Integer | Chave estrangeira referenciando Servico(id)
colaboradorId | Integer | Chave estrangeira referenciando Colaborador(id)
afinidade | Integer | Afinidade do colaborador com o serviço (0 = Baixa, 1 = Alta)