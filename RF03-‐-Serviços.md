## Serviços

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