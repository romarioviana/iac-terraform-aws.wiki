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

