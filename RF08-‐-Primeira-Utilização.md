RF05| Primeira Utilização
-- | --
Função | Garantir que o sistema execute um processo de configuração inicial ao ser utilizado pela primeira vez.
Descrição | O sistema executa um processo de configuração ao ser iniciado pela primeira vez, incluindo a definição de preferências iniciais, a configuração de opções do usuário e a integração com sistemas necessários.
Entradas | - Dados de configuração inicial (preferências de usuário, idioma, etc.)<br>- Dados do sistema (configuração de integrações e opções)
Origem | O processo é acionado automaticamente ao detectar a primeira utilização do sistema ou após a reinstalação, com isso o usuário preenche um formulário na interface de cadastro do estabelecimento e envia os dados através do botão "Cadastrar".
Saída | - Mensagem de sucesso ou erro após o envio do formulário, além da atualização das informações do estabelecimento no sistema.
Destino | O processo de configuração é concluído e o usuário pode começar a utilizar o sistema com suas preferências personalizadas.
Ação | <pre>**Cadastro de Estabelecimento:**<br> - O usuário, ao acessar a interface de cadastro, preenche os campos obrigatórios e opcionalmente adiciona uma logo e seleciona os ramos de atividade e serviços oferecidos.<br><br>**Preenchimento do Formulário:** <br> - O formulário exige o preenchimento de "Nome" e "Telefone" (com validação de formato). <br> - O usuário pode fornecer "Endereço" e adicionar uma "Logo" clicando para enviar uma imagem. <br> - O sistema permite selecionar múltiplos ramos de atividade e serviços através de um dropdown. <br><br> **Envio do Formulário:** <br> - Ao clicar em "Cadastrar", os dados são validados. <br> - Se os dados estiverem corretos, eles são enviados para os serviços responsáveis pelo cadastro do estabelecimento e dos serviços vinculados. <br> - O sistema exibe uma mensagem de sucesso ou erro, conforme o retorno do servidor.</pre>
Pré-condição | - O sistema deve estar instalado e não configurado.<br>- O usuário deve estar logado para iniciar o processo de configuração.
Pós-condição | - O sistema deve estar configurado de acordo com as preferências do usuário.<br>- O processo de configuração é concluído e o usuário pode começar a usar o sistema com suas preferências.
Efeitos colaterais | - Mudanças nas configurações podem afetar o comportamento do sistema e as preferências do usuário.
