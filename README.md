# Guia Definitivo sobre GIT e GITHUB

## Preparação Inicial de Versionamento

- 1º Passo - Instalar o GIT => Software de Versionamento
- 2º Passo - Configurar o GIT 
    - git config --global user.name "MeuUsername"
    - git config --global user.email "meu@email.com"
- 3º Passo - Inicar o Repositório dentro do Projeto (.git)
    - git init
- 4º Passo - Sincronizar o GIT com o GITHUB 
    - Criar um repositório no GitHub 
    - git remote add origin "endereço do Repositório"
- 5º Passo - Adicionar Arquivos ao Repositório Local (GIT)
    - git add . ( vai adicionar todos os arquivos ao repositório)
- 6º Passo - Criar a Versão Local
    - git commit -m "meu texto" 
- 7º Passo - Enviar para o GITHUB (nuvem)
    - git push -u origin main
- 8º Passo - Atualizar repositório Local com arquivos da Nuvem
    - git pull
- 9º Passo - Clonar meu Repositório da Nuvem
    - git clone "endereço do Repositório Online"