RF07 | Cadastro Por Ramo
-- | --
Função | Gerenciar os ramos de atividade e seus respectivos serviços oferecidos no sistema.
Descrição | O sistema permite a criação de serviços vinculados a diferentes ramos de atividade, facilitando o gerenciamento desses serviços pelos usuários.
Entradas | ID do Ramo de Atividade, Nome do Serviço, Descrição do Serviço, Estado de Desabilitado, Estado de Favorito.
Origem | Criação de Serviços por Ramo: O usuário seleciona o ramo de atividade e cadastra os serviços associados.
Saída | Criação de Serviços: Mensagem de sucesso ou erro exibida ao usuário via console.
Destino | As mensagens são exibidas ao usuário via console.
Ação | Interface: O usuário acessa a interface da pagina inicial, e no primeiro login ele vai definir o ramo de atividade e seleciona "Cadastrar Serviços", depois ele acrescentar mais ou remover os seus serviços. 2. Um formulário é aberto para preenchimento das informações do novo estabelecimento se caso for em configurações. 3. O sistema valida os dados.
Pré-condição | O sistema deve estar em execução, o usuário deve estar logado, e o ramo de atividade deve existir na lista ramosDeAtividade.
Pós-condição | - Criação: Novos serviços são adicionados ao banco de dados associados ao ramo de atividade selecionado.

### Diagrama de sequência

```mermaid
    sequenceDiagram
    participant User
    participant Sistema
    participant RamoDeAtividade
    participant Servico
    participant ServicoRepository

    User->>Sistema: Solicita cadastrar Serviços por Ramo(ramoId)
    Sistema->>RamoDeAtividade: Verificar se ramoId existe
    RamoDeAtividade-->>Sistema: Retorna ramoSelecionado
    Sistema->>Servico: Itera sobre servicos do ramoSelecionado
    Servico->>ServicoRepository: CriarServico()
    ServicoRepository-->>Servico: Serviço criado
    Sistema-->>User: Confirmação de serviços cadastrados com sucesso
```