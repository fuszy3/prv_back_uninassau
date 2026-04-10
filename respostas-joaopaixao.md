## Perguntas (Git e GitHub - básico)
1. Qual a diferença entre `git init` e `git clone`?
## Git init é responsável por iniciar git ao seu repositorio, já o git clone é responsável por copiar o codigo do repositorio dentro da sua pasta. 

2. O que faz o comando `git status`?
## É utilizado para verificar o estado atual do repositorio mostrando quais arquivos foram modificados ou não a area de stage.

3. Para que serve o `git add` antes do `git commit`?
## O git add serve para preparar as modificações que você deseja acresentar no proximo git commit.g

4. Qual a diferença entre `git pull` e `git fetch`?
## O git fetch baixa novas alterações do repositorio remoto sem aplicar as mesmas ao seu código permitindo revisão e alteração. Enquanto git pull baixa essas alterações e já mescla as mesmas automaticamente na sua branch atual. 

5. O que é um branch e por que ele é usado?
## A branch é um cópia de todos os arquivos em um repositorio e serve para você conseguir fazer alterações sem afetar a branch principal.

6. O que é um Pull Request no GitHub?
## É uma solicitação feita para integrar alterações de um código de uma branch para outro. 

7. Explique a diferença entre branch de origem e branch de destino em um PR.
## A diferença entre branch de origem e branch de destino é que a branch de origem é onde os desenvolvedores criam as funcionalidades, alterações e correções e a branch de destino é onde será aplicada a versão final com todas as alterações e revisões feitas.

8. O que acontece se duas pessoas alterarem a mesma linha de um arquivo em branches diferentes?
## O git vai entrar em conflito pois não vai decidir automaticamente qual a versão correta.

9. Para que serve o arquivo `.gitignore`?
## O arquivo .gitignore diz ao git quais arquivos ou pastas ele deve ignorar em um projeto

10. Qual é a função do `README.md` em um projeto?
## É um arquivo de texto utilizado para descrever seu projeto. E informar para os programadores porque seu projeto é util, explicando oque ele faz e quais as ferramentas necessarias para utilizar ele.