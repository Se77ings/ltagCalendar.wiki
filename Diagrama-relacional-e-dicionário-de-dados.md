
### Tabela: Agendamento
Nome da Coluna | Tipo | Restrição
-- | -- | --
id | INTEGER | PRIMARY KEY AUTOINCREMENT
Nome | TEXT | NOT NULL
Telefone | TEXT | NOT NULL
Data | TEXT | NOT NULL
Hora | TEXT | NOT NULL
Servico | TEXT | NOT NULL
Prestador | TEXT | NULL

### Dicionário de dados:
 - **INTEGER:** Tipo de dado que armazena números inteiros. 
 - **TEXT:** Tipo de dado que armazena cadeias de caracteres (texto).
 - **PRIMARY KEY:** Constrangimento que identifica de forma única cada registro em uma tabela. Não permite valores nulos e deve ser único.
 - **AUTOINCREMENT:** Propriedade que faz com que o valor de uma coluna seja incrementado automaticamente a cada nova inserção. Geralmente usado com chaves primárias.

 - NOT NULL: Constrangimento que indica que uma coluna não pode ter valores nulos.
 - NULL: Valor que indica a ausência de um valor ou dado
