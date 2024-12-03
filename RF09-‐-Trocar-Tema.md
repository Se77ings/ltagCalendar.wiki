RF01 | Cadastro Inicial
-- | --
**Função** | Gerenciar o cadastro inicial de dados para um estabelecimento.
**Descrição** | O sistema permite que o usuário registre informações iniciais sobre um estabelecimento, incluindo nome, telefone, endereço, logo e ramo de atividade, para posterior criação de um estabelecimento no sistema.
**Entradas** | Os dados para o cadastro incluem:  
- Nome do Estabelecimento (obrigatório)  
- Telefone (obrigatório)  
- Endereço (opcional)  
- Logo (opcional)  
- Ramo de Atividade e Serviços (opcional)
**Origem** | O usuário preenche um formulário na interface de cadastro do estabelecimento e envia os dados através do botão "Cadastrar". 
**Saída** | Mensagem de sucesso ou erro após o envio do formulário, além da atualização das informações do estabelecimento no sistema.
**Destino** | A mensagem de sucesso ou erro é exibida ao usuário por meio de um toast ou alerta, e a página de cadastro é atualizada conforme necessário.
**Ação** | 
<pre> 
Cadastro de Estabelecimento:
- O usuário, ao acessar a interface de cadastro, preenche os campos obrigatórios e opcionalmente adiciona uma logo e seleciona os ramos de atividade e serviços oferecidos.
 
Preenchimento do Formulário:
- O formulário exige o preenchimento de "Nome" e "Telefone" (com validação de formato).
- O usuário pode fornecer "Endereço" e adicionar uma "Logo" clicando para enviar uma imagem.
- O sistema permite selecionar múltiplos ramos de atividade e serviços através de um dropdown.

Envio do Formulário:
- Ao clicar em "Cadastrar", os dados são validados.
- Se os dados estiverem corretos, eles são enviados para os serviços responsáveis pelo cadastro do estabelecimento e dos serviços vinculados.
- O sistema exibe uma mensagem de sucesso ou erro, conforme o retorno do servidor.
</pre>
