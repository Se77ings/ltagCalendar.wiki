| RF01          | Agendamentos |
|---------------|-----------------| 
| **Função**             | Registrar um novo agendamento no banco de dados. |
| **Descrição**          | O sistema registra um novo agendamento com base nas informações fornecidas pelo usuário. |
| **Entradas**           | Os dados para registrar um agendamento são :<pre>- Nome do cliente <br>- Telefone<br>- Data e Horário<br>- Serviço a ser realizado<br>- Profissional que vai realizar o serviço (opcional)</pre> |
| **Origem**             | O usuário deve selecionar a opção de "Novo Agendamento" no menu principal do sistema. |
| **Saída**              | Caso não haja outro agendamento no mesmo horário, o sistema informará uma mensagem indicando que o agendamento foi criado com sucesso. Se houverem agendamentos, o sistema deve confirmar se o usuário realmente quer criar um novo serviço, caso sim, o sistema informa que foi registrado. |
| **Destino**            | Essa mensagem aparece ao usuário via pop-up. |
| **Ação**               | Ao selecionar a opção, o sistema exibe o formulário solicitando os dados via pop-up. ao preencher e enviar o formulário, uma verificação é feita no banco, validando se não há conflito de data e hora. se houver, exibe o pop-up confirmando com o usuário se realmente quer inserir, caso não haja, informa uma mensagem que o agendamento foi realizado |
| **Pré-condição**       | - O programa deve estar em execução, e o usuário deve ter selecionado a opção equivalente a este requisito. |
| **Pós-condição**       | - As informações do agendamento serão atualizadas no banco de dados . |
| **Efeitos colaterais** | Nenhum. |


## Diagrama de sequência

```mermaid
sequenceDiagram
    participant Usuario
    participant Sistema
    participant Agendamento
    participant AgendamentoServicos
    participant ServicoRepository

    Usuario->>Sistema: Solicita criar Agendamento(nome, telefone, data, hora, servicos)
    Sistema->>Agendamento: validarAgendamento()
    Agendamento-->>Sistema: Dados Validados
    Sistema->>Agendamento: CriarAgendamento()
    Agendamento-->>Sistema: Retorna agendamentoId
    Sistema->>AgendamentoServicos: VincularAgendamentoServicos(agendamentoId, servicoId) [para cada servico]
    AgendamentoServicos->>ServicoRepository: VerificarServico(servicoId)
    ServicoRepository-->>AgendamentoServicos: Serviço válido
    AgendamentoServicos-->>Sistema: Serviço vinculado
    Sistema-->>Usuario: Confirmação de criação com agendamentoId
```


