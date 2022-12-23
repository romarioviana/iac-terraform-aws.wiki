# Criando par de chaves no console AWS
Acesse a console EC2 da AWS, no menu ```Rede e segurança```, acesse a opção ```Pares de chaves``` aqui na opção ```Criar par de chaves```. No campo ```nome do par de chaves``` coloca ```iac-aws-key```, no campo  ```Formato``` seleciona a opão ```pem```.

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
Agora salve arquivo, e vamos rodar o terraform com o comando ```terraform apply```

### Acessando a máquina criada na AWS pelo SSH

O primeiro passo é obter o IP público da maquina criada na AWS. Para isso podemos acessar a instância criada no EC2 ou usar o comando ```terraform show ``` para retorna o state com informações da máquina criada, que no nosso caso a que precisamos é o public_dns ou public_ip para fazermos o acesso a máquina via ```SSH```.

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
    key_name                             = "isc-chave-nuvem"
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
     ssh -i "isc-chave-nuvem.pem" ubuntu@ec2-54-185-5-145.us-west-2.compute.amazonaws.com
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
