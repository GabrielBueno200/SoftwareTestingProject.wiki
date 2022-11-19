## 1. Testes de Casos de Uso

<p align="justify">Nesta página serão especificados os testes de caso de uso a serem realizados, incluindo tabela de cenários, tabela de decisão e roteiro de teste.</p>


### 1.1 - E1: Adicionar Aluno

#### 1.1.1 - Tabela de Cenários

<table>
<thead>
  <tr>
    <th>Cenários</th>
    <th colspan="2">Sequência de Fluxos</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Cenário 01</td>
    <td>Fluxo principal</td>
    <td></td>
  </tr>
  <tr>
    <td>Cenário 02</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 4.a</td>
  </tr>
  <tr>
    <td>Cenário 03</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 4.b</td>
  </tr>
</tbody>
</table>

#### 1.1.2 - Tabela de Decisão

<table>
<thead>
  <tr>
    <th colspan="4">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
    <td>03</td>
  </tr>
  <tr>
    <td>Registro Cbj</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Não preenchido</td>
  </tr>
  <tr>
    <td>Nome</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Válido</td>
  </tr>
  <tr>
    <td>CPF</td>
    <td>Válido</td>
    <td>Inválido</td>
    <td>Não preenchido</td>
  </tr>
  <tr>
    <td>RG</td>
    <td>Válido</td>
    <td>Inválido</td>
    <td>Válido</td>
  </tr>
  <tr>
    <td>Órgão Emissor</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Válido</td>
  </tr>
  <tr>
    <td>E-mail</td>
    <td>Válido</td>
    <td>Inválido</td>
    <td>Válido</td>
  </tr>
  <tr>
    <td>Data de nascimento</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Válido</td>
  </tr>
  <tr>
    <td>Telefone 1</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Válido</td>
  </tr>
  <tr>
    <td>Telefone 2</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Válido</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>Cadastrado<br>Emite carteira de filiado.</td>
    <td>Erro: dados inválidos<br>Solicita que os dados inválidos sejam corrigidos.</td>
    <td>Erro: dados obrigatórios faltantes<br>Solicita que os dados obrigatórios sejam preenchidos.</td>
  </tr>
</tbody>
</table>

#### 1.1.3 - Roteiro de Teste

##### 1.1.3.1 - Cenário 01

1. Assegurar que o sistema esteja iniciado na tela principal.
2. Assegurar que o aluno não tenha sido cadastrado previamente.
3. Selecionar a opção "Cadastrar Aluno"
4. Após exibir a tela de cadastro de aluno:
    * Verificar se os campos estão vazios
    * Preencher o campo "Registro CBJ" = 1123
    * Preencher o campo "Nome" = Carlos Araújo
    * Preencher o campo "CPF" = 421.400.500-70
    * Preencher o campo "RG" = 50.057.060-7
    * Preencher o campo "Órgão Emissor" = SSP
    * Preencher o campo "E-mail" = carlos.araujo@hotmail.com
    * Preencher o campo "Data de nascimento" = 05/03/1986
    * Preencher o campo "Telefone 1" = (94) 2576-4833
    * Preencher o campo "Telefone 2" = (79) 2717-5668
    * Selecionar a opção "Confirmar cadastro"
4. Verificar se foi retornada uma mensagem confirmando a filiação do aluno e fornecendo o seu número de filiado.

##### 1.1.3.2 - Cenário 02

1. Assegurar que o sistema esteja iniciado na tela principal.
2. Selecionar a opção "Cadastrar Aluno"
3. Após exibir a tela de cadastro de aluno:
    * Verificar se os campos estão vazios
    * Preencher o campo "Registro CBJ" = 1123
    * Preencher o campo "Nome" = Carlos Araújo
    * Preencher o campo "CPF" = 42040.500-70
    * Preencher o campo "RG" = 50057.060-7
    * Preencher o campo "Órgão Emissor" = SSP
    * Preencher o campo "E-mail" = 123carlos.araujo@hotmail
    * Preencher o campo "Data de nascimento" = 05/03/1986
    * Preencher o campo "Telefone 1" = (94) 2576-4833
    * Preencher o campo "Telefone 2" = (79) 2717-5668
    * Selecionar a opção "Confirmar cadastro"
4. Verificar se foi retornada uma mensagem informando que dados inválidos foram inseridos e que é preciso corrigi-los.


##### 1.1.3.3 - Cenário 03


1. Assegurar que o sistema esteja iniciado na tela principal.
2. Selecionar a opção "Cadastrar Aluno"
3. Após exibir a tela de cadastro de aluno:
    * Verificar se os campos estão vazios
    * Manter vazio o campo "Registro CBJ" = ""
    * Preencher o campo "Nome" = Carlos Araújo
    * Manter vazio o campo "CPF" = ""
    * Preencher o campo "RG" = 50057.060-7
    * Preencher o campo "Órgão Emissor" = SSP
    * Preencher o campo "E-mail" = 123carlos.araujo@hotmail
    * Preencher o campo "Data de nascimento" = 05/03/1986
    * Preencher o campo "Telefone 1" = (94) 2576-4833
    * Preencher o campo "Telefone 2" = (79) 2717-5668
    * Selecionar a opção "Confirmar cadastro"
4. Verificar se foi retornada uma mensagem informando que dados obrigatórios não foram fornecidos e que eles precisam ser preenchidos.

### 1.2 - E4: Buscar Aluno

#### 1.2.1 - Tabela de Cenários

<table>
<thead>
  <tr>
    <th>Cenários</th>
    <th colspan="2">Sequência de Fluxos</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Cenário 01</td>
    <td>Fluxo principal</td>
    <td></td>
  </tr>
  <tr>
    <td>Cenário 02</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 4.a</td>
  </tr>
</tbody>
</table>

#### 1.2.2 - Tabela de Decisão

<table>
<thead>
  <tr>
    <th colspan="3">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
  </tr>
  <tr>
    <td>Registro Cbj</td>
    <td>Não preenchido</td>
    <td>Não Preenchido</td>
  </tr>
  <tr>
    <td>Nome</td>
    <td>Preenchido</td>
    <td>Preenchido</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>Retorna lista de possíveis alunos procurados.</td>
    <td>Erro: Nenhum aluno foi encontrado com os dados informados
  </tr>
</tbody>
</table>

#### 1.2.3 - Roteiro de Teste

Considerar nos roteiros de teste desse caso de uso que apenas o aluno abaixo está cadastrado:
   * Nome: José da Silva
   * Registro Cbj: 1123
   * CPF: 421.400.500-70
   * E-mail: jose.silva@hotmail.com
   * RG: 38.573.379-3
   * Órgão Expedidor: SSP
   * Data de Nascimento: 15/01/1992
   * Telefone 1: (11) 2784-1150
   * Telefone 2: (11) 2785-1130

##### 1.2.3.1 - Cenário 01


1. Assegurar que o sistema esteja iniciado na tela principal.
2. Assegurar que o aluno tenha sido cadastrado previamente.
3. Selecionar a opção "Buscar Aluno"
4. Após exibir a tela de busca de aluno:
    * Verificar se os campos estão vazios
    * Manter vazio o campo "Registro Cbj" = ""
    * Preencher o campo "Nome" = José da Silva
    * Selecionar a opção "Buscar"
5. Verificar se foi retornada uma lista de possíveis alunos procurados.

##### 1.2.3.2 - Cenário 02

1. Assegurar que o sistema esteja iniciado na tela principal.
2. Selecionar a opção "Buscar Aluno"
3. Após exibir a tela de busca de aluno:
    * Verificar se os campos estão vazios
    * Manter vazio o campo "Registro CBJ" = ""
    * Preencher o campo "Nome" = Joaquim Mendes
    * Selecionar a opção "Buscar"
4. Verificar se foi retornada uma mensagem informando que não foram encontrados alunos com os dados fornecidos.

<br>

---

<br>

### 1.3 - E2: Atualizar Aluno

#### 1.3.1 - Tabela de Cenários

<table>
<thead>
  <tr>
    <th>Cenários</th>
    <th colspan="4">Sequência de Fluxos</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Cenário 01</td>
    <td>Fluxo principal</td>
    <td></td>
    <!--<td></td>-->
  </tr>
  <tr>
    <td>Cenário 02</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 3.a</td>
    <!--<td></td>-->
  </tr>
  <tr>
    <td>Cenário 03</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 6.a</td>
    <!--<td></td>-->
  </tr>
  <tr>
    <td>Cenário 04</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 6.b</td>
    <!--<td></td>
  </tr>
  <!--<tr>
    <td>Cenário 05</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 3.a</td>
    <td>Fluxo alternativo 6.a</td>
  </tr>
  <tr>
    <td>Cenário 06</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 3.a</td>
    <td>Fluxo alternativo 6.b</td>
  </tr>-->
</tbody>
</table>

#### 1.3.2 - Tabela de Decisão

<table>
<thead>
  <tr>
    <th colspan="7">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
    <td>03</td>
    <td>04</td>
    <!--<td>05</td>
    <td>06</td>-->
  </tr>
  <tr>
    <td>Registro Cbj</td>
    <td>Válido</td>
    <td>Não preenchido</td>
    <td>Válido</td>
    <td>Válido</td>
    <!--<td>Não preenchido</td>
    <td>Não preenchido</td>-->
  </tr>
  <tr>
    <td>Nome</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Inválido</td>
    <td>Não preenchido</td>
    <!--<td>Inválido</td>
    <td>Não preenchido</td>-->
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>Atualizado</td>
    <td>Atualizado</td>
    <td>Erro: dados inválidos<br>Solicita que os dados inválidos sejam corrigidos.</td>
    <td>Erro: dados obrigatórios faltantes<br>Solicita que os dados obrigatórios sejam preenchidos.</td>
    <!--<td>Erro: dados inválidos<br>Solicita que os dados inválidos sejam corrigidos.</td>
    <td>Erro: dados obrigatórios faltantes<br>Solicita que os dados obrigatórios sejam preenchidos.</td>-->
  </tr>
</tbody>
</table>

#### 1.3.3 - Roteiro de Teste

Considerar nos roteiros de teste desse caso de uso que apenas o aluno abaixo está cadastrado:
   * Nome: José da Silva
   * Registro Cbj: 1123
   * CPF: 421.400.500-70
   * E-mail: jose.silva@hotmail.com
   * RG: 38.573.379-3
   * Órgão Expedidor: SSP
   * Data de Nascimento: 15/01/1992
   * Telefone 1: (11) 2784-1150
   * Telefone 2: (11) 2785-1130

##### 1.3.3.1 - Cenário 01

1. Assegurar que o sistema esteja iniciado na tela principal.
2. Assegurar que o aluno tenha sido cadastrado previamente.
3. Selecionar a opção "Atualizar Aluno"
4. Após exibir a tela de atualização de aluno:
     * Verificar se o campo "Registro Cbj" não está preenchido
     * Preencher o campo "Registro Cbj" = 1123
     * Verificar se foram retornados os dados do aluno José da Silva
     * Atualizar o registro do aluno fornecendo os novos dados:
         * Preencher o campo "Nome" = José da Silva Oliveira
     * Selecionar a opção "Atualizar Dados"
5. Verificar se foi retornada uma mensagem confirmando a atualização dos dados do aluno.

##### 1.3.3.2 - Cenário 02

1. Assegurar que o sistema esteja iniciado na tela principal.
2. Assegurar que o aluno tenha sido cadastrado previamente.
3. Selecionar a opção "Atualizar Aluno"
4. Após exibir a tela de atualização de aluno:
    * Verificar se o campo de número de registro do aluno não está preenchido
    * Selecionar a opção "Procurar Aluno"
    * Após exibir a tela de busca de aluno:
        * Verificar se os campos estão vazios
        * Preencher o campo "Nome" = José da Silva
        * Selecionar a opção "Buscar"
        * Verificar se o aluno José da Silva consta na lista de possíveis alunos retornada
        * Selecionar o aluno José da Silva
    * Após exibir a tela de atualização do aluno:
        * Verificar se foram retornados os dados do aluno José da Silva
        * Atualizar o registro do aluno fornecendo os dados atualizados:
            * Preencher o campo "Nome" = Jose da Silva Oliveira
    * Selecionar a opção "Atualizar Dados"
5. Verificar se foi retornada uma mensagem confirmando a atualização dos dados do aluno.

##### 1.3.3.3 - Cenário 03

1. Assegurar que o sistema esteja iniciado na tela principal.
2. Assegurar que o aluno tenha sido cadastrado previamente.
3. Selecionar a opção "Atualizar Aluno"
4. Após exibir a tela de atualização de aluno:
     * Verificar se o campo "Registro Cbj" não está preenchido
     * Preencher o campo "Registro Cbj" = 1123
     * Verificar se foram retornados os dados do aluno José da Silva
     * Atualizar o registro do aluno fornecendo os novos dados:
         * Preencher o campo "Nome" = "$Joao 123"
     * Selecionar a opção "Atualizar Dados"
5. Verificar se foi retornada uma mensagem informando que foram fornecidos dados inválidos e que eles precisam ser corrigidos.

##### 1.3.3.4 - Cenário 04

1. Assegurar que o sistema esteja iniciado na tela principal.
2. Assegurar que o aluno tenha sido cadastrado previamente.
3. Selecionar a opção "Atualizar Aluno"
4. Após exibir a tela de atualização de aluno:
     * Verificar se o campo "Registro Cbj" não está preenchido
     * Preencher o campo "Registro Cbj" = 1123
     * Verificar se foram retornados os dados do aluno José da Silva
     * Atualizar o registro do aluno fornecendo os novos dados:
         * Deixar vazio o campo "Nome" = ""
     * Selecionar a opção "Atualizar Dados"
5. Verificar se foi retornada uma mensagem informando que dados obrigatórios não foram fornecidos e que eles precisam ser preenchidos.

<!--
##### 1.3.3.5 - Cenário 05

1. Assegurar que o sistema esteja iniciado na tela principal.
2. Assegurar que o aluno tenha sido cadastrado previamente.
3. Selecionar a opção "Atualizar Aluno"
4. Após exibir a tela de atualização de aluno:
     * Verificar se o campo de número de registro do aluno não está preenchido
     * Selecionar a opção "Procurar Aluno"
     * Após exibir a tela de busca de aluno:
         * Verificar se os campos estão vazios
         * Preencher o campo "Nome" = José da Silva
         * Selecionar a opção "Buscar"
         * Verificar se o aluno José da Silva consta na lista de possíveis alunos retornada
         * Selecionar o aluno José da Silva
     * Após exibir a tela de atualização do aluno:
         * Verificar se foram retornados os dados do aluno José da Silva
         * Atualizar o registro do aluno fornecendo os dados atualizados:
             * Preencher o campo "Nome" = $Joao 123
     * Selecionar a opção "Atualizar Dados"
5. Verificar se foi retornada uma mensagem informando que foram fornecidos dados inválidos e que eles precisam ser corrigidos.

##### 1.3.3.6 - Cenário 06

1. Assegurar que o sistema esteja iniciado na tela principal.
2. Assegurar que o aluno tenha sido cadastrado previamente.
3. Selecionar a opção "Atualizar Aluno"
4. Após exibir a tela de atualização de aluno:
    * Verificar se o campo de número de registro do aluno não está preenchido
    * Selecionar a opção "Procurar Aluno"
    * Após exibir a tela de busca de aluno:
        * Verificar se os campos estão vazios
        * Preencher o campo "Nome" = José da Silva
        * Selecionar a opção "Buscar"
        * Verificar se o aluno José da Silva consta na lista de possíveis alunos retornada
        * Selecionar o aluno José da Silva
    * Após exibir a tela de atualização do aluno:
        * Verificar se foram retornados os dados do aluno José da Silva
        * Atualizar o registro do aluno fornecendo os novos dados:
            * Deixar vazio o campo "Nome" = ""
        * Selecionar a opção "Atualizar Dados"
5. Verificar se foi retornada uma mensagem informando que dados obrigatórios não foram fornecidos e que eles precisam ser preenchidos.
-->
<br>

---

<br>

### 1.4 - E5: Adicionar Professor

#### 1.4.1 - Tabela de Cenários

<table>
  <thead>
    <tr>
      <th>Cenários</th>
      <th colspan="2">Sequência de Fluxos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Cenário 01</td>
      <td>Fluxo principal</td>
      <td></td>
      <!--<td></td>-->
    </tr>
    <tr>
      <td>Cenário 02</td>
      <td>Fluxo principal</td>
      <td>Fluxo alternativo 3.a</td>
      <!--<td></td>-->
    </tr>
    <tr>
      <td>Cenário 03</td>
      <td>Fluxo principal</td>
      <td>Fluxo alternativo 6.a</td>
      <!--<td></td>-->
    </tr>
    <tr>
      <td>Cenário 04</td>
      <td>Fluxo principal</td>
      <td>Fluxo alternativo 6.b</td>
      <!--<td></td>-->
    </tr>
    <!--<tr>
      <td>Cenário 05</td>
      <td>Fluxo principal</td>
      <td>Fluxo alternativo 3.a</td>
      <td>Fluxo alternativo 6.a</td>
    </tr>
    <tr>
      <td>Cenário 06</td>
      <td>Fluxo principal</td>
      <td>Fluxo alternativo 3.a</td>
      <td>Fluxo alternativo 6.b</td>
    </tr>-->
  </tbody>
</table>

#### 1.4.2 - Tabela de Decisão

<table>
<thead>
  <tr>
    <th colspan="2">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
    <td>03</td>
    <td>04</td>
    <!--<td>05</td>
    <td>06</td>-->
  </tr>
  <tr>
    <td>Professor já possui registro como aluno</td>
    <td>Sim</td>
    <td>Não</td>
    <td>Sim</td>
    <td>Sim</td>
    <!--<td>Não</td>
    <td>Não</td>-->
  </tr>
 <tr>
    <td>Registro Cbj</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Não preenchido</td>
    <!--<td>Válido</td>
    <td>Não preenchido</td>-->
  </tr>
  <tr>
    <td>Nome</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Inválido</td>
    <td>Válido</td>
    <!--<td>Inválido</td>
    <td>Válido</td>-->
  </tr>
  <tr>
    <td>CPF</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Inválido</td>
    <td>Não preenchido</td>
    <!--<td>Inválido</td>
    <td>Não preenchido</td>-->
  </tr>
  <tr>
    <td>RG</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Inválido</td>
    <td>Válido</td>
    <!--<td>Inválido</td>
    <td>Válido</td>-->
  </tr>
  <tr>
    <td>Órgão Emissor</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Válido</td>
    <!--<td>Válido</td>
    <td>Válido</td>-->
  </tr>
  <tr>
    <td>E-mail</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Válido</td>
    <!--<td>Válido</td>
    <td>Válido</td>-->
  </tr>
  <tr>
    <td>Data de nascimento</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Válido</td>
    <!--<td>Válido</td>
    <td>Válido</td>-->
  </tr>
  <tr>
    <td>Telefone 1</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Válido</td>
    <!--<td>Válido</td>
    <td>Válido</td>-->
  </tr>
  <tr>
    <td>Telefone 2</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Válido</td>
    <!--<td>Válido</td>
    <td>Válido</td>-->
  </tr>
  <tr>
    <td>Telefone 2</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Válido</td>
    <!--<td>Válido</td>
    <td>Válido</td>-->
  </tr>
  <tr>
    <td>Entidades</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Válido</td>
    <!--<td>Válido</td>
    <td>Válido</td>-->
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>Cadastrado</td>
    <td>Cadastrado</td>
    <td>Erro: dados inválidos<br>Solicita que os dados inválidos sejam corrigidos.</td>
    <td>Erro: dados obrigatórios faltantes<br>Solicita que os dados obrigatórios sejam preenchidos.</td>
    <!--<td>Erro: dados inválidos<br>Solicita que os dados inválidos sejam corrigidos.</td>
    <td>Erro: dados obrigatórios faltantes<br>Solicita que os dados obrigatórios sejam preenchidos.</td>-->
  </tr>
</tbody>
</table>

#### 1.4.3 - Roteiro de Teste

Considerar nos roteiros de teste desse caso de uso que:
1. Apenas o aluno abaixo está cadastrado:
   * Nome: Reginaldo Borba
   * Registro Cbj: 1532
   * CPF: 373.229.570-24
   * E-mail: reginaldo.borba@gmail.com
   * RG: 34.497.982-9
   * Órgão Expedidor: SSP
   * Data de Nascimento: 20/05/1976
   * Telefone 1: (95) 2249-1294
   * Telefone 2: (98) 3422-5862
2. Apenas a entidade abaixo está cadastrada
   * Nome: Escola de Judô de SP
   * CNPJ: 53.557.364/0001-33
   * Fone 1: (88) 2236-7495
   * Fone 2: (62) 2873-3737

##### 1.4.3.1 - Cenário 01
1. Assegurar que o sistema esteja iniciado na tela principal.
2. Assegurar que o professor não tenha sido cadastrado previamente.
3. Selecionar a opção "Cadastrar Professor"
2. Após exibir a tela de cadastro de professor:
    * Verificar se foi retornada uma mensagem de confirmação perguntando se o professor já possui registro de aluno
    * Confirmar a mensagem retornada selecionando a opção "Sim"
    * Selecionar a opção "Buscar Aluno"
    * Após exibir a tela de busca de aluno:
        * Verificar se os campos estão vazios
        * Preencher o campo "Nome" = Reginaldo Borba
        * Selecionar a opção "Buscar"
        * Verificar se o aluno Reginaldo Borba consta na lista de possíveis alunos retornada
        * Selecionar o aluno Reginaldo Borba
    * Após exibir a tela de cadastro de professor:
        * Verificar se os campos estão atualizados com os dados do aluno a ser promovido a professor
        * Selecionar as entidades em que o professor ministra aulas = Escola de Judô de SP
        * Selecionar a opção "Confirmar Cadastro"
3. Verificar se foi confirmado o cadastro do professor e se o seu número de filiado foi fornecido.

##### 1.4.3.2 - Cenário 02
1. Assegurar que o sistema esteja iniciado na tela principal.
2. Assegurar que o professor não tenha sido cadastrado previamente.
3. Selecionar a opção "Cadastrar Professor"
2. Após exibir a tela de cadastro de professor:
    * Verificar se os campos estão vazios
    * Verificar se foi retornada uma mensagem de confirmação perguntando se o professor já possui registro de aluno
    * Negar a mensagem retornada selecionando a opção "Não"
    * Preencher o campo "Registro CBJ" = 1583
    * Preencher o campo "Nome" = Leandro Souza
    * Preencher o campo "CPF" = 869.559.830-67
    * Preencher o campo "RG" = 12.405.733-0
    * Preencher o campo "Órgão Emissor" = SSP
    * Preencher o campo "E-mail" = leandro.souza@gmail.com
    * Preencher o campo "Data de nascimento" = 20/05/2002
    * Preencher o campo "Telefone 1" = (65) 2736-1335
    * Preencher o campo "Telefone 2" = (99) 3566-8584
    * Selecionar as entidades em que o professor ministra aulas = Escola de Judô de SP
    * Selecionar a opção "Confirmar cadastro"
3. Verificar se foi confirmado o cadastro do professor e se o seu número de filiado foi fornecido.

##### 1.4.3.3 - Cenário 03
1. Assegurar que o sistema esteja iniciado na tela principal.
2. Assegurar que o professor não tenha sido cadastrado previamente.
3. Selecionar a opção "Cadastrar Professor"
2. Após exibir a tela de cadastro de professor:
    * Verificar se os campos estão vazios
    * Verificar se foi retornada uma mensagem de confirmação perguntando se o professor já possui registro de aluno
    * Negar a mensagem retornada selecionando a opção "Não"
    * Preencher o campo "Registro CBJ" = 1583
    * Preencher o campo "Nome" = @L3andro S0uza
    * Preencher o campo "CPF" = 869559.830-67a
    * Preencher o campo "RG" = 12405.7330
    * Preencher o campo "Órgão Emissor" = SSP
    * Preencher o campo "E-mail" = leandro.souza@gmail.com
    * Preencher o campo "Data de nascimento" = 20/05/2002
    * Preencher o campo "Telefone 1" = (65) 2736-1335
    * Preencher o campo "Telefone 2" = (99) 3566-8584
    * Selecionar as entidades em que o professor ministra aulas = Escola de Judô de SP
    * Selecionar a opção "Confirmar cadastro"
3. Verificar se foi retornada uma mensagem informando que dados inválidos foram inseridos e que é preciso corrigi-los.

##### 1.4.3.4 - Cenário 04
1. Assegurar que o sistema esteja iniciado na tela principal.
2. Assegurar que o professor não tenha sido cadastrado previamente.
3. Selecionar a opção "Cadastrar Professor"
2. Após exibir a tela de cadastro de professor:
    * Verificar se os campos estão vazios
    * Verificar se foi retornada uma mensagem de confirmação perguntando se o professor já possui registro de aluno
    * Negar a mensagem retornada selecionando a opção "Não"
    * Manter vazio o campo "Registro CBJ" = ""
    * Preencher o campo "Nome" = @L3andro S0uza
    * Preencher o campo "CPF" = ""
    * Preencher o campo "RG" = 12.405.733-0
    * Preencher o campo "Órgão Emissor" = SSP
    * Preencher o campo "E-mail" = leandro.souza@gmail.com
    * Preencher o campo "Data de nascimento" = 20/05/2002
    * Preencher o campo "Telefone 1" = (65) 2736-1335
    * Preencher o campo "Telefone 2" = (99) 3566-8584
    * Selecionar as entidades em que o professor ministra aulas = Escola de Judô de SP
    * Selecionar a opção "Confirmar cadastro"
3. Verificar se foi retornada uma mensagem informando que dados obrigatórios não foram fornecidos e que eles precisam ser preenchidos.

<!--
#############################################################################################################
1. Assegurar que o professor não tenha sido cadastrado previamente.
2. Executar o teste com professor possuindo registro prévio como aluno e dados válidos:
    * Selecionar a opção "Cadastrar Professor"
    * Selecionar a opção "Buscar Filiados"
    * Verificar se os campos estão vazios
    * Inserir dados já conhecidos do professor
    * Selecionar a opção "Buscar"
    * Verificar se foi retornada uma lista de possíveis professores de acordo com os dados fornecidos
    * Verificar se o professor pesquisado consta na lista retornada
    * Selecionar professor pesquisado
    * Inserir as entidades em que o professor ministra aulas
    * Selecionar a opção "Confirmar Cadastro"
3. Verificar se foi confirmado o cadastro do professor e se o seu número de filiado foi fornecido.

##### 1.4.3.2 - Cenário 02

1. Assegurar que o professor não tenha sido cadastrado previamente.
2. Executar o teste com professor não possuindo registro prévio como aluno e dados válidos:
    * Selecionar opção "Cadastrar Professor"
    * Verificar se os campos estão vazios
    * Inserir dados já conhecidos do professor
    * Selecionar a opção "Confirmar Cadastro"
3. Verificar se foi confirmado o cadastro do professor e se o seu número de filiado foi fornecido.

##### 1.4.3.3 - Cenário 03

1. Assegurar que o professor não tenha sido cadastrado previamente.
2. Executar o teste com professor possuindo registro prévio como aluno e dados válidos:
    * Selecionar opção "Cadastrar Professor"
    * Selecionar opção "Buscar Filiados"
    * Verificar se os campos estão vazios
    * Inserir dados conhecidos sobre professor
    * Selecionar opção "Buscar"
3. Verificar se foi informado que não foi encontrado nenhum aluno com os dados fornecidos

##### 1.4.3.4 - Cenário 04

A)

1. Assegurar que o professor não tenha sido cadastrado previamente.
2. Executar o teste com professor possuindo registro prévio como aluno e dados inválidos:
    * Selecionar opção "Cadastrar Professor"
    * Selecionar opção "Buscar Filiados"
    * Verificar se os campos estão vazios
    * Inserir dados já conhecidos do professor
    * Selecionar opção "Buscar"
    * Verificar se foi retornada uma lista de possíveis professores de acordo com os dados fornecidos
    * Verificar se o professor pesquisado consta na lista retornada
    * Selecionar professor pesquisado
    * Clicar no botão de "Confirmar Cadastro"
3. Verificar se o sistema informa que dados inválidos foram fornecidos. <br> O sistema retorna à tela de cadastro de professores.

B)

1. Assegurar que o professor não tenha sido cadastrado previamente.
2. Executar o teste com professor não possuindo registro prévio como aluno e dados inválidos:
    * Selecionar opção "Cadastrar Professor"
    * Verificar se os campos estão vazios
    * Inserir dados do professor
    * Selecionar opção "Confirmar Cadastro"
3. Verificar se o sistema informa que dados inválidos foram fornecidos. <br> O sistema retorna à tela de cadastro de professores.

##### 1.4.3.5 - Cenário 05

1. Assegurar que o secretário está na tela inicial do sistema.
2. Executar o teste com professor possuindo registro prévio como aluno e com dados obrigatórios faltantes:
    * Selecionar opção "Cadastrar Professor"
    * Selecionar opção "Buscar Filiados"
    * Verificar se os campos estão vazios
    * Inserir dados conhecidos sobre professor
    * Selecionar opção "Buscar"
    * Verificar se o professor pesquisado consta na lista retornada pelo sistema
    * Selecionar professor pesquisado
    * Não preencher campos obrigatórios
    * Selecionar op~]a "Confirmar Cadastro"
3. Verificar se o sistema informa que dados obrigatórios não foram fornecidos.

B)

1. Assegurar que o secretário está na tela inicial do sistema.
2. Executar o teste com professor não possuindo registro prévio como aluno e com dados obrigatórios faltantes:
    * Selecionar opção "Cadastrar Professor"
    * Verificar se os campos estão vazios
    * Inserir dados do professor
    * Selecionar opção "Confirmar Cadastro"
3. Verificar se o sistema informa que dados inválidos foram fornecidos.

<br>

---
#############################################################################################################
-->

<br>

### 1.5 - E5: Buscar Professor

#### 1.5.1 - Tabela de Cenários

<table>
<thead>
  <tr>
    <th>Cenários</th>
    <th colspan="2">Sequência de Fluxos</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Cenário 01</td>
    <td>Fluxo principal</td>
    <td></td>
  </tr>
  <tr>
    <td>Cenário 02</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 4.a</td>
  </tr>
</tbody>
</table>

#### 1.5.2 - Tabela de Decisão

<table>
<thead>
  <tr>
    <th colspan="3">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
  </tr>
  <tr>
    <td>Dados informados</td>
    <td>Encontrados</td>
    <td>Não encontrados</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>O sistema retorna uma lista de professores.</td>
    <td>Erro: O Sistema informa que nenhum professor foi encontrado com os dados fornecidos.<br>O sistema retorna à tela de "Busca de professores".</td>
  </tr>
</tbody>
</table>

#### 1.5.3 - Roteiro de Teste

##### 1.5.3.1 - Cenário 01

1. Assegurar que o professor tenha sido cadastrado previamente.
2. Executar o teste com dados do professor válidos:
    * Selecionar opção "Pesquisar Professor"
    * Verificar se os campos estão vazios
    * Inserir os dados do professor
    * Selecionar a opção "Buscar"
3. Verificar se foi retornada a lista com possíveis professores.

##### 1.6.3.2 - Cenário 02

1. Assegurar que o professor não tenha sido cadastrado previamente.
2. Executar o teste com dados do professor não cadastrado:
    * Selecionar a opção "Pesquisar Professor"
    * Verificar se os campos estão vazios
    * Inserir os dados do professor 
    * Selecionar a opção "Buscar"
3. Verificar se o sistema informa que nenhum professor foi encontrado com os dados fornecidos.

<br>

---

<br>

### 1.6 - E6: Atualizar Professor

#### 1.6.1 - Tabela de Cenários

<table>
<thead>
  <tr>
    <th>Cenários</th>
    <th colspan="2">Sequência de Fluxos</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Cenário 01</td>
    <td>Fluxo principal</td>
    <td></td>
  </tr>
  <tr>
    <td>Cenário 02</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 3.a</td>
  </tr>
  <tr>
    <td>Cenário 03</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 6.a</td>
  </tr>
  <tr>
    <td>Cenário 04</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 6.b</td>
  </tr>
</tbody>
</table>

#### 1.6.2 - Tabela de Decisão

<table>
<thead>
  <tr>
    <th colspan="5">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
    <td>03</td>
    <td>04</td>
  </tr>
  <tr>
    <td>Número de Registro do Professor</td>
    <td>Informado</td>
    <td>Não informado</td>
    <td>Qualquer</td>
    <td>Qualquer</td>
  </tr>
  <tr>
    <td>Dados do Professor</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Inválido</td>
    <td>Faltando</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>Atualizado</td>
    <td>O secretário busca pelo professor.<br>Atualizado. <br></td>
    <td>Erro: O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos.</td>
    <td>Erro: O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos.</td>
  </tr>
</tbody>
</table>

#### 1.6.3 - Roteiro de Teste

##### 1.6.3.1 - Cenário 01

1. Assegurar que o professor esteja cadastrado.
2. Executar o teste com dados do professor válidos e número de registro do professor informado:
    * Selecionar opção "Atualizar Professor"
    * Verificar se o campo de número de registro está vazio
    * Inserir o número de registro do professor
    * Verificar se o professor procurado está correto
    * Inserir os dados atualizados do professor
    * Selecionar a opção "Atualizar Dados"
3. Verificar se o sistema confirma a atualização dos dados do Professor.

##### 1.6.3.2 - Cenário 02

1. Assegurar que o professor esteja cadastrado.
2. Executar o teste com dados do professor válidos e número de registro do professor faltando:
    * Selecionar opção "Atualizar Professor"
    * Clicar em "Procurar Professor"
    * Informar os dados conhecidos do professor
    * Clicar no botão de "Buscar"
    * Verificar se o professor procurado consta na lista retornada
    * Clicar no professor procurado
    * Inserir os dados atualizados do professor
    * Clicar em "Atualizar Dados"
3. Verificar se o sistema confirma a atualização dos dados do Professor.

##### 1.6.3.3 - Cenário 03

1. Assegurar que o professor esteja cadastrado.
2. a)
    Executar o teste com dados do professor inválidos e N° de registro informado:
    * Selecionar opção "Atualizar Professor"
    * Verificar se o campo de número de registro está vazio
    * Inserir o número de registro do professor
    * Verificar se o professor procurado está correto
    * Inserir os dados inválidos atualizando o professor
    * Clicar em "Atualizar Dados"

   b)
   Executar o teste com dados do professor inválidos e N° de registro não informado:
    * Selecionar opção "Atualizar Professor"
    * Clicar em "Procurar Professor"
    * Informar os dados conhecidos do professor
    * Clicar no botão de "Buscar"
    * Verificar se o professor procurado consta na lista retornada
    * Clicar no professor procurado
    * Inserir os dados inválidos atualizando o professor
    * Clicar em "Atualizar Dados"
3. Verificar se o sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos. <br> O Sistema retorna para a tela de "Atualizar Professor".

##### 1.6.3.4 - Cenário 04

1. Assegurar que o professor esteja cadastrado.
2. a)
    Executar o teste com dados obrigatórios do professor incompletos e número de registro informado:
    * Selecionar opção "Atualizar Professor"
    * Verificar se o campo de número de registro está vazio
    * Inserir o número de registro do professor
    * Verificar se o professor procurado está correto
    * Não preencher campos obrigatórios
    * Clicar em "Atualizar Dados"

   b)
    Executar o teste com dados obrigatórios do professor incompletos e número de registro não informado:
    * Selecionar opção "Atualizar Professor"
    * Clicar em "Procurar Professor"
    * Informar os dados conhecidos do professor
    * Clicar no botão de "Buscar"
    * Verificar se o professor procurado consta na lista retornada
    * Clicar no professor procurado
    * Não preencher campos obrigatórios
    * Clicar em "Atualizar Dados"

3. Verificar se o sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos. <br> O Sistema retorna para a tela de "Atualizar Professor".

<br>

---

<br>


### 1.7 - E9: Adicionar Entidade

#### 1.7.1 - Tabela de Cenários

<table>
<thead>
  <tr>
    <th>Cenários</th>
    <th colspan="2">Sequência de Fluxos</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Cenário 01</td>
    <td>Fluxo principal</td>
    <td></td>
  </tr>
  <tr>
    <td>Cenário 02</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 4.a</td>
  </tr>
  <tr>
    <td>Cenário 03</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 4.b</td>
  </tr>
</tbody>
</table>

#### 1.7.2 - Tabela de Decisão

<table>
<thead>
  <tr>
    <th colspan="4">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
    <td>03</td>
  </tr>
  <tr>
    <td>Dados da Entidade</td>
    <td>Válidos</td>
    <td>Inválidos</td>
    <td>Faltando</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>Cadastrado</td>
    <td>Erro: O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos.</td>
    <td>Erro: O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos.</td>
  </tr>
</tbody>
</table>

#### 1.7.3 - Roteiro de Teste

##### 1.7.3.1 - Cenário 01

1. Assegurar que a entidade não esteja cadastrada.
2. Executar o teste com dados da entidade válidos:
    * Selecionar botão "Cadastrar Entidade"
    * Verificar se os campos estão vazios
    * Inserir os dados válidos de entidade
    * Seleciona a opção “Confirmar Cadastro”
3. Verificar se o sistema confirma o cadastro da Entidade.

##### 1.7.3.2 - Cenário 02

1. Assegurar que a entidade não esteja cadastrada.
2. Executar o teste com dados da entidade inválidos:
    * Selecionar botão "Cadastrar Entidade"
    * Verificar se os campos estão vazios
    * Inserir os dados inválidos de entidade
    * Clicar no botão de "Confirmar cadastro"
3. Verificar se o sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos. <br> O sistema retorna para a tela de "Cadastro de entidades".

##### 1.7.3.3 - Cenário 03

1. Assegurar que a entidade não esteja cadastrada.
2. Executar o teste com dados obrigatórios da entidade incompletos:
    * Selecionar botão "Cadastrar Entidade"
    * Verificar se os campos estão vazios
    * Clicar no botão de "Confirmar cadastro"
3. Verificar se o sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos. <br> O sistema retorna para a tela de "Cadastro de entidades".

<br>

---

<br>


### 1.8 - E12: Buscar Entidade

#### 1.8.1 - Tabela de Cenários

<table>
<thead>
  <tr>
    <th>Cenários</th>
    <th colspan="2">Sequência de Fluxos</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Cenário 01</td>
    <td>Fluxo principal</td>
    <td></td>
  </tr>
  <tr>
    <td>Cenário 02</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 4.a</td>
  </tr>
</tbody>
</table>

#### 1.8.2 - Tabela de Decisão

<table>
<thead>
  <tr>
    <th colspan="3">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
  </tr>
  <tr>
    <td>Dados informados</td>
    <td>Encontrados</td>
    <td>Não encontrados</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>Recebe uma lista de entidades.</td>
    <td>Erro: O sistema informa que nenhuma Entidade foi encontrada com os dados fornecidos. <br> O sistema retorna a tela de "Buscar entidades"</td>
  </tr>
</tbody>
</table>

#### 1.8.3 - Roteiro de Teste

##### 1.8.3.1 - Cenário 01

1. Assegurar que a entidade esteja cadastrado.
2. Executar o teste com dados da entidade válidos:
    * Selecionar a opção "Pesquisar Entidades"
    * Verificar se os campos estão vazios
    * Inserir os dados conhecidos sobre entidade
    * Clicar no botão de "Buscar"
3. Verificar se o sistema retorna uma lista de entidades.

##### 1.8.3.2 - Cenário 02

1. Assegurar que a entidade não esteja cadastrado.
2. Executar o teste com dados de uma entidade não cadastrada no sistema:
    * Selecionar a opção "Pesquisar Entidades"
    * Verificar se os campos estão vazios
    * Inserir os dados inválidos
    * Clicar no botão de "Buscar"
3. Verificar se o sistema informa que nenhuma Entidade foi encontrada com os dados fornecidos. <br> O sistema retorna a tela de "Buscar entidades".


<br>

---

<br>


### 1.9 - E10: Atualizar Entidade

#### 1.9.1 - Tabela de Cenários

<table>
<thead>
  <tr>
    <th>Cenários</th>
    <th colspan="2">Sequência de Fluxos</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Cenário 01</td>
    <td>Fluxo principal</td>
    <td></td>
  </tr>
  <tr>
    <td>Cenário 02</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 3.a</td>
  </tr>
  <tr>
    <td>Cenário 03</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 6.a</td>
  </tr>
  <tr>
    <td>Cenário 04</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 6.b</td>
  </tr>
</tbody>
</table>

#### 1.9.2 - Tabela de Decisão

<table>
<thead>
  <tr>
    <th colspan="3">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
    <td>03</td>
    <td>04</td>
  </tr>
  <tr>
    <td>Número de registro da Entidade</td>
    <td>Válido</td>
    <td>Faltante</td>
    <td>Qualquer</td>
    <td>Qualquer</td>
  </tr>
  <tr>
    <td>Dados da Entidade</td>
    <td>válido</td>
    <td>válido</td>
    <td>Inválido</td>
    <td>Faltante</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>Atualiza Entidade.</td>
    <td>Atualiza Entidade.</td>
    <td>Erro: O sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos. <br>O sistema retorna à tela de "Atualizar Entidade".</td>
    <td>Erro: O sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos. <br>O sistema retorna à tela de "Atualizar Entidade".</td>
  </tr>
</tbody>
</table>

#### 1.9.3 - Roteiro de Teste

##### 1.9.3.1 - Cenário 01

1. Assegurar que a entidade esteja cadastrada.
2. Executar o teste com dados da entidade válidos e Número de registro da Entidade válido:
    * Seleciona a opção “Atualizar Entidade”
    * Verificar se os campos estão vazios
    * Inserir número de registro da Entidade válido
    * Inserir novos dados da entidade válidos
    * Selecionar opção "Atualizar Dados"
3. Verificar se o sistema confirma a atualização dos dados da Entidade.

##### 1.9.3.2 - Cenário 02

1. Assegurar que a entidade esteja cadastrada.
2. Executar o teste com dados da entidade válidos e Número de registro da Entidade faltante:
    * Seleciona a opção “Atualizar Entidade”
    * Verificar se os campos estão vazios
    * Selecionar opção "Procurar Entidade"
    * Verificar se os campos estão vazios
    * Inserir dados válidos sobre a entidade
    * Selecionar a opção "Buscar"
    * Verificar se a entidade procurada consta na lista retornada pelo sistema
    * Selecionar entidade procurada
    * Inserir novos dados da entidade válidos
    * Selecionar opção "Atualizar Dados"
3. Verificar se o sistema confirma a atualização dos dados da Entidade.

##### 1.9.3.3 - Cenário 03

A)

1. Assegurar que a entidade esteja cadastrada.
2. Executar o teste com dados da entidade inválidos e Número de registro da Entidade válido:
    * Seleciona a opção “Atualizar Entidade”
    * Verificar se os campos estão vazios
    * Inserir número de registro da Entidade válido
    * Inserir novos dados da entidade inválidos
    * Selecionar opção "Atualizar Dados"
3. Verificar se o sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos. <br> O sistema retorna a tela de "Atualizar Entidade"

B)

1. Assegurar que a entidade esteja cadastrada.
2. Executar o teste com dados da entidade inválidos e Número de registro da Entidade faltante:
    * Seleciona a opção “Atualizar Entidade”
    * Verificar se os campos estão vazios
    * Selecionar opção "Procurar Entidade"
    * Verificar se os campos estão vazios
    * Inserir dados válidos sobre a entidade
    * Selecionar a opção "Buscar"
    * Verificar se a entidade procurada consta na lista retornada pelo sistema
    * Selecionar entidade procurada
    * Inserir novos dados da entidade válidos
    * Selecionar opção "Atualizar Dados"
3. Verificar se o sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos. <br> O sistema retorna a tela de "Atualizar Entidade"

##### 1.9.3.4 - Cenário 04

A)

1. Assegurar que a entidade esteja cadastrada.
2. Executar o teste com dados da entidade faltante e Número de registro da Entidade válido:
    * Seleciona a opção “Atualizar Entidade”
    * Verificar se os campos estão vazios
    * Inserir número de registro da Entidade válido
    * Não preencher dados obrigatórios sobre a entidade
    * Selecionar opção "Atualizar Dados"
3. Verificar se o sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos. <br> O sistema retorna a tela de "Atualizar Entidade"

B)

1. Assegurar que a entidade esteja cadastrada.
2. Executar o teste com dados da entidade faltante e Número de registro da Entidade faltante:
    * Seleciona a opção “Atualizar Entidade”
    * Verificar se os campos estão vazios
    * Selecionar opção "Procurar Entidade"
    * Verificar se os campos estão vazios
    * Não preencher dados obrigatórios sobre a entidade
    * Selecionar a opção "Buscar"
    * Verificar se a entidade procurada consta na lista retornada pelo sistema
    * Selecionar entidade procurada
    * Inserir novos dados da entidade válidos
    * Selecionar opção "Atualizar Dados"
3. Verificar se o sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos. <br> O sistema retorna a tela de "Atualizar Entidade"