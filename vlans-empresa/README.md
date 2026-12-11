# Lab: VLANs na rede da empresa

A rede do [projeto da empresa](../projeto-rede-2008/) dividida em VLANs: uma por setor, uma para os servidores e outra para a gerência dos switches. O switch central vira um 3560 de camada 3 e roteia entre as VLANs; o servidor entrega a cada VLAN a sua faixa por DHCP, com o `ip helper-address`. A DIR-03, da Diretoria, fica ligada ao switch do Financeiro, mas continua na VLAN 30.

| VLAN | Nome | Rede | Gateway (SW-CORE) | Quem fica nela |
|---|---|---|---|---|
| 10 | RH | 192.168.11.0/24 | 192.168.11.1 | RH-01, RH-02 e RH-PTR01 (.10, fixo) |
| 20 | FINANCEIRO | 192.168.12.0/24 | 192.168.12.1 | FIN-01 e FIN-02 |
| 30 | DIRETORIA | 192.168.13.0/24 | 192.168.13.1 | DIR-01, DIR-02 e DIR-03 |
| 99 | GERENCIA | 192.168.99.0/24 | 192.168.99.1 | SW-RH .11, SW-FIN .12, SW-DIR .13 |
| 100 | SERVIDORES | 192.168.100.0/24 | 192.168.100.1 | SERVIDOR 192.168.100.10 (DHCP) |
| 999 | NATIVA | — | — | só a VLAN nativa dos troncos |

| Dispositivo | Portas |
|---|---|
| MODEM (1941) | Gi0/1 203.0.113.1/24 → SW-CORE Gi0/1; rota para 192.168.0.0/16 via 203.0.113.2 |
| SW-CORE (3560-24PS) | Fa0/1 acesso VLAN 100 (SERVIDOR); Fa0/2, Fa0/3, Fa0/4 troncos 802.1Q para SW-RH, SW-FIN e SW-DIR; Gi0/1 roteada, 203.0.113.2/24 |
| SW-RH (2960) | Fa0/1–3 VLAN 10; Gi0/1 tronco (10,99,999) |
| SW-FIN (2960) | Fa0/1–2 VLAN 20; Fa0/3 VLAN 30 (DIR-03); Gi0/1 tronco (20,30,99,999) |
| SW-DIR (2960) | Fa0/1–2 VLAN 30; Gi0/1 tronco (30,99,999) |
| SERVIDOR (Server-PT) | Fa0 192.168.100.10/24, gateway 192.168.100.1; pools serverPool, VLAN10-RH, VLAN20-FINANCEIRO e VLAN30-DIRETORIA |

Os troncos usam a VLAN nativa 999, a lista de VLANs permitidas e `switchport nonegotiate`. As portas sem uso ficam desligadas. Os endereços externos são da faixa reservada para documentação (RFC 5737); o NAT para a internet fica fora deste lab.

## Como testar

Num PC, em **Desktop > IP Configuration**, escolha DHCP: o PC recebe um endereço a partir do .100 da rede do seu setor (a DIR-03 recebe um da 192.168.13.0/24). Em **Desktop > Command Prompt** do RH-01:

```
C:\> ping 192.168.12.100
C:\> ping 192.168.100.10
C:\> ping 203.0.113.1
```

Nos switches, `show vlan brief`, `show interfaces trunk` e, no SW-CORE, `show ip route`.

## Arquivos

- `lab-vlans-empresa.pkt`: o lab pronto (Packet Tracer 9.0.1).
- `lab-vlans-empresa.ptc`: as mesmas mudanças por script, com o [PT Controle](https://github.com/helio-andrade/pt-controle), a partir de uma cópia do `lab-projeto-rede-2008.pkt`.
- `cfg/`: a configuração de cada switch e do modem, em texto, para colar na CLI.

## Passo a passo

- [VLANs na rede da empresa: um setor por VLAN no Packet Tracer](https://cod3x.net/vlans-rede-empresa-packet-tracer/)
