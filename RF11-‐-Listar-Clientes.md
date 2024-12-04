RF11| Listar Clientes
-- | --
Função | Exibir a lista de clientes com agendamentos, permitindo visualização e filtros.
Descrição | O sistema permite a listagem dos clientes que possuem agendamentos registrados. A lista pode ser filtrada de acordo com o período selecionado pelo usuário. Cada cliente exibido contém informações como nome e telefone, e ao clicar em um cliente, o sistema exibe detalhes sobre ele.
Entradas | - Filtro de período (Todo o período, Últimos 30 dias, Agosto/2024, 2023, Intervalo personalizado)<br> - Lista de clientes com nome, telefone e e-mail.
Origem | - Filtro: O usuário seleciona o filtro desejado na interface de filtros.<br> - Listagem: A lista de clientes é exibida automaticamente ao carregar a tela.
Saída | - Listagem de clientes exibida na interface.<br> - Caso não haja clientes, uma mensagem "Nenhum cliente encontrado" é exibida.<br> - Exibição de detalhes do cliente ao clicar em um item da lista.
Destino | As informações são exibidas na tela de clientes, com a possibilidade de interação através de toques nos itens da lista.
Ação | <pre> Inicialização e Renderização:<br> - Ao acessar a tela, o sistema executa a função `useEffect()` para carregar os clientes de teste.<br> - A função `setClientes()` é chamada para armazenar os dados dos clientes na variável de estado `clientes`.<br><br> Filtro de Período:<br> - O usuário seleciona uma opção de filtro utilizando o componente `Filtros`. <br> - O estado `filtroSelecionado` é atualizado com o filtro escolhido.<br><br> Renderização da Lista de Clientes:<br> - A lista de clientes é renderizada utilizando o componente `FlatList`. <br> - Para cada cliente, a função `renderCliente()` exibe o nome e o telefone.<br> - Caso o usuário toque em um cliente, o sistema exibe um alerta com detalhes sobre o cliente selecionado.<br><br> Validação da Lista:<br> - Caso não haja clientes, o sistema exibe a mensagem "Nenhum cliente encontrado".<br><br> Estilo e Tema:<br> - O tema da interface (escuro ou claro) é definido através do contexto `useTheme`, alterando a cor de fundo e o estilo dos elementos conforme o tema selecionado pelo usuário.</pre>
Pré-condição | - O sistema deve estar em execução.<br> - O usuário deve ter acesso à tela de clientes.<br> - O banco de dados ou lista de clientes deve estar disponível.
Pós-condição | - A lista de clientes é exibida na interface com as informações de nome e telefone.<br> - A mensagem "Nenhum cliente encontrado" é exibida caso não haja clientes.<br> - Detalhes do cliente são exibidos ao clicar em um item da lista.
Efeitos colaterais | - Nenhum.

```mermaid
sequenceDiagram
    participant User as Usuário
    participant ListaClientes as Componente ListaClientes
    participant Filtros as Componente Filtros
    participant AgendamentoService as Serviço de Agendamento
    participant DatePicker as DateTimePicker

    User->>ListaClientes: Acessa a página de lista de clientes
    activate ListaClientes
    ListaClientes->>Filtros: Exibe opções de filtro
    User->>Filtros: Seleciona filtro (ex: "personalizado")
    Filtros-->>ListaClientes: Retorna filtro selecionado
    ListaClientes->>DatePicker: Solicita intervalo de datas (se personalizado)
    User->>DatePicker: Seleciona Data Início e Data Fim
    DatePicker-->>ListaClientes: Retorna intervalo de datas

    ListaClientes->>AgendamentoService: Chama filtrarClientes(filtro, dataInicio, dataFim)
    activate AgendamentoService
    AgendamentoService-->>ListaClientes: Retorna lista de clientes filtrados
    deactivate AgendamentoService

    ListaClientes-->>User: Exibe lista de clientes
    deactivate ListaClientes

    alt Nenhum cliente encontrado
        ListaClientes-->>User: Exibe mensagem "Nenhum cliente encontrado."
    end
```
