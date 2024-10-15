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