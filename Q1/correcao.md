Correção — Questão 1 (AV1 2026.2)

Nota: 0,7 / 2,0

Erros identificados

1. Chave de configuração incorreta (-0,5)

Executado: git config user.mail deborah.macedo.104@ufrn.edu.br

Problema: A chave correta no Git é user.email. Como o Git aceita chaves personalizadas sem exibir erro, o comando gravou uma variável inválida no .git/config e os commits acabaram usando o e-mail global da máquina em vez do e-mail da UFRN.

Correção:

git config --local user.email "deborah.macedo.104@ufrn.edu.br"
git config --get user.email


2. Resolução do conflito invertida e sem git add (-0,6)

Executado: git checkout --theirs h1.c seguido de git commit -am "c5"

Problema: Estando na branch main durante git merge b1, --ours representa a main (c2) e --theirs representa b1 (c3). Ao usar --theirs, a modificação de c3 foi mantida e a de c2 foi descartada — o oposto do que pedia o enunciado ("ignorar a modificação feita em c3"). Além disso, em conflitos de merge, o arquivo resolvido deve ser explicitamente adicionado ao staging com git add h1.c antes do git commit.

Correção:

git checkout --ours h1.c
git add h1.c
git commit -m "c5"


3. Histórico bruto e arquivos binários pelo PowerShell (-0,2)

Problema: O arquivo de comandos continha comandos com erro de digitação (git mege b1), tentativas repetidas e o desvio de reset. Além disso, o uso de echo >> no PowerShell salvou os arquivos em UTF-16, fazendo o Git tratá-los como binários (Bin) e impedindo a exibição das marcas textuais de conflito (<<<<<<<, =======, >>>>>>>).

Correção: Utilizar o Git Bash (UTF-8 por padrão) e revisar/limpar o .txt antes da entrega.

Pontos positivos

Nenhum ID (hash) de commit foi utilizado diretamente nos comandos (HEAD~1 usado corretamente).

Boa recuperação do passo pulado (c3) utilizando git reset --hard HEAD~1 nas duas branches.

Envio correto das branches (main e b1) e da tag (t1) para o repositório remoto.

Gabarito limpo de referência (Git Bash)

# 1. Configurar e-mail localmente
git config --local user.email "deborah.macedo.104@ufrn.edu.br"

# 2. Commit c1 (main)
echo "AA" > h1.c
echo "BB" > h2.c
git add h1.c h2.c
git commit -m "c1"

# 3. Commit c2 (main)
echo "AA" >> h1.c
git add h1.c
git commit -m "c2"

# 4. Criar branch b1 a partir de c1
git switch -c b1 HEAD~1

# 5. Commit c3 (b1)
echo "AAAA" >> h1.c
git add h1.c
git commit -m "c3"

# 6. Commit c4 (b1)
echo "BB" >> h2.c
git add h2.c
git commit -m "c4"

# 7. Voltar para main e fazer merge de b1 (gera conflito em h1.c)
git switch main
git merge b1

# 8. Resolver conflito ignorando c3 (mantendo a versão da main)
git checkout --ours h1.c
git add h1.c
git commit -m "c5"

# 9. Criar tag t1 no commit de merge
git tag t1

# 10. Enviar branches e tag para o remoto
git push origin main b1
git push origin t1


Checklist para a próxima tentativa

[ ] Abrir o terminal no Git Bash (evitar PowerShell para criação de arquivos).

[ ] Configurar git config --local user.email e validar o autor no primeiro commit com git log -1.

[ ] No conflito estando na main, manter a versão local com --ours (ou editar os marcadores), rodar git add h1.c e só então git commit -m "c5".

[ ] Limpar o arquivo de comandos antes de finalizar.