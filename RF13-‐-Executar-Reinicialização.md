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
   sequenceDiagram
    participant U as Usuário
    participant App as Aplicativo
    participant DB as Database
    participant TS as Toast

    U->>App: Solicita reinicialização (limpar banco de dados)
    App->>App: Chama clearDatabase()
    App->>DB: Chama limpaDatabase()
    DB-->>App: Confirmação de limpeza do banco de dados
    App->>TS: Chama showToast("Erro ao limpar banco de dados") alt Se erro
    App->>TS: Chama showToast("Banco de dados limpo com sucesso!") alt Sucesso
```