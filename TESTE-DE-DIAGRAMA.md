```mermaid
sequenceDiagram
Participant User
Participant CadastroInicial (React Component)
Participant EstabelecimentoService (Service)
Participant ServicoService (Service)
Participant DeviceEventEmitter
Participant Toast

User->CadastroInicial: Interage com formulário (preenche dados)
CadastroInicial->CadastroInicial: HandleChange (atualiza formData)
CadastroInicial->CadastroInicial: Valida os dados (nome, telefone)
CadastroInicial->CadastroInicial: Exibe erros de validação, se houver

User->CadastroInicial: Seleciona logo (Imagem)
CadastroInicial->CadastroInicial: Chama ImagePicker (pickImage)
CadastroInicial->CadastroInicial: Exibe imagem selecionada ou mensagem para selecionar logo

User->CadastroInicial: Seleciona ramo(s) e serviço(s)
CadastroInicial->CadastroInicial: Chama handleChange (atualiza ramos e serviços)

User->CadastroInicial: Clica em "Cadastrar"
CadastroInicial->CadastroInicial: Valida dados (verifica campos obrigatórios)
CadastroInicial->CadastroInicial: Envia dados para o serviço "adicionarEstabelecimentoAsync"
CadastroInicial->ServicoService: Chama "adicionarServico" para cada serviço
ServicoService->ServicoService: Envia dados do serviço

EstabelecimentoService->CadastroInicial: Chama "adicionarEstabelecimentoAsync"
EstabelecimentoService->DeviceEventEmitter: Emite evento "atualizarEstabelecimento"
DeviceEventEmitter->CadastroInicial: Atualiza estado

CadastroInicial->Toast: Exibe mensagem de sucesso ou erro
Toast->CadastroInicial: Mostra a mensagem na tela

CadastroInicial->User: Navega ou atualiza estado


```