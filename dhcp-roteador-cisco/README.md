# Lab: servidor DHCP no roteador Cisco

Um roteador Cisco (R1) entrega os endereços de quatro redes: três VLANs ligadas a ele por subinterfaces e uma filial atrás de outro roteador (R2), que repassa os pedidos com o `ip helper-address`. Os dois switches também recebem o endereço de gerência por DHCP. O SRV faz só o papel de DNS.

| Rede | Endereço | Gateway | Excluídos | Pool |
|---|---|---|---|---|
| VLAN 10 ADM | 192.168.10.0/24 | R1 Gi0/0.10 (.1) | .1 a .19 | `ADM` |
| VLAN 20 LAB | 192.168.20.0/24 | R1 Gi0/0.20 (.1) | .1 a .9 | `LAB` |
| VLAN 99 GERENCIA | 192.168.99.0/24 | R1 Gi0/0.99 (.1) | .1 a .9 | `GERENCIA` |
| FILIAL | 192.168.30.0/24 | R2 Gi0/0 (.1) | .1 a .9 | `FILIAL` |
| Enlace R1–R2 | 10.0.0.0/30 | - | - | - |

| Dispositivo | Endereço | Como |
|---|---|---|
| SRV (Server-PT) | 192.168.10.5 | fixo; DNS de `empresa.internal`, DHCP desligado |
| IMP (Printer-PT) | 192.168.10.10 | fixo |
| PC-ADM1 | 192.168.10.20 | DHCP |
| PC-LAB1, PC-LAB2 | 192.168.20.11 e .12 | DHCP |
| SW1 (Vlan99) | 192.168.99.10 | DHCP |
| SW2 (Vlan1) | 192.168.30.10 | DHCP pelo relay |
| PC-FIL1, PC-FIL2 | 192.168.30.11 e .12 | DHCP pelo relay |

## Como testar

- No R1: `show ip dhcp binding`, `show ip dhcp pool` e `show ip dhcp conflict`.
- No PC-FIL1: `ipconfig /all` mostra o servidor DHCP 10.0.0.1, do outro lado do R2.
- Nos PCs: `ping srv.empresa.internal`.
- Conflito: ponha um PC da VLAN 20 com IP fixo dentro do pool e peça um endereço em outro.
- Sem o relay: tire o `ip helper-address` do R2 e use `ipconfig /release` e `ipconfig /renew` num PC da filial.

O Packet Tracer não aceita a reserva por MAC (`host`, `client-identifier`), o `lease` nem o `ip dhcp ping packets`.

## Arquivos

- `lab-dhcp-roteador.pkt`: o lab pronto (Packet Tracer 9.0.1).
- `cfg/`: a configuração de cada roteador e switch, em texto, para colar na CLI.

## Passo a passo

- [Servidor DHCP no roteador Cisco: pools por VLAN, relay e conflitos no Packet Tracer](https://cod3x.net/servidor-dhcp-roteador-cisco-packet-tracer/)
