RF04| Compartilhar Mensagem
-- | --
Função | Permitir o compartilhamento de mensagens formatadas com informações personalizadas.
Descrição | O sistema permite criar, atualizar, excluir, obter e compartilhar mensagens personalizadas. Essas mensagens podem conter variáveis que são substituídas por dados específicos relacionados a atendimentos ou serviços.
Entradas | Os dados para gerenciar e compartilhar uma mensagem incluem:- Mensagem (texto com variáveis)- Dados do atendimento (Nome, Serviço, Data, Hora)- ID da Mensagem (para atualização, exclusão e compartilhamento)
Origem | - Criação/Atualização/Exclusão: O administrador seleciona a opção correspondente na interface de mensagens.- Compartilhamento: O compartilhamento é realizado a partir do menu de ações do atendimento ou da tela de mensagens.- Obtenção: As mensagens são listadas no menu de mensagens para edição e seleção.
Saída | - Criação/Atualização/Exclusão: Mensagem de sucesso ou erro exibida ao usuário via pop-up.- Obtenção: Mensagem formatada exibida na tela ou retornada para compartilhamento.- Compartilhamento: Mensagem personalizada enviada via integração externa (e-mail, SMS ou outro meio configurado).
Destino | As mensagens são exibidas na interface do usuário ou enviadas para o destinatário especificado pelo sistema de integração.
Ação | <pre> Criação de Mensagem:<br> - O usuário seleciona "Nova Mensagem" na interface de gerenciamento. <br> - Um formulário é exibido para que o usuário insira o texto da mensagem com suporte a variáveis como `{Nome}`, `{Serviço}`, `{Data}`, e `{Hora}`.<br><br> Validação:<br> - A função `validarMensagem()` verifica se a mensagem é válida e contém conteúdo.<br> - Se a mensagem estiver vazia ou for inválida, um erro é retornado ao usuário.<br><br> Armazenamento:<br> - Após a validação, a função `CriarMensagem()` salva a mensagem no banco de dados.<br> - O sistema exibe uma confirmação de sucesso ao usuário.<br><br> Atualização:<br> - O usuário edita uma mensagem existente identificada pelo `id`.<br> - Após a validação, a função `EditarMensagem()` atualiza o registro no banco de dados.<br><br> Exclusão:<br> - A função `ExcluirMensagem()` remove uma mensagem identificada pelo `id`.<br> - O sistema verifica dependências para evitar a exclusão de mensagens em uso.<br><br> Compartilhamento:<br> - A mensagem personalizada é obtida usando `ObterMensagemFormatadaAsync()`, que substitui variáveis pelos dados do atendimento.<br> - A função de integração envia a mensagem pelo canal configurado, como e-mail ou SMS.<br><br> Formatação:<br> - A função `substituirVariaveis()` personaliza a mensagem com dados do atendimento.<br> - Se múltiplos serviços estiverem associados, `formatarServicos()` concatena os nomes corretamente.<br><br> Feedback ao Usuário:<br> - Após o compartilhamento, o sistema exibe uma mensagem indicando o sucesso ou erro na operação.<br></pre>
Pré-condição | - O sistema deve estar em execução.- O usuário deve estar logado para acessar a funcionalidade.- A mensagem deve existir para ser compartilhada ou atualizada.
Pós-condição | - Criação: Nova mensagem adicionada ao banco de dados.- Atualização: Mensagem existente modificada.- Exclusão: Mensagem removida do banco de dados.- Compartilhamento: Mensagem enviada com sucesso pelo canal configurado.
Efeitos colaterais | - Mensagens podem ser duplicadas caso compartilhadas repetidamente sem revisão.

```mermaid
sequenceDiagram
    participant Usuário
    participant ServiçoMensagem
    participant MensagemRepository
    participant AgendamentoService

    Usuário ->> ServiçoMensagem: Solicita criação de mensagem
    ServiçoMensagem ->> ServiçoMensagem: validarMensagem(mensagem)
    ServiçoMensagem ->> MensagemRepository: CriarMensagem(mensagem)
    MensagemRepository -->> ServiçoMensagem: Confirmação de criação
    ServiçoMensagem -->> Usuário: Retorna status de sucesso

    Usuário ->> ServiçoMensagem: Solicita atualização de mensagem
    ServiçoMensagem ->> ServiçoMensagem: validarMensagem(mensagem)
    ServiçoMensagem ->> MensagemRepository: EditarMensagem(mensagem)
    MensagemRepository -->> ServiçoMensagem: Confirmação de atualização
    ServiçoMensagem -->> Usuário: Retorna status de sucesso

    Usuário ->> ServiçoMensagem: Solicita mensagem formatada
    ServiçoMensagem ->> MensagemRepository: ObterMensagem()
    MensagemRepository -->> ServiçoMensagem: Retorna mensagem
    ServiçoMensagem ->> AgendamentoService: obterServicosPorAgendamentoAsync(atendimento.id)
    AgendamentoService -->> ServiçoMensagem: Retorna serviços
    ServiçoMensagem ->> ServiçoMensagem: formatarServicos(serviços)
    ServiçoMensagem ->> ServiçoMensagem: substituirVariaveis(mensagem, atendimento)
    ServiçoMensagem -->> Usuário: Retorna mensagem formatada

    Usuário ->> ServiçoMensagem: Solicita exclusão de mensagem
    ServiçoMensagem ->> MensagemRepository: ExcluirMensagem()
    MensagemRepository -->> ServiçoMensagem: Confirmação de exclusão
    ServiçoMensagem -->> Usuário: Retorna status de sucesso

    Usuário ->> ServiçoMensagem: Solicita garantir mensagem padrão
    ServiçoMensagem ->> MensagemRepository: GarantirMensagemPadrao()
    MensagemRepository -->> ServiçoMensagem: Confirmação de operação
    ServiçoMensagem -->> Usuário: Retorna status de sucesso
```
