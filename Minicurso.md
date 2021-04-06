![ERAD2021](https://github.com/larcc-group/opennebula-erad2021/blob/main/img/ERAD2021.png)

Esta é a página para documentação do minicurso ERAD 2021.

## Detalhamento das Páginas desta Wiki

A seguir serão explicados os conteúdos dos arquivos presentes nesta Wiki.

### [Instalação do OpenNebula em Máquinas Virtuais](https://github.com/larcc-group/nebula-cloud/wiki/Instala%C3%A7%C3%A3o-do-OpenNebula-Front-End-nas-M%C3%A1quinas-Virtuais)

Nesta página esta documentado o procedimento utilizado para instalar o OpenNebula Front-end, assim como os nodos KVM. Além disso são exemplificados como adicionar um nodo ao OpenNebula Sunstone e como criar novo acesso e novo usuário..
# Instalação do OpenNebula Front-end
Nesta sessão será descrito como é realizada a instalação e configuração do OpenNebula. Todo o passo-a-passo seguiu a documentação criada pelo time de desenvolvimento do OpenNebula, disponível [aqui](https://docs.opennebula.io/5.12/deployment/opennebula_installation/frontend_installation.html).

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

# Preparando o SO para hospedar o ambiente de nuvem.
## Configuração dos nomes dos Hosts
Primeiramente, é necessário que todas as máquinas tenham seus nomes e IPs inseridos no arquivo em ``\etc\hosts`` de todas as máquinas. Desta forma o OpenNebula usa nomes ao invez de IPs.

Atualizações?
Bridges Linux?
Conferir se os nodos suportam virtualização?
O que mais precisa ser feito?

# Preparando o SO
Este manual foca exclusivamente na instalação de nodos do OpenNebula a serem adicionados à nuvem. Porém, é necessário a execução de etapas anteriores como instalação e atualização do sistema operacional, configuração de rede, verificação do suporte a virtualização. [Aqui](https://github.com/larcc-group/sys-admin/wiki/OpenNebula-Node) é possível encontrar uma documentação para realizar tais etapas, neste manual se presume que tais configurações já foram realizadas de forma efetiva.

# Instalação do OpenNebula Node KVM
Para adicionar nodos no Front-end, primeiramente devemos instalar os serviços para adicionar o nodo. A seguir será descrito como esse processo foi feito. Todo o passo-a-passo seguiu a documentação criada pelo time de desenvolvimento do OpenNebula, disponível [aqui](https://docs.opennebula.io/5.12/deployment/node_installation/kvm_node_installation.html).

 1 Passo. Adicionar os repositórios do Opennebula
**Executar como sudo :** ``sudo wget -q -O- https://downloads.opennebula.io/repo/repo.key | apt-key add -``

**Ubuntu 20.04 - OpenNebula Versão Comunitária:** ``sudo echo "deb https://downloads.opennebula.io/repo/5.12/Ubuntu/20.04 stable opennebula" > /etc/apt/sources.list.d/opennebula.list``

**Atualizar:** ``sudo apt-get update``

## 2 Passo. Instalar o Software do OpenNebula
**Executar:** ``sudo apt-get install opennebula-node``, ``sudo service libvirt-bin restart``

