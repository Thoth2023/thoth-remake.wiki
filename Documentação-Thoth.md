Welcome to the thoth2.0 wiki!

**Documentação - Regras de Negócio:**
https://thoth-rsl.online/public/docs/mapping/ 

**Thoth Book** (atualizar/criar)
[thoth-rsl.online/guide](https://diegos-personal-organization.gitbook.io/index/)

## Documentação Técnica: 

### Regra Dev uso do Git

1. Crie sempre uma nova branche a partir de **"develop"**
1. **Nomeie a branche** seguindo o seguinte padrão para bug ou feature: `bug/idIssue@Título da tarefa`
1. Após criar a branche, **faça um "GIT PULL" na branch "develop"**, repita essa operação sempre nos dias que for desenvolver;
1. Trabalhe na codificação e implemetação e vá fazendo commits sempre que necessário;
1. **Sempre antes** de executar um "GIT PUSH" e solicitar um PR para "develop", sempre **verifique se não houve atualização no código, executando um "GIT PULL"**, após isso se estiver OK, prossiga com:  `GIT PUSH ORIGIN <nome da branche> `
1. Após o push, solicite um **PR (Pull Request) para "develop"**, o mesmo será aceito após revisão.

### Em caso de atualizações do projeto - (Após Merge em develop)

Após criar a branche e verificar se há alterações/atualizações no código  `git pull develop`,  **caso haja novos arquivos ou alterações**, 
pode ser necessário rodar os comandos abaixo.

**1. Atualizar dependências**
`# composer update` 

Caso de algum erro ao atualizar as dependências, o mais rápido é:
    1.1- deletar a pasta "/vendor/"
    1.2- rodar o comando e reinstalar todas as dependências novamente (se der limpar o cache): 
`# composer install ou composer install --no--cache ` 

**2- Atualizar o banco de dados, caso tenha alterações de DataBase:**

`# php artisan migrate:refresh --seed`

### Desenvolvendo com Livewire na Thoth
* Tutorial passo-a-passo: https://github.com/matheusboeira/tutorial-livewire