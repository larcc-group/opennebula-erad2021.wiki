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
