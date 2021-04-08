![ERAD2021](https://github.com/larcc-group/opennebula-erad2021/blob/main/img/ERAD2021.png)

Esta é a página para documentação do minicurso ERAD 2021 com o passo-a-passo da instalação, configuração e testes realizados.


# Instalação do OpenNebula Front-end
Nesta sessão será descrito como é realizada a instalação e configuração do OpenNebula. Todo o passo-a-passo seguiu a documentação criada pelo time de desenvolvimento do OpenNebula, disponível [aqui](https://docs.opennebula.io/6.0/installation_and_configuration/frontend_installation/install.html).

## Configurar o Host Front-end

Primeiro devemos **atualizar o sistema com usuário root:** ``apt update -y && apt upgrade -y`` e instalar alguns pacotes ``apt-get -y install gnupg wget apt-transport-https vim``

É necessário modificar o hostname e a lista de hosts. Para isso, modifique o arquivo em ``/etc/hostname`` e em ``/etc/hosts``. No primeiro adicione o nome do host (em nosso caso usamos o nome erad-front). No segundo arquivo adicione o ip (para verificar o ip do host use o comando ``ip a``) e o nome dado ao host na segunda linha. Após realizar ambas as alterações reinicia a máquina para aplicá-las (``reboot``).

Adicione um usuário com permissões de root. Para isso utilize o comando adduser $USER, substituindo o $USER pelo nome do usuário. Em nosso caso utilizaremos o nome erad ``adduser erad``, digite a senha desejada e confirme a criação do mesmo. Agora utilize o comando ``visudo`` para delegar permissões ao usuário. Dentro do arquivo que será aberto, adicione uma entrada no item **# User privilege specification** linha 20. A primeira entrada será do usuaŕio root. Basta clonar essa linha e substituir o nome do usuário, pelo criado recentemente. Em nosso caso, esta entrada seria ``erad    ALL=(ALL:ALL) ALL``.

## Adicionar os repositórios do Opennebula

Ainda utilizando o usuário root, adicione a chave GPG de assinatura do repositório opennebula usando o comando ``wget -q -O- https://downloads.opennebula.io/repo/repo.key | apt-key add -``

Agora adicione o repositório: **este comando é valido especificamente para o sistema Ubuntu 20.04 - OpenNebula Versão Comunitária:** ``echo "deb https://downloads.opennebula.io/repo/6.0/Ubuntu/20.04 stable opennebula" > /etc/apt/sources.list.d/opennebula.list``

Atualize o apt: ``apt update``

## Instalar o Software do OpenNebula

Para realizar a instalação podemos usuar o usuário criado (para realizar login nele, basta digitar su $USER, em nosso caso ``su erad``), com o comando.``sudo apt-get -y install opennebula opennebula-sunstone opennebula-fireedge opennebula-gate opennebula-flow opennebula-provision``

Modificar o arquivo ``sudo vim /etc/one/sunstone-server.conf``, comentando as duas ultimas linhas do arquivo (para comentar basta adicionar o # na frente da linha).

``#:private_fireedge_endpoint: http://localhost:2616``

``#:public_fireedge_endpoint: http://localhost:2616``

Este passo é necessário para desabilitar uma funcionalidade nova do OpenNebula, conhecida como FireEdge, que esta fora do escopo deste minicurso.

## Iniciar o OpenNebula e seus serviço
**Inicializar serviços OpenNebula:** ``sudo systemctl start opennebula opennebula-sunstone opennebula-fireedge opennebula-gate opennebula-flow``

**Iniciar automaticamente os serviços em cada inicialização:** ``sudo systemctl enable opennebula opennebula-sunstone opennebula-fireedge opennebula-gate opennebula-flow``

## Verificar a Instalação
**Mude para o usuário oneadmin:** ``sudo su oneadmin``

**Checar a instalação como user oneadmin:** ``oneuser show``

Por exemplo, o parâmetro AUTH_DRIVER usualmente é mostrado como "core" e parâmetro "ENABLED" indica "Yes" evidenciando que o usuário está habilitado, autorizado e autenticado. Fique atento que caso tenha ocorrido algo errado o comando acima retorne algum "Failed", sendo necessário um debugging.

Caso a instalação tenha sido bem sucedida, podemos fazer login na interface Web no OpenNebula, conhecida como Sunstone. Ela utiliza o endereço IP da máquina Front-end + porta 9869. Vale prestar atenção se essa porta não esta bloqueada. O usuário administrador é o oneadmin e a senha deste é encontrada em ``/var/lib/one/.one/one_auth`` no host Front-end (pode ser modificaficada editando o mesmo arquivo e reiniciando o sistema).

# Instalação do OpenNebula Node LXC

## Configurar o(s) Hosts que serão usados como nodos da nuvem

Primeiro devemos **atualizar o sistema com usuário root:** ``apt update -y && apt upgrade -y`` e instalar alguns pacotes ``apt-get -y install gnupg wget apt-transport-https vim``

É necessário modificar o hostname e a lista de hosts. Para isso, modifique o arquivo em ``/etc/hostname`` e em ``/etc/hosts``. No primeiro adicione o nome do host. No segundo arquivo adicione o ip (para verificar o ip do host use o comando ``ip a``) e o nome dado ao host na segunda linha. Agora que temos ambos front-end e hosts com seus devidos nomes, é necessário que todos possuam seus nomes nos arquivos hosts. 

Adicione um usuário com permissões de root. Para isso utilize o comando adduser $USER, substituindo o $USER pelo nome do usuário. Em nosso caso utilizaremos o nome erad ``adduser erad``, digite a senha desejada e confirme a criação do mesmo. Agora utilize o comando ``visudo`` para delegar permissões ao usuário. Dentro do arquivo que será aberto, adicione uma entrada no item **# User privilege specification** linha 20. A primeira entrada será do usuaŕio root. Basta clonar essa linha e substituir o nome do usuário, pelo criado recentemente. Em nosso caso, esta entrada seria ``erad    ALL=(ALL:ALL) ALL``.

Tambem é necessário configurar um ponte Linux (bridge) na rede dos nodos. Posteriormente, ao definir a rede no OpenNebula, você especificará o nome desta ponte e o OpenNebula saberá que deve conectar a VM a esta ponte, dando-lhe assim conectividade com o dispositivo físico da rede conectado à ponte.

Para isso crie um arquivo yaml com o seguinte comando: ``sudo touch /etc/netplan/rede.yaml``. Dentro deste arquivo define-se os endereços IP e argumentos da rede, sendo estes individuais para cada máquina. Em nosso caso, a interface física presente é a ``eth0`` e sobre esta criaremos a bridge. Abaixo adicionaremos uma imagem alusiva ao conteúdo do arquivo de rede com comentários. Modifique-o conforme o nome/endereços de sua rede.

![rede](https://github.com/larcc-group/opennebula-erad2021/blob/main/img/rede.png)

Tome cuidado com a identação deste documento. Para aplicar as configurações de rede utilize o comando ``sudo netplan apply``, e caso nenhuma mensagem de erro aparecer, a identação e utilização dos argumentos foram usados de forma acertiva. 

Após realizar as alterações se reinicia a máquina para aplicá-las (``reboot``). Uma vez realizada essa configuração, pode-se visualizar a bridge usando o comando ``ìp a``, onde deve ser mostrada um interface br0, neste caso.

## Adicionar os repositórios do Opennebula

Ainda utilizando o usuário root, adicione a chave GPG de assinatura do repositório opennebula usando o comando ``wget -q -O- https://downloads.opennebula.io/repo/repo.key | apt-key add -``

Agora adicione o repositório: **este comando é valido especificamente para o sistema Ubuntu 20.04 - OpenNebula Versão Comunitária:** ``echo "deb https://downloads.opennebula.io/repo/6.0/Ubuntu/20.04 stable opennebula" > /etc/apt/sources.list.d/opennebula.list``

Atualize o apt: ``apt update``

## Instalar o Software do OpenNebula Node

Para realizar esta instalação podemos usuar o usuário criado (para realizar login nele, basta digitar su $USER, em nosso caso ``su erad``), e o comando.``sudo apt-get -y install opennebula-node-lxc``

## 6 Passo. Configurar SSH sem senha
Quando o OpenNebula Front-end foi instalado, ele criou uma chave privada e o usuário oneadmin. É necessário logar no Front-end e usar o usuário oneadmin.

**Executar como usuário root:** ``sudo su oneadmin``

Uma vez logado no usuário oneadmin, entrar na pasta onde está a chave SSH:

``cd ~/.ssh/``

Nesta pasta encontra-se as chaves privada (id.rsa) e pública (id.rsa.pub) e o documento com as chaves já autorizadas (authorized_keys). Caso este último ainda não tenha sido criado, crie-o.

``touch authorized_keys``

Vale lembrar que os nomes dos nodos nos pŕoximos comandos devem ser substituidos pelos nomes dos nodos aos quais se deseja adicionar. Crie a pasta known_hosts executando o seguinte comando:

``ssh-keyscan sunstone nodo1 nodo2 nodoN >> /var/lib/one/.ssh/known_hosts``

Agora será necessário distribuir a chave pública (id.rsa.pub) e o arquivo known_hosts. É necessário estar logado com o usuário oneadmin:

``ssh-copy-id -i /var/lib/one/.ssh/id_rsa.pub nodo1``

``ssh-copy-id -i /var/lib/one/.ssh/id_rsa.pub nodo2``

``ssh-copy-id -i /var/lib/one/.ssh/id_rsa.pub nodoN``

``scp -p /var/lib/one/.ssh/known_hosts nodo1:/var/lib/one/.ssh/``

``scp -p /var/lib/one/.ssh/known_hosts nodo2:/var/lib/one/.ssh/``

``scp -p /var/lib/one/.ssh/known_hosts nodoN:/var/lib/one/.ssh/``

Valide se as conexões SSH estão funcionando. Para isso execute apartir do host Front-end:

``ssh nodoN``

Depois teste a conexão SSH com os nodos apartir do Front-end:

``ssh Nodo1``

``ssh Nodo2``

``ssh NodoN``

Lembre-se que a conexão entre os nodos e para com o Front-end deve acontecer no usuário oneadmin sem senha. Desta forma quando as VMs foram criadas o OpenNebula conseguirá copiar as VMs atravez do SSH para os nodos.


## 7 Passo. Adicionar o Nodo ao OpenNebula

Para adicionar um nodo ao OpenNebula é necessário realizar o login no Sunstone (interface Web OpenNebula). [Aqui](https://docs.opennebula.io/5.12/deployment/node_installation/kvm_node_installation.html#step-7-adding-a-host-to-opennebula) encontra-se o manual de instalção e configuração do OpenNebula para adicionar nodos, podendo ser seguido para adicionar todos os futuros servidores. O usuário é oneadmin e a senha foi criada durante a instalação do OpenNebula, podendo ser encontrada na máquina front end, logar com o usuário oneadmin e digitar o comando:

``cat ~/.one/one_auth``

Após, no lado esquerdo ir em Infrastructure > Hosts. Clicar no botao de +.

![Cloud_1](https://github.com/larcc-group/opennebula-erad2021/blob/main/img/cloud_1.png)

Em Type deixe a opção KVM selecionada, e em Hostname adicione o nome da máquina.

![Cloud_2](https://github.com/larcc-group/opennebula-erad2021/blob/main/img/cloud_2.png)

Por fim, verifique se a máquina adicionada aparece com o status ON. Isso deve acontecer em até 1 min após sua adicão ao Front-end. 

![Cloud_3](https://github.com/larcc-group/opennebula-erad2021/blob/main/img/cloud_3.png)

Caso o status apareça como err, verifique o log em ``/var/log/one/oned.log`` do front-end. Provavelmente o problema esta relacionado ao SSH.

# Criar uma rede

# Baixar Templates



Atualizações?
Bridges Linux?
Conferir se os nodos suportam virtualização?
O que mais precisa ser feito?




