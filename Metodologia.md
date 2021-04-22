Para este projeto vamos usar máquinas virtuais simulando um ambiente real. Além disso teremos as duas máquinas virtuais conectando via rede (LAN) e tendo IP real para conectividade (estamos testando via modo bridge usando VirtualBox como gerenciador de máquinas virtuais), podemos através dos testes colocar essas máquinas em outros ambientes (WAN) em qualquer computador na internet (desde que tenha o VirtualBox configurado com a nossa máquina virtual salva).

![Metodology](https://raw.githubusercontent.com/agenteph/my5Gc-non3gpp-Case/main/docs/modelo1.png)

A máquina 01 usa o Núcleo do [my5G Core](my5g.github.io) (uma iniciativa que torna os sistemas de software 5G acessíveis também a não especialistas, ou seja, um "how-to" de fácil entendimento. Além disso, a iniciativa tem interesse em permitir o uso de sistemas de software 5G em uma grande variedade de cenários. Por fim, a iniciativa my5G visa criar um ambiente amigável para que alunos, pesquisadores e profissionais aprendam e contribuam com os sistemas de software 5G), o my5G usa como base  núcleo [Free5GC](https://www.free5gc.org) (que é um projeto de código aberto para redes de núcleo móvel de 5ª geração (5G). O objetivo final deste projeto é implementar a rede principal 5G (5GC) definida no 3GPP Versão 15 (R15) e além.

A máquina 02 usa a mesma base do núcleo acima, mas neste caso atua como uma UE, que é equipamento do usuário, que no nosso caso é uma máquina virtual 02. Nela temos novamente a base do framework my5g para uma UE, [veja aqui mais detalhes](https://github.com/my5G/my5G-non3GPP-access).

Assim temos a máquina 01 e a máquina 02 conectados via modo bridge usando IP LAN (WLAN) e testando o acesso em ambas. Logo mais a frente vamos usar alguns testes para envolver melhor os resultados de conectividade.

