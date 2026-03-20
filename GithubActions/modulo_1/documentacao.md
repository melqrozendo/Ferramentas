DevOps com CI/CD e github actions: 
video Aula: https://www.youtube.com/watch?v=W_Fhjmsq7hU
Aula de criar pipelines: https://www.youtube.com/watch?v=cmv8XjvfQZ4
Documentacao online: https://docs.github.com/pt/actions

1-Estrutura do DevOps: Test/Build/Deploy
-Realizamos Testes seja na mão ou automaticos;
-Realizamos o processo de Build (preparar as coisas que iremos subir do projeto)
-Realizamos o Deploy (publicamos os arquivos separados)

Continuos Integration (CI):  Um conceito do Devops
Funcionamento: Desenvolvedores realizam commits em um repositorio, nessas plataformas existe
a disponibilidade de servidores CI que ficam ouvindo o que esta chegando dos commits realizados
onde quando configurado nos avisa se 'Deu bom' ou 'Deu ruim'.

2-Como implementar integração continua?
Podemos fazer isso atraves do github Actions
-Como o github actions funciona?
# Workflow: é um fluxo de trabalho (ou seja, um script onde definimos o que vai acontecer dentro de nossa integracao continua)
# Arquivo .yml: onde nos estruturamos o Workflow

## Name: Nome do workflow
## On: Gatilhos (por exemplo de um push) para que o workflow seja executado
## Jobs: Define o que será executado. Podemos ter vários jobs, que executam de maneira paralela
### --Steps: Cada job é composto de varios steps, que podem executar comandos de terminal, scripts de npm, outros workflows de GH Actions, etc;
-------: Podemos ter vários steps, que executam de maneira cocncorrente (um executado e só depois o proximo é excecutado)

3-Instalar a extensao do github Actions

4-Iniciar um projeto
### npm init -y

5-No arquivo package.json vamos adicionar alguns scripts
"scripts": {
    "test": "echo \"Tests running...\"",
    "build": "echo \"Build running...\"",
    "deploy": "echo \"Deploying new build to cloud server...\""
  },

6-Na raiz do projeto vamos criar uma pasta .github\workflows\main.yml

7-No jobs, vamos configurar a maquina em que a aplicação vai rodar, definindo o container
do Sistema Operacional (no linux x1, windows x2, macos x10)

8-comandos de run:
npm install: vai subir as versoes atualizadas das dependencioas da aplicação, por isso, utilizamos
o npm ci;

9-Quando fazemos o push para o nosso repositorio no github ele já vai ativar o workflow do Action

***PREFIXOS DE GIT FLOW***
O "prefixo" de uma branch é uma convenção de nomenclatura usada para organizar o fluxo de trabalho em equipe. Eles servem para que qualquer pessoa (ou ferramenta de automação) saiba exatamente o que aquela branch faz antes mesmo de olhar o código.

Geralmente, o formato segue o padrão: tipo/descricao-curta.

1. Prefixos mais comuns (Padrão Git Flow)

Aqui estão os prefixos que você encontrará em 90% dos projetos profissionais:

    feature/: Usado para o desenvolvimento de novas funcionalidades.

        Exemplo: feature/login-social

    bugfix/ ou fix/: Usado para corrigir erros em ambiente de desenvolvimento.

        Exemplo: fix/erro-calculo-frete

    hotfix/: Reservado para correções críticas que precisam ir direto para produção (geralmente vindo da branch main).

        Exemplo: hotfix/vazamento-dados

    docs/: Mudanças apenas na documentação (README, arquivos Markdown).

        Exemplo: docs/instrucoes-docker

    refactor/: Melhoria no código que não altera a funcionalidade (limpeza de código).

        Exemplo: refactor/limpar-index-js

    test/: Criação ou alteração de testes unitários ou de integração.

        Exemplo: test/validacao-usuario

2. Por que usar prefixos?

O uso de prefixos ajuda na organização visual e na automação do CI/CD (Integração e Entrega Contínua).

    Scannability: No terminal ou no GitHub, você consegue filtrar rapidamente o que é erro e o que é novidade.

    Automação: Você pode configurar o Docker ou o Jenkins para rodar testes específicos apenas em branches que começam com feature/.

    Hierarquia: No Git, o uso da barra / cria uma estrutura de "pastas" em muitos programas de interface gráfica (como o GitKraken ou VS Code), agrupando as branches.

3. Exemplo Prático de Criação

Se você for começar a trabalhar no erro da variável port que vimos no seu index.js, o comando ideal seria:

#### git checkout -b fix/corrigir-porta-servidor