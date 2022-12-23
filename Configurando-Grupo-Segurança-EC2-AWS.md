# Acertando as configurações do grupo de segurança.
 
Em fase de desenvolvimento da aplicação, é interessante deixarmos todas as portas abertas, assim temos acesso a todas as partes da máquina e também permitimos que requisições de qualquer lugar possam ser respondidas pela máquina, então vamos configurar o grupo de segurança para que a máquina possa responder a todas as requisições.

Vamos começar indo para o painel da EC2 para acessar as configurações do grupo de segurança. Nós podemos acessar essas configurações através da seção ```Recursos``` e em seguida ```Grupos de segurança```, ou através do menu lateral na seção ```Rede e segurança``` e em seguida ```Security groups```.

Vamos selecionar o único item da lista. Ele tem um campo chamado ```Nome do grupo de segurança``` e esse campo deve ter o valor ```default```. Na parte inferior da tela aparecerá uma aba com as configurações do grupo de segurança, nesta aba temos informações de ```Regras de entrada``` e ```Regras de saída```, que são as configurações de conexão das máquinas que estão nesse grupo.

Vamos em ```Regras de entrada``` e em seguida em ```Edit inbound rules``` (Editar regras de entrada). Na nova janela, podemos criar novas regras clicando em ```Adicionar regra```. Lembrando que cada regra só contempla 1 endereço, então não podemos colocar todos em uma única regra. Assim que criarmos uma nova regra temos que selecionar o ```Tipo```, que no nosso caso é ```Todo o tráfego``` e a ```Origem``` que é ```anywhere-IPv4```, vamos fazer o mesmo processo de criar uma nova regra para o ```anywhere-IPv6```.

Agora podemos seguir o mesmo caminho para as ```Regras de saída```. As diferenças são que ao invés de ```Edit inbound rules``` será ```Edit outbound rules``` e no lugar de ```Origem``` teremos ```Destino```.


