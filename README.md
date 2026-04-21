Aqui está a atualização das User Stories, incorporando as novas regras de negócio sobre a senha forte e os e-mails de confirmação. As alterações foram aplicadas principalmente nas funcionalidades de **Login nutricionista** e **Login paciente** (onde o cadastro e a validação de senha ocorrem).

---

### 1. Funcionalidade: Login nutricionista

**Título:** Login do usuário nutricionista
Como **usuário nutricionista**, quero **acessar o sistema com meu próprio login e senha**, para que **eu possa gerenciar os dados de todos os meus pacientes com segurança e privacidade**.

**Regras de negócio:**
- RN1: Apenas um usuário com perfil de nutricionista pode realizar o login nesta área.
- RN2: O sistema deve validar as credenciais (e-mail/usuário e senha) antes de conceder acesso.
- RN3: A senha deve ter no mínimo 8 caracteres, contendo letras, números e caracteres especiais.
- RN4: Após o cadastro do nutricionista, o sistema deve enviar um e-mail de confirmação de cadastro para o nutricionista.

**Critérios de aceitação:**
- CA1: O nutricionista consegue realizar login com sucesso usando credenciais válidas.
- CA2: O sistema exibe mensagem de erro amigável para credenciais inválidas.
- CA3: O sistema rejeita o cadastro de uma senha que não atenda aos requisitos mínimos (8 caracteres, letras, números e caracteres especiais).
- CA4: Após o cadastro bem-sucedido, o nutricionista recebe um e-mail de confirmação.
- CA5: Após o login, o nutricionista tem acesso às funcionalidades de gestão de pacientes e dados.

---

### 2. Funcionalidade: Login paciente

**Título:** Login do paciente

Como **paciente**, quero **acessar o sistema com meu próprio login e senha**, para que **eu possa visualizar meus próprios dados de evolução da dieta de forma restrita e segura**.

**Regras de negócio:**
- RN1: Apenas um usuário com perfil de paciente pode realizar o login nesta área.
- RN2: O paciente só pode visualizar seus próprios dados cadastrados, não tendo acesso a dados de outros pacientes.
- RN3: A senha deve ter no mínimo 8 caracteres, contendo letras, números e caracteres especiais.
- RN4: Após o cadastro do paciente, o sistema deve enviar um e-mail de confirmação de cadastro para o paciente.
- RN5: Após o cadastro do paciente, o sistema deve enviar um e-mail de notificação para o nutricionista informando que um novo paciente foi cadastrado.

**Critérios de aceitação:**
- CA1: O paciente consegue realizar login com sucesso usando credenciais válidas.
- CA2: O sistema exibe mensagem de erro amigável para credenciais inválidas.
- CA3: O sistema rejeita o cadastro de uma senha que não atenda aos requisitos mínimos (8 caracteres, letras, números e caracteres especiais).
- CA4: Após o cadastro bem-sucedido do paciente, ele recebe um e-mail de confirmação.
- CA5: Após o cadastro bem-sucedido do paciente, o nutricionista responsável recebe um e-mail de notificação informando "Novo paciente cadastrado no sistema".
- CA6: Após o login, o paciente vê apenas suas próprias informações e registros.

---

### 3. Funcionalidade: Cadastro de dados antropométricos e medidas

**Título:** Cadastro de dados de evolução do paciente
Como **paciente** (ou **nutricionista**, em nome do paciente), quero **cadastrar peso, data da pesagem, IMC calculado automaticamente e medidas dos braços, pernas, cintura e tórax**, para que **eu possa registrar a evolução física ao longo do tratamento nutricional**.

**Regras de negócio:**
- RN1: O campo "data da pesagem" é obrigatório e não pode ser futuro.
- RN2: O IMC deve ser calculado automaticamente pelo sistema com base no peso e na altura cadastrada previamente do paciente.
- RN3: Todas as medidas (braços, pernas, cintura, tórax) são opcionais, mas devem ser registradas em centímetros.

**Critérios de aceitação:**
- CA1: O sistema permite salvar um novo registro contendo todos os campos solicitados.
- CA2: O IMC é calculado automaticamente e exibido ao usuário antes do salvamento.
- CA3: O sistema valida que a data da pesagem não é futura.
- CA4: O registro fica associado ao paciente logado ou ao paciente selecionado pelo nutricionista.

---

### 4. Funcionalidade: Listar todos registros de dados cadastrados por paciente e mostrar um registro específico (nutricionista)

**Título:** Gerenciamento completo do histórico do paciente pelo nutricionista
Como **usuário nutricionista**, quero **listar todos os registros de dados cadastrados por um determinado paciente e também poder visualizar apenas um registro específico dessa lista**, para que **eu possa acompanhar a evolução do paciente ao longo do tempo e analisar pontos específicos da dieta**.

**Regras de negócio:**
- RN1: A listagem de todos os registros por paciente é uma funcionalidade exclusiva do nutricionista.
- RN2: O nutricionista pode selecionar um paciente (ex.: por ID ou nome) antes de visualizar os registros.
- RN3: O nutricionista pode clicar em um registro da lista para visualizar seus detalhes completos.

**Critérios de aceitação:**
- CA1: O nutricionista consegue visualizar uma lista com todos os registros de um paciente específico.
- CA2: O nutricionista consegue selecionar um registro da lista e visualizar seus dados completos (peso, IMC, medidas, data).
- CA3: O paciente não tem acesso a essa funcionalidade (não consegue listar registros de outros pacientes).

---

### 5. Funcionalidade: Listar seus últimos dados cadastrados (paciente)

**Título:** Visualização da própria evolução pelo paciente
Como **paciente**, quero **listar apenas meus últimos dados cadastrados (ex.: os 5 registros mais recentes ou o registro mais atual)**, para que **eu possa acompanhar rapidamente minha evolução recente sem me perder em dados antigos**.

**Regras de negócio:**
- RN1: O paciente só pode visualizar seus próprios registros.
- RN2: Por padrão, o sistema mostra os últimos 5 registros ordenados por data da pesagem decrescente.
- RN3: O paciente não pode ver registros de outros pacientes.

**Critérios de aceitação:**
- CA1: Após o login, o paciente visualiza uma lista com seus últimos registros cadastrados.
- CA2: Os registros aparecem ordenados do mais recente para o mais antigo.
- CA3: O paciente não tem acesso a nenhum dado de outros pacientes.
- CA4: O paciente pode visualizar os detalhes de cada um de seus próprios registros, se desejar.