RF03| Serviços
-- | --
Função | Gerenciar os serviços oferecidos no sistema.
Descrição | O sistema permite a criação, atualização, remoção e obtenção de serviços que podem ser agendados pelo usuário. Além disso, possibilita a vinculação de serviços a colaboradores específicos com níveis de afinidade.
Entradas | Os dados para gerenciar um serviço incluem:- Nome do Serviço- Descrição- Favorito (opcional)- ID do Serviço (para atualização e remoção)- ID do Colaborador e Afinidade (para vinculação)
Origem | - Criação/Atualização/Remoção: O usuário seleciona a opção correspondente no menu de administração.- Vinculação: Durante a criação ou atualização de um serviço, o usuário pode associar colaboradores.- Obtenção: A listagem de serviços pode ser solicitada através do usuários.
Saída | - Criação/Atualização/Remoção: Mensagem de sucesso ou erro exibida ao usuário via pop-up.- Obtenção: Lista de serviços exibida na interface do usuário.- Vinculação: Confirmação da associação entre serviço e colaborador via pop-up.
Destino | As mensagens e listagens são exibidas ao usuário em componentes de listagem na interface principal.
Ação |# Criação de Serviço - Detalhamento

## Ação: Criação de Serviço

### Iniciar Criação de Serviço
1. O usuário, ao acessar a interface de gerenciamento de serviços, seleciona a opção "Novo Serviço".
2. Isso abre um formulário de entrada para o usuário preencher as informações do novo serviço que deseja adicionar.

### Preenchimento do Formulário
1. O formulário de criação de serviço inclui os campos obrigatórios "Nome" e "Descrição".
2. O usuário pode também marcar o serviço como "Favorito", uma opção que facilita o acesso rápido ao serviço na interface.

### Envio do Formulário
1. Após preencher todos os campos obrigatórios e opcionais, o usuário clica em "Enviar" para submeter o formulário.
2. Neste ponto, a aplicação executa uma validação dos dados.

### Validação dos Dados
1. A função `validarServico()` verifica se todos os campos obrigatórios foram preenchidos.
2. Caso algum campo obrigatório esteja faltando, o sistema retorna uma mensagem de erro informando o problema ao usuário.
3. Somente se os dados estiverem completos, o sistema prossegue para a criação do serviço.

### Armazenamento no Banco de Dados
1. Após a validação, o sistema chama a função `CriarServico()` para armazenar as informações na tabela `Servico` no banco de dados.
2. Isso inclui o nome, descrição e estado de favorito do serviço.

### Confirmação ao Administrador
1. Com a criação bem-sucedida do novo serviço, o sistema exibe uma mensagem de confirmação ao usuário.
2. A mensagem indica que o serviço foi criado com sucesso, proporcionando um feedback positivo ao usuário.

## Ação: Atualização/Remoção de Serviço
O processo de atualização e remoção de serviços é semelhante, com as seguintes diferenças:

### Identificação do Serviço
1. O serviço a ser atualizado ou removido é identificado pelo seu `servicoId`, um identificador exclusivo que garante a manipulação do serviço correto.

### Atualização
1. No caso de atualização, os dados são validados novamente e a função `AtualizarServico()` é chamada para salvar as mudanças no banco de dados.

### Remoção
1. No caso de remoção, o sistema verifica se o serviço não está associado a atendimentos existentes (usando a função `ExisteAtendimentoComServicoAsync`), para garantir que não há dependências antes de desativá-lo com a função `DesabilitarServico()`.

Pré-condição | - O sistema deve estar em execução.- O usuário deve estar logado para gerenciar os serviços.- Para atualização/remover, o servicoId deve existir no banco de dados.
Pós-condição | - Criação: Novo registro adicionado à tabela Serviço.- Atualização: Registro existente na tabela Servico atualizado.- Remoção: Registro removido da tabela Servico.- Vinculação: Registro adicionado ou atualizado na tabela ServicosPorColaborador.
Efeitos colaterais | - Nenhum.



### Diagrama de sequência

```mermaid
sequenceDiagram
    participant Admin
    participant Sistema
    participant Servico
    participant ServicoRepository
    participant ServicosPorColaborador

    Admin->>Sistema: Solicita criar Serviço(nome, descricao, favorito)
    Sistema->>Servico: validarServico()
    Servico-->>Sistema: Dados Validados
    Sistema->>Servico: CriarServico()
    Servico->>ServicoRepository: Inserir serviço no banco
    ServicoRepository-->>Servico: Retorna serviçoId
    Servico-->>Sistema: Retorna serviçoId
    Sistema-->>Admin: Confirmação de criação com serviçoId

    Admin->>Sistema: Solicita atualizar Serviço(servicoId, nome, descricao, favorito)
    Sistema->>Servico: validarServico()
    Servico-->>Sistema: Dados Validados
    Sistema->>Servico: AtualizarServico()
    Servico->>ServicoRepository: Atualizar serviço no banco
    ServicoRepository-->>Servico: Serviço atualizado
    Servico-->>Sistema: Confirmação de atualização
    Sistema-->>Admin: Confirmação de atualização

    Admin->>Sistema: Solicita remover Serviço(servicoId)
    Sistema->>Servico: ExisteAtendimentoComServico(servicoId)
    Servico->>ServicoRepository: Verificar atendimentos vinculados
    ServicoRepository-->>Servico: Retorna status de atendimentos
    alt Sem atendimentos
        Sistema->>Servico: RemoverServico()
        Servico->>ServicoRepository: Remover serviço do banco
        ServicoRepository-->>Servico: Serviço removido
        Servico-->>Sistema: Confirmação de remoção
        Sistema-->>Admin: Confirmação de remoção
    else Com atendimentos
        Sistema-->>Admin: Erro - Serviço está vinculado a atendimentos
    end

    Admin->>Sistema: Solicita listar Serviços (favoritos ou todos)
    Sistema->>Servico: ObterServicosPorFavorito()
    Servico->>ServicoRepository: Buscar serviços favoritos
    ServicoRepository-->>Servico: Retorna lista de serviços
    Servico-->>Sistema: Retorna lista de serviços
    Sistema-->>Admin: Exibe lista de serviços
```