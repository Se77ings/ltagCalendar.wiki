### Imagem do Diagrama de Classes:  
![Diagrama de Classes](https://github.com/user-attachments/assets/00504083-8e68-49dc-a9d9-495387b232b6)

## Dicionário de Dados:
1. AgendamentoRepository
    - **db:** Conexão  com o banco de dados.
    - **CriarAgendamento(agendamento):** Insere um novo agendamento.
    - **ObterAgendamentos():** Retorna todos os agendamentos.
    - **AtualizarAgendamento(agendamento):** Atualiza os dados de um agendamento.
    - **RemoverAgendamento(id):** Remove um agendamento pelo ID.
    - **ObterAgendamentosPaginado(pagina, limite):** Retorna agendamentos por limite de páginas.


2. AgendamentoService
    - **adicionarAgendamento(agendamento):** Chama o repositório para adicionar um agendamento.
    - **AtualizarAgendamentoAsync(agendamento):** Atualiza um agendamento assincronamente.
    - **obterAgendamentos():** Obtém todos os agendamentos.
    - **ObterAgendamentosPaginadoAsync(limit, offset):** Obtém agendamentos paginados.
    - **RemoverAgendamento(id):** Remove um agendamento pelo ID.
    - **validarAgendamento(agendamento):** Valida os dados de um agendamento.

3. NovoAgendamento
    - **useState():** Hook do React para gerenciamento de estado.
    - **useRef():** Hook para referenciar elementos de forma persistente.
    - **setDate():** Define a data.
    - **setShow():** Mostra ou oculta o seletor de data.
    - **setDateString():** Define a data em formato de string.
    - **setTime():** Define a hora.
    - **setShowtime():** Mostra ou oculta o seletor de hora.
    - **setTimeString():** Define o horário em formato de string.
    - **onChange(event, selectedDate):** Ação ao mudar a data.
    - **onChangeTime(event, selectedTime):** Ação ao mudar o horário.
    - **focusInput(field):** Foca em um campo de input específico.
    - **criarAgendamento(fecharModal, nome, telefone, data, hora, prestador, servico):** Função para criar um novo agendamento.

4. Home
    - **useState():** Hook do React usado para gerenciar estado.
    - **useEffect():** Hook do React usado para realizar efeitos colaterais em componentes.
    - **navigation():** Navegação entre telas.
    - **setCurrentMonth():** Define o mês atual.
    - **generateDays():** Gera os dias do mês.
    - **onDayPress(day):** Ação ao pressionar um dia.
    - **goToPreviousMonth():** Vai para o mês anterior.
    - **goToNextMonth():** Vai para o próximo mês.
    - **renderDay(item):** Renderiza um dia no calendário.
    - **excluirAgendamento(id):** Exclui um agendamento.
    - **editarAgendamento(item):** Edita um agendamento.
    - **isPast(date, time):** Verifica se a data/horário já passou.
    - **renderAgendamento(item):** Renderiza um agendamento.

5. Agendamento
    - **id:** Identificador único do agendamento. Tipo: Int.
    - **nome:** Nome do cliente que fez o agendamento. Tipo: String.
    - **telefone:** Número de telefone do cliente. Tipo: String.
    - **servico:** Tipo de serviço agendado. Tipo: String.
    - **horario:** Horário do agendamento. Tipo: String.
    - **data:** Data do agendamento. Tipo: String.
    - **imagemServico:** URL ou caminho da imagem do serviço. Tipo: String.

  - Termos e Tipos Usados
    - **Int:** Tipo de dado para representar números inteiros.
    - **String:** Tipo de dado para representar textos.
    - **Hook:** Ferramentas do React para manipular o ciclo de vida de componentes funcionais.
    - **Date:** Tipo de dado que armazena informações sobre datas.