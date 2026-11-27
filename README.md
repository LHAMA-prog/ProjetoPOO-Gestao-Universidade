# Gestão Universitária — Projeto Final de POO

Sistema de **gestão de universidade** desenvolvido em grupo como **Projeto Final da disciplina de Programação Orientada a Objetos (POO)**.
O objetivo do trabalho foi modelar um problema real com orientação a objetos e implementá-lo em Java,
aplicando herança, classes abstratas, polimorfismo, interfaces, composição, agregação, encapsulamento,
exceções customizadas, persistência em arquivo e interface gráfica com `javax.swing`.

O sistema permite que a **Secretaria** gerencie alunos, professores, departamentos, cursos, disciplinas,
turmas, matrículas e notas.

![Tela de Alunos](docs/screenshots/readme/tela_alunos.png)

> Repositório original do grupo: [ordePJoao/gestao_universidade](https://github.com/ordePJoao/gestao_universidade).
> Esta cópia mantém o histórico completo de commits, com a autoria de cada integrante.

## Funcionalidades

* Cadastro, listagem, edição e exclusão de alunos, professores, departamentos, cursos, disciplinas e turmas
* Matrícula acadêmica do aluno gerada automaticamente (ano + curso + número, ex.: `2026BSI4821`)
* Busca de aluno por matrícula, CPF ou nome
* Vínculo de disciplinas a cursos e de professores a departamentos
* Matrícula de alunos em turmas, com controle de vagas
* Lançamento de notas, cálculo de média e situação (aprovado/reprovado)
* Tratamento de erros com exceções customizadas, exibidas em `JOptionPane`
* Salvamento e carregamento automático dos dados (pergunta se deseja salvar ao fechar)

## Tecnologias

* Java 17
* Maven
* Swing (`javax.swing`) e AWT (`java.awt`)
* Serialização nativa (`java.io`)
* JUnit 5 (testes)

## Como executar

Requisitos: JDK 17 ou superior e Maven instalados.

```bash
git clone https://github.com/LHAMA-prog/ProjetoPOO-Gestao-Universidade.git
cd ProjetoPOO-Gestao-Universidade
mvn clean package
java -jar target/gestao-universidade-1.0.jar
```

Para rodar apenas os testes:

```bash
mvn test
```

## Estrutura do projeto

```
src/main/java/br/edu/universidade/
├── Main.java
├── model/          Entidades do domínio (Pessoa, Aluno, Professor, Curso, Turma, Matricula...)
├── persistence/    Salvar e carregar dados
├── exception/      Exceções customizadas
└── view/           Telas Swing
src/test/java/      Testes unitários (JUnit 5)
data/               Arquivo de dados gerado em execução
docs/               UML, casos de uso, relatório e screenshots
```

## Modelagem

* Diagrama de classes: `docs/uml/gestao_universidade - DIAGRAMA DE CLASSES.pdf`
* Diagrama de casos de uso: `docs/uml/casos_de_uso.pdf`

## Conceitos de POO aplicados

* **Herança:** `Pessoa` (abstrata) é a base de `Aluno` e `Professor`
* **Classe abstrata e polimorfismo:** `getIdent()` e `exibirDados()` se comportam de forma diferente em cada subclasse
* **Interfaces:** `Exibivel` (domínio) e `Atualizavel` (telas que recarregam ao abrir a aba)
* **Agregação:** `Universidade`, `Curso` e `Disciplina`; `Departamento` e `Professor`
* **Composição:** `Matricula` e `Avaliacao`
* **Encapsulamento:** atributos privados e coleções devolvidas como listas imutáveis
* **Exceções customizadas:** pacote `exception`, com hierarquia baseada em `UniversidadeException`:
  * `NotaInvalidaException`: nota fora do intervalo de 0.0 a 10.0.
  * `MatriculaDuplicadaException`: aluno já possui vínculo ativo na mesma turma.
  * `TurmaCheiaException`: turma sem vagas disponíveis.
  * `AlunoNaoEncontradoException`: consulta por matrícula não localiza o aluno.
  * `CpfInvalidoException`: prevista para CPF inválido (a conferência dos dígitos verificadores ainda não é aplicada no cadastro).

## Persistência de dados

O sistema usa **serialização binária nativa do Java** (`ObjectOutputStream` e `ObjectInputStream`).

* **Arquivo:** `data/universidade.dat` (gerado em cada máquina e ignorado pelo Git)
* **Objeto raiz:** `Universidade`, que guarda todas as listas e entidades do sistema
* **Regra:** toda classe de modelo implementa `java.io.Serializable` e declara `serialVersionUID`
* **Primeira execução:** se o arquivo não existir, o sistema inicia com uma `Universidade` vazia

## Equipe e organização

Projeto desenvolvido por um grupo de 8 integrantes, com papéis P1 a P8, tasks no GitHub Issues,
uma branch por task (`feature/#N-descricao`) e Pull Requests revisados por outra pessoa antes do merge na `develop`.

Integrantes no GitHub: [@ordePJoao](https://github.com/ordePJoao), [@graziellelaura](https://github.com/graziellelaura),
[@LHAMA-prog](https://github.com/LHAMA-prog), [@Lethicia-almzd](https://github.com/Lethicia-almzd),
[@mouraleticia](https://github.com/mouraleticia), [@luiz-sonoda](https://github.com/luiz-sonoda) e
[@fredcatro](https://github.com/fredcatro).

### Minha participação (P7 — Isac Alves, @LHAMA-prog)

* **Task #15:** esqueleto Swing das telas de Aluno e Professor e menu da tela principal
* **Task #18:** tela principal com uma única instância de `Universidade` compartilhada entre as telas,
  salvar (Ctrl+S, menu e botão), pergunta "deseja salvar?" ao fechar e interface `Atualizavel`
* **Task #19:** telas de Aluno e Professor ligadas ao núcleo: cadastro, listagem em `JTable`,
  edição, exclusão, validações e mensagens de erro em `JOptionPane`

Documentação detalhada da minha parte: [`docs/relatorio/p7_telas_aluno_professor_navegacao.md`](docs/relatorio/p7_telas_aluno_professor_navegacao.md)

![Tela de Turmas](docs/screenshots/readme/tela_turmas.png)
