RF04 | Colaboradores
-- | --
Função | Gerenciar os colaboradores envolvidos nos atendimentos, incluindo criação, atualização, remoção e obtenção de informações sobre os colaboradores.
Descrição | O sistema permite a administração dos colaboradores que realizam os serviços agendados, incluindo a associação de colaboradores a serviços específicos com níveis de afinidade. Isso assegura que os colaboradores sejam designados adequadamente para os serviços com os quais estão mais qualificados ou preferidos.
Entradas | Os dados para gerenciar um colaborador incluem:- Nome do Colaborador- ID do Colaborador (para atualização e remoção)- ID do Serviço e Afinidade (para vinculação a serviços)
Origem | - O usuário seleciona a opção correspondente no menu de administração.- Vinculação: Durante a criação ou atualização de um colaborador, o usuário pode associar serviços.- Obtenção: A listagem de colaboradores pode ser solicitada pelo usuário.
Saída | - Criação/Atualização/Remoção: Uma mensagem de sucesso ou erro exibida ao usuário via pop-up.- Obtenção: Lista de colaboradores exibida na interface do usuário ou em componentes de seleção para agendamentos.- Vinculação: Confirmação da associação entre colaborador e serviço via pop-up.
Destino | As mensagens e listagens são exibidas ao usuário via pop-up ou em componentes de listagem na interface de usuário .A listagem de colaboradores para usuários é exibida em componentes de seleção durante a criação de agendamentos.
Ação |<pre> Criação de Colaborador<br> 1. O administrador acessa a interface de gerenciamento de colaboradores e seleciona a opção "Novo Colaborador".<br> 2. Isso abre um formulário para o administrador preencher as informações do novo colaborador. <br><br> Preenchimento do Formulário<br> - O formulário inclui campos obrigatórios como "Nome" do colaborador.<br> - O administrador também pode optar por associar o colaborador a um ou mais serviços durante o processo de criação, selecionando os serviços de interesse. <br><br> Envio do Formulário<br> - Após preencher os campos, o administrador clica em "Enviar" para submeter as informações.<br> - 2. Neste ponto, a aplicação executa a validação dos dados para garantir que os campos obrigatórios foram preenchidos.<br><br> Validação dos Dados<br> - A função `validarColaborador()` verifica se o campo obrigatório `nome` está preenchido.<br> - Caso algum campo obrigatório esteja faltando, o sistema retorna uma mensagem de erro informando o administrador.<br> - Somente se os dados estiverem completos, o sistema prossegue para a criação do colaborador.<br><br> Armazenamento no Banco de Dados<br> - Após a validação, o sistema chama a função `CriarColaborador()` para armazenar as informações do colaborador na tabela `Colaborador` no banco de dados.<br> - Caso o colaborador tenha serviços associados, a função `VincularServicoColaborador()` é chamada para registrar cada vínculo entre o colaborador e os serviços escolhidos.<br><br> Confirmação ao Administrador<br>- Com a criação bem-sucedida do colaborador, o sistema exibe uma mensagem de confirmação informando que o colaborador foi criado com sucesso e está associado aos serviços indicados, se aplicável.<br><br> Validação e Salvamento<br> - A função `validarColaborador()` é executada para garantir que os campos obrigatórios estão preenchidos.<br> - Se os dados são válidos, o sistema chama a função `AtualizarColaborador()` para salvar as mudanças no banco de dados.<br> - Em seguida, o sistema remove todos os vínculos atuais com os serviços através da função `DesvincularTodosServicosColaborador()` e cria novos vínculos com os serviços selecionados usando `VincularServicoColaborador()`.<br><br> Confirmação ao Administrador<br> - Após a atualização, o sistema exibe uma mensagem de sucesso indicando que as informações do colaborador foram atualizadas.<br><br> Iniciar Remoção de Colaborador<br> - O administrador seleciona um colaborador e escolhe a opção "Remover".<br> - O sistema verifica se o colaborador não possui dependências críticas ou vínculos obrigatórios.<br> - Uma mensagem de confirmação é exibida ao administrador informando que o colaborador foi removido com sucesso.<br><br> Listagem de Colaboradores<br> - O sistema permite obter todos os colaboradores registrados através da função `ObterColaboradores()` e exibi-los na interface.<br> - Além disso, há a opção de listar apenas os colaboradores vinculados a um serviço específico usando `ObterColaboradoresPorServico()`.<br><br> Exibição na Interface<br> - A lista de colaboradores é apresentada ao administrador, e os dados podem ser utilizados em componentes de seleção ao agendar ou associar serviços.<br><br> Associação de Colaboradores e Serviços<br> - O sistema permite vincular colaboradores a serviços, facilitando o gerenciamento e a associação a diferentes atendimentos.<br> - Após a criação ou atualização, o sistema confirma a associação entre colaborador e serviço e exibe uma mensagem ao administrador confirmando o vínculo.<br></pre>
Pré-condição | - O sistema deve estar em execução.- O usuário deve estar autenticado e para gerenciar os colaboradores.- Para atualização/remover, o colaboradorId deve existir no banco de dados.- Para vinculação, os servicoId devem existir na tabela Servico.
Pós-condição | - Criação: Novo registro adicionado à tabela Colaborador.- Atualização: Registro existente na tabela Colaborador atualizado.- Remoção: Registro removido da tabela Colaborador.- Vinculação: Registro adicionado ou atualizado na tabela ServicosPorColaborador.
Efeitos colaterais | - Nenhum.


### Diagrama de sequência

```mermaid
sequenceDiagram
    participant Admin
    participant Sistema
    participant Colaborador
    participant ColaboradorRepository
    participant ServicosPorColaborador

    Admin->>Sistema: Solicita criar Colaborador(nome)
    Sistema->>Colaborador: validarColaborador()
    Colaborador-->>Sistema: Dados Validados
    Sistema->>Colaborador: CriarColaborador()
    Colaborador->>ColaboradorRepository: Inserir colaborador no banco
    ColaboradorRepository-->>Colaborador: Retorna colaboradorId
    Colaborador-->>Sistema: Retorna colaboradorId
    Sistema-->>Admin: Confirmação de criação com colaboradorId

    Admin->>Sistema: Solicita atualizar Colaborador(colaboradorId, nome, servicoId, afinidade)
    Sistema->>Colaborador: validarColaborador()
    Colaborador-->>Sistema: Dados Validados
    Sistema->>Colaborador: AtualizarColaborador(servicoId, afinidade)
    Colaborador->>ColaboradorRepository: Atualizar colaborador no banco
    ColaboradorRepository-->>Colaborador: Colaborador atualizado
    Colaborador-->>Sistema: Confirmação de atualização
    Sistema->>ServicosPorColaborador: Vincular ao serviço com afinidade
    ServicosPorColaborador->>ColaboradorRepository: Atualizar relação serviço-colaborador
    ServicosPorColaborador-->>Sistema: Relação atualizada
    Sistema-->>Admin: Confirmação de atualização

    Admin->>Sistema: Solicita remover Colaborador(colaboradorId)
    Sistema->>Colaborador: RemoverColaborador()
    Colaborador->>ColaboradorRepository: Remover colaborador do banco
    ColaboradorRepository-->>Colaborador: Colaborador removido
    Colaborador-->>Sistema: Confirmação de remoção
    Sistema-->>Admin: Confirmação de remoção

    Admin->>Sistema: Solicita listar Colaboradores
    Sistema->>Colaborador: ObterColaboradores()
    Colaborador->>ColaboradorRepository: Buscar colaboradores no banco
    ColaboradorRepository-->>Colaborador: Retorna lista de colaboradores
    Colaborador-->>Sistema: Retorna lista de colaboradores
    Sistema-->>Admin: Exibe lista de colaboradores
```