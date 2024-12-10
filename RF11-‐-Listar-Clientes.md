RF11| Listar Clientes
-- | --
Função | Exibir a lista de clientes com agendamentos, permitindo visualização e filtros.
Descrição | O sistema permite a listagem dos clientes que possuem agendamentos registrados. A lista pode ser filtrada de acordo com o período selecionado pelo usuário. Cada cliente exibido contém informações como nome e telefone, e ao clicar em um cliente, o sistema exibe detalhes sobre ele.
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
