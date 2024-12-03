
![MEU CASO DE USO](https://github.com/user-attachments/assets/a1560e82-cbd5-4c07-a76b-d43481207bca)

O único Ator a interagir com o sistema é o usuário, o mesmo tem total acesso à todas as funções descritas abaixo:

# Pré-condições e Pós-condições dos Requisitos Funcionais

## [RF01 - Agendamentos](https://github.com/Se77ings/ltagCalendar/wiki/RF01-‐-Agendamentos) 
**Descrição:** O usuário registra um novo agendamento.

- **Pré-condição:** 
  - O usuário deve estar autenticado no sistema.
  - O serviço e o colaborador para o agendamento devem estar cadastrados no sistema.
  - O horário selecionado para o agendamento deve estar disponível (sem conflitos com outros agendamentos).

- **Pós-condição:** 
  - O novo agendamento é registrado e armazenado no sistema.
  - O agendamento fica visível na agenda (Página Inicial) para a data e horário selecionados.
  - O usuário recebe uma mensagem de confirmação do agendamento registrado.

---

## [RF02 - Calendário](https://github.com/Se77ings/ltagCalendar/wiki/RF02-‐-Calendário)
**Descrição:** Tela inicial, onde o usuário pode visualizar os agendamentos existentes para a data selecionada, bem como editar ou excluir um agendamento.

- **Pré-condição:** 
  - O usuário deve estar autenticado no sistema.
  - Devem existir agendamentos para a data selecionada, para que possam ser visualizados ou editados.

- **Pós-condição:** 
  - O usuário consegue visualizar os agendamentos para a data selecionada.
  - Em caso de edição, o agendamento é atualizado com as novas informações.
  - Em caso de exclusão, o agendamento é removido do sistema, liberando o horário.

---

## [RF03 - Serviços](https://github.com/Se77ings/ltagCalendar/wiki/RF03-%E2%80%90-Servi%C3%A7os)
**Descrição:** Permite ao administrador adicionar, alterar ou excluir serviços oferecidos pelo estabelecimento.

- **Pré-condição:** 
  - O usuário deve estar autenticado no sistema.
  - O usuário deve selecionar o ramo de atuação do seu estabelecimento para um pré-carregamento dos serviços que serão prestados.
  - As informações do serviço a ser cadastrado, alterado ou excluído devem estar corretamente preenchidas.

- **Pós-condição:** 
  - O novo serviço é adicionado à lista de serviços disponíveis, ou o serviço selecionado é atualizado com as novas informações.
  - Se o serviço foi excluído, ele é removido da lista de serviços oferecidos e deixa de estar disponível para novos agendamentos.

---

## [RF04 - Colaboradores](https://github.com/Se77ings/ltagCalendar/wiki/RF04-%E2%80%90-Colaboradores)
**Descrição:** Permite ao administrador adicionar, alterar ou excluir colaboradores, bem como vincular colaboradores a serviços.

- **Pré-condição:** 
  - O usuário deve estar autenticado como administrador do sistema.
  - As informações do colaborador a ser cadastrado, alterado ou excluído devem estar corretamente preenchidas.
  - Os serviços aos quais o colaborador será vinculado devem estar previamente cadastrados no sistema.

- **Pós-condição:** 
  - O novo colaborador é registrado no sistema e vinculado aos serviços selecionados.
  - Se o colaborador foi alterado, suas informações e serviços vinculados são atualizados no sistema.
  - Se o colaborador foi excluído, ele é removido do sistema e seus agendamentos futuros são notificados ou redistribuídos.

---

## [RF05 - Atendimentos](https://github.com/Se77ings/ltagCalendar/wiki/RF05-%E2%80%90-Atendimentos)
**Descrição:** Permite ao administrador visualizar, alterar ou finalizar atendimentos agendados.

- **Pré-condição:** 
  - O usuário deve estar autenticado no sistema.
  - Devem existir atendimentos agendados para a data e hora selecionadas.

- **Pós-condição:** 
  - O usuário visualiza os atendimentos agendados.
  - Em caso de alteração, o atendimento é atualizado com as novas informações.
  - Em caso de finalização, o atendimento é marcado como concluído e não pode mais ser alterado ou cancelado.

## [RF06 - Cadastro Estabelecimentos](https://github.com/Se77ings/ltagCalendar/wiki/RF06-%E2%80%90-Cadastro-Estabelecimentos)
**Descrição:** O usuário cadastra novos serviços para um ramo de atividade específico.

- **Pré-condição:** 
  - O sistema deve estar em execução.
  - O usuário deve estar autenticado no sistema.
  - O ramo de atividade deve estar previamente cadastrado no sistema.

- **Pós-condição:** 

  - Novos serviços são registrados e armazenados no sistema associados ao ramo de atividade selecionado.
  - O usuário recebe uma mensagem de confirmação dos serviços cadastrados com sucesso.

## [RF07 - Cadastro Por Ramo](https://github.com/Se77ings/ltagCalendar/wiki/RF07-%E2%80%90-Cadastro-Por-Ramo)
**Descrição:** O usuário cadastra um novo estabelecimento no sistema.

- **Pré-condição:** 
  - O sistema deve estar em execução.
  - O usuário deve estar autenticado no sistema.
  - O nome e o telefone do estabelecimento devem ser fornecidos.

- **Pós-condição:** 
  - O novo estabelecimento é registrado e armazenado no sistema.
  - O usuário recebe uma mensagem de confirmação do estabelecimento criado com sucesso.

---

## [RF08 - Primeira Utilização](https://github.com/Se77ings/ltagCalendar/wiki/RF08-%E2%80%90-Primeira-Utiliza%C3%A7%C3%A3o)
**Descrição:** O aplicativo deve verificar se é a primeira inicialização no dispositivo e realizar a configuração inicial obrigatória.

- **Pré-condição:** 
  - O aplicativo está sendo executado pela primeira vez no dispositivo.

- **Pós-condição:** 
  - O usuário recebe uma mensagem de boas-vindas e pode visualizar rapidamente as principais funcionalidades do aplicativo, com a opção de pular esta etapa.
  - Os dados iniciais obrigatórios são cadastrados e armazenados no sistema.
  - O aplicativo exibe a tela principal com os dados informados.

- **Dados obrigatórios a serem cadastrados na primeira inicialização:** 
  - Nome do estabelecimento (exibido na tela principal).
  - Telefone para contato.

- **Dados opcionais:** 
  - Endereço.
  - Logotipo (se não informado, será utilizado o logotipo padrão do aplicativo e exibido na tela principal).
  - Ramo de atividade (ex.: geral, escritório contábil, advocacia, salão de beleza, oficina mecânica).

- **Funcionalidades acessíveis após a configuração inicial:** 
  - Alterar nome do estabelecimento.
  - Alterar telefone.
  - Alterar/remover endereço.
  - Alterar/remover logotipo.

---

## [RF09 - Trocar Tema](https://github.com/Se77ings/ltagCalendar/wiki/RF09-%E2%80%90-Trocar-Tema)
**Descrição:** Permitir que o usuário escolha o tema visual do aplicativo entre as opções disponíveis.

- **Pré-condição:** 
  - O aplicativo deve possuir temas pré-configurados.

- **Pós-condição:** 
  - O tema selecionado é aplicado imediatamente em todas as telas do aplicativo.
  - A configuração do tema é salva e será utilizada nas futuras execuções do aplicativo.

- **Opções de tema disponíveis:** 
  - Baseado no sistema operacional (utilizado como padrão na primeira inicialização).
  - Tema claro (light).
  - Tema escuro (dark).

---

## [RF10 - Compartilhamento de Mensagem](https://github.com/Se77ings/ltagCalendar/wiki/RF10-%E2%80%90-Compartilhamento-de-Mensagem) 
**Descrição:** Permitir que o usuário copie ou compartilhe um texto com os dados de um atendimento.

- **Pré-condição:** 
  - O atendimento deve estar registrado no sistema.
  - O texto genérico deve ser configurado pelo desenvolvedor.
  - O cliente pode personalizar o texto genérico sem alterar o código-fonte.

- **Pós-condição:** 
  - O texto é copiado para a área de transferência ou compartilhado com um aplicativo externo.
  - O cliente pode salvar e utilizar um texto personalizado para o atendimento.

---

## [RF11 - Listar Clientes](https://github.com/Se77ings/ltagCalendar/wiki/RF11-%E2%80%90-Listar-Clientes)
**Descrição:** Criar uma tela para listar todos os clientes atendidos, com opções de filtragem.

- **Pré-condição:** 
  - Os dados dos clientes devem estar cadastrados no sistema.

- **Pós-condição:** 
  - O usuário pode visualizar uma lista de clientes em ordem alfabética.
  - O usuário consegue filtrar clientes por nome, mês, ano, ou intervalo de datas.
  - A lista exibida reflete os critérios de filtragem selecionados.

---

## [RF12 - Realizar Backup](https://github.com/Se77ings/ltagCalendar/wiki/RF12-%E2%80%90-Realizar-Backup)
**Descrição:** Permitir que o usuário faça um backup completo do aplicativo e restaure os dados a partir de um arquivo de backup.

- **Pré-condição:** 
  - O usuário deve estar autenticado no sistema.
  - O aplicativo deve ter permissão para salvar arquivos no dispositivo.

- **Pós-condição:** 
  - Um arquivo de backup é gerado contendo todos os dados do sistema (dados, configurações e logotipo).
  - O sistema é restaurado para o estado contido no arquivo de backup selecionado.
  - Em caso de restauração, os dados existentes no sistema são substituídos.

---

## [RF13 - Executar Reinicialização](https://github.com/Se77ings/ltagCalendar/wiki/RF13-%E2%80%90-Executar-Reinicializa%C3%A7%C3%A3o)
**Descrição:** Permitir que o usuário reinicie o aplicativo para as configurações iniciais, removendo todos os dados e personalizações.

- **Pré-condição:** 
  - O usuário deve estar autenticado no sistema.
  -Uma mensagem de confirmação deve ser exibida para informar que todos os dados serão perdidos.

- **Pós-condição:** 
  - Todos os dados do sistema são removidos, incluindo atendimentos, configurações, logotipo e tema.
  - O aplicativo volta para o estado inicial de instalação.

---