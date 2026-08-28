# Meu Primeiro Projeto
Projeto criado na aula de Git e GitHub por Sandro Amâncio.

## Comandos usados nessa tarefa
## Para verificar se o git está instalado
```bash
$ git --version 
```
## Para ver o que já está configurado
```bash
$ git config --list
```
## Para configurar meus dados
```bash
$ git config --global user.name "Sandro Amancio"
$ git config --global user.email "sandrosa@email.com"
```
## Para apagar a configuração dos meus dados
```bash
$ git config --global user.name "Sandro Amancio"
$ git config --global user.email "sandrosa@email.com"
```
## Para conferir
```bash
$ git config user.name
$ git config user.email
```
## Para inicializar um repositório
```bash
$ git init
```
## Para verificar as mudanças
```bash
$  git status
```
## Para enviar para area de staging
```bash
$  git add arquivo.algumacoisa
```
## Para enviar ao repositório
```bash
$ git commit -m "mensagem" 
```
## Para criar o repositorio principal
```bash
$ git branch -M main
```
## Para vincular o repositório local com o repositorio online
```bash
$ git remote add origin https://github.com/meu-usuario/meu-primeiro-projeto-git-git.git
```
## Para enviar os arquivos locais para o repositório online
```bash
$ git push -u origin main
```
FIM

4. Adicionar para area de staging, enviar para o repositório e enviar para o repositório online
```bash
$ git add README.md
$ git commit -m "Adiciona secao comandos Git no README"
$ git push -u origin melhoria-readme
```