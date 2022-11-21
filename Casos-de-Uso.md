# Formulário de Casos de Uso

## 1. DIAGRAMA DE CASOS DE USO

A imagem abaixo representa o diagrama de casos de uso do projeto Judocas.

<img src="https://github.com/GabrielBueno200/SoftwareTestingProject/blob/doc/documentos/Diagrama%20de%20Casos%20de%20Uso.PNG">

## 2.FORMULÁRIO DE CASOS DE USO

|Caso de Uso|E1 - Adicionar Aluno|
| :- | :- |
|Descrição|Registra dados do aluno no sistema|
|<p>Ator(es)</p><p></p>|<p>Secretário</p>|
|Prioridade|Alta|
|Risco|Baixo|
|Pré-condições / Suposições|<p>1. O secretário está com o sistema iniciado na tela principal.
|Trigger||
|Fluxo de Eventos|<p>1. O Secretário seleciona a opção “Cadastrar Aluno” do sistema;</p><p>2. O Sistema exibe a tela de cadastro de alunos;</p><p>3. O Secretário insere os dados do Aluno no sistema;</p><p>4. O Secretário seleciona a opção “Confirmar Cadastro”;</p><p>5. O Sistema confirma a filiação do Aluno e fornece o número de filiado;</p>|
|Fluxo Alternativo|<p>4.a Dados inválidos foram fornecidos</p><p>`  `4.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;</p><p>`  `4.a.2 Retorna para o passo 2.</p><p>4.b Dados obrigatórios não foram fornecidos</p><p>`  `4.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;</p><p>`  `4.b.2 Retorna para o passo 2.</p>|
|Pós-condições|1. O Sistema emitir carteira de filiado|
|Requisitos não-funcionais relacionados|<p>E1-1. Usabilidade</p><p>E1-2. Confiabilidade</p>|

<br>

---

<br>

|Caso de Uso|E2 – Atualizar Aluno|
| :- | :- |
|Descrição|Atualiza os dados pessoais de um aluno previamente cadastrado no sistema.|
|<p>Ator(es)</p><p></p>|<p>Secretário</p>|
|Prioridade|Alta|
|Risco|Baixo|
|Pré-condições / Suposições|<p>1. O Secretário sabe o número de registro do Aluno na Federação, ou sabe outras informações para que possa localizá-lo no sistema;</p><p>2. O secretário está com o sistema iniciado na tela principal.</p>|
|Trigger||
|Fluxo de Eventos|<p>1. O Secretário seleciona a opção “Atualizar Aluno” no sistema;</p><p>2. O Sistema exibe a tela de atualização de alunos;</p><p>3. O Secretário fornece ao sistema o número de registro do Aluno a ser atualizado;</p><p>4. O Sistema exibe os dados do Aluno a ser atualizado;</p><p>5. O Secretário fornece os novos dados do Aluno;</p><p>6. O Secretário seleciona a opção “Atualizar Dados”</p><p>7. O Sistema confirma a atualização dos dados do Aluno;</p>|
|Fluxo Alternativo|<p>3.a. O Secretário não sabe o número de registro do Aluno</p><p>`  `3.a.1 O Secretário seleciona a opção “Procurar Aluno”</p><p>`  `3.a.2 O Sistema mostra a tela de busca de alunos;</p><p>`  `3.a.3 O Secretário fornece ao sistema os dados que ele já sabe sobre o aluno;</p><p>`  `3.a.4 O Secretário seleciona a opção “Buscar”;</p><p>`  `3.a.5 De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis alunos que o Secretário estava procurando.</p><p>`  `3.a.6 O Secretário seleciona o Aluno que procura atualizar</p><p>`  `3.a.7 O Sistema retorna para a tela de atualização do Aluno.</p><p>`  `3.a.8. Retorna para o passo 4</p><p>6.a Dados inválidos foram fornecidos</p><p>`  `6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;</p><p>`  `6.a.2 Retorna para o passo 3.</p><p>6.b Dados obrigatórios não foram fornecidos</p><p>`  `6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;</p><p>`  `6.b.2 Retorna para o passo 3.</p>|
|Pós-condições||
|Requisitos não-funcionais relacionados|<p>E1-1. Usabilidade</p><p>E1-2. Confiabilidade</p>|

<br>

---

<br>

|Caso de Uso|E4 - Buscar Aluno|
| :- | :- |
|Descrição|Pesquisa por alunos cadastrados no sistema|
|Ator(es)|Secretário|
|Prioridade|Alta|
|Risco|Baixo|
|Pré-condições / Suposições|<p>1. Já existem alunos cadastrados no sistema;</p><p>2. O secretário já sabe qual aluno vai buscar e alguns dados sobre ele;</p><p>3. O secretário está com o sistema iniciado na tela principal.</p>|
|Trigger|O Secretário necessita dos dados de um aluno; Atualização de aluno;|
|Fluxo de Eventos|<p>1. O Secretário seleciona a opção “Pesquisar Aluno” no sistema;</p><p>2. O Sistema exibe a tela de busca de alunos;</p><p>3. O Secretário fornece ao sistema os dados que ele já sabe sobre o aluno;</p><p>4. O Secretário seleciona a opção “Buscar”;</p><p>5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis alunos que o Secretário estava procurando.</p>|
|Fluxo Alternativo|<p>4.a O Sistema não encontrou nenhum Aluno com os dados informados</p><p>`  `4.a.1 O Sistema informa que nenhum aluno foi encontrado com os dados fornecidos;</p><p>`  `4.a.2 Retorna para o passo 2.</p>|
|Pós-condições||
|Requisitos não-funcionais relacionados|<p>E1-1. Performance</p>|

<br>

---

<br>

|Caso de Uso|E5 - Adicionar Professor|
| :- | :- |
|Descrição|Registra um professor no sistema|
|<p>Ator(es)</p><p></p>|<p>Secretário</p>|
|Prioridade|Alta|
|Risco|Baixo|
|Pré-condições / Suposições|<p>1. O secretário está com o sistema iniciado na tela principal.</p>|
|Trigger||
|Fluxo de Eventos|<p>1. O Secretário seleciona a opção “Cadastrar Professor”;</p><p>2. O Sistema exibe a tela de cadastro de professores;</p><p>3. O Secretário informa que o professor não possui registro de Aluno;</p><p><p>4. O Secretário fornece os dados do Professor ao Sistema;</p><p>5. O Secretário insere as Entidades em que o professor ministra aulas;</p><p>6. O Secretário seleciona a opção “Confirmar Cadastro”;</p><p>7. O Sistema confirma o cadastro do Professor e informa o número de filiado do mesmo;</p>|
|Fluxo Alternativo|<p>3.a O Professor possui registro de Aluno</p><p>`  `3.a.1 O Secretário seleciona a opção “Buscar Aluno”;</p><p>`  `3.a.2 O Sistema mostra a tela de busca de alunos;</p><p>`  `3.a.3 O Secretário informa os dados que sabe sobre o Aluno que será promovido a Professor;</p><p>`  `3.a.4 O Secretário seleciona a opção “Buscar”</p><p>`  `3.a.5 O Sistema mostra uma lista de possíveis Alunos;</p><p>`  `3.a.6 O Secretário seleciona o Aluno a ser promovido a Professor;</p><p>`  `3.a.7 O Sistema retorna para a tela de cadastro de professores;</p><p>`  `3.a.8. O Sistema exibe os dados do Aluno a ser promovido para professor;</p><p>`   `3.a.9 Retorna para o passo 5;</p><p>6.a Dados inválidos foram fornecidos</p><p>`  `6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;</p><p>`  `6.a.2 Retorna para o passo 2.</p><p>6.b Dados obrigatórios não foram fornecidos</p><p>`  `6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;</p><p>`  `6.b.2 Retorna para o passo 2.</p>|
|Pós-condições||
|Requisitos não-funcionais relacionados|<p>E1-1. Usabilidade</p><p>E1-2. Confiabilidade</p>|

<br>

---

<br>

|Caso de Uso|E6 – Atualizar Professor|
| :- | :- |
|Descrição|Atualiza os dados pessoais de um professor previamente cadastrado no sistema.|
|<p>Ator(es)</p><p></p>|<p>Secretário</p>|
|Prioridade|Alta|
|Risco|Baixo|
|Pré-condições / Suposições|<p>1. O Secretário sabe o número de registro do Professor, ou sabe outras informações para que possa localizá-lo no sistema;</p><p>2. O Secretário está com o sistema iniciado na tela principal.</p>|
|Trigger||
|Fluxo de Eventos|<p>1. O Secretário seleciona a opção “Atualizar Professor” no sistema;</p><p>2. O Sistema exibe a tela de atualização de professores;</p><p>3. O Secretário fornece ao sistema o número de registro do Professor a ser atualizado;</p><p>4. O Sistema exibe os dados do Professor a ser atualizado;</p><p>5. O Secretário fornece os novos dados do Professor;</p><p>6. O Secretário seleciona a opção “Atualizar Dados”</p><p>7. O Sistema confirma a atualização dos dados do Professor;</p>|
|Fluxo Alternativo|<p>3.a. O Secretário não sabe o número de registro do Professor</p><p>`  `3.a.1 O Secretário seleciona a opção “Procurar Professor”</p><p>`  `3.a.2 O Sistema mostra a tela de busca de professores;</p><p>`  `3.a.3 O Secretário fornece ao sistema os dados que ele já sabe sobre o professor;</p><p>`  `3.a.4 O Secretário seleciona a opção “Buscar”;</p><p>`  `3.a.5 De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis professores que o Secretário estava procurando;</p><p>`  `3.a.6 O Secretário seleciona o Professor que está procurando.</p> <p>`  `3.a.7 O Sistema retorna para a tela de atualização de professores.</p><p>`  `3.a.8. Retorna para o passo 4</p> <p>6.a Dados inválidos foram fornecidos</p><p>`  `6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;</p><p>`  `6.a.2 Retorna para o passo 3.</p><p>6.b Dados obrigatórios não foram fornecidos</p><p>`  `6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;</p><p>`  `6.b.2 Retorna para o passo 3.</p>|
|Pós-condições||
|Requisitos não-funcionais relacionados|<p>E1-1. Usabilidade</p><p>E1-2. Confiabilidade</p>|

<br>

---

<br>

|Caso de Uso|E8 - Buscar Professor|
| :- | :- |
|Descrição|Pesquisa por professores cadastrados no sistema|
|Ator(es)|Secretário|
|Prioridade|Alta|
|Risco|Baixo|
|Pré-condições / Suposições|<p>1. Já existem professores cadastrados no sistema;</p><p>2. O secretário já sabe qual professor vai buscar e algumas dados sobre ele;</p><p>3. O secretário está com o sistema iniciado na tela principal.</p>|
|Trigger|O Secretário necessita dos dados de um professor; Atualização de professor;|
|Fluxo de Eventos|<p>1. O Secretário seleciona a opção “Pesquisar Professor” no sistema;</p><p>2. O Sistema exibe a tela de busca de professores;</p><p>3. O Secretário fornece ao sistema os dados que ele já sabe sobre o professor;</p><p>4. O Secretário seleciona a opção “Buscar”;</p><p>5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis professores que o Secretário estava procurando.</p>|
|Fluxo Alternativo|<p>4.a O Sistema não encontrou nenhum Professor com os dados informados</p><p>`  `4.a.1 O Sistema informa que nenhum professor foi encontrado com os dados fornecidos;</p><p>`  `4.a.2 Retorna para o passo 2.</p>|
|Pós-condições||
|Requisitos não-funcionais relacionados|<p>E1-1. Performance</p>|

<br>

---

<br>

|Caso de Uso|E9 - Adicionar Entidade|
| :- | :- |
|Descrição|Registra uma Entidade no sistema|
|Ator(es)|Secretário|
|Prioridade|Alta|
|Risco|Baixo|
|Pré-condições / Suposições|<p>1. O secretário está com o sistema iniciado na tela principal.</p><p>2. O secretário possui as informações necessárias da entidade que o professor ministra aulas e ainda não está cadastrada no sistema|
|Trigger|Uma nova entidade oferecer prática de Judô;|
|Fluxo de Eventos|<p>1. O Secretário seleciona a opção “Cadastrar Entidade” no sistema;</p><p>2. O Sistema exibe a tela de cadastro de entidades;</p><p>3. O Secretário insere os dados da Entidade no Sistema;</p><p>4. O Secretário seleciona a opção “Confirmar Cadastro”;</p><p>5. O Sistema confirma o cadastro da Entidade.</p>|
|Fluxo Alternativo|<p>4.a Dados inválidos foram fornecidos</p><p>`  `4.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;</p><p>`  `4.a.2 Retorna para o passo 2.</p><p>4.b Dados obrigatórios não foram fornecidos</p><p>`  `4.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;</p><p>`  `4.b.2 Retorna para o passo 2.</p>|
|Pós-condições||
|Requisitos não-funcionais relacionados|<p>E1-1. Usabilidade</p><p>E1-2. Confiabilidade</p>|

<br>

---

<br>

|Caso de Uso|E10 – Atualizar Entidade|
| :- | :- |
|Descrição|Atualiza os dados de uma Entidade previamente cadastrada no sistema.|
|Ator(es)|Secretário|
|Prioridade|Alta|
|Risco|Baixo|
|Pré-condições / Suposições|1. O Secretário está com o sistema iniciado na tela principal.|
|Trigger|Mudanças nos dados da Entidade são notificados ao Secretário.|
|Fluxo de Eventos|<p>1. O Secretário seleciona a opção “Atualizar Entidade” no sistema;</p><p>2. O Sistema exibe a tela de atualização de entidades;</p><p>3. O Secretário fornece ao sistema o número de registro da Entidade a ser atualizada;</p><p>4. O Secretário seleciona a opção "Buscar"</p><p>5. O Secretário seleciona a entidade referente a sua busca</p><p>6. O Sistema exibe os dados da Entidade a ser atualizada;</p><p>7. O Secretário fornece os novos dados da Entidade;</p><p>8. O Secretário seleciona a opção “Atualizar Dados”</p><p>9. O Sistema confirma a atualização dos dados da Entidade;</p>|
|Fluxo Alternativo|<p>3.a. O Secretário não sabe o número de registro da Entidade</p><p>`  `3.a.1 O Secretário seleciona a opção “Procurar Entidade”</p><p>`  `3.a.2 O Sistema mostra a tela de busca de entidades;</p><p>`  `3.a.3 O Secretário fornece ao sistema os dados que ele já sabe sobre a entidade;</p><p>`  `3.a.4 O Secretário seleciona a opção “Buscar”;</p><p>`  `3.a.5 De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis entidades que o Secretário estava procurando;</p><p>`  `3.a.6 O Secretário seleciona a Entidade que está procurando.</p><p>`  `3.a.7 Retorna para o passo 6.</p><p>7.a Dados inválidos foram fornecidos</p><p>`  `7.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;</p><p>`  `7.a.2 Retorna para o passo 2.</p><p>7.b Dados obrigatórios não foram fornecidos</p><p>`  `7.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;</p><p>`  `7.b.2 Retorna para o passo 2.</p>|
|Pós-condições||
|Requisitos não-funcionais relacionados|<p>E1-1. Usabilidade</p><p>E1-2. Integridade de Dados</p>|

---

<br>

|Caso de Uso|E12 - Buscar Entidade|
| :- | :- |
|Descrição|Pesquisa por entidades cadastradas no sistema|
|Ator(es)|Secretário|
|Prioridade|Alta|
|Risco|Baixo|
|Pré-condições / Suposições|<p>1. Já existem entidades cadastradas no sistema;</p><p>2. O secretário já sabe qual entidade vai buscar e algumas dados sobre ela;</p><p>3. O secretário está com o sistema iniciado na tela principal.</p>|
|Trigger|O Secretário necessita dos dados de uma entidade; Atualização de entidade;|
|Fluxo de Eventos|<p>1. O Secretário seleciona a opção “Pesquisar Entidades” no sistema;</p><p>2. O Sistema exibe a tela de busca de entidades;</p><p>3. O Secretário fornece ao sistema os dados que ele já sabe sobre a entidade;</p><p>4. O Secretário seleciona a opção “Buscar”;</p><p>5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis entidadees que o Secretário estava procurando.</p>|
|Fluxo Alternativo|<p>4.a O Sistema não encontrou nenhuma Entidade com os dados informados</p><p>`  `4.a.1 O Sistema informa que nenhuma Entidade foi encontrada com os dados fornecidos;</p><p>`  `4.a.2 Retorna para o passo 2.</p>|
|Pós-condições||
|Requisitos não-funcionais relacionados|<p>E1-1. Performance</p>|