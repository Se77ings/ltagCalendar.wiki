RF08| Primeira Utilização |
|---------------|-----------------| 
Função | Garantir que o sistema execute um processo de configuração inicial ao ser utilizado pela primeira vez. |
Descrição | O sistema executa um processo de configuração ao ser iniciado pela primeira vez, incluindo a definição de preferências iniciais, a configuração de opções do usuário e a integração com sistemas necessários. |
Entradas | - Nome do Estabelecimento (obrigatório) <br> - Telefone (obrigatório) <br> - Endereço (opcional) <br> - Logo (opcional) <br> - Ramo de Atividade e Serviços (opcional). |
Origem | O processo é acionado automaticamente ao detectar a primeira utilização do sistema ou após a reinstalação, com isso o usuário preenche um formulário na interface de cadastro do estabelecimento e envia os dados através do botão "Cadastrar". |
Saída | - Mensagem de sucesso ou erro após o envio do formulário, além da atualização das informações do estabelecimento no sistema. |
Destino | O processo de configuração é concluído e o usuário pode começar a utilizar o sistema com suas preferências personalizadas. |
Ação | <pre>**Cadastro de Estabelecimento:**<br> - O usuário, ao acessar a interface de cadastro, preenche os campos obrigatórios e opcionalmente adiciona uma logo e seleciona os ramos de atividade e serviços oferecidos.<br><br>**Preenchimento do Formulário:** <br> - O formulário exige o preenchimento de "Nome" e "Telefone" (com validação de formato). <br> - O usuário pode fornecer "Endereço" e adicionar uma "Logo" clicando para enviar uma imagem. <br> - O sistema permite selecionar múltiplos ramos de atividade e serviços através de um dropdown. <br><br> **Envio do Formulário:** <br> - Ao clicar em "Cadastrar", os dados são validados. <br> - Se os dados estiverem corretos, eles são enviados para os serviços responsáveis pelo cadastro do estabelecimento e dos serviços vinculados. <br> - O sistema exibe uma mensagem de sucesso ou erro, conforme o retorno do servidor.</pre> |
Pré-condição | - O sistema deve estar instalado e não configurado.<br>- O usuário deve estar logado para iniciar o processo de configuração. |
Pós-condição | - O sistema deve estar configurado de acordo com as preferências do usuário.<br>- O processo de configuração é concluído e o usuário pode começar a usar o sistema com suas preferências. |
Efeitos colaterais | - Mudanças nas configurações podem afetar o comportamento do sistema e as preferências do usuário. |

```mermaid
sequenceDiagram
    participant User as Usuário
    participant App as App
    participant CadastroInicial as CadastroInicial Component
    participant Services as Services (adicionarEstabelecimentoAsync & adicionarServico)
    participant Toast as Toast Notification
    participant Alert as Alert Dialog

    User->>App: Abre a tela "Cadastro Inicial"
    App->>CadastroInicial: Renderiza o componente
    User->>CadastroInicial: Preenche o campo Nome
    CadastroInicial->>CadastroInicial: Atualiza estado (formData.nome)
    User->>CadastroInicial: Preenche o campo Telefone
    CadastroInicial->>CadastroInicial: Formata telefone e atualiza estado (formData.telefone)
    User->>CadastroInicial: Seleciona Ramo(s) e Serviço(s)
    CadastroInicial->>CadastroInicial: Atualiza estado (formData.ramos, formData.servicos)
    User->>CadastroInicial: Envia imagem do logotipo
    CadastroInicial->>ImagePicker: Abre seletor de imagem
    ImagePicker-->>CadastroInicial: Retorna imagem selecionada
    CadastroInicial->>CadastroInicial: Atualiza estado (image)

    User->>CadastroInicial: Clica no botão "Cadastrar"
    CadastroInicial->>CadastroInicial: Valida dados
    alt Dados válidos
        CadastroInicial->>Services: Chama adicionarEstabelecimentoAsync
        Services-->>CadastroInicial: Retorna sucesso ou erro
        CadastroInicial->>Services: Chama adicionarServico para cada serviço selecionado
        CadastroInicial->>Toast: Exibe notificação de sucesso
        CadastroInicial->>DeviceEventEmitter: Emite evento "atualizarEstabelecimento"
    else Dados inválidos
        CadastroInicial->>CadastroInicial: Define erros no estado
        CadastroInicial->>Alert: Exibe alerta de erro
    end
```