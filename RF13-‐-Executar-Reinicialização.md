RF13| Executar Reinicialização
-- | --
Função | Permitir a reinicialização do sistema para aplicação de alterações ou correções.
Descrição | O sistema oferece uma funcionalidade para reiniciar o serviço, seja por solicitação do administrador ou devido a mudanças críticas no sistema que exijam reinicialização.
Entradas | - Instrução de Reinicialização (manual ou programada)<br>- Razão da Reinicialização (opcional, caso seja configurado um motivo)
Origem | - Reinicialização Manual: O administrador aciona a reinicialização pela interface do sistema.<br>- Reinicialização Programada: O sistema reinicia automaticamente em intervalos específicos ou após alterações críticas.
Saída | - Mensagem informando o sucesso ou erro na reinicialização.<br>- Sistema reiniciado com aplicação das mudanças configuradas.
Destino | O sistema será reiniciado, aplicando alterações de configuração ou resolvendo falhas.
Ação | <pre> Iniciar Reinicialização:<br> - O administrador seleciona a opção "Reiniciar Sistema" na interface de administração.<br> - O sistema solicita confirmação da ação para evitar reinicializações acidentais.<br><br> Execução:<br> - O sistema interrompe processos em andamento de forma segura e reinicia os serviços.<br><br> Feedback ao Usuário:<br> - Após a reinicialização, o sistema exibe uma mensagem de sucesso ou erro.<br> - Caso ocorra erro, o sistema fornece sugestões para resolução.
Pré-condição | - O sistema deve estar em execução.<br>- O usuário deve ser um administrador para realizar a reinicialização.<br>- Mudanças críticas devem estar prontas para serem aplicadas.
Pós-condição | - Sistema reiniciado com as alterações ou correções aplicadas.
Efeitos colaterais | - Durante a reinicialização, os serviços ficam temporariamente indisponíveis.

```mermaid
sequenceDiagram
    participant Usuário
    participant App
    participant FileSystem
    participant SQLite

    Usuário->>App: Inicia importação (importDb)
    App->>DocumentPicker: Seleciona arquivo (getDocumentAsync)
    DocumentPicker-->>App: Retorna URI do arquivo
    alt Banco de dados existe
        App->>Usuário: Exibe alerta de substituição
        Usuário-->>App: Confirma substituição
        App->>SQLite: Fecha conexão com banco
        App->>FileSystem: Remove banco atual
        FileSystem-->>App: Banco removido com sucesso
        App->>FileSystem: Substitui banco pelo novo (copyAsync)
        FileSystem-->>App: Substituição bem-sucedida
        App->>SQLite: Reabre banco de dados
        SQLite-->>App: Conexão reaberta com sucesso
        App->>Usuário: Mensagem de sucesso
    else Novo banco
        App->>SQLite: Fecha conexão com banco
        App->>FileSystem: Substitui banco pelo novo (copyAsync)
        FileSystem-->>App: Substituição bem-sucedida
        App->>SQLite: Reabre banco de dados
        SQLite-->>App: Conexão reaberta com sucesso
        App->>Usuário: Mensagem de sucesso
    end
    App->>Usuário: Mensagem de erro em falhas
```