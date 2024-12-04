| RF09          | Trocar Tema|
|---------------|-----------------| 
| **Função**             | Alterar o tema do aplicativo entre claro e escuro. |
| **Descrição**          | O sistema permite que o usuário alterne entre os temas claro e escuro para ajustar a aparência do aplicativo conforme sua preferência, e inicialmente é adicionado automaticamente o tema que está configurado no celular. |
| **Entradas**           | Nenhuma|
| **Origem**             | Este requisito pode ser acessado na tela de configurações do aplicativo. |
| **Saída**              | O tema do aplicativo será atualizado para claro ou escuro, dependendo da escolha do usuário. |
| **Destino**            | A alteração é refletida em toda a interface do aplicativo. |
| **Ação**               | Quando o usuário seleciona a opção de alternar tema, o sistema atualiza o estilo visual para o tema correspondente. |
| **Pré-condição**       | - O programa deve estar em execução. |
| **Pós-condição**       | - O tema permanece alterado até que o usuário o modifique novamente. |
| **Efeitos colaterais** | Nenhum. |

```mermaid
sequenceDiagram
    participant Usuário
    participant AppConfig
    participant ThemeContext
    participant Interface
    
    Usuário->>AppConfig: Clique no botão "Alterar Tema"
    AppConfig->>ThemeContext: Chamada para toggleTheme()
    ThemeContext-->>ThemeContext: Verifica tema atual
    ThemeContext-->>ThemeContext: Altera o tema para "claro" ou "escuro"
    ThemeContext->>Interface: Atualiza o estado do tema
    Interface-->>Usuário: Exibe a interface com o novo tema
```