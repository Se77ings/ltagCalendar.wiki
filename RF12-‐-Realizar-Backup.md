RF12| Realizar Backup
-- | --
Função | Permitir a realização de backup dos dados do sistema.
Descrição | A função exportDB realiza o backup do banco de dados. Dependendo da opção escolhida pelo usuário, ela pode exportar o banco de dados para um arquivo ou compartilhá-lo diretamente após o salvamento,. O arquivo é criado no dispositivo selecionando um diretório especificado e pode ser colocada uma forma de autenticação padrão do celular.
Entradas | - Instrução de Backup (manual ou automático)<br>- Intervalo de Tempo (para backups automáticos)<br>- Local de Armazenamento (destino do backup)
Origem | - O banco de dados SQLite armazenado localmente no dispositivo no dispositivo do usuário (Sistema Android ou iOS).
Saída | - Mensagem de sucesso ou erro exibida ao usuário via pop-up.<br>- Arquivo de backup gerado e armazenado no local especificado.
Destino | O backup do banco de dados pode ser salvo em um diretório selecionado pelo usuário no dispositivo ou compartilhado após ser executado o backup.
Ação | <pre> - A função verifica a existência do banco de dados <br> - Verifica se o compartilhamento está disponível no dispositivo. <br> - Compartilha o banco de dados. <br> - Solicita permissões para acessar o diretório no Android.<br> Cria um arquivo no diretório especificado e copia o conteúdo do banco de dados para ele.<br></pre>
Pré-condição | -O usuário tem permissão para acessar os diretórios de armazenamento, se necessário ( Podendo ter uma senha para o salvamento ).<br>
Pós-condição | -O banco de dados é copiado para o diretório ou compartilhado conforme a escolha do usuário. <br> O usuário recebe uma notificação indicando se o backup foi bem-sucedido ou se ocorreu algum erro. <br>
Efeitos colaterais | - Nenhum.

```mermaid
sequenceDiagram
    participant U as Usuário
    participant App as Aplicativo
    participant FS as FileSystem
    participant TS as Toast
    participant SH as Sharing

    U->>App: Solicita backup (compartilhar = true/false)
    App->>App: exportDB(compartilhar)
    
    alt Compartilhar = true
        App->>SH: Sharing.isAvailableAsync()
        SH-->>App: Retorna disponibilidade de compartilhamento
        alt Compartilhamento disponível
            App->>FS: FileSystem.documentDirectory
            App->>SH: Sharing.shareAsync(dbPath)
            SH-->>App: Confirmação de salvamento ou compartilhamento ( podendo ter uma forma de auntenticação )
            App->>TS: showToast("Banco de dados compartilhado com sucesso!")
        else
            App->>TS: Chama showToast("A funcionalidade de compartilhamento não está disponível.")
        end
    else Compartilhar = false
        App->>FS: FileSystem.getInfoAsync(dbPath)
        FS-->>App: Retorna se o arquivo existe
        alt Arquivo existe
            App->>FS: FileSystem.StorageAccessFramework.requestDirectoryPermissionsAsync()
            FS-->>App: Retorna permissões do diretório
            alt Permissões concedidas
                App->>FS: FileSystem.StorageAccessFramework.createFileAsync()
                FS-->>App: Retorna URI do arquivo criado
                App->>FS: FileSystem.readAsStringAsync(dbPath)
                FS-->>App: Retorna conteúdo do banco de dados
                App->>FS: FileSystem.StorageAccessFramework.writeAsStringAsync()
                FS-->>App: Confirma escrita do arquivo
                App->>TS: showToast("Banco de dados exportado com sucesso!")
            else
                App->>TS: showToast("Permissão negada para acessar o diretório.")
            end
        else
            App->>TS: showToast("O arquivo do banco de dados não foi encontrado.")
        end
    end
```
