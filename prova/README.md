# Prova Prática - Git e GitHub (Básico)

## Objetivo
Avaliar se o aluno consegue executar um fluxo básico de trabalho com Git/GitHub e responder perguntas conceituais.

## Regras da prova
Cada aluno deve realizar **todos** os passos abaixo:

1. Criar uma branch a partir da branch `develop`.
2. Criar um novo arquivo com as respostas das perguntas deste README.
3. Executar `git add` e `git commit` com uma mensagem clara.
4. Abrir um Pull Request para a branch `developer` (branch de destino da avaliação).

## Nome da branch
Use o padrão:

`prova/<seu-nome-sobrenome>`

Exemplo:

`prova/joao-silva`

## Arquivo de respostas
Crie um arquivo na raiz do projeto com o nome:

`respostas-<seu-nome-sobrenome>.md`

Exemplo:

`respostas-joao-silva.md`

No arquivo, responda as perguntas mantendo a numeração.

## Perguntas (Git e GitHub - básico)
1. Qual a diferença entre `git init` e `git clone`?
o git clone ele pega o repositorio ja existente e coloca na maquina, enquanto o init ele prepara um novo repositorio na sua maquina do zero
2. O que faz o comando `git status`?
mostra o estado atual do git do que foi alterado 
3. Para que serve o `git add` antes do `git commit`?
ele move as alteracoes feita para o indicie e o commit ele permite com que voce faca anotacoes do que foi feito dentro do script
4. Qual a diferença entre `git pull` e `git fetch`?
git pull ele puxa do repositorio da branch atual enquanto a fetch puxa apenas um repositorio espercifico
5. O que é um branch e por que ele é usado?
para separar as atividades e demandas, por exemplo: main/master e aplicacao definitiva, develop e um clone da master com modificacoes ativas, hotfix para resolver bugs de forma rapida e mandar direto pra main.
6. O que é um Pull Request no GitHub?
pull request serve para visualizar o fork feito por outros colaboradores no seu projeto
7. Explique a diferença entre branch de origem e branch de destino em um PR.
origem e que ja existe no repo original e o pr sao dos colaboradores fizeram e que subiu ou esta em analise para o repo original
8. O que acontece se duas pessoas alterarem a mesma linha de um arquivo em branches diferentes?
vai mostrar uma linha de erro 
9. Para que serve o arquivo `.gitignore`?
para indicar para o git quais arquivos/pastas nao devem ser enviados para repo remoto
10. Qual é a função do `README.md` em um projeto?
para mostrar as instrucoes do projeto e de como funciona 

## Fluxo esperado (resumo)
1. Atualizar branch local `develop`.
2. Criar branch da prova a partir de `develop`.
3. Criar e preencher o arquivo de respostas.
4. Rodar `git add` e `git commit`.
5. Enviar branch para o remoto.
6. Abrir PR para `developer`.

## Critérios de avaliação
A nota será baseada em:

- Execução correta do fluxo Git/GitHub.
- PR aberto corretamente para a branch `developer`.
- Clareza e correção das respostas.
- Organização (nome da branch, nome do arquivo e histórico de commit).

## Observação importante
Para evitar cópia entre alunos, a correção será feita individualmente pelos Pull Requests. Não compartilhe link do seu PR com colegas durante a prova.
