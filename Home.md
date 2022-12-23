 # Tabela de Conteúdo
1. [Lab IaC Infrastructure as Code](#Lab-IaC-Infrastructure-as-Code)
2. [Construir a Infraestrutura com Terraform](#Construir-a-Infraestrutura-com-Terraform)
3. [Configurando Acesso SSH a Máquina AWS](#Configurando-acesso-SSH-a-máquina-AWS)
4. [Topic subsubsubsubtitle](https://github.com/romarioviana/iac-terraform-aws/wiki/O-que-%C3%A9--infrastructure-as-Code---IaC-%3F)

# Topic Title
## Topic Subtitle 1
--------------------------------------------------

# Lab IaC Infrastructure as Code

Nesse Lab de **Infraestrutura como código**, iremos replicar ambientes e entender como automatizar a instalação de uma máquina, instalando as dependências necessárias através de ferramentas de provisionamento.  Iremos utiliza as as ferramentas Terraform, Ansible e AWS CLI.

## O que faremos nesse Lab:

* Instalação e configuração das ferramentas **Terraform, Ansible e AWS CLI**;
* Criação dos arquivos necessários para o Terroform;
* Criação dos arquivos necessários do Ansible;
* Criar uma infraestrutura utilizando o Terraform e a EC2 da AWS;
* Executar comandos dentro das máquinas durante a sua criação;
* Fazer o provisionamento com o Ansible, instalando dependências e bibliotecas, modificando arquivos e executando comandos.


## O que é  Infrastructure as Code - IaC?

A infraestrutura como código (IaC) , é um jeito que temos de escrever e executar código para nós podermos definir, implantar, atualizar e gerenciar a infraestrutura sem ter que clicar em uma página para executar comandos ou executar comandos no terminal via Bash. 

Uma característica muito importante do IaC é que você pode gerenciar servidores, banco de dados, redes, arquivos de log, configurações de aplicativos, documentação, testes automatizados, entre outras coisas, através de código.

As ferramentas de IaC, como por exemplo Terraform, dão suporte a atualizações futuras e são idempotentes, ou seja, se executarmos várias vezes o nosso código, temos certeza que sempre teremos a mesma saída, mesmo executando o código em uma máquina que ele já foi executado.

Benefícios do IaC:
* Fazer um processo de deploy mais automatizado;
* Rapidez para executar as etapas do processo, porque é feita por um computador;
* Processo mais seguro, pois como é automatizado, ele é mais consistente.
* Podemos guardar o nosso código de IaC no controle de versão, podendo voltar o código para a versão anterior de forma simples caso tenha algum problema.
* Velocidade e segurança, pois como está tudo definido em um arquivo, facilitando a manutenção. 
* Reuso de código, pois podemos copiar blocos de código e reutiliza-los para fazer outras partes da nossa infraestrutura, deixando todo o processo mais ágio.


# Construir a Infraestrutura com Terraform

## Terraform 
É uma ferramenta que permite criarmos, alterarmos e melhorarmos a infraestrutura de forma rápida e previsível.

### Como o Terraform funciona? 
Primeiramente criamos um script de configuração com a linguagem (HCL - HashiCorp Configuration Language) específica do Terraform. Esse script é interpretado pelo Terraform que irá fazer todo o serviço especificado do script, por exemplo criar um servidor Linux em vários provedores de cloud (AWS,  Azure, Google Cloud, entre outros). Então dessa forma, com o mesmo código conseguimos subir um servidor em vários provedores, e isso é possível por que o Terraform quem é responsável por fazer digamos assim, a tradução do nosso script para vários provedores de Cloud.


## Pré-requisitos
* Instalar o [Terraform](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli);
* Instalar o [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html);
* Conta na [AWS](https://aws.amazon.com/free) e credenciais associadas para permitem criar recursos;
* O arquivo [README.md](http://readme.md/) contém todas as instruções para atender os pré-requisitos.

**_Para usar suas credenciais do IAM para autenticar o provedor Terraform AWS, defina a variável de ambiente AWS_ACCESS_KEY_ID. OBS.: Colocar essas informações no README._**


## Explicando as configurações Infraestrutura

A configuração do ```Terraform``` é feita por um conjunto de arquivos, onde o arquivo principal é o ```main.tf```, é nele que fica o nosso código com as instruções para o ```Terraform```. No nosso caso, a configuração para definir uma única instância do AWS EC2.

Cada configuração do ```Terraform``` deve estar em seu próprio diretório de trabalho. As configurações do nosso Lab estão no repositóro do GitHup.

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
    key_name      = "isc-chave-nuvem"
    tags = {
      Name = "InstanciaAwsTerraform"
    }
  }
```

Esta é uma configuração completa para fazer o deploy com o ```Terraform```, muito simples. As seções a seguir explica cada bloco dessa configuração com mais detalhes.

### Detalhando os blocos das configurações do arquivo ```main.tf```:
* O bloco ```terraform {}``` contém as configurações do Terraform, incluindo os provedores necessários que o Terraform usará para provisionar sua infraestrutura, no nosso caso o provider para AWS.

* O bloco ```provider``` configura o provedor especificado, neste caso aws. Um provedor é um plug-in que o Terraform usa para criar e gerenciar seus recursos.

* O bloco ```resource``` para definir componentes de sua infraestrutura. Um recurso pode ser um componente físico ou virtual, como uma instância do EC2, ou pode ser um recurso lógico, como um aplicativo Heroku. 

  * O ```resource``` têm duas strings antes do bloco: o ```tipo de resource``` e o ```nome do resource```. Neste exemplo, o tipo de recurso é ```aws_instance``` e o nome é ```app_server```. O prefixo do tipo é mapeado para o nome do provedor. Na configuração de exemplo, o Terraform gerencia o recurso ```aws_instance``` com o provedor ```aws```. Juntos, o tipo e o nome do recurso formam um ID exclusivo para o recurso. Por exemplo, o ID de sua instância do EC2 é ```aws_instance.app_server```.

  * O ```resource``` contêm argumentos que você usa para configurar o recurso. Os argumentos podem incluir coisas como tamanhos de máquinas, nomes de imagens de disco ou IDs de VPC. A referência de nossos provedores lista os argumentos obrigatórios e opcionais para cada recurso. Para sua instância do EC2, a configuração de exemplo define o ID da AMI para uma imagem do Ubuntu e o tipo de instância para ```t2.micro```, que se qualifica para o nível gratuito da AWS. Ele também define uma tag para dar um nome à instância.


## Inicializar o diretório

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

You may now begin working with Terraform. Try running "terraform plan" to see
any changes that are required for your infrastructure. All Terraform commands
should now work.

If you ever set or change modules or backend configuration for Terraform,
rerun this command to reinitialize your working directory. If you forget, other
commands will detect it and remind you to do so if necessary.
```

O Terraform baixa o provedor ```aws``` e o instala em um subdiretório oculto do seu diretório de trabalho atual, denominado ```.terraform```. O comando ```terraform init``` imprime qual versão do provedor foi instalada. O Terraform também cria um arquivo de bloqueio chamado ```.terraform.lock.hcl``` que especifica as versões exatas do provedor usadas, para que você possa controlar quando deseja atualizar os provedores usados para seu projeto.

## Plano de execução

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

## Criando a infraestrutura 

Agora vamos aplicar a configuração com o comando ```terraform apply```. O Terraform imprimirá uma saída semelhante à mostrada abaixo. Nós truncamos parte da saída para economizar espaço.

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

OBS.: Toda a configuração do Terraform para subir/acessar a conta na ```AWS```, nós já fizemos essa atividade preparando ambiente descrita no ```README.md```.

Referência: 

* [Documentação Terraform](http://terraform.io/)
* [Documentação Terraform para AWS](https://developer.hashicorp.com/terraform/tutorials/aws-get-started).
* [Documentação Terraform criando infrastrutura AWS](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/aws-build)
