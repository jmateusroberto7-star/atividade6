# Atividade 6
Projeto desenvolvido para praticar os conceitos fundamentais do Git: branches, commits, merge e resolução de conflitos.
## Oque foi feito
1. Criação do repositório com `git init`
2. Primeiro commit com a estrutura inicial do projeto
3. Criação da branch `rodape`
   - Adicionado um rodapé na página
   - Merge realizado com sucesso sem conflitos

4. Criação da branch `titulo-novo`
 - Alteração do título na branch
- Alteração do mesmo título na branch `main`

5. Merge das branches
 - Ocorreu um conflito, que foi resolvido
  
6. Envio do projeto para o GitHub
   ## Comandos utilizados
   ``bash
   git init
   git add .
    git commit -m "Estrutura inicial"
   git checkout -b rodape
   git add .
   git commit -m "Adiciona rodapé"
   git checkout main
   git merge rodape
   git checkout -b titulo-novo
   git add .
   git commit -m "Muda título na branch"
   git checkout main
   git add.
    commit -m "Muda título na main"
   git merge titulo-novo

   ## Objetivo
   Praticar o fluxo de trabalho com branches,entender como funciona o merge e aprender a resolver conflitos de código.

    ## Autor
   ### Mateus Roberto da Silva

   ## Data de publicação: 11/12/26
    
