RF11| Listar Clientes
-- | --
Função | Exibir a lista de clientes com agendamentos, permitindo visualização e filtros.
Descrição | Este requisito funcional descreve de maneira clara e objetiva como o sistema deve comportar-se ao filtrar e exibir clientes com agendamentos, levando em consideração todas as variáveis envolvidas, como entradas e saídas do sistema.
Entradas | - Nome do Cliente: Texto inserido pelo usuário no campo de busca, Filtro Selecionado: Opção de filtro escolhida, como "Todo o período", "Última semana", "Últimos 30 dias", etc e Intervalo de Datas: Data de início e data de fim, caso o filtro "personalizado" seja selecionado.
Origem | - O valor do nomeCliente vem do campo de entrada de texto (TextInput), o filtroSelecionado e o intervalo vêm das opções de filtro definidas no componente de Filtros e a seleção de datas para o intervalo vem do componente DateTimePicker.
Saída | - Lista de Clientes: Exibição dos clientes filtrados de acordo com o nome, intervalo de datas e filtro selecionado. Se não houver clientes correspondentes, uma mensagem de "Nenhum cliente encontrado" será exibida.
Destino | Tela de Lista de Clientes: A lista de clientes filtrados será exibida na interface da aplicação.
Ação | <pre> - O usuário insere o nome do cliente no campo de busca (caso deseje filtrar por nome).<br> - O usuário escolhe um filtro de período (por exemplo, "Últimos 30 dias", "Ano Passado", ou "Intervalo Personalizado"). <br> - Se "Intervalo Personalizado" for selecionado, o usuário escolhe as datas de início e fim usando o DateTimePicker. <br> - A lista de clientes é atualizada automaticamente sempre que um filtro é alterado ou uma nova busca é realizada. <br>Os clientes que atendem aos critérios de filtro são exibidos na tela. <br> - Se não houver clientes correspondentes, exibe a mensagem "Nenhum cliente encontrado". 
Pré-condição | - A aplicação deve estar carregada e o usuário deve estar na tela de ListaClientes. <br> - A lista de clientes deve estar disponível para ser filtrada através do serviço filtrarClientes.
Pós-condição | - A lista de clientes será atualizada com base nos filtros selecionados e exibida na tela. <br> - Caso algum erro ocorra ao carregar os clientes, a lista de clientes permanece vazia, e nenhuma mensagem de erro específica é mostrada, mas a funcionalidade de filtros continuará disponível.
Efeitos colaterais | - Nenhum.

```mermaid
sequenceDiagram
    participant User
    participant ListaClientes
    participant Filtros
    participant DateTimePicker
    participant agendamentoService
    
    User->>ListaClientes: Insere nomeCliente
    ListaClientes->>agendamentoService: filtrarClientes(filtroSelecionado, intervalo.dataInicio, intervalo.dataFim, nomeCliente)
    agendamentoService-->>ListaClientes: clientesFiltrados
    ListaClientes->>User: Exibe lista de clientes

    User->>Filtros: Seleciona filtro
    Filtros->>ListaClientes: setFiltroSelecionado(filtro)
    ListaClientes->>ListaClientes: carregarClientes()

    User->>DateTimePicker: Seleciona dataInicio
    DateTimePicker-->>ListaClientes: onChange(dataInicio)
    ListaClientes->>ListaClientes: handleDataChange(event, selectedDate, "dataInicio")

    User->>DateTimePicker: Seleciona dataFim
    DateTimePicker-->>ListaClientes: onChange(dataFim)
    ListaClientes->>ListaClientes: handleDataChange(event, selectedDate, "dataFim")

    ListaClientes->>agendamentoService: filtrarClientes(filtroSelecionado, intervalo.dataInicio, intervalo.dataFim, nomeCliente)
    agendamentoService-->>ListaClientes: clientesFiltrados
    ListaClientes->>User: Exibe lista de clientes
    end
```
