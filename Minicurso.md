![ERAD2021](https://github.com/larcc-group/opennebula-erad2021/blob/main/img/ERAD2021.png)

Esta é a página para documentação do minicurso ERAD 2021 com o passo-a-passo da instalação, configuração e testes realizados.


# Instalação do OpenNebula Front-end
Nesta sessão será descrito como é realizada a instalação e configuração do OpenNebula. Todo o passo-a-passo seguiu a documentação criada pelo time de desenvolvimento do OpenNebula, disponível [aqui](https://docs.opennebula.io/6.0/index.html).

## Configurar o Host Front-end

Primeiro devemos **atualizar o sistema com usuário root:** ``apt update -y && apt upgrade -y`` e instalar alguns pacotes ``apt-get -y install gnupg wget apt-transport-https vim``

É necessário modificar o hostname e a lista de hosts. Para isso, modifique o arquivo em ``/etc/hostname`` e em ``/etc/hosts``. No primeiro adicione o nome do host (em nosso caso usamos o nome erad-front). No segundo arquivo adicione o ip (para verificar o ip do host use o comando ``ip a``) e o nome dado ao host na segunda linha. Após realizar ambas as alterações reinicia a máquina para aplicá-las (``reboot``).

Adicione um usuário com permissões de root. Para isso utilize o comando adduser $USER, substituindo o $USER pelo nome do usuário. Em nosso caso utilizaremos o nome erad ``adduser erad``, digite a senha desejada e confirme a criação do mesmo. Agora utilize o comando ``usermod -a -G sudo erad`` para delegar permissões ao usuário.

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

## Iniciar o OpenNebula e seus serviços
**Inicializar serviços OpenNebula:** ``sudo systemctl start opennebula opennebula-sunstone opennebula-fireedge opennebula-gate opennebula-flow``

**Iniciar automaticamente os serviços em cada inicialização:** ``sudo systemctl enable opennebula opennebula-sunstone opennebula-fireedge opennebula-gate opennebula-flow``

## Verificar a Instalação
**Mude para o usuário oneadmin:** ``sudo su oneadmin``

**Checar a instalação como user oneadmin:** ``oneuser show``

Por exemplo, o parâmetro AUTH_DRIVER usualmente é mostrado como "core" e parâmetro "ENABLED" indica "Yes" evidenciando que o usuário está habilitado, autorizado e autenticado. Fique atento que caso tenha ocorrido algo errado o comando acima retorne algum "Failed", sendo necessário um debugging.

Caso a instalação tenha sido bem sucedida, podemos fazer login na interface Web no OpenNebula, conhecida como Sunstone. Ela utiliza o endereço IP da máquina Front-end + porta 9869. Vale prestar atenção se essa porta não esta bloqueada. O usuário administrador é o oneadmin e a senha deste é encontrada em ``/var/lib/one/.one/one_auth`` no host Front-end (pode ser modificaficada editando o mesmo arquivo e reiniciando o sistema).

## Criar Usuário no OpenNebula
Para criar um usuário no OpenNebula, basta acessar o Sunstone, ir em System -> Users. Ali deve-se clicar no ícone verde + e completar as informações com o nome do usuário e senha. Como exemplo criamos o usuário eradm, visto na imagem abaixo. 
![user](https://github.com/larcc-group/opennebula-erad2021/blob/main/img/user1.png)
Ainda, quando clicamos no usuario criado podemos fazer uma série de configuração importantes, como estabelecer cotas para utilização dos recursos computacionais e adicionar um chave publica para acesso seguro e exclusivo as VMs criadas por este usuário.

## Criar uma rede virtual
Para que haja conexão do Front-end OpenNebula para com os nodos adicionados, assim como das VMs criadas para com a Internet, é necessário que haja uma rede virtual criada. Nesta etapa, é crucial que bridges Linux tenham sido configuradas nos nodos (esse processo será mostrado adiante), desta forma as VMs que serão hospedadas nos nodos receberam um IP da rede configurada. Para criar a rede deve-se realizar o login no OpenNebula Sunstone, e na barra esquerda ir em Networks -> Virtual Networks. Clicar no botão verde + e ir em Create.
![rede1](https://github.com/larcc-group/opennebula-erad2021/blob/main/img/rede_virtual.png)
Na tela a seguir (aba General) deve-se completar o nome da rede virtual desejado (circulado em vermelho).
![rede2](https://github.com/larcc-group/opennebula-erad2021/blob/main/img/rede1.png)
Na aba Conf deve-se digitar o nome da bridge criada. Em nosso caso é br0.
![rede3](https://github.com/larcc-group/opennebula-erad2021/blob/main/img/rede2.png)
Na aba Address deve-se adicionar o endereço inicial a ser disponibilizado para as VMs e a quantidade de endereços.
![rede4](https://github.com/larcc-group/opennebula-erad2021/blob/main/img/rede3.png)
Por fim, na aba Context deve-se adicionar o endereço IP, máscara de rede, gateway e DNS.
![rede4](https://github.com/larcc-group/opennebula-erad2021/blob/main/img/rede4.png)
Após esta configuração deve-se aplica-la clicando no botão em verde Create e a rede virtual estará criada.

## Baixar Templates
A utilização de templates é uma das principais features da utilização do OpenNebula. Com ela você consegue criar máquinas virtuais já configuradas em poucos minutos. Além disso, o OpenNebula possua um "Marketplace" com templates de SOs para varios virtualizadores já prontas que podem ser usadas como base. Para realizar o download de templates é necessário ir em Storage -> Apps na barra lateral esquerda. Ali pode-se selecionar a template para download e clicar no botão de importar para a datastore, como na imagem abaixo.
![template1](https://github.com/larcc-group/opennebula-erad2021/blob/main/img/template1.png)
Após deve-se adicionar o nome da template e selecionar em qual datastore esta será armazenada. Por fim, deve clicar no botão verde Download.
![template2](https://github.com/larcc-group/opennebula-erad2021/blob/main/img/template2.png)

Uma vez que a template foi baixada, vamos dar permissão para o usuario previamente configurado utilizá-la. Para isso, vamos em Templates - VMs, clicamos sob a template e adicionamos as permissões como na imagem abaixo.
![tem](https://github.com/larcc-group/opennebula-erad2021/blob/main/img/template.png)
Além disso, tambem precisamos dar permissão ao disco desta template. Para isso, vamos em Storage - Images e clicamos sob a template. A confgiuração em si é identica a realizada anterior e pode ser vista na imagem abaixo.
![temp2](https://github.com/larcc-group/opennebula-erad2021/blob/main/img/template3.png)

Agora o usuário já poderá criar suas VMs apartir dessa template.

# Instalação do OpenNebula Node LXC

## Configurar o(s) Hosts que serão usados como nodos da nuvem

Primeiro devemos **atualizar o sistema com usuário root:** ``apt update -y && apt upgrade -y`` e instalar alguns pacotes ``apt-get -y install gnupg wget apt-transport-https vim``

É necessário modificar o hostname e a lista de hosts. Para isso, modifique o arquivo em ``/etc/hostname`` e em ``/etc/hosts``. No primeiro adicione o nome do host. No segundo arquivo adicione o ip (para verificar o ip do host use o comando ``ip a``) e o nome dado ao host na segunda linha. Agora que temos ambos front-end e hosts com seus devidos nomes, é necessário que todos possuam seus nomes nos arquivos hosts. 

Adicione um usuário com permissões de root. Para isso utilize o comando adduser $USER, substituindo o $USER pelo nome do usuário. Em nosso caso utilizaremos o nome erad ``adduser erad``, digite a senha desejada e confirme a criação do mesmo. Agora utilize o comando ``usermod -a -G sudo erad`` para delegar permissões ao usuário.

Tambem é necessário configurar um ponte Linux (bridge) na rede dos nodos. Posteriormente, ao definir a rede no OpenNebula, você especificará o nome desta ponte e o OpenNebula saberá que deve conectar a VM a esta ponte, dando-lhe assim conectividade com o dispositivo físico da rede conectado à ponte.

Para isso crie um arquivo yaml com o seguinte comando: ``sudo touch /etc/netplan/rede.yaml``. Dentro deste arquivo define-se os endereços IP e argumentos da rede, sendo estes individuais para cada máquina. Disponibilizaremos um exemplo deste arquivo [aqui](https://github.com/larcc-group/opennebula-erad2021/blob/main/img/rede.yaml). Em nosso caso, a interface física presente é a ``eth0`` e sobre esta criaremos a bridge. Abaixo adicionaremos uma imagem alusiva ao conteúdo do arquivo de rede com comentários. Modifique-o conforme o nome/endereços de sua rede.

![rede](https://github.com/larcc-group/opennebula-erad2021/blob/main/img/rede.png)

Tome cuidado com a identação deste documento. Para aplicar as configurações de rede utilize o comando ``sudo netplan apply``, e caso nenhuma mensagem de erro aparecer, a identação e utilização dos argumentos foram usados de forma acertiva. 

Após realizar as alterações se reinicia a máquina para aplicá-las (``reboot``). Uma vez realizada essa configuração, pode-se visualizar a bridge usando o comando ``ìp a``, onde deve ser mostrada um interface br0, neste caso.

## Adicionar os repositórios do Opennebula

Ainda utilizando o usuário root, adicione a chave GPG de assinatura do repositório opennebula usando o comando ``wget -q -O- https://downloads.opennebula.io/repo/repo.key | apt-key add -``

Agora adicione o repositório: **este comando é valido especificamente para o sistema Ubuntu 20.04 - OpenNebula Versão Comunitária:** ``echo "deb https://downloads.opennebula.io/repo/6.0/Ubuntu/20.04 stable opennebula" > /etc/apt/sources.list.d/opennebula.list``

Atualize o apt: ``apt update``

## Instalar o Software do OpenNebula Node

Para realizar esta instalação podemos utilizar o usuário criado (para realizar login nele, basta digitar su $USER, em nosso caso ``su erad``), e o comando.``sudo apt-get -y install opennebula-node-lxc``

Após, retornamos ao user root para resetar a senha do usuário oneadmin:

``passwd oneadmin``

Ainda com usuário root, realizamos uma configuração no serviço do SSH, permitindo que o login entre máquinas possa ser feito via senha. Para isso iremos em ``vim /etc/ssh/sshd_config`` e procuramos a sintaxe ``PasswordAuthentication``. Para realizar a procura, usando o edito vim, apenas digite / e a sintaxe. Quando encontrarmos, devemos reecrever para permitir, substituindo o no por yes. Agora devemos reiniciar o serviço SSH para que as alterações façam efeito, atravez do comando:

``service sshd restart``

## Configurar SSH sem senha
Quando o OpenNebula Front-end foi instalado, ele criou uma chave privada e o usuário oneadmin. É necessário logar no Front-end e usar o usuário oneadmin para realizar as próximas etapas.

**Executar como usuário root:** ``sudo su oneadmin``

Uma vez logado no usuário oneadmin, entrar na pasta onde está a chave SSH:

``cd ~/.ssh/``

Nesta pasta encontra-se as chaves privada (id.rsa) e pública (id.rsa.pub) e o documento com as chaves já autorizadas (authorized_keys). Vale lembrar que os nomes dos nodos nos pŕoximos comandos devem ser substituidos de acordo com os nomes utilizados em seu ambiente. Crie a pasta known_hosts executando o seguinte comando:

``ssh-keyscan erad-front erad-node1 erad-node2 >> /var/lib/one/.ssh/known_hosts``

Agora será necessário distribuir a chave pública (id.rsa.pub) e o arquivo known_hosts. É necessário estar logado com o usuário oneadmin:

``ssh-copy-id -i /var/lib/one/.ssh/id_rsa.pub erad-node1``

``ssh-copy-id -i /var/lib/one/.ssh/id_rsa.pub erad-node2``

``scp -p /var/lib/one/.ssh/known_hosts erad-node1:/var/lib/one/.ssh/``

``scp -p /var/lib/one/.ssh/known_hosts erad-node2:/var/lib/one/.ssh/``

Valide se as conexões SSH estão funcionando. Para isso execute apartir do host Front-end:

``ssh erad-front``

Depois teste a conexão SSH com os nodos apartir do Front-end:

``ssh erad-node1``

``ssh erad-node2``

Lembre-se que a conexão entre os nodos e para com o Front-end deve acontecer no usuário oneadmin sem senha. Desta forma quando as VMs foram criadas o OpenNebula conseguirá copiar as VMs atravez do SSH para os nodos.


## Adicionar o Nodo ao OpenNebula

Para adicionar um nodo ao OpenNebula é necessário realizar o login no Sunstone (interface Web OpenNebula). As credenciais são: o usuário oneadmin e a senha foi criada durante a instalação do OpenNebula, podendo ser encontrada na máquina front-end, logar com o usuário oneadmin e digitar o comando:

``cat ~/.one/one_auth``

Após, no lado esquerdo ir em Infrastructure > Hosts. Clicar no botão verde +.

![Cloud_1](https://github.com/larcc-group/opennebula-erad2021/blob/main/img/hosts1.png)

Em Type deixe a opção LXC selecionada, e em Hostname adicione o nome da máquina.

![Cloud_2](https://github.com/larcc-group/opennebula-erad2021/blob/main/img/hosts2.png)

Por fim, verifique se a máquina adicionada aparece com o status ON. Isso deve acontecer em até 1 min após sua adicão ao Front-end. 

![Cloud_3](https://github.com/larcc-group/opennebula-erad2021/blob/main/img/hosts3.png)

Caso o status apareça como err, verifique o log em ``/var/log/one/oned.log`` do front-end. Provavelmente o problema esta relacionado ao SSH.

# Criar VMs
A criação de VMs pode ser feito por ambos usuários administradores ou comuns. Aqui usaremos um usuário comum para demonstrar essa etapa. Para isso logamos no Sunstone com o usuário erad.
![vm1](https://github.com/larcc-group/opennebula-erad2021/blob/main/img/vm1.png)
Após vamos na aba VMs (circulado em vermelho)
![vm2](https://github.com/larcc-group/opennebula-erad2021/blob/main/img/vm2.png)
Por fim completamos as informações com o nome das VMs e a quantidade de recursos computacionais.
![vm3](https://github.com/larcc-group/opennebula-erad2021/blob/main/img/vm3.png)
Após poucos minutos teremos a VM pronto para acesso.

## Experimentação com programas paralelos
Uma vez criada uma VM, vamos realizar uma experimentação usando programas paralelos com MPI. Para isso, vamos:

**Atualizar o sistema:** ``apt update -y && apt upgrade -y``

**Instalar alguns pacotes:** ``apt install make gfortran openmpi-bin libopenmpi-dev g++ openssh-server vim -y``

**Editar o hostname:** ``vim /etc/hostname``

**Editar o arquivo hosts:** ``vim /etc/hosts``

**Criar um novo usuário e logar neste:** ``adduser erad`` ``su erad``

**Criar uma chave RSA:** ``ssh-keygen -t rsa``

**Liberar o acesso SSH para a VM:** ``cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys``

Apenas no primeiro acesso será necessário aceitar a conexão, a partir da próxima vez, ela será feita de forma automática e sem senha. Agora vamos realizar o download do benchmark NAS, logo após a de-compressão, sendo feita da seguinte maneira:

``cd $HOME; wget https://www.nas.nasa.gov/assets/npb/NPB3.4.1.tar.gz; tar -zxvf NPB3.4.1.tar.gz; cd NPB3.4.1/NPB3.4-MPI/``

Os benchmarks serão compilados usando um arquivo de configuração do compilador e outro da suíte, ambos localizados no diretório config. Por primeiro realizaremos a copia dos arquivos de configuração.

``cp config/make.def.template config/make.def``

``cp config/suite.def.template config/suite.def``

Após realizaremos uma alteração no arquivo de compilação, sendo a troca do compilador Fortran para mpifort. Para realizar essas alteração  utilize o comando abaixo:

``sed -i "s/MPIFC = mpif90/MPIFC = mpifort/g" config/make.def``

O arquivo da suíte descreve os benchmarks e tamanhos de execução (definidos em letras). Por padrão todos os programas estão listados para serem compilados com a classe S, mas iremos modificá-los para uma classe com maior entrada de dados. Para realizar isso, execute os comandos a seguir que realizam a inserção das aplicações junto com a classe A no arquivo suite.def.

``for bench in bt cg ep ft is lu mg sp; do``

``for size in A; do``

``echo "$bench    $size" >> config/suite.def;``

``done;``

``done``

Agora realizamos a compilação dos programas, utilizando o comando:

``make suite``

Podemos criar uma template da instância. Para criar, primeiro precisamos nos logar na interface web do OpenNebula, clicar na representação da VM e desligá-la. Após ir no ícone de salvar em verde (mostrado na imagem abaixo) e aguardar o processo terminar.

![vm](https://github.com/larcc-group/opennebula-erad2021/blob/main/img/vm.png)

Por fim, podemos religar a instância normalmente, clicando no ícone “Play” e criar uma nova VM pré-configurada usando a template. Para realizara criação da VM, deve-se utilizar o processo já descrito no inicio deste documento e selecionar o nome da template salva. Com a nova VM criada, precisamos apenas modificar o nome desta no arquivo hostname para inst2, e adicionamos o IP e hostname no arquivo hosts. É necessário reiniciar a VM.

``vim /etc/hostname``

``vim /etc/hosts``

Ainda, na primeira VM configurada, também é necessário adicionar o IP e hostname no arquivo hosts da VM criada a partir da template.

``vim /etc/hosts``

Agora, é necessário realizar o primeiro acesso entre as VMs e após esse acesso, esse processo será realizado sem senha. Assim, através da utilização da template para criar a segunda VM (poderiam ser N VMs), criou-se um ambiente computacional totalmente funcional em menos de 5 minutos. Pode-se então executar uma aplicação usando o seguinte comando:

``mpiexec -np 4 --host inst1,inst1,inst2,inst2 NPB3.4.1/NPB3.4-MPI/bin/ft.A.x``

Desta forma, estamos executando a aplicação FT classe A com 4 processos localizados 2 em cada instância.  Ainda poderíamos fazer essa delimitação do número de processos usando um arquivo:

``echo "inst1 slots=2" > hostsmpi``

``echo "ints2 slots=2" >> hostsmpi``

Assim, podemos modificar o comando de execução para:

``mpiexec -np 4 --machinefile hostsmpi NPB3.4.1/NPB3.4-MPI/bin/ft.A.x``