RF13| Executar Reinicialização
-- | --
Função | Nesse requisito a função clearDatabase apaga os dados no banco de dados, efetivamente reinicializando-o. Isso é feito através da limpeza do banco de dados, removendo todas as informações armazenadas.
Descrição | O sistema oferece uma funcionalidade para reiniciar todos os dados do App, voltando para as configurações iniciais.
Entradas | - Nenhuma entrada explícita (é uma função que será chamada para limpar o banco de dados), só tem que ser confirmado se o usuário quer mesmo realizar a Reinicialização.
Origem | - Após a Reinicialização, o usuário volta para a tela principal, direto para o passo a passo do usuário, como se fosse entrar no sistema pela primeira vez.
Saída | - Caso a operação de reinicialização (limpeza) seja bem-sucedida: Mensagem de sucesso exibida através de um Toast ou Caso ocorra algum erro: Mensagem de erro exibida através de um Toast.
Destino | O banco de dados ltagDatabase será apagado e reinicializado, sem dados anteriores.
Ação | A função chama a função limpaDatabase que realiza a limpeza do banco de dados e após a execução, exibe um Toast com a mensagem de sucesso ou erro, dependendo do resultado da operação.
Pré-condição | - O banco de dados ltagDatabase deve existir e estar acessível para limpeza <br> - O sistema não precisa de permissões adicionais para manipulação do banco de dados, pois é uma operação interna.
Pós-condição | - O banco de dados é limpo e reinicializado, ficando pronto para ser preenchido com novos dados <br>
- O usuário recebe uma mensagem de sucesso ou erro.
Efeitos colaterais | - Nenhum.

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