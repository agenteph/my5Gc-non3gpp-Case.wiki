## Recommended Environment for Machine 01 - Core.

Software (minimum) You can use actual versions like Ubuntu 20.04:

    OS: Ubuntu 20.04
    gcc 7.3.0
    Go 1.14.4 linux/amd64
    kernel version 5.0.0-23-generic or higher (for UPF)

        Notes:  
            - You can use `uname -r` to check your current kernel version.  
            - Also tested on Ubuntu 20.04 with `5.4.0-53-generic` kernel version.   
            - You can use `go version` to check your current Go version.

- Hardware minimum
    - CPU: Intel i5 processor
    - RAM: 4GB
    - Hard drive: 40G
    - NIC card: 1Gbps ethernet card

- Hardware recommended
    - CPU: Intel i7 processor
    - RAM: 8GB
    - Hard drive: 160G
    - NIC card: 10Gbps ethernet card

## Recommended Environment for Machine 02 - UE.

 - Software (minimum) You can use actual versions like Ubuntu 16.04 or higher
 
		OS: Ubuntu 16.04 or higher
		gcc 7.3.0
		Go 1.14.4 linux/amd64

Requirements

	Go 1.4.4

Compilation

     cd ~
     git clone --recursive https://github.com/my5G/my5G-core
     git clone https://github.com/my5G/UE-IoT-non3GPP my5G-core/src/ue
     cd my5G-core
     go build -o bin/ue -x src/ue/ue.go

Usage (create the ipsec link required)

	ip link add ipsec0 type vti local LOCAL_UE_IP remote N3IWF_IP key 5
	ip link set ipsec0 up

execute UE in background

	./ue &

trigger initial registration procedure

	./src/ue/trigger_initial_request.sh
    
    Options:
      --ue_addr         address in which the UE is listening to trigger procedures
      --ue_port         port in which the UE is listening to trigger procedures
      --scheme          [https|http]
      --n3iwf_address   address of the n3iwf
      --supi_or_suci    unique subscriber identifier
      --k               key
      --opc             operator code
      --ike_bind_addr   address to bind UE IKE to

## Installation on Machine 01

> All steps must be run from the `/home/<user>` folder with `sudo` privileges. If you are going to customize or install as `root`, please set paths, folders and tools according to your new configuration.

### A. Pre-requisite

 1. General required packages 
    ```bash
    sudo apt -y update && sudo apt -y upgrade
    sudo apt -y install mongodb wget git net-tools
    sudo systemctl status mongodb
    # if mongodb is not active
    sudo systemctl start mongodb
    ```

2. Require go language

    If another version of Go is installed

    ```bash
    # Please remove the previous Go version
    sudo rm -rf /usr/local/go
    ```
    ```bash
    # Install Go 1.14.4 in AMD64
    wget https://dl.google.com/go/go1.14.4.linux-amd64.tar.gz
    sudo tar -C /usr/local -zxvf go1.14.4.linux-amd64.tar.gz
    ```
    ```bash
    # Install Go 1.14.4 in i386
    wget https://golang.org/dl/go1.14.4.linux-386.tar.gz
    sudo tar -C /usr/local -zxvf go1.14.4.linux-386.tar.gz
    ```


    Clean installation
    ```bash 
    # Install Go 1.14.4 in AMD64
    wget https://dl.google.com/go/go1.14.4.linux-amd64.tar.gz
    sudo tar -C /usr/local -zxvf go1.14.4.linux-amd64.tar.gz

    # Install Go 1.14.4 in i386
    wget https://golang.org/dl/go1.14.4.linux-386.tar.gz
    sudo tar -C /usr/local -zxvf go1.14.4.linux-386.tar.gz

    mkdir -p ~/go/{bin,pkg,src}
    echo 'export GOPATH=$HOME/go' >> ~/.bashrc
    echo 'export GOROOT=/usr/local/go' >> ~/.bashrc
    echo 'export PATH=$PATH:$GOPATH/bin:$GOROOT/bin' >> ~/.bashrc
    source ~/.bashrc
    ```

3. Required packages for control and user planes
    ```bash
    sudo apt -y update
    sudo apt -y install gcc cmake autoconf build-essential
    sudo apt -y install libtool pkg-config libmnl-dev libyaml-dev 
    go get -u github.com/sirupsen/logrus
    go get -u github.com/calee0219/fatal
    ```
4. Installing kernel module
    > * Required minimum kernel version `5.0.0-23-generic`. This request is from the module **gtp5g**.  
    > * Some linux kernel versions between `5.0.0-23-generic` and `5.4.0-53-generic` were tested without problems.   
    > * For any more details please check [here](https://github.com/PrinzOwO/gtp5g). 

    Please check Linux kernel version if it is `5.0.0-23-generic` or higher
    ```bash
    uname -r
    ```

    Get Linux kernel module 5G GTP-U
    ```bash
    cd ~
    git clone https://github.com/PrinzOwO/gtp5g.git
    ```
    Install Linux kernel module 5G GTP-U
    ```bash
    cd ~/gtp5g
    make
    sudo make install
    ```
5. Network Setting
    ```bash
    sudo sysctl -w net.ipv4.ip_forward=1
    sudo iptables -t nat -A POSTROUTING -o <dn_interface> -j MASQUERADE
    sudo systemctl stop ufw
    ```

### B. Install my5G-core entities
    
1. Clone the My5G-core project and its submodules
    ```bash
    cd ~
    git clone https://github.com/my5G/my5G-core.git
    cd ~/my5G-core
    git checkout master
    git submodule sync
    git submodule update --init --jobs `nproc`
    git submodule foreach git checkout master
    git submodule foreach git pull --jobs `nproc`
    ```

2. Run the script to install dependent packages
    ```bash
    cd ~/my5G-core
    go mod download
    ```
3. Compile network function services in `my5g-core`
    ```bash
    cd ~/my5G-core
    make all 
    ```
4. Customize the NFs as desired. The NF configuration file is `~/my5G-core/config/<someNF>cfg.conf`, for example: `~/my5G-core/config/amfcfg.conf`. Samples files are located on: `~/my5G-core/sample/` 

## Checking
The goal is to validate the installation procedures in order to check if everything is ok.

### A. Run the Core Network 

Run whole core network for test if everything its ok.

     cd ~/my5G-core 
     ./run.sh

## Installation on Machine 02

Ubuntu Server para a UE (1gb de RAM) para teste.

1. Pacotes Necessários:

		sudo apt -y update && sudo apt -y upgrade
		sudo apt -y install mongodb wget git net-tools
		sudo systemctl status mongodb 
		if mongodb its not active set:
		sudo systemctl start mongodb

* Instalando o GO para compilação

    ```bash
    # Install Go 1.14.4 in AMD64
    wget https://dl.google.com/go/go1.14.4.linux-amd64.tar.gz
    sudo tar -C /usr/local -zxvf go1.14.4.linux-amd64.tar.gz
    ```
    ```bash
    # Install Go 1.14.4 in i386
    wget https://golang.org/dl/go1.14.4.linux-386.tar.gz
    sudo tar -C /usr/local -zxvf go1.14.4.linux-386.tar.gz
    ```

		mkdir -p ~/go/{bin,pkg,src}
		echo 'export GOPATH=$HOME/go' >> ~/.bashrc
		echo 'export GOROOT=/usr/local/go' >> ~/.bashrc
		echo 'export PATH=$PATH:$GOPATH/bin:$GOROOT/bin' >> ~/.bashrc
		source ~/.bashrc

3. Finalizando a instalação com mais pacotes necessários:

		sudo apt -y update
		sudo apt -y install gcc cmake autoconf build-essential
		sudo apt -y install libtool pkg-config libmnl-dev libyaml-dev 
		go get -u github.com/sirupsen/logrus
		go get -u github.com/calee0219/fatal

4. Configurações de Rede

		sudo sysctl -w net.ipv4.ip_forward=1
		sudo iptables -t nat -A POSTROUTING -o <dn_interface> -j MASQUERADE
		sudo systemctl stop ufw

5. Instalando o my5G-core

		cd ~
		git clone https://github.com/my5G/my5G-core.git
		cd ~/my5G-core
		git checkout master
		git submodule sync
		git submodule update --init --jobs `nproc`
		git submodule foreach git checkout master
		git submodule foreach git pull --jobs `nproc`

Verificando as Dependencias:

	cd ~/my5G-core
	go mod download

Compilando o my5g

	cd ~/my5G-core
	make all

Baixando o Módulo UE para conexão.

	cd ~
	git clone --recursive https://github.com/my5G/my5G-core
	git clone https://github.com/my5G/my5G-non3GPP-access.git my5G-core/src/ue
	cd my5G-core
	go build -o bin/ue -x src/ue/ue.go

###  Tudo pronto até aqui. Agora vamos configurar o acesso entre o núcleo my5G-cre (machine 01) e a UE (machine 02) via LAN para o estudo de caso para testar a conexão non-3GPP conforme imagem abaixo.

(imagem com o exemplo de conexão para a configuração de acesso).
