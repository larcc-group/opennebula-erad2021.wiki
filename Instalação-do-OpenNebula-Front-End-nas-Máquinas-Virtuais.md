# Recursos computacionais disponíveis no Frontend.
## Processador
2 cores de um Chip Intel Xeon a 3.2 GHz
## Memória
6 GB de RAM
## Discos
No mínimo 100 GB disponível

# Preparando o SO para hospedar o ambiente de nuvem.
## Configuração dos nomes dos Hosts
Primeiramente, é necessário que todas as máquinas tenham seus nomes e IPs inseridos no arquivo em ``\etc\hosts`` de todas as máquinas. Desta forma o OpenNebula usa nomes ao invez de IPs. A lista abaixo contem a informação atual:

192.168.40.74	SUNSTONE

192.168.40.130	FUSCA01


192.168.20.10	DODGE01

192.168.20.11	DODGE02

192.168.20.12	DODGE03

192.168.20.49	MASERATI01

192.168.20.100	MUSTANG01

192.168.20.101	MUSTANG02

192.168.20.102	MUSTANG03

192.168.20.92	MUSTANG04

Atualizações?
Bridges Linux?
Conferir se os nodos suportam virtualização?
O que mais precisa ser feito?

# Instalação do OpenNebula Front-end
Nesta Wiki será descrito como foi feita a instalação e configuração do OpenNebula na máquina virtual. Todo o passo-a-passo seguiu a documentação criada pelo time de desenvolvimento do OpenNebula, disponível [aqui](https://docs.opennebula.io/5.12/deployment/opennebula_installation/frontend_installation.html).

## 1 Passo. Adicionar os repositórios do Opennebula
**Executar o comando:** ``sudo wget -q -O- https://downloads.opennebula.io/repo/repo.key | apt-key add -``

**Ubuntu 20.04 - OpenNebula Versão Comunitária:** ``sudo echo "deb https://downloads.opennebula.io/repo/5.12/Ubuntu/20.04 stable opennebula" > /etc/apt/sources.list.d/opennebula.list``

**Atualizar:** ``sudo apt-get update``

## 2 Passo. Instalar o Software do OpenNebula
**Executar como sudo:** ``sudo apt-get install opennebula opennebula-sunstone opennebula-gate opennebula-flow``

## 3 Passo. Instalar o Ruby. O ruby é necessário no OpenNebula para instalar os pacotes e configurações padrão do OpenNebula.
**Executar como sudo:** ``sudo  test -L /usr/share/one/gems && unlink /usr/share/one/gems``

**Executar como sudo:** ``sudo /usr/share/one/install_gems``

## 4 Passo. Iniciar o OpenNebula
**Serviço OpenNebula:** ``sudo systemctl start opennebula``

**Serviço Sunstone (Interface Web) :** ``sudo systemctl start opennebula-sunstone``

## 5 Passo. Verificar a Instalação
**Mude para o usuário oneadmin:** ``sudo su oneadmin``

**Checar a instalação como user oneadmin:** ``oneuser show``

Por exemplo, o parâmetro AUTH_DRIVER usualmente é mostrado como "core" e parâmetro "ENABLED" indica "Yes" evidenciando que o usuário está habilitado, autorizado e autenticado. Fique atento que caso tenha ocorrido algo errado o comando acima retorne algum "Failed", sendo necessário um debugging.

## 6 Passo. Configurar SSH sem senha
Quando o OpenNebula Front-end foi instalado, ele criou uma chave privada e o usuário oneadmin. É necessário logar no Front-end e usar o usuário oneadmin.

**Executar como usuário larcc:** ``sudo su``

**Executar como usuário root:** ``su oneadmin``

Uma vez logado no usuário oneadmin, entrar na pasta onde está a chave SSH:

``cd ~/.ssh/``

Nesta pasta encontra-se as chaves privada (id.rsa) e pública (id.rsa.pub) e o documento com as chaves já autorizadas (authorized_keys). Caso este último ainda não tenha sido criado, crie-o.

``touch authorized_keys``

Vale lembrar que os nomes dos nodos nos pŕoximos comandos devem ser substituidos pelos nomes dos nodos aos quais se deseja adicionar. Crie a pasta known_hosts executando o seguinte comando:

``ssh-keyscan sunstone DODGE01 DODGE02 DODGE03 >> /var/lib/one/.ssh/known_hosts``

Agora será necessário distribuir a chave pública (id.rsa.pub) e o arquivo known_hosts. É necessário estar logado com o usuário oneadmin:

``ssh-copy-id -i /var/lib/one/.ssh/id_rsa.pub DODGE01``

``ssh-copy-id -i /var/lib/one/.ssh/id_rsa.pub DODGE02``

``ssh-copy-id -i /var/lib/one/.ssh/id_rsa.pub DODGE03``

``scp -p /var/lib/one/.ssh/known_hosts DODGE01:/var/lib/one/.ssh/``

``scp -p /var/lib/one/.ssh/known_hosts DODGE02:/var/lib/one/.ssh/``

``scp -p /var/lib/one/.ssh/known_hosts DODGE03:/var/lib/one/.ssh/``

Valide se as conexões SSH estão funcionando. Para isso execute apartir do Front-end execute:

``ssh SUNSTONE``

Depois teste a conexão SSH com os nodos apartir do Front-end:

``ssh DODGE01``

``ssh SUNSTONE``

``ssh DODGE02``

Lembre-se que a conexão entre os nodos e para com o Front-end deve acontecer no usuário oneadmin sem senha. Desta forma quando as VMs foram criadas o OpenNebula conseguirá copiar as VMs atravez do SSH para os nodos.


## 7 Passo. Adicionar o Nodo ao OpenNebula

Para adicionar um nodo ao OpenNebula é necessário realizar o login em [OpenNebula](http://138.94.76.170:8090/). [Aqui](https://docs.opennebula.io/5.12/deployment/node_installation/kvm_node_installation.html#step-7-adding-a-host-to-opennebula) encontra-se o manual de instalção e configuração do OpenNebula para adicionar nodos, podendo ser seguido para adicionar todos os futuros servidores. O usuário é oneadmin e a senha foi criada durante a instalação do OpenNebula, podendo ser encontrada na máquina front end, logar com o usuário oneadmin e digitar o comando:

``cat ~/.one/one_auth``

Após, no lado esquerdo ir em Infrastructure > Hosts. Clicar no botao de +.

![Cloud_1](https://github.com/larcc-group/nebula-cloud/blob/main/img/cloud_1.png)

Em Type deixe a opção KVM selecionada, e em Hostname adicione o nome da máquina.

![Cloud_2](https://github.com/larcc-group/nebula-cloud/blob/main/img/cloud_2.png)

Por fim, verifique se a máquina adicionada aparece com o status ON. Isso deve acontecer em até 1 min após sua adicão ao Front-end. 

![Cloud_3](https://github.com/larcc-group/nebula-cloud/blob/main/img/cloud_3.png)

Caso o status apareça como err, verifique o log em ``/var/log/one/oned.log`` do front-end. Provavelmente o problema esta relacionado ao SSH.

# Criar uma rede

# Baixar Templates
