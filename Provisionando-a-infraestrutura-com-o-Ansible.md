# Provisionando a Infraestrutura

Podemos utilizar o Terraform para provisionar a infraestrutura, mas nesse caso não é muito legal utiliza-lo por que dependendo da mudança ele irá destruir a instância no EC2 e criar uma nova. E ficar destruindo e subindo máquina o tempo inteiro leva um tempo.
A solução é utilizar o Ansible, que nos permite automatizar a instalação e atualização de aplicativos dentro dos nossos servidores, e também gerenciar algumas configurações, além de ferramentas de entrega continua.

# Pré-requisitos
* Instalar o Ansible;
* Instalar o Python;
* Conta na AWS;
* O arquivo [README.md](http://readme.md/) contém todas as instruções para essas instalações.


# Explicando as configurações Infraestrutura

Primeiro certifique de estar no diretório ``iac-terraform-aws`` do projeto baixado anteriormente.

```sh
$ cd ~/iac-terraform-aws
```
Nesse diretório temos dois arquivos ``host.yml`` e ``playbook.yml`` que são essenciais para o Ansible funcionar.
No ``hosts.yml``, é onde mapeamos os hosts, esse mapeamento é feito por categorias onde uma categoria pode ter um ou mais hosts. Então temos a categoria ``[terraform_ansible]`` e nessa categoria temos o IP público da nossa máquina no EC2. 

Essa categoria é referenciada no arquivo ``playbook.yml``, como veremos mais à frente.

Abra ``playbook.yml`` em seu editor de texto e veja o seu código

```sh
- hosts: terraform_ansible
  tasks:
  - name: criando arquivo index
    copy:
      dest: /home/ubuntu/index.html
      content: <h1>Hello wold!</h1></br></br><h2>Feito com ansible!!!</h2></br></br><h2>Muito legal!!!</h2>

  - name: criando servidor http
    shell:  "nohup busybox httpd -f -p 8080 &"

  - name: Instalando Python3 e virtualenv
    # Para fazer atualização de packages
    apt:
      # Instalação dos packages
      pkg:
      - python3
      - virtualenv
      # para fazer a atualização dos repositórios do gerenciador de packages
      update-cache: yes
    # para executar a tarfa como superusuario sudo
    become: yes

  - name: Ligando Virtualenv e instalando dependencias com pip (Django e Django rest)
    # tarefa do tipo pip. PIP package-management system written in Python
    pip:
      # Ligar virtualenv
      virtualenv: /home/ubuntu/tcc/venv
      # Instalar os packages Django e Django rest
      name:
        - django
        - djangorestframework

  - name: Iniciando Projeto  Django
    shell: '. /home/ubuntu/tcc/venv/bin/activate; django-admin startproject setup /home/ubuntu/tcc/'
    ignore_errors: yes

  - name: Alterando o host do settings
    # Para alterar uma linha em um arquivo
    lineinfile:
      path: /home/ubuntu/tcc/setup/settings.py
      # Expressão a ser alterada
      regexp: 'ALLOWED_HOSTS'
      # Novo valor
      line:   'ALLOWED_HOSTS = ["*"]'
      # senão achar a regexp não irá alterar o arquivo.
      backrefs: yes
```

Esta é uma configuração completa para fazer o provisionamento da instância criada na EC2 com o Ansible, muito simples. As seções a seguir explica cada bloco dessa configuração com mais detalhes.

## Detalhes das configurações do Playbook

## Noções básicas do Playbook:
* ``hosts``: são os hosts gerenciados para executar as tasks. Que no nosso caso é a categoria ``terraform_ansible``criada no arquivo ``hosts.yml``. Ou seja, em qual máquina que nós vamos trabalhar.
* ``tasks``: As tarefas a serem executadas chamando os módulos e passando as opções necessárias.
* ``name``: Uma tarefa específica. Aí a ideia é cada ação que fizemos vai ser uma tarefa nova. Digamos que casa tarefa seja um bloco de comando para executar uma tarefa específica. Por exemplo, executar um comando shell ou criar arquivos de configuração.
* ``become``: indica se a tarefa irá ser executada com o super usuário ``sudo``.
* ``apt``: é para fazer a instalação dos pacotes
* ``pkg``: é a abreviação de pacote.

## Tarefas do nosso Playbook
* Criando arquivo index: Essa tarefa cria um arquivo ``index.html`` na pasta ``/home/ubuntu`` no servidor
* Criando servidor http: Essa tarefa cria um ``servidor http`` para poder acessar o arquivo criado anteriormente pela internet.
* Instalando Python3 e virtualenv: Essa tarefa instala o ``Python3`` e a ``virtalenv``.
* Ligando Virtualenv e instalando dependências com pip (Django e Django rest): Essa tarefa liga a ``virtualenv`` na pasta ``/home/ubuntu/tcc/venv`` e faz a instalação das dependências ``Django`` e ``Django Rest`` na ``virtualenv``.
* Iniciando Projeto Django: Essa tarefa ``ativa a virtualenv`` e cria um ``projeto Django`` na pasta ``/home/ubuntu/tcc/`` de teste.
* Alterando o host do settings do Djanjo: Essa tarefa altera o ``host`` para permite o acesso ao Django de qualquer IP, pois por padrão o Django vem com esse bloqueio. 



