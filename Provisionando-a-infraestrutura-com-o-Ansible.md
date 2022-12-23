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

### Noções básicas do Playbook:
* ``hosts``: são os hosts gerenciados para executar as tasks. Que no nosso caso é a categoria ``terraform_ansible``criada no arquivo ``hosts.yml``. Ou seja, em qual máquina que nós vamos trabalhar.
* ``tasks``: As tarefas a serem executadas chamando os módulos e passando as opções necessárias.
* ``name``: Uma tarefa específica. Aí a ideia é cada ação que fizemos vai ser uma tarefa nova. Digamos que casa tarefa seja um bloco de comando para executar uma tarefa específica. Por exemplo, executar um comando shell ou criar arquivos de configuração.
* ``become``: indica se a tarefa irá ser executada com o super usuário ``sudo``.
* ``apt``: é para fazer a instalação dos pacotes
* ``pkg``: é a abreviação de pacote.

### Tarefas do nosso Playbook
* Criando arquivo index: Essa tarefa cria um arquivo ``index.html`` na pasta ``/home/ubuntu`` no servidor
* Criando servidor http: Essa tarefa cria um ``servidor http`` para poder acessar o arquivo criado anteriormente pela internet.
* Instalando Python3 e virtualenv: Essa tarefa instala o ``Python3`` e a ``virtalenv``.
* Ligando Virtualenv e instalando dependências com pip (Django e Django rest): Essa tarefa liga a ``virtualenv`` na pasta ``/home/ubuntu/tcc/venv`` e faz a instalação das dependências ``Django`` e ``Django Rest`` na ``virtualenv``.
* Iniciando Projeto Django: Essa tarefa ``ativa a virtualenv`` e cria um ``projeto Django`` na pasta ``/home/ubuntu/tcc/`` de teste. Algumas funções específicas de bibliotecas, como a django-admin, não estão presentes nativamente no Ansible, nesses casos podemos utilizar o parâmetro shell: para executar as funções que queremos.
* Alterando o host do settings do Djanjo: Essa tarefa altera o ``host`` para permite o acesso ao Django de qualquer IP, pois por padrão o Django vem com esse bloqueio. 


# Aplicando a configuração na maquina da EC2

Parâmetros do comando ansible-playbook: 
* Qual o playbook que vamos executar, no nosso caso é o ``playbook.yml``. 
* ``-u`` indicar qual o usuário da nossa máquina na EC2 que Ansible irá usar.
* ``--private-key`` indicar qual a chave privada o Ansible irá usar para fazer o acesso a máquina via SSH.
* E por fim, precisamos falar em qual máquina que o Ansible irá aplicar essa configuração. Vamos passar o menos ``-i`` informar o arquivo de hosts de onde ele irá pegar o IP da máquina.

O comando para executar o nosso playblook.yml é:
```sh
   sudo ansible-playbook playbook.yml -u ubuntu --private-key isc-chave-nuvem.pem -i hosts.yml
```

Saída após a execução do comando:
```sh
PLAY [terraform_ansible] *******************************************************************************************

TASK [Gathering Facts] *********************************************************************************************
The authenticity of host '34.222.126.125 (34.222.126.125)' can't be established.
ED25519 key fingerprint is SHA256:FJjOjdbBcsx06AmSTp03IarUqEmpAtDXAkLBXP6hduk.
This key is not known by any other names
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
ok: [34.222.126.125]

TASK [criando arquivo index] ***************************************************************************************
changed: [34.222.126.125]

TASK [criando servidor http] ***************************************************************************************
changed: [34.222.126.125]

TASK [Instalando Python3 e virtualenv] *****************************************************************************
changed: [34.222.126.125]

TASK [Ligando Virtualenv e instalando dependencias com pip (Django e Django rest)] **********************************
changed: [34.222.126.125]

TASK [Iniciando Projeto  Django] ************************************************************************************
changed: [34.222.126.125]

TASK [Alterando o host do settings] *********************************************************************************
changed: [34.222.126.125]

PLAY RECAP **********************************************************************************************************
34.222.126.125             : ok=7    changed=6    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

```
 
# Conferindo o provisionamento na maquina da EC2 

Vamos conferir as instalações na máquina. Para isso, acesse a máquina via SSH (veja instruções aqui), e execute o comando  ``ls``, nós temos a pasta TCC e o arquivo index.html, já é um bom sinal.
```sh
   ~$ ls
   index.html  tcc
```

Vamos ver o que temos aqui dentro da pasta TCC, para isso de o comando ``cd tcc`` e depois o camando ``ls``, temos a nossa virtual env.
```sh
   ~$ cd tcc
   ~/tcc$ ls
manage.py  setup  venv
```

Agora vamos rodar o comando para inicializar a ativar o ambiente virtual do Django
```sh
   ubuntu@ip-172-31-31-135:~/tcc$ . venv/bin/activate
  (venv) ubuntu@ip-172-31-31-135:~/tcc$
```

Com o ambiente virtual ativado, pode executar o comando para ver os módulos que foram instalados no venv
```sh
   (venv) ubuntu@ip-172-31-31-135:~/tcc$ pip freeze
   asgiref==3.6.0
   Django==4.1.4
   djangorestframework==3.14.0
   pytz==2022.7
   sqlparse==0.4.3
```

Agora vamos executar o comando para subir o servidor e vermos a página inicial do Django na internet.

> O manage.py é capaz de criar diversas coisas com Python, então nós vamos pedir para o Python executar o comando para subir o servidor DJango.

> Nesse comando, passamos um IP, que é o IP que será permitido abrir o servidor. No caso da nossa máquina na AWS, nós não queremos que ele abra só para máquina, nós queremos que ele abra para a internet inteira. Então passamos 0.0.0.0.0 a porta 8000.

```sh
   python manage.py runserver 0.0.0.0:8000
```

Olha que maravilha, nosso servidor Django está de pé!
Temos o nosso servidor Django funcionando com todo o script que nós criamos lá para a AWS com o Terraform e o Ansible.

```sh
Watching for file changes with StatReloader
Performing system checks...

System check identified no issues (0 silenced).

You have 18 unapplied migration(s). Your project may not work properly until you apply the migrations for app(s): admin, auth, contenttypes, sessions.
Run 'python manage.py migrate' to apply them.
December 23, 2022 - 17:15:03
Django version 4.1.4, using settings 'setup.settings'
Starting development server at http://0.0.0.0:8000/
Quit the server with CONTROL-C.
```

Agora acesso o endereço http://IP_PUBLICO_MAQUINA_AWS:8000/ para ver a tela de boas vinda do DJango!


### Considerações 
Durante a inicialização do projeto, feito através do comando django-admin startproject setup /home/ubuntu/tcc/ podemos encontrar um erro, e esse erro é sobre substituir arquivos já existentes. No caso do Django, a substituição não é realizada para se manter a segurança e certificar que os dados do projeto atual não serão perdidos. Contudo, isso impede o nosso playbook de continuar a sua execução.

Para podermos continuar a execução nesse caso, podemos usar um outro parâmetro, o ignore_errors: yes. Esse parâmetro vai fazer com que o playbook continue independente do comando ter retornado OK, changed ou fail.

Contudo, tome cuidado, pois diferentes bibliotecas ou programas podem ter características diferentes, substituindo o projeto atual, ou ignorando erros sérios que podem comprometer a integridade do projeto como um todo.
Então, o ato de ignorar erros pode, e deve, ser usado em algumas situações, mas sempre com muito cuidado!

> Um Playbook deve ser idempotente, portanto se um Playbook for executado uma vez para colocar os hosts no estado correto, deve ser seguro executá-lo uma segunda vez e não deverá fazer mais alterações nos hosts.


### Resumo do Lab
* Aprendemos o que é a infraestrutura como código e suas vantagens;
* Aprendemos como criar os arquivos necessários para o Terraform, e a criar uma infraestrutura utilizando o Terraform e a EC2 da AWS;
* Aprendemos e como executar comandos dentro das máquinas durante a sua criação;
* Também praticamos com o Ansible, onde conhecemos como funciona o playbook, e fizemos o provisionamento na máquina que criamos com o Terraform na EC2, onde instalamos dependência e bibliotecas, além de executar comandos e modificar arquivos. 


:rocket::rocket::rocket:
