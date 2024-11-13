RF05 | Atendimentos
-- | --
Função | Gerenciar os estabelecimentos cadastrados no sistema..
Descrição | O sistema permite a criação, atualização, remoção e obtenção de estabelecimentos que podem ser gerenciados pelos usuários.
Entradas | Nome do Estabelecimento, Telefone, Endereço, logo.
Origem | Criação/Atualização/Remoção: O usuário seleciona a opção correspondente no menu de administração e Obtenção da listagem de estabelecimentos que pode ser solicitada pelo usuário..
Saída | Criação/Atualização/Remoção: Mensagem de sucesso ou erro exibida ao usuário via console e Obtenção da Lista de estabelecimentos retornada pela função.
Destino | As mensagens são exibidas ao usuário via console ou retornadas nas respostas das funções.
Ação | Interface:1.O usuário acessa a interface de gerenciamento de estabelecimentos e seleciona "Novo Estabelecimento".2. Um formulário é aberto para preenchimento das informações do novo estabelecimento.3. Caso falte algum campo ou o telefone não esteja no formato correto, uma mensagem de erro é retornada.4. O sistema valida os dados.
Pré-condição | O sistema deve estar em execução, o usuário deve estar logado, o estabelecimentoId deve existir no banco de dados para atualização/remover.
Pós-condição | - Criação: Novo registro adicionado, o Registro deve ser atualizado e em remoção o registro deve ser removido.
Efeitos colaterais | - Nenhum.

### Diagrama de sequência

```mermaid
sequenceDiagram
    sequenceDiagram
    participant User
    participant Sistema
    participant Estabelecimento
    participant EstabelecimentoRepository

    User->>Sistema: Solicita criar Estabelecimento(nome, telefone)
    Sistema->>Estabelecimento: validarEstabelecimento()
    Estabelecimento-->>Sistema: Dados Validados
    Sistema->>Estabelecimento: CriarEstabelecimento()
    Estabelecimento->>EstabelecimentoRepository: Inserir estabelecimento no banco
    EstabelecimentoRepository-->>Estabelecimento: Retorna estabelecimentoId
    Estabelecimento-->>Sistema: Retorna estabelecimentoId
    Sistema-->>User: Confirmação de criação com estabelecimentoId

    User->>Sistema: Solicita atualizar Estabelecimento(estabelecimentoId, nome, telefone)
    Sistema->>Estabelecimento: validarEstabelecimento()
    Estabelecimento-->>Sistema: Dados Validados
    Sistema->>Estabelecimento: AtualizarEstabelecimento()
    Estabelecimento->>EstabelecimentoRepository: Atualizar estabelecimento no banco
    EstabelecimentoRepository-->>Estabelecimento: Estabelecimento atualizado
    Estabelecimento-->>Sistema: Confirmação de atualização
    Sistema-->>User: Confirmação de atualização

    User->>Sistema: Solicita remover Estabelecimento(estabelecimentoId)
    Sistema->>Estabelecimento: Verificar dependências
    Estabelecimento->>EstabelecimentoRepository: Verificar se existem dependências
    EstabelecimentoRepository-->>Estabelecimento: Retorna status de dependências
    alt Sem dependências
        Sistema->>Estabelecimento: RemoverEstabelecimento()
        Estabelecimento->>EstabelecimentoRepository: Remover estabelecimento do banco
        EstabelecimentoRepository-->>Estabelecimento: Estabelecimento removido
        Estabelecimento-->>Sistema: Confirmação de remoção
        Sistema-->>User: Confirmação de remoção
    else Com dependências
        Sistema-->>User: Erro - Estabelecimento possui dependências
    end

    User->>Sistema: Solicita listar Estabelecimentos
    Sistema->>Estabelecimento: ObterEstabelecimentoAsync()
    Estabelecimento->>EstabelecimentoRepository: Buscar estabelecimentos no banco
    EstabelecimentoRepository-->>Estabelecimento: Retorna lista de estabelecimentos
    Estabelecimento-->>Sistema: Retorna lista de estabelecimentos
    Sistema-->>User: Exibe lista de estabelecimentos
```