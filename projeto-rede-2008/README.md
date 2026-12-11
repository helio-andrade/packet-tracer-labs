# Lab: projeto de rede de uma empresa com um servidor Windows

Topologia do projeto de rede de uma empresa pequena, com três setores e sete funcionários. Um servidor com duas placas fica entre o modem do provedor e a rede interna e faz o papel de controlador de domínio, DNS, DHCP, roteador com NAT e servidor de arquivos. A rede interna tem um switch central e um switch por setor.

| Dispositivo | Porta | Endereço |
|---|---|---|
| Internet (Cloud-PT) | Ethernet6 → MODEM Gi0/0 | — |
| MODEM (1941) | Gi0/0 → Internet; Gi0/1 → SERVIDOR Fa0 | Gi0/0 198.51.100.2/30; Gi0/1 203.0.113.1/24 |
| SERVIDOR (Server-PT com o módulo PT-HOST-NM-1CFE) | Fa0 (Externa) → MODEM; Fa1 (LAN) → SW-CORE Fa0/1 | Fa0 203.0.113.2/24, gateway 203.0.113.1; Fa1 192.168.10.1/24 |
| SW-CORE (2960-24TT) | Fa0/2, Fa0/3 e Fa0/4 → switches dos setores | sem IP |
| SW-RH, SW-FIN, SW-DIR (2960-24TT) | Gi0/1 → SW-CORE | sem IP |
| RH-01, RH-02 (PC-PT) | → SW-RH | DHCP |
| RH-PTR01 (Printer-PT) | → SW-RH Fa0/3 | 192.168.10.10/24, gateway 192.168.10.1 |
| FIN-01, FIN-02 (PC-PT) | → SW-FIN | DHCP |
| DIR-01, DIR-02, DIR-03 (PC-PT) | → SW-DIR | DHCP |

Os endereços externos são da faixa reservada para documentação (RFC 5737). Os cabos entre switches e entre o modem e o servidor são cruzados.

## DHCP do SERVIDOR

Na FastEthernet1 (LAN): rede 192.168.10.0/24, gateway e DNS 192.168.10.1, faixa de 192.168.10.100 a 192.168.10.199. A impressora tem o IP .10, fora da faixa; no servidor Windows do projeto, ele vem de uma reserva pelo MAC.

## Como testar

Num PC, em **Desktop > IP Configuration**, escolha DHCP: o PC recebe um endereço a partir de 192.168.10.100. Em **Desktop > Command Prompt**:

```
C:\> ping 192.168.10.1
C:\> ping 192.168.10.10
```

No Packet Tracer, o Server-PT não faz roteamento nem NAT: o lab documenta a topologia e testa a parte local da rede. A configuração completa (Active Directory, DHCP com reserva, NAT, contas, pasta compartilhada e GPOs) é feita num Windows Server 2008 R2 no VirtualBox, no passo a passo abaixo.

## Arquivos

- `lab-projeto-rede-2008.pkt`: o lab pronto (Packet Tracer 9.0.1).
- `lab-projeto-rede-2008.ptc`: o mesmo lab montado e configurado por script, com o [PT Controle](https://github.com/helio-andrade/pt-controle).

## Passo a passo

- [Projeto de rede com Windows Server 2008 R2: AD, DHCP, NAT e GPO num servidor só](https://cod3x.net/projeto-rede-windows-server-2008/)
