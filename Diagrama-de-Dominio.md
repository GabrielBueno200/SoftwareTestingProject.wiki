# Diagrama de Domínio

A imagem abaixo representa o diagrama de domínio do projeto Judocas.

<img src="https://github.com/GabrielBueno200/SoftwareTestingProject/blob/doc/documentos/DiagramasJude/Diagrama%20de%20Dom%C3%ADnio.png">

## Observações

1. No Sistema haverá cadastro de alunos e professores. As duas entidades possuem atributos em comum que foram colocados na classe Filiado.
2. Foi preferido agregação ao invés de herança devido às associações das classes. Um aluno pode ser “promovido” a professor, e nesse caso ele deverá continuar com o mesmo número de filiado. No sistema deverá ser cadastrado um professor, relacionando-o a um filiado (aluno) já cadastrado no sistema. Um professor poderá se associar com várias entidades, enquanto um aluno só pode se associar com uma.