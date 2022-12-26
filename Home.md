 # Tabela de Conteúdo
1. [Lab Infrastructure as Code - IaC](#Lab-Infrastructure-as-Code---IaC)
2. [Construindo a Infraestrutura com Terraform](#Construindo-a-Infraestrutura-com-Terraform)
3. [Configurando Acesso SSH a Máquina AWS](#Configurando-acesso-SSH-a-máquina-AWS)
4. [Configurando Grupo Segurança EC2 AWS](#Configurando-Grupo-Segurança-EC2-AWS)
4. [Provisionando a Infraestrutura com o Ansible](#Provisionando-a-Infraestrutura-com-o-Ansible)


# Lab Infrastructure as Code - IaC

Nesse Lab de **Infraestrutura como código**, iremos replicar ambientes e entender como automatizar a instalação de uma máquina, instalando as dependências necessárias através de ferramentas de provisionamento. E para isso iremos utiliza as tecnologias / ferramentas Terraform, Ansible e AWS CLI, EC2 - AWS e Linux Ubuntu.

O objetivo é criar uma instância de uma máquina no EC2 da AWS com o sistema operacional Ubuntu, configurar as chaves de segurança da EC2 para permitir o acesso a instância no EC2 via SSH, acessar a instância via SSH, montar um servidor Python2 e suas dependências (Virtualenv, Django, Django rest) em um ambiente virtualizado, configura o hosts do Django para permitir o acesso de qualquer IP e por fim, acessar o acessar a página de boas vindas do DJango na internet.

 
### O que faremos:

* Instalação e configuração das ferramentas Terraform, Ansible e AWS CLI;
* Criação dos arquivos necessários para o Terroform;
* Criação dos arquivos necessários do Ansible;
* Criar infraestrutura na EC2 da AWS, utilizado o Terraform para criar a instância do servidor (SO ubuntu) na EC2 - AWS;
* Configura o servidor para ser acessado via SSH.
* Executar comandos dentro das máquinas durante a sua criação;
* Fazer o provisionamento com o Ansible, instalando dependências e bibliotecas, modificando arquivos e executando comandos;
* Assim, teremos o ambiente preparado e configurado através de código de forma prática, objetiva e simpla. Com gerenciamento dos pacotes e com as aplicações necessárias para o um time de desenvolvimento começar o seu trabalho que será o de desenvolver uma aplicação em ```DJango```. 



### O que é  Infrastructure as Code - IaC?

A infraestrutura como código (IaC), é um jeito que temos de escrever e executar código para nós podermos definir, implantar, atualizar e gerenciar a infraestrutura sem ter que clicar em uma página para executar comandos ou executar comandos no terminal via Bash. 

Uma característica muito importante do IaC é que você pode gerenciar servidores, banco de dados, redes, arquivos de log, configurações de aplicativos, documentação, testes automatizados, entre outras coisas, através de código.

As ferramentas de IaC, como por exemplo Terraform, dão suporte a atualizações futuras e são idempotentes, ou seja, se executarmos várias vezes o nosso código, temos certeza que sempre teremos a mesma saída, mesmo executando o código em uma máquina que ele já foi executado.

Benefícios do IaC:
* Fazer um processo de deploy mais automatizado;
* Rapidez para executar as etapas do processo, porque é feita por um computador;
* Processo mais seguro, pois como é automatizado, ele é mais consistente.
* Podemos guardar o nosso código de IaC no controle de versão, podendo voltar o código para a versão anterior de forma simples caso tenha algum problema.
* Velocidade e segurança, pois toda a configuração fica definido em um ou dois arquivos para facilitando a manutenção. 
* Reuso de código, pois podemos copiar blocos de código e reutiliza-los para fazer outras partes da nossa infraestrutura, deixando todo o processo mais ágio.


# Construindo a Infraestrutura com Terraform

### Terraform 
É uma ferramenta que permite criar, alterar e melhorar a infraestrutura de forma rápida e previsível.

### Como o Terraform funciona? 
Primeiramente criamos um script de configuração com a linguagem (HCL - HashiCorp Configuration Language) específica do Terraform. Esse script é interpretado pelo Terraform que irá fazer todo o serviço especificado do script, por exemplo criar um servidor Linux em vários provedores de cloud (AWS,  Azure, Google Cloud, entre outros). Então dessa forma, com o mesmo código conseguimos subir um servidor em vários provedores, e isso é possível por que o Terraform quem é responsável por fazer digamos assim, a tradução do nosso script para vários provedores de Cloud.


### Pré-requisitos
* Instalar o Terraform;
* Instalar o AWS CLI;
* Conta na AWS e credenciais associadas para permitem criar recursos;
* O arquivo [README] contém todas as instruções para atender os pré-requisitos.

**_Para usar suas credenciais do IAM para autenticar o provedor Terraform AWS, defina a variável de ambiente AWS_ACCESS_KEY_ID. OBS.: Colocar essas informações no README._**


### Explicando as configurações Infraestrutura

A configuração do ```Terraform``` é feita por um conjunto de arquivos, onde o arquivo principal é o ```main.tf```, é nele que fica o nosso código com as instruções para o ```Terraform```. No nosso caso, a configuração para criar uma única instância de uma máquina do o SO Ubuntu do AWS EC2.

Cada configuração do ```Terraform``` deve estar em seu próprio diretório de trabalho. As configurações do nosso Lab estão no repositório do GitHup. Veja as instrução no [README].

### Entrar na home do usuário e fazer o clone do projeto 
```sh
  $ cd ~
  $ git clone https://github.com/romarioviana/iac-terraform-aws.git
```

### Entrar no diretório iac-terraform-aws do projeto baixado.

```sh
  $ cd ~/iac-terraform-aws
```

### Abra main.tf em seu editor de texto e veja o seu código

```sh
  terraform {
    required_providers {
      aws = {
        source  = "hashicorp/aws"
        version = "~> 4.16"
      }
    }
    required_version = ">= 1.2.0"
  }

  provider "aws" {
    region  = "us-west-2"
  }

  resource "aws_instance" "app_server" {
    ami           = "ami-0ecc74eca1d66d8a6"
    instance_type = "t2.micro"
    key_name      = "iac-aws-key"
    tags = {
      Name = "InstanciaAwsTerraform"
    }
  }
```
> ATENÇÂO                                                                                                                                
> O atributo ```key_name = "iac-aws-key"``` do arquivo main.tf é necessário para quando formos acessar a maquina que será criada na EC2 via ```SSH```, as instruções de como gerar e configura esse chave está na sessão [Configurando Acesso SSH a Máquina AWS](#Configurando-acesso-SSH-a-máquina-AWS).

Esta é uma configuração completa para fazer o deploy com o ```Terraform```, muito simples. As seções a seguir explica cada bloco dessa configuração com mais detalhes.

### Detalhando os blocos das configurações do arquivo ```main.tf```:
* O bloco ```terraform {}``` contém as configurações do Terraform, incluindo os provedores necessários que o Terraform usará para provisionar sua infraestrutura, no nosso caso o provider para AWS.

* O bloco ```provider``` configura o provedor especificado, neste caso aws. Um provedor é um plug-in que o Terraform usa para criar e gerenciar seus recursos.

* O bloco ```resource``` para definir componentes de sua infraestrutura. Um recurso pode ser um componente físico ou virtual, como uma instância do EC2, ou pode ser um recurso lógico, como um aplicativo Heroku. 

  * O ```resource``` têm duas strings antes do bloco: o ```tipo de resource``` e o ```nome do resource```. Neste exemplo, o tipo de recurso é ```aws_instance``` e o nome é ```app_server```. O prefixo do tipo é mapeado para o nome do provedor. Na configuração de exemplo, o Terraform gerencia o recurso ```aws_instance``` com o provedor ```aws```. Juntos, o tipo e o nome do recurso formam um ID exclusivo para o recurso. Por exemplo, o ID de sua instância do EC2 é ```aws_instance.app_server```.

  * O ```resource``` contêm argumentos que você usa para configurar o recurso. Os argumentos podem incluir coisas como tamanhos de máquinas, nomes de imagens de disco ou IDs de VPC. A referência de nossos provedores lista os argumentos obrigatórios e opcionais para cada recurso. Para sua instância do EC2, a configuração de exemplo define o ID da AMI para uma imagem do Ubuntu e o tipo de instância para ```t2.micro```, que se qualifica para o nível gratuito da AWS. Ele também define uma tag para dar um nome à instância.


### Inicializar o diretório

Ao criar uma nova configuração ou verificar uma configuração existente no controle de versão, você precisa inicializar o diretório com ```terraform init```. Antes de dar o comando, certifique que esteja no diretório ```iac-terraform-aws``` onde contém o arquivo ```main.tf``` .

A inicialização de um diretório de configuração baixa e instala os provedores definidos na configuração, que neste caso é o provedor ```aws```. Só é necessário executar esse comando se alterarmos algo no bloco ```terraform {}```, já que o comando vai verificar e atualizar as configurações e plugins.

### Inicialize o diretório.

```sh
$ terraform init

Initializing the backend...

Initializing provider plugins...
- Reusing previous version of hashicorp/aws from the dependency lock file
- Using previously-installed hashicorp/aws v4.46.0

Terraform has been successfully initialized!

```

O Terraform baixa o provedor ```aws``` e o instala em um subdiretório oculto do seu diretório de trabalho atual, denominado ```.terraform```. O comando ```terraform init``` imprime qual versão do provedor foi instalada. O Terraform também cria um arquivo de bloqueio chamado ```.terraform.lock.hcl``` que especifica as versões exatas do provedor usadas, para que você possa controlar quando deseja atualizar os provedores usados para seu projeto.

### Plano de execução

O comando ```terraform plan``` imprime o plano de execução que descreve as ações que o Terraform executará para alterar sua infraestrutura conforme à configuração.
No plano podemos verificar as mudanças que serão feitas, ele retornará uma lista com as configurações da instância e um resumo, onde podemos ver a quantidade de máquinas a serem criadas, modificadas ou destruídas.
O formato de saída é semelhante ao formato ```diff``` gerado por ferramentas como o Git. A saída tem um ```+``` ao lado de ```aws_instance.app_server```, o que significa que o Terraform criará esse recurso. Abaixo disso, mostra os atributos que serão definidos. Quando o valor exibido for (known after apply), significa que o valor não será conhecido até que o recurso seja criado. Por exemplo, a AWS Amazon Resource Names (ARNs) das instâncias na criação, portanto, o Terraform não pode saber o valor do atributo arn até que você aplique a alteração e o provedor da AWS retorne esse valor da API da AWS. Nós truncamos parte da saída para economizar espaço.

```sh
$ terraform plan
aws_instance.app_server: Refreshing state... [id=i-05f7163487f2b59b3]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # aws_instance.app_server will be created
  + resource "aws_instance" "app_server" {
      + ami                                  = "ami-0ecc74eca1d66d8a6"
      + arn                                  = (known after apply)
      + associate_public_ip_address          = (known after apply)
      + source_dest_check                    = true
      + subnet_id                            = (known after apply)
      + tags                                 = {
          + "Name" = "InstanciaAwsTerraform"
        }
      + enclave_options {
          + enabled = (known after apply)
        }
    }
  ...
Plan: 1 to add, 0 to change, 0 to destroy.
```

### Criando a infraestrutura 

Agora vamos aplicar a configuração para criar a instância no EC2 com o comando ```terraform apply```. O Terraform imprimirá uma saída semelhante à mostrada abaixo. Nós truncamos parte da saída para economizar espaço.

```sh

$ terraform apply
aws_instance.app_server: Refreshing state... [id=i-05f7163487f2b59b3]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # aws_instance.app_server will be created
  + resource "aws_instance" "app_server" {
      + ami                                  = "ami-0ecc74eca1d66d8a6"
      + arn                                  = (known after apply)
  ...

 Plan: 1 to add, 0 to change, 0 to destroy.

Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value:
```

Antes de aplicar qualquer alteração, o Terraform imprime o plano de execução.

O Terraform agora fará uma pausa e aguardará sua aprovação antes de prosseguir. Se algo no plano parecer incorreto ou perigoso, é seguro abortar aqui antes que o Terraform modifique sua infraestrutura.

Nesse caso, o plano é aceitável, então digite yes no prompt de confirmação para prosseguir. A execução do plano levará alguns minutos, pois o Terraform aguarda a disponibilização da instância do EC2.

```sh
  Enter a value: yes

aws_instance.app_server: Creating...
aws_instance.app_server: Still creating... [10s elapsed]
aws_instance.app_server: Still creating... [20s elapsed]
aws_instance.app_server: Still creating... [30s elapsed]
aws_instance.app_server: Creation complete after 37s [id=i-0c4c3b690fba28294]

Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

Agora você criou uma infraestrutura usando o Terraform! Visite o console do EC2 e encontre sua nova instância do EC2.

> Nas próximas sessões iremos acessar a instância criada no EC2 pelo SSH.

Referência: 
* [Documentação Terraform]
* [Documentação Terraform para AWS]
* [Documentação Terraform criando infrastrutura AWS]


# Configurando Grupo Segurança EC2 AWS

### Acertando as configurações do grupo de segurança.
 
Em fase de desenvolvimento da aplicação, é interessante deixarmos todas as portas abertas, assim temos acesso a todas as partes da máquina e também permitimos que requisições de qualquer lugar possam ser respondidas pela máquina, então vamos configurar o grupo de segurança para que a máquina possa responder a todas as requisições. Esse passo é necessário para podemos acessar a nossa instância criada na EC2 via ```SSH```.

Vamos começar indo para o painel da EC2 para acessar as configurações do grupo de segurança. Nós podemos acessar essas configurações através da seção ```Recursos``` e em seguida ```Grupos de segurança```, ou através do menu lateral na seção ```Rede e segurança``` e em seguida ```Security groups```.

Vamos selecionar o único item da lista. Ele tem um campo chamado ```Nome do grupo de segurança``` e esse campo deve ter o valor ```default```. Na parte inferior da tela aparecerá uma aba com as configurações do grupo de segurança, nesta aba temos informações de ```Regras de entrada``` e ```Regras de saída```, que são as configurações de conexão das máquinas que estão nesse grupo.

Vamos em ```Regras de entrada``` e em seguida em ```Edit inbound rules``` (Editar regras de entrada). Na nova janela, podemos criar novas regras clicando em ```Adicionar regra```. Lembrando que cada regra só contempla 1 endereço, então não podemos colocar todos em uma única regra. Assim que criarmos uma nova regra temos que selecionar o ```Tipo```, que no nosso caso é ```Todo o tráfego``` e a ```Origem``` que é ```anywhere-IPv4```, vamos fazer o mesmo processo de criar uma nova regra para o ```anywhere-IPv6```.

Agora podemos seguir o mesmo caminho para as ```Regras de saída```. As diferenças são que ao invés de ```Edit inbound rules``` será ```Edit outbound rules``` e no lugar de ```Origem``` teremos ```Destino```.


# Configurando acesso SSH a máquina AWS

### Criando par de chaves no console AWS

Acesse a console EC2 da AWS, e selecione a região ```Oeste dos EUA (OREGON) us-west-2``` no menu superior ao lado do nome do usuário logado na EC2. Isso é necessário por que iremos criar a nossa instância na região us-west-2 e a chave tem que ser criada na mesma região.

Agora no menu ```Rede e segurança```, acesse a opção ```Pares de chaves``` aqui na opção ```Criar par de chaves```. No campo ```nome do par de chaves``` coloca ```iac-aws-key```, no campo  ```Formato``` seleciona a opção ```pem```.

Colocar esse arquivo junto dos outros arquivos da configuração do terraform no diretório ```iac-terraform-aws```.
Execute esse comando para garantir que sua chave não fique visível publicamente.
```sh
  chmod 400 iac-aws-key.pem
```

### Configurando a key no recurso do terraform

No arquivo ```main.th```, adicionar o atributo ```key_name``` ao bloco ```resource```.
Colocar a tag ```key_name``` em qualquer lugar dentro desse bloco de recurso, e passar o nome da nossa chave, no nosso caso aqui é ```iac-aws-key```. 
```sh
  key_name = iac-aws-key
``` 
Agora salve arquivo, é necessário fazer essa alteração antes de executar o comando ```terraform apply``` do Terraform. Isso é necessário para podermos acessar a máquina via ```SSH```.

### Acessando a máquina criada na AWS pelo SSH

O primeiro certifique de ter executado as instruções da sessão [Configurando Grupo Segurança EC2 AWS], o próximo passo é obter o IP público da maquina criada na AWS. Para isso podemos acessar a instância criada no EC2 ou usar o comando ```terraform show ``` para retorna o state com informações da máquina criada, que no nosso caso a que precisamos é o public_dns ou public_ip para fazermos o acesso a máquina via ```SSH```.

```sh
romario@ubutun-server:~/labs/iac-terraform-aws$ terraform show
# aws_instance.app_server:
resource "aws_instance" "app_server" {
    ami                                  = "ami-0ecc74eca1d66d8a6"
    arn                                  = "arn:aws:ec2:us-west-2:070244486470:instance/i-0959965a3ef668791"
    associate_public_ip_address          = true
    availability_zone                    = "us-west-2b"
    cpu_core_count                       = 1
    cpu_threads_per_core                 = 1
    ......
    id                                   = "i-0959965a3ef668791"
    instance_initiated_shutdown_behavior = "stop"
    instance_state                       = "running"
    instance_type                        = "t2.micro"
    ipv6_address_count                   = 0
    ipv6_addresses                       = []
    key_name                             = "iac-aws-key"
    monitoring                           = false
    primary_network_interface_id         = "eni-05a8a7d1363b131a0"
    private_dns                          = "ip-172-31-25-43.us-west-2.compute.internal"
    private_ip                           = "172.31.25.43"
    public_dns                           = "ec2-54-185-5-145.us-west-2.compute.amazonaws.com"
    public_ip                            = "54.185.5.145"
    
   .......
```
   
  De posso do IP publico, vamos fazer o acesso SSH a instância da máquina que criamos na EC2.
  ```sh
     ssh -i "iac-aws-key.pem" ubuntu@ec2-54-185-5-145.us-west-2.compute.amazonaws.com
  ```
  
  Agora estamos dentro da máquina criada na EC2 pelo Terraform. Veja: 
  ```sh
     Welcome to Ubuntu 22.04.1 LTS (GNU/Linux 5.15.0-1026-aws x86_64)

     * Documentation:  https://help.ubuntu.com
     * Management:     https://landscape.canonical.com
     * Support:        https://ubuntu.com/advantage

     System information as of Thu Dec 22 17:56:53 UTC 2022

     System load:  0.0               Processes:             97
     Usage of /:   20.0% of 7.57GB   Users logged in:       0
     Memory usage: 21%               IPv4 address for eth0: 172.31.25.43
     Swap usage:   0%

     0 updates can be applied immediately.

    The list of available updates is more than a week old.
    To check for new updates run: sudo apt update

    Last login: Thu Dec 22 17:33:17 2022 from 201.17.159.87
    To run a command as administrator (user "root"), use "sudo <command>".
    See "man sudo_root" for details.

    ubuntu@ip-172-31-25-43:~$
  ```

# Provisionando a Infraestrutura com o Ansible

### Provisionando a Infraestrutura

Podemos utilizar o Terraform para provisionar a infraestrutura, mas nesse caso não é muito legal utiliza-lo por que dependendo da mudança ele irá destruir a instância no EC2 e criar uma nova. E ficar destruindo e subindo máquina o tempo inteiro leva um tempo.
A solução é utilizar o Ansible, que nos permite automatizar a instalação e atualização de aplicativos dentro dos nossos servidores, e também gerenciar algumas configurações, além de ferramentas de entrega continua.

### Pré-requisitos
* Instalar o Ansible;
* Instalar o Python;
* Conta na AWS;
* O arquivo [README.md](http://readme.md/) contém todas as instruções para essas instalações.


### Explicando as configurações Infraestrutura

Primeiro certifique de estar no diretório ``iac-terraform-aws`` do projeto baixado anteriormente.

```sh
$ cd ~/iac-terraform-aws
```
Nesse diretório temos dois arquivos ``host.yml`` e ``playbook.yml`` que são essenciais para o Ansible funcionar.
No ``hosts.yml``, é onde mapeamos os hosts, esse mapeamento é feito por categorias onde uma categoria pode ter um ou mais hosts. Então temos a categoria ``[terraform_ansible]`` e nessa categoria temos o IP público da nossa máquina no EC2. 

Essa categoria é referenciada no arquivo ``playbook.yml``, como veremos mais à frente.

Abra ``host.yml`` em seu editor de texto e altere o IP do grupo ``terraform_ansible`` para o IP de publico da sua instância que foi criada na EC2.

Agora abra ``playbook.yml`` em seu editor de texto e veja o seu código

```sh
- hosts: terraform_ansible
  tasks:
  - name: Criando arquivo index
    copy:
      src: index.html
      dest: /home/ubuntu/index.html

  - name: Criando servidor http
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
      virtualenv: /home/ubuntu/projeto-django/venv
      # Instalar os packages Django e Django rest
      name:
        - django
        - djangorestframework

  - name: Iniciando Projeto  Django
    shell: '. /home/ubuntu/projeto-django/venv/bin/activate; django-admin startproject setup /home/ubuntu/projeto-django/'
    ignore_errors: yes

  - name: Alterando o host do settings do DJango
    # Para alterar uma linha em um arquivo
    lineinfile:
      path: /home/ubuntu/projeto-django/setup/settings.py
      # Expressão a ser alterada
      regexp: 'ALLOWED_HOSTS'
      # Novo valor
      line:   'ALLOWED_HOSTS = ["*"]'
      # senão achar a regexp não irá alterar o arquivo.
      backrefs: yes
```

Esta é uma configuração completa para fazer o provisionamento da instância criada na EC2 com o Ansible, muito simples. As seções a seguir explica cada bloco dessa configuração com mais detalhes.

### Detalhes das configurações do Playbook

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
* Ligando Virtualenv e instalando dependências com pip (Django e Django rest): Essa tarefa liga a ``virtualenv`` na pasta ``/home/ubuntu/projeto-django/venv`` e faz a instalação das dependências ``Django`` e ``Django Rest`` na ``virtualenv``.
* Iniciando Projeto Django: Essa tarefa ``ativa a virtualenv`` e cria um ``projeto Django`` na pasta ``/home/ubuntu/projeto-django/`` de teste. Algumas funções específicas de bibliotecas, como a django-admin, não estão presentes nativamente no Ansible, nesses casos podemos utilizar o parâmetro shell: para executar as funções que queremos.
* Alterando o host do settings do Djanjo: Essa tarefa altera o ``host`` para permite o acesso ao Django de qualquer IP, pois por padrão o Django vem com esse bloqueio. 


### Aplicando a configuração de provisionamento do Ansible na maquina da EC2

Parâmetros do comando ansible-playbook: 
* Qual o playbook que vamos executar, no nosso caso é o ``playbook.yml``. 
* ``-u`` indicar qual o usuário da nossa máquina na EC2 que Ansible irá usar.
* ``--private-key`` indicar qual a chave privada o Ansible irá usar para fazer o acesso a máquina via SSH.
* E por fim, precisamos falar em qual máquina que o Ansible irá aplicar essa configuração. Vamos passar o menos ``-i`` informar o arquivo de hosts de onde ele irá pegar o IP da máquina.

O comando para executar o nosso playblook.yml é:
```sh
   sudo ansible-playbook playbook.yml -u ubuntu --private-key iac-aws-key.pem -i hosts.yml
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
 
### Conferindo o provisionamento na maquina da EC2 

Vamos conferir as instalações na máquina. Para isso, acesse a máquina via SSH (veja instruções na sessão [Configurando Acesso SSH a Máquina AWS]), e execute o comando  ``ls``, nós temos a pasta projeto-django e o arquivo index.html, já é um bom sinal.
```sh
   ~$ ls
   index.html  projeto-django
```

Vamos ver o que temos aqui dentro da pasta projeto-django, para isso de o comando ``cd projeto-django`` e depois o camando ``ls``, temos a nossa virtual env.
```sh
   ~$ cd projeto-django
   ~/projeto-django$ ls
manage.py  setup  venv
```

Agora vamos rodar o comando para inicializar a ativar o ambiente virtual do Django
```sh
   ubuntu@ip-172-31-31-135:~/projeto-django$ . venv/bin/activate
  (venv) ubuntu@ip-172-31-31-135:~/projeto-django$
```

Com o ambiente virtual ativado, pode executar o comando para ver os módulos que foram instalados no venv
```sh
   (venv) ubuntu@ip-172-31-31-135:~/projeto-django$ pip freeze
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

> ATENÇÃO                                                                                                                                   
> Não esquecer de executar o comando ```terraform destroy``` para destruir a instância criada no nosso Lab para evitar cobranças indesejadas na AWS.


> Dicas                                                                                                                                   
> Executar o comando ```terraform -help ``` para ver todos os comandos do Terraform.


### Considerações 
Durante a inicialização do projeto, feito através do comando django-admin startproject setup /home/ubuntu/projeto-django/ podemos encontrar um erro, e esse erro é sobre substituir arquivos já existentes. No caso do Django, a substituição não é realizada para se manter a segurança e certificar que os dados do projeto atual não serão perdidos. Isso impede o nosso playbook de continuar a sua execução.

Para podermos continuar a execução nesse caso, podemos usar um outro parâmetro, o ignore_errors: yes. Esse parâmetro vai fazer com que o playbook continue independente do comando ter retornado OK, changed ou fail.

Contudo, tome cuidado, pois diferentes bibliotecas ou programas podem ter características diferentes, substituindo o projeto atual, ou ignorando erros sérios que podem comprometer a integridade do projeto como um todo.
Então, o ato de ignorar erros pode, e deve, ser usado em algumas situações, mas sempre com muito cuidado!

 > ATENÇÃO                                                                                                                               
 > Um Playbook deve ser idempotente, portanto se um Playbook for executado uma vez para colocar os hosts no estado correto, deve ser seguro executá-lo uma segunda vez e não deverá fazer mais alterações nos hosts.


### Resumo do Lab
* Aprendemos o que é a infraestrutura como código e suas vantagens;
* Aprendemos como criar os arquivos necessários para o Terraform, e a criar uma infraestrutura utilizando o Terraform e a EC2 da AWS;
* Aprendemos e como executar comandos dentro das máquinas durante a sua criação;
* Também praticamos com o Ansible, onde conhecemos como funciona o playbook, e fizemos o provisionamento na máquina que criamos com o Terraform na EC2, onde instalamos dependência e bibliotecas, além de executar comandos e modificar arquivos. 

---

Referências:
* [README]
* [Documentação Terraform]
* [Documentação Terraform para AWS]
* [Documentação Terraform criando infrastrutura AWS]
* [AWS Account]
* [AWS CLI]
* [Configurando credenciais para o AWS CLI]
* [Security credentials EC2 - AWS]
* [Terraform]
* [Ansible]
* [How Ansible Works ]
* [Ansible Exercises ]
* [Instalar o Ansible]
* [Instalar o Python ]



:rocket::rocket::rocket:


[README]: ../#readme
[Documentação Terraform]: http://terraform.io/
[Documentação Terraform para AWS]: https://developer.hashicorp.com/terraform/tutorials/aws-get-started
[Documentação Terraform criando infrastrutura AWS]: https://developer.hashicorp.com/terraform/tutorials/aws-get-started/aws-build
[Security credentials EC2 - AWS]: https://console.aws.amazon.com/iam/home?#/security_credentials
[Terraform]: https://developer.hashicorp.com/terraform
[Ansible]: https://www.ansible.com/
[Configurando credenciais para o AWS CLI]: https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html
[AWS Account]: https://aws.amazon.com/free
[AWS CLI]: https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html
[Instalar o Ansible]: https://docs.ansible.com/ansible/latest/installation_guide/installation_distros.html#installing-ansible-on-ubuntu
[Instalar o Python ]: https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html#control-node-requirements
[How Ansible Works ]: https://www.ansible.com/overview/how-ansible-works
[Ansible Exercises ]: https://github.com/ansible/workshops/tree/devel/exercises/












