RF04 | Colaboradores
-- | --
Função | Gerenciar os colaboradores envolvidos nos atendimentos, incluindo criação, atualização, remoção e obtenção de informações sobre os colaboradores.
Descrição | O sistema permite a administração dos colaboradores que realizam os serviços agendados, incluindo a associação de colaboradores a serviços específicos com níveis de afinidade. Isso assegura que os colaboradores sejam designados adequadamente para os serviços com os quais estão mais qualificados ou preferidos.
Entradas | Os dados para gerenciar um colaborador incluem:- Nome do Colaborador- ID do Colaborador (para atualização e remoção)- ID do Serviço e Afinidade (para vinculação a serviços)
Origem | - Criação/Atualização/Remoção: O administrador seleciona a opção correspondente no menu de administração.- Vinculação: Durante a criação ou atualização de um colaborador, o administrador pode associar serviços.- Obtenção: A listagem de colaboradores pode ser solicitada por usuários ou administradores.
Saída | - Criação/Atualização/Remoção: Mensagem de sucesso ou erro exibida ao administrador via pop-up.- Obtenção: Lista de colaboradores exibida na interface do administrador ou em componentes de seleção para agendamentos.- Vinculação: Confirmação da associação entre colaborador e serviço via pop-up.
Destino | As mensagens e listagens são exibidas ao administrador via pop-up ou em componentes de listagem na interface de administração.A listagem de colaboradores para usuários é exibida em componentes de seleção durante a criação de agendamentos.
Ação | Criação de Colaborador:1. Administrador seleciona "Novo Colaborador".2. Preenche o formulário com o nome do colaborador.3. Envia o formulário.4. O sistema valida os dados.5. Dados são armazenados na tabela Colaborador no banco de dados.6. Confirmação é exibida ao administrador.Atualização/Remoção: Similar, com identificação pelo colaboradorId.Vinculação: Associar serviços com afinidade.
Pré-condição | - O sistema deve estar em execução.- O administrador deve estar autenticado e autorizado a gerenciar colaboradores.- Para atualização/remover, o colaboradorId deve existir no banco de dados.- Para vinculação, os servicoId devem existir na tabela Servico.
Pós-condição | - Criação: Novo registro adicionado à tabela Colaborador.- Atualização: Registro existente na tabela Colaborador atualizado.- Remoção: Registro removido da tabela Colaborador.- Vinculação: Registro adicionado ou atualizado na tabela ServicosPorColaborador.
Efeitos colaterais | - Remoção de Colaborador: Deve garantir que o colaborador não esteja associado a atendimentos ativos para evitar inconsistências.- Vinculação: Atualizações na tabela de vinculação podem afetar a disponibilidade de colaboradores para serviços específicos e impactar a alocação em atendimentos futuros.
Detalhes Adicionais | Tabelas de Banco de Dados Envolvidas:- Colaborador- ServicosPorColaboradorEstrutura das Tabelas:- Colaborador: - id (INTEGER, PK) - nome (VARCHAR(100))- ServicosPorColaborador: - id (INTEGER, PK) - servicoId (INTEGER, FK) - colaboradorId (INTEGER, FK) - afinidade (INTEGER)Componentes de Exibição:- Formulários de criação/atualização de colaboradores na interface de administração.- Listagens de colaboradores no painel de administração e nas interfaces de seleção para agendamentos.

## Colaboradores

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