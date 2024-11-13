
![LTAG CASOS DE USO](https://github.com/user-attachments/assets/4aac0887-e957-4169-8378-d64d8b0f0661)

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
