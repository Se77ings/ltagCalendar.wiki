RF05| Realizar Backup
-- | --
Função | Permitir a realização de backup dos dados do sistema.
Descrição | O sistema permite realizar backups periódicos e manuais dos dados armazenados, garantindo a segurança das informações em caso de falhas ou perda de dados.
Entradas | - Instrução de Backup (manual ou automático)<br>- Intervalo de Tempo (para backups automáticos)<br>- Local de Armazenamento (destino do backup)
Origem | - Backup Manual: O administrador aciona o processo de backup a partir da interface de administração.<br>- Backup Automático: O sistema realiza backups automaticamente de acordo com o intervalo configurado.
Saída | - Mensagem de sucesso ou erro exibida ao usuário via pop-up.<br>- Arquivo de backup gerado e armazenado no local especificado.
Destino | O arquivo de backup é armazenado no local configurado pelo administrador (servidor local, nuvem, etc.).
Ação | <pre> Iniciar Backup:<br> - O administrador seleciona a opção "Realizar Backup" na interface de administração.<br> - O sistema inicia o processo de backup, verificando os dados a serem copiados e o local de destino.<br><br> Validação:<br> - O sistema verifica se o local de armazenamento está acessível e se há espaço suficiente para o backup.<br> - Caso haja erro, uma mensagem é exibida ao usuário.<br><br> Backup Automático:<br> - O sistema realiza backups de forma automática com base no intervalo configurado.<br> - O administrador pode definir a frequência e o local de armazenamento para os backups automáticos.<br><br> Feedback ao Usuário:<br> - Após a conclusão do backup, o sistema exibe uma mensagem informando o sucesso ou falha do processo.<br></pre>
Pré-condição | - O sistema deve estar em execução.<br>- O usuário deve ser um administrador para realizar o backup.<br>- O local de armazenamento deve estar configurado corretamente.
Pós-condição | - Backup completo dos dados armazenados no local especificado.
Efeitos colaterais | - Possíveis falhas de backup devido a falta de espaço ou falhas de rede.
