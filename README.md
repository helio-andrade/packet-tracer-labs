# Labs do Cisco Packet Tracer

Arquivos de laboratório do Cisco Packet Tracer usados nos posts do [cod3x.net](https://cod3x.net/). Cada pasta tem o arquivo `.pkt`, pronto para abrir, e um README com a topologia, os endereços e o link para o passo a passo.

Os arquivos foram salvos no **Packet Tracer 9.0.1**; versões mais antigas podem não abrir.

| Pasta | Lab | Passo a passo |
|---|---|---|
| [`dhcp-4-pcs`](dhcp-4-pcs/) | servidor DHCP, switch 2960 e 4 PCs | [roteiro pela interface](https://cod3x.net/roteiro-packet-tracer-dhcp-interface/) e [versão por script](https://cod3x.net/packet-tracer-laboratorio-dhcp-por-script/) |
| [`dhcp-internet-nat`](dhcp-internet-nat/) | servidor DHCP, impressora com IP fixo, 2 PCs, roteador com NAT, modem DSL, nuvem e servidor da internet com HTTP e DNS | [Servidor DHCP no Packet Tracer](https://cod3x.net/servidor-dhcp-packet-tracer/) |
| [`ssh-roteador`](ssh-roteador/) | roteador 1941 com SSH versão 2, AAA com usuário local e vty só com SSH, switch 2960 e PC de administração | [Lab de SSH em roteadores Cisco](https://cod3x.net/lab-configuracao-do-acesso-remoto-com-ssh-em-roteadores-cisco/) |
| [`projeto-rede-2008`](projeto-rede-2008/) | projeto de rede de uma empresa: modem 1941, servidor com duas placas e DHCP, switch central, um switch por setor, 7 PCs e impressora | [Projeto de rede com Windows Server 2008 R2](https://cod3x.net/projeto-rede-windows-server-2008/) |
| [`projeto-rede-2008-iniciantes`](projeto-rede-2008-iniciantes/) | o mesmo projeto com os nomes e os endereços do enunciado da avaliação (modem 201.76.136.1/21, servidor 201.76.140.210/21, SWITCH-CORE e SW01-RH, SW02-FINANCEIRO e SW03-DIRETORIA) | [Projeto de rede para iniciantes, só pelas janelas](https://cod3x.net/projeto-rede-windows-server-2008-iniciantes/) |
| [`vlans-empresa`](vlans-empresa/) | a rede do projeto dividida em VLANs: switch 3560 de camada 3 com SVIs, troncos 802.1Q com VLAN nativa 999, DHCP com um pool por VLAN e `ip helper-address` | [VLANs na rede da empresa](https://cod3x.net/vlans-rede-empresa-packet-tracer/) |
| [`nat-empresa`](nat-empresa/) | a rede com VLANs saindo para a internet: NAT com sobrecarga (PAT) no roteador da borda, roteador do provedor e servidor com DNS e HTTP | [NAT na rede da empresa](https://cod3x.net/nat-rede-empresa-packet-tracer/) |
| [`nuvem-cloud-pt`](nuvem-cloud-pt/) | três labs com a nuvem (Cloud-PT): DSL com DHCP e PPPoE, cabo com roteador doméstico e TV, Frame Relay com LMI Cisco, ANSI e Q.933a, subinterfaces e OSPF, e acesso discado | [A nuvem do Packet Tracer em três labs](https://cod3x.net/nuvem-cloud-pt-packet-tracer/) |
| [`dhcp-roteador-cisco`](dhcp-roteador-cisco/) | servidor DHCP num roteador Cisco: um pool por VLAN com subinterfaces, faixas excluídas, filial com `ip helper-address`, switches com gerência por DHCP e conflito de endereço | [Servidor DHCP no roteador Cisco](https://cod3x.net/servidor-dhcp-roteador-cisco-packet-tracer/) |
| [`config-basica-roteador`](config-basica-roteador/) | configuração básica de roteador 1941: console, senhas, banner, interface, Telnet, SSH versão 2, ACL nas vty e bloqueio de logins | [Configuração básica de roteadores Cisco](https://cod3x.net/c/24881/) (13 aulas) |

Para montar e conferir labs por script, veja também o [PT Controle](https://github.com/helio-andrade/pt-controle).

## Licença

MIT. O Cisco Packet Tracer é da Cisco e não faz parte deste repositório.
