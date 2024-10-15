RF05 | Atendimentos
-- | --
Função | Gerenciar a realização de atendimentos para os agendamentos, incluindo a atualização do status do agendamento e a vinculação de colaboradores aos atendimentos.
Descrição | O sistema permite a realização de atendimentos associados a agendamentos específicos. Isso inclui a atualização do status do agendamento para finalizado e a atribuição de colaboradores qualificados para realizar os serviços agendados.
Entradas | Os dados para realizar um atendimento incluem:- ID do Agendamento- Lista de Colaboradores (opcional ou obrigatório, conforme negócio)- Data e Hora de Atendimento (se aplicável)
Origem | O usuário (provavelmente um administrador ou profissional de atendimento) seleciona a opção de "Realizar Atendimento" a partir de uma lista de agendamentos pendentes na interface do sistema.
Saída | - Realização de Atendimento: Mensagem de sucesso ou erro exibida ao usuário via pop-up.- Atualização de Status: O status do agendamento é atualizado na interface.- Vinculação de Colaboradores: Confirmação da associação entre colaboradores e atendimento via pop-up ou atualização na interface de agendamentos.
Destino | As mensagens e atualizações são exibidas ao usuário via pop-up ou diretamente na interface de agendamentos.As informações atualizadas, como status finalizado e colaboradores vinculados, são refletidas nos componentes de visualização de agendamentos e histórico de atendimentos.
Ação | Realização de Atendimento:1. Usuário seleciona um agendamento pendente e escolhe "Realizar Atendimento".2. O sistema exibe um formulário ou interface para selecionar os colaboradores envolvidos.3. O usuário seleciona os colaboradores e confirma a realização.4. O sistema atualiza o status do agendamento para finalizado na tabela Agendamento.5. O sistema vincula os colaboradores ao atendimento na tabela AgendamentoColaborador.6. Confirmação é exibida ao usuário.
Pré-condição | - O sistema deve estar em execução.- O usuário deve estar autenticado e autorizado a realizar atendimentos.- O agendamento selecionado deve existir e estar em um estado que permita a realização do atendimento (não finalizado).- Os colaboradores selecionados devem estar disponíveis e qualificados para os serviços agendados.
Pós-condição | - O status do agendamento é atualizado para finalizado na tabela Agendamento.- Registros são adicionados à tabela AgendamentoColaborador para associar colaboradores ao atendimento.- O histórico de atendimentos é atualizado para refletir o atendimento realizado.
Efeitos colaterais | - Disponibilidade de Colaboradores: A vinculação de colaboradores a atendimentos pode afetar a disponibilidade desses colaboradores para novos agendamentos.- Histórico de Atendimentos: O sistema mantém um registro detalhado dos atendimentos realizados, o que pode aumentar o tamanho das tabelas de histórico ao longo do tempo.
Detalhes Adicionais | Tabelas de Banco de Dados Envolvidas:- Agendamento- AgendamentoColaborador- ColaboradorEstrutura das Tabelas:- Agendamento: - id (INTEGER, PK) - nome (VARCHAR(100)) - telefone (VARCHAR(15)) - data (DATE) - hora (TIME) - finalizado (BOOLEAN)- AgendamentoColaborador: - id (INTEGER, PK) - agendamentoId (INTEGER, FK) - colaboradorId (INTEGER, FK)Componentes de Exibição:- Interface de realização de atendimentos na plataforma de administração.- Atualizações em tempo real na listagem de agendamentos e no histórico de atendimentos.

## Atendimentos

```mermaid
sequenceDiagram
    participant Usuario
    participant Sistema
    participant Agendamento
    participant AgendamentoColaborador
    participant ColaboradorRepository

    Usuario->>Sistema: Solicita realizar Atendimento (agendamentoId, colaboradores)
    Sistema->>Agendamento: RealizarAtendimento(agendamentoId)
    Agendamento->>Agendamento: Atualizar status finalizado
    Agendamento-->>Sistema: Confirmação de atualização
    Sistema->>AgendamentoColaborador: VincularAtendimentoColaboradores(agendamentoId, colaboradorId) [para cada colaborador]
    AgendamentoColaborador->>ColaboradorRepository: Verificar colaboradorId
    ColaboradorRepository-->>AgendamentoColaborador: Retorna colaborador válido
    AgendamentoColaborador-->>Sistema: Colaborador vinculado ao atendimento
    Sistema-->>Usuario: Confirmação de atendimento realizado
```