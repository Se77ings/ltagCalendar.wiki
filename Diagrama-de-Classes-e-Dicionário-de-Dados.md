```mermaid
classDiagram
    class Agendamento {
        +id: int
        +nome: string
        +telefone: string
        +data: Date
        +hora: Time
        +servicos: List<Servico>
        +colaboradores: List<Colaborador>
    }

    class Servico {
        +id: int
        +nome: string
        +descricao: string
    }

    class Colaborador {
        +id: int
        +nome: string
        +servicos: List<Servico>
    }

    class AgendamentoService {
        +adicionarAgendamento(agendamento)
        +realizarAtendimento(agendamento)
        +verificarDuplicados(data, hora)
        +atualizarAgendamento(agendamento)
        +obterAgendamentos(): List<Agendamento>
        +obterServicosColaboradoresPorAgendamento(id): List<Servico>
        +obterAgendamentosPaginado(limit, offset): List<Agendamento>
        +removerAgendamento(id)
    }

    class ColaboradorService {
        +adicionarColaborador(colaborador)
        +atualizarColaborador(colaborador)
        +removerColaborador(id)
        +obterColaboradoresPorServico(servicoId): List<Colaborador>
        +obterTodosColaboradores(): List<Colaborador>
        +obterTodosColaboradoresComServicos(): List<Colaborador>
    }

    class ServicoService {
        +adicionarServico(servico)
        +atualizarServico(servico)
        +desabilitarServico(id)
        +vincularServicoColaborador(servicoId, colaboradorId, afinidade)
        +obterServicosPorColaborador(colaboradorId): List<Servico>
        +obterTodosServicos(): List<Servico>
        +obterTodosServicosAtivos(): List<Servico>
        +existeAtendimentoComServico(servicoId): bool
        +existeServicoComColaborador(servicoId): bool
    }

    class AgendamentoRepository {
        +criarAgendamento(agendamento)
        +atualizarAgendamento(agendamento)
        +desvincularAgendamentoServicos(agendamentoId)
        +desvincularAtendimentoColaboradores(agendamentoId)
        +obterAgendamentos(): List<Agendamento>
        +obterAgendamentosPaginado(pagina, limite): List<Agendamento>
        +realizarAtendimento(request)
        +removerAgendamento(id)
        +verificarDuplicados(data, hora, id): bool
        +vincularAgendamentoServicos(agendamentoId, servicoId)
        +vincularAtendimentoColaboradores(agendamentoId, colaboradorId)
        +obterServicosColaboradoresPorAgendamento(agendamentoId): List<Servico>
    }

    class ColaboradorRepository {
        +criarColaborador(colaborador)
        +atualizarColaborador(colaborador)
        +obterColaboradoresPorServico(servicoId): List<Colaborador>
        +obterColaboradores(): List<Colaborador>
        +removerColaborador(id)
    }

    class ServicoRepository {
        +criarServico(servico)
        +atualizarServico(servico)
        +desabilitarServico(id)
        +obterServicosFavoritosAtivos(): List<Servico>
        +obterServicosPorColaborador(colaboradorId): List<Servico>
        +obterServicosPorFavorito(): List<Servico>
        +vincularServicoColaborador(request)
        +desvincularServicoColaborador(request)
        +desvincularTodosServicosColaborador(request)
        +existeAtendimentoComServico(servicoId): bool
        +existeServicoComColaborador(servicoId): bool
    }

    class RamoService {
        +id: int
        +nome: string
        +servicos: List<Servico>
        +cadastrarServicosPorRamo(ramoId)
    }

    class MensagemRepository {
        +CriarMensagem(mensagem: String): Promise
        +EditarMensagem(mensagem: String): Promise
        +ObterMensagem(): Promise~String|null~
        +ExcluirMensagem(): Promise
        +GarantirMensagemPadrao(): Promise
    }

    class MensagemService {
        +adicionarMensagem(mensagem: String): Promise~Response~
        +AtualizarMensagemAsync(mensagem: String): Promise~Response~
        +ObterMensagemAsync(): Promise~Response~
        +ObterMensagemFormatadaAsync(atendimento: Atendimento): Promise~Response~
        +ExcluirMensagemAsync(): Promise~Response~
        +GarantirMensagemPadraoAsync(): Promise~Response~
    }

    class EstabelecimentoRepository {
        +CriarEstabelecimento(estabelecimento: Estabelecimento): Promise
        +ObterEstabelecimento(): Promise~Estabelecimento~
        +AtualizarEstabelecimento(estabelecimento: Estabelecimento): Promise
    }

    class EstabelecimentoService {
        +adicionarEstabelecimentoAsync(estabelecimento: Estabelecimento): Promise~Response~
        +ObterEstabelecimentoAsync(): Promise~Response~
        +AtualizarEstabelecimentoAsync(estabelecimento: Estabelecimento): Promise~Response~
        -validarEstabelecimento(estabelecimento: Estabelecimento): void
    }

    class Estabelecimento {
        +id: Integer
        +nome: String
        +telefone: String
        +endereco: String
        +logo: String
    }

    class CadastroInicial {
        +useState(formData)
        +useState(erro)
        +useState(image)
        +handleChange(name, value)
        +handleSendData()
        +pickImage()
        +render()
    }

    class Atendimento {
        +id: Integer
        +nome: String
        +servico: String
        +data: String
        +hora: String
    }

    class GerenciarMensagem {
        +texto: string
        +variaveis: List
        +exibirSugestoes: bool
        +modalVisible: bool
        +handleInputChange(input: string): void
        +inserirVariavel(variavel: string): void
        +atualizarMensagemBanco(): void
        +limparMensagem(): void
        +formatarMensagem(): void
        +useEffect(): void
    }

    class ListaClientes {
        -useState~Array~clientes
        -useState~String~filtroSelecionado
        -theme: String
        -textColor: String
        -renderCliente(item): JSX.Element
        -opcoes: Array
        -useEffect(): void
        +render(): JSX.Element
    }

    class Filtros {
        +filtroSelecionado: String
        +setFiltroSelecionado: Function
        +lista: Array
    }

    class TrocaTema{
        +theme: o tema atual ('light' ou 'dark').
        +toggleTheme: a função que permite alternar o tema.
    }




    Agendamento "1" -- "*" Servico : contém >
    Agendamento "1" -- "*" Colaborador : vincula >
    Colaborador "*" -- "*" Servico : vincula >
    AgendamentoService "1" -- "*" Agendamento : gerencia >
    ColaboradorService "1" -- "*" Colaborador : gerencia >
    ServicoService "1" -- "*" Servico : gerencia >
    AgendamentoService "1" --> AgendamentoRepository : usa >
    ColaboradorService "1" --> ColaboradorRepository : usa >
    ServicoService "1" --> ServicoRepository : usa >
    ServicoRepository "1" --> RamoService : utiliza >
    EstabelecimentoService "1" --> EstabelecimentoRepository : utiliza >
    MensagemService "1" --> MensagemRepository : utiliza >
    Agendamento "1" --> Atendimento : gera >
    Estabelecimento "1" --> CadastroInicial : inicializa >
    GerenciarMensagem "1" --> MensagemRepository : utiliza >
    ListaClientes "1" --> Filtros : aplica >
```

# Dicionário de Dados

## 1. Agendamento ( Representa um agendamento feito pelo usuário )
- **id**: `int` - Identificador único do agendamento.
- **nome**: `string` - Nome do cliente que agendou.
- **telefone**: `string` - Telefone de contato do cliente.
- **data**: `string` - Data do agendamento (formato sugerido: YYYY-MM-DD).
- **hora**: `string` - Hora do agendamento (formato sugerido: HH:MM).
- **servicos**: `Servico[]` - Lista de serviços associados ao agendamento.
- **colaboradores**: `Colaborador[]` - Lista de colaboradores associados ao agendamento.

## 2. Servico ( Representa os serviços que podem ser agendados )
- **id**: `int` - Identificador único do serviço.
- **nome**: `string` - Nome do serviço.
- **descricao**: `string` - Descrição detalhada do serviço.

## 3. Colaborador ( Representa um colaborador que pode atender os agendamentos )
- **id**: `int` - Identificador único do colaborador.
- **nome**: `string` - Nome do colaborador.
- **servicos**: `Servico[]` - Lista de serviços que o colaborador pode realizar.

## 4. AgendamentoService ( Responsável por gerenciar agendamentos, permite obter serviços e colaboradores relacionados a um agendamento específico )
- **adicionarAgendamento(agendamento)**: Método para adicionar um novo agendamento.
- **RealizarAtendimentoAsync(agendamento)**: Método para realizar atendimento de um agendamento de forma assíncrona.
- **VerificarDuplicadosAsync(data, hora)**: Método para verificar se já existe um agendamento na mesma data e hora.
- **AtualizarAgendamentoAsync(agendamento)**: Método para atualizar um agendamento existente.
- **obterAgendamentos()**: Método para obter todos os agendamentos.
- **obterServicosColaboradoresPorAgendamentoAsync(id)**: Método para obter serviços e colaboradores de um agendamento específico.
- **ObterAgendamentosPaginadoAsync(limit, offset)**: Método para obter agendamentos de forma paginada.
- **RemoverAgendamentoAsync(id)**: Método para remover um agendamento.

## 5. ColaboradorService ( Gerencia colaboradores, permitindo adicionar, atualizar, remover e consultar colaboradores )
- **adicionarColaborador(colaborador)**: Método para adicionar um novo colaborador.
- **AtualizarColaboradorAsync(colaborador)**: Método para atualizar um colaborador existente.
- **RemoverColaboradorAsync(id)**: Método para remover um colaborador.
- **ObterColaboradoresPorServicoAsync(servicoId)**: Método para obter colaboradores que podem realizar um serviço específico.
- **ObterTodosColaboradoresAsync()**: Método para obter todos os colaboradores.
- **ObterTodosColaboradoresComServicosAsync()**: Método para obter todos os colaboradores junto com os serviços que realizam.

## 6. ServicoService ( Gerencia serviços, permitindo adicionar, atualizar, desabilitar, consultar serviços e vincular serviços a colaboradores )
- **adicionarServico(servico)**: Método para adicionar um novo serviço.
- **AtualizarServicoAsync(servico)**: Método para atualizar um serviço existente.
- **DesabilitarServicoAsync(id)**: Método para desabilitar um serviço.
- **VincularServicoColaboradorAsync(servicoId, colaboradorId, afinidade)**: Método para vincular um serviço a um colaborador.
- **ObterServicosPorColaboradorAsync(colaboradorId)**: Método para obter serviços de um colaborador específico.
- **ObterTodosServicosAsync()**: Método para obter todos os serviços.
- **ObterTodosServicosAtivosAsync()**: Método para obter todos os serviços ativos.
- **ExisteAtendimentoComServicoAsync(servicoId)**: Método para verificar se existe atendimento relacionado a um serviço.
- **ExisteServicoComColaboradorAsync(servicoId)**: Método para verificar se um serviço está vinculado a um colaborador.

## 7. AgendamentoRepository ( Gerencia a persistência de dados relacionados a agendamentos, permitindo vincular ou desvincular serviços e colaboradores a agendamento )
- **CriarAgendamento(agendamento)**: Método para criar um novo agendamento.
- **AtualizarAgendamento(agendamento)**: Método para atualizar um agendamento existente.
- **DesvincularAgendamentoServicos(agendamentoId)**: Método para desvincular serviços de um agendamento.
- **DesvincularAtendimentoColaboradores(agendamentoId)**: Método para desvincular colaboradores de um agendamento.
- **ObterAgendamentos()**: Método para obter todos os agendamentos.
- **ObterAgendamentosPaginado(pagina, limite)**: Método para obter agendamentos de forma paginada.
- **RealizarAtendimento(request)**: Método para registrar o atendimento de um agendamento.
- **RemoverAgendamento(id)**: Método para remover um agendamento.
- **VerificarDuplicados(data, hora, id)**: Método para verificar agendamentos duplicados.
- **VincularAgendamentoServicos(agendamentoId, servicoId)**: Método para vincular serviços a um agendamento.
- **VincularAtendimentoColaboradores(agendamentoId, colaboradorId)**: Método para vincular colaboradores a um agendamento.
- **obterServicosColaboradoresPorAgendamento(agendamentoId)**: Método para obter serviços e colaboradores de um agendamento.

## 8. ColaboradorRepository ( Gerencia a persistência de dados dos colaboradores, tendo a funcionalidade de obter colaboradores que realizam um serviço específico )
- **CriarColaborador(colaborador)**: Método para criar um novo colaborador.
- **AtualizarColaborador(colaborador)**: Método para atualizar um colaborador existente.
- **ObterColaboradoresPorServico(servicoId)**: Método para obter colaboradores que realizam um serviço específico.
- **ObterColaboradores()**: Método para obter todos os colaboradores.
- **RemoverColaborador(id)**: Método para remover um colaborador.

## 9. ServicoRepository ( Gerencia a persistência de dados dos serviços, vincula e desvincula serviços a colaboradores )
- **CriarServico(servico)**: Método para criar um novo serviço.
- **AtualizarServico(servico)**: Método para atualizar um serviço existente.
- **DesabilitarServico(id)**: Método para desabilitar um serviço.
- **ObterServicosFavoritosAtivos()**: Método para obter serviços favoritos ativos.
- **ObterServicosPorColaborador(colaboradorId)**: Método para obter serviços associados a um colaborador específico.
- **ObterServicosPorFavorito()**: Método para obter serviços favoritos.
- **VincularServicoColaborador(request)**: Método para vincular um serviço a um colaborador.
- **DesvincularServicoColaborador(request)**: Método para desvincular um serviço de um colaborador.
- **DesvincularTodosServicosColaborador(request)**: Método para desvincular todos os serviços de um colaborador.
- **ExisteAtendimentoComServico(servicoId)**: Método para verificar se existe atendimento relacionado a um serviço.
- **ExisteServicoComColaborador(servicoId)**: Método para verificar se um serviço está vinculado a um colaborador.

## 10. RamoService ( Gerencia ramos de serviços, permitindo cadastrar novos serviços com opções pré-selecionadas para um ramo específico )
- **cadastrarServicosPorRamo(ramoId)**: Método para cadastrar um novo serviço com opções pré selecionadas.
- **id**: `int` - Identificador único do ramo.
- **nome**: `string` - Nome do ramo.
- **serviço**: `[]` - Todos os serviços que podem ser cadastrados em relação ao ramo selecionado.

## 11. Estabelecimento ( Representa um estabelecimento, contendo informações do mesmo )
- **id**: `int` -  Identificador único do estabelecimento.
- **nome**: `string` - Método para atualizar um serviço existente.
- **telefone**:  `string` - Telefone de contato do estabelecimento.
- **endereco**:  `string` - Endereço do estabelecimento.
- **logo**:  `img` - Caminho para a logo do estabelecimento.

## 12. Atendimento ( Representa um Atendimento, contendo informações do mesmo )
- **id**: `int` -  Identificador único do Atendimento.
- **nome**: `string` - Nome do atendimento em específico.
- **servico**:  `string` - Serviço que será prestado no atendimento.
- **data**:  `date` - Data que será realizado o atendimento.
- **hora**:  `dateTime` - A hora que será realizado a atendimento.

## 13. MensagemRepository ( Gerencia a persistência de mensagens, permitindo criar, editar, excluir e obter a mensagem atual. Ele também garante que uma mensagem padrão esteja configurada )
- **CriarMensagem: (mensagem: string)**: Método para criar uma nova mensagem.
- **EditarMensagem: (mensagem: string)**: Método para editar uma mensagem existente.
- **ObterMensagem: ()**: Método para retorna a mensagem atual.
- **ExcluirMensagem: ()**: Método para excluir a mensagem.
- **GarantirMensagemPadrao: ()**: Método para garantir que uma mensagem padrão esteja configurada.

## 13. MensagemService ( Gerencia o fluxo de mensagens, permitindo adicionar, atualizar, excluir e obter mensagens )
- **adicionarMensagem(mensagem: String)**: Método para adicionar uma nova mensagem.
- **AtualizarMensagemAsync(mensagem: String)**: Método para atualizar uma mensagem existente.
- **ObterMensagemAsync()**: Método para Obter uma mensagem.
- **ObterMensagemFormatadaAsync(atendimento: Atendimento)**: Método para obter uma mensagem formatada.
- **ExcluirMensagemAsync()**: Método para excluir uma mensagem.
- **GarantirMensagemPadraoAsync()**: Método para iniciar com uma mensagem padrão.

## 14. EstabelecimentoRepository ( Gerencia a persistência de dados de um estabelecimento, permitindo criar, obter e atualizar as informações do estabelecimento )
- **CriarEstabelecimento(estabelecimento: Estabelecimento)**: Método para criar um estabelecimento.
- **ObterEstabelecimento()**: Método para obter os dados do estabelecimento.
- **AtualizarEstabelecimento(estabelecimento: Estabelecimento)**: Método para atualizar os dados do estabelecimento.

## 15. EstabelecimentoService ( gerencia operações assíncronas relacionadas a estabelecimentos, permitindo adicionar, obter, atualizar e validar os dados de um estabelecimento )
- **adicionarEstabelecimentoAsync(estabelecimento: Estabelecimento)**: Método para adiconar um estabelecimento.
- **ObterEstabelecimentoAsync()**: Método para obter os dados do estabelecimento de forma assíncrona.
- **AtualizarEstabelecimentoAsync(estabelecimento: Estabelecimento)**: Método para atualizar os dados do estabelecimento de forma assíncrona.
- **validarEstabelecimento(estabelecimento: Estabelecimento)**: Método para validar os dados do estabelecimento.

## 16. GerenciarMensagem ( Responsável por manipular e atualizar o texto de uma mensagem, permitindo alterar o conteúdo com base na entrada do usuário )
- **handleInputChange(input: string)**: Método para atualizar o texto da mensagem com base na entrada do usuário. 
- **inserirVariavel(variavel: string)**: Método para inserir uma variável no texto da mensagem no ponto atual do cursor.
- **atualizarMensagemBanco()**: Método para atualizar a mensagem no banco de dados com o texto atual.
- **limparMensagem()**: Método para limpar o conteúdo do texto da mensagem.
- **formatarMensagem():**: Método para aplicar formatação específica ao texto da mensagem, como substituição de variáveis por valores reais.


## Relacionamentos ( Descreve as interações e associações entre as entidades no sistema, como agendamentos, serviços e colaboradores )
- **Agendamento contém Servicos**: Um agendamento pode ter vários serviços.
- **Agendamento vincula Colaboradores**: Um agendamento pode estar associado a vários colaboradores.
- **Colaborador vincula Servicos**: Um colaborador pode estar vinculado a vários serviços.
- **AgendamentoService gerencia Agendamentos**: O serviço de agendamento gerencia os agendamentos.
- **ColaboradorService gerencia Colaboradores**: O serviço de colaboradores gerencia os colaboradores.
- **ServicoService gerencia Servicos**: O serviço de serviços gerencia os serviços.
- **Serviços e Repositórios**: Cada serviço utiliza seu respectivo repositório para persistência de dados.
