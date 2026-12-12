# Lab: projeto de rede da empresa, versão para iniciantes

A mesma rede do lab [`projeto-rede-2008`](../projeto-rede-2008/), com os nomes e os endereços do enunciado da avaliação: um servidor com duas placas entre o modem do provedor e a rede interna, um switch central e um switch por setor, com sete PCs e a impressora do RH. As notas ao lado dos equipamentos trazem os endereços.

| Dispositivo | Porta | Endereço |
|---|---|---|
| Internet (Cloud-PT) | → MODEM Gi0/0 | — |
| MODEM (1941) | Gi0/0 → Internet; Gi0/1 → SERVIDOR Fa0 | Gi0/1 201.76.136.1/21 (255.255.248.0) |
| SERVIDOR (Server-PT com o módulo PT-HOST-NM-1CFE) | Fa0 (Externa) → MODEM; Fa1 (LAN) → SWITCH-CORE | Fa0 201.76.140.210/21, gateway 201.76.136.1, DNS 201.76.128.43; Fa1 192.168.10.1/24 |
| SWITCH-CORE (2960-24TT) | → switches dos setores | sem IP |
| SW01-RH, SW02-FINANCEIRO, SW03-DIRETORIA (2960-24TT) | → SWITCH-CORE | sem IP |
| RH-01, RH-02 (PC-PT) | → SW01-RH | DHCP |
| RH-PTR01 (Printer-PT) | → SW01-RH | 192.168.10.10/24, gateway 192.168.10.1 |
| FIN-01, FIN-02 (PC-PT) | → SW02-FINANCEIRO | DHCP |
| DIR-01, DIR-02, DIR-03 (PC-PT) | → SW03-DIRETORIA | DHCP |

Os endereços da placa externa, do modem e do DNS (201.76.x.x) são os do enunciado e servem só para o exercício. O segundo DNS do enunciado, 201.76.128.34, fica anotado no plano: o Server-PT aceita um DNS só. Os cabos entre switches e entre o modem e o servidor são cruzados.

## DHCP do SERVIDOR

Na FastEthernet1 (LAN): gateway e DNS 192.168.10.1, a partir de 192.168.10.100, com 100 endereços. A impressora tem o IP .10, fora da faixa; no servidor Windows do projeto, ele vem de uma reserva pelo MAC 00:19:B9:FB:E2:58.

## Como testar

Num PC, em **Desktop > IP Configuration**, escolha DHCP: o PC recebe um endereço a partir de 192.168.10.100, com o gateway e o DNS 192.168.10.1.

No Packet Tracer, o Server-PT não faz Active Directory, roteamento nem NAT: o lab documenta a topologia e testa a parte local da rede. O servidor de verdade é montado num Windows Server 2008 R2 no VirtualBox, no passo a passo abaixo, só pelas janelas.

## Arquivos

- `lab-projeto-rede-2008-iniciantes.pkt`: o lab pronto (Packet Tracer 9.0.1).

## Passo a passo

- [Projeto de rede com Windows Server 2008 R2 para iniciantes, só pelas janelas](https://cod3x.net/projeto-rede-windows-server-2008-iniciantes/)
- Versão com comandos: [Projeto de rede com Windows Server 2008 R2: AD, DHCP, NAT e GPO num servidor só](https://cod3x.net/projeto-rede-windows-server-2008/)
