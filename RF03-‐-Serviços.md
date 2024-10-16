RF03| Serviços
-- | --
Função | Gerenciar os serviços oferecidos no sistema.
Descrição | O sistema permite a criação, atualização, remoção e obtenção de serviços que podem ser agendados pelo usuário. Além disso, possibilita a vinculação de serviços a colaboradores específicos com níveis de afinidade.
Entradas | Os dados para gerenciar um serviço incluem:- Nome do Serviço- Descrição- Favorito (opcional)- ID do Serviço (para atualização e remoção)- ID do Colaborador e Afinidade (para vinculação)
Origem | - Criação/Atualização/Remoção: O usuário seleciona a opção correspondente no menu de administração.- Vinculação: Durante a criação ou atualização de um serviço, o usuário pode associar colaboradores.- Obtenção: A listagem de serviços pode ser solicitada através do usuários.
Saída | - Criação/Atualização/Remoção: Mensagem de sucesso ou erro exibida ao administrador via pop-up.- Obtenção: Lista de serviços exibida na interface do usuário.- Vinculação: Confirmação da associação entre serviço e colaborador via pop-up.
Destino | As mensagens e listagens são exibidas ao usuário em componentes de listagem na interface principal.
Ação | Criação de Serviço:1. Administrador seleciona "Novo Serviço".2. Preenche o formulário com nome, descrição e marcação como favorito (opcional).3. Envia o formulário.4. O sistema valida os dados.5. Dados são armazenados na tabela Servico no banco de dados.6. Confirmação é exibida ao administrador.Atualização/Remoção: Similar, com identificação pelo servicoId.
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