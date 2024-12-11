RF10| Compartilhar Mensagem
-- | --
Função | Permitir o compartilhamento de mensagens formatadas com informações personalizadas.
Descrição | O sistema deve permitir o compartilhamento de mensagens relacionadas a um agendamento, garantindo que a mensagem seja criada, editada, excluída ou obtida de forma correta e eficiente. As funcionalidades principais envolvem a criação, atualização, obtenção e exclusão de mensagens, além de garantir que uma mensagem padrão esteja configurada.
Entradas | Os dados para gerenciar e compartilhar uma mensagem incluem:- Mensagem (texto com variáveis)- Dados do atendimento (Nome, Serviço, Data, Hora)- ID da Mensagem (para atualização, exclusão e compartilhamento)
Origem | - Criação/Atualização/Exclusão: O administrador seleciona a opção correspondente na interface de mensagens.- Compartilhamento: O compartilhamento é realizado a partir do menu de ações do atendimento ou da tela de mensagens.- Obtenção: As mensagens são listadas no menu de mensagens para edição e seleção.
Saída | - Criação/Atualização/Exclusão: Mensagem de sucesso ou erro exibida ao usuário via pop-up.- Obtenção: Mensagem formatada exibida na tela ou retornada para compartilhamento.- Compartilhamento: Mensagem personalizada enviada via integração externa (e-mail, SMS ou outro meio configurado).
Destino | A funcionalidade visa fornecer ao usuário final o envio ou alteração de mensagens de forma personalizada.
Ação | <pre> Criar Mensagem: O sistema valida os dados da mensagem e, se válidos, cria a mensagem no banco de dados.<br> Editar Mensagem: O sistema valida os dados da mensagem e, se válidos, atualiza a mensagem existente no banco de dados. <br> Excluir Mensagem: O sistema remove a mensagem do banco de dados. <br> Obter Mensagem: O sistema recupera a mensagem configurada no banco de dados <br> Garantir Mensagem Padrão: Caso não exista uma mensagem padrão, o sistema garante que uma mensagem padrão seja configurada. <br> Formatar Mensagem: O sistema formata a mensagem de acordo com as variáveis do atendimento, como nome, serviço, data e hora. <br>
Pré-condição | - O sistema deve estar em execução.- O usuário deve estar logado para acessar a funcionalidade.- A mensagem deve existir para ser compartilhada ou atualizada.
Pós-condição | - Criação: Nova mensagem adicionada ao banco de dados.- Atualização: Mensagem existente modificada.- Exclusão: Mensagem removida do banco de dados.- Compartilhamento: Mensagem enviada com sucesso pelo canal configurado.
Efeitos colaterais | - Nenhum.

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
