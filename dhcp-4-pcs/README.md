# Lab: servidor DHCP com 4 PCs

Um switch 2960, um servidor com IP fixo e serviço DHCP e quatro PCs que recebem o endereço automaticamente.

| Dispositivo | Porta no switch | Endereço |
|---|---|---|
| Server0 | Fa0/24 | 192.168.1.10/24 (fixo) |
| PC0 a PC3 | Fa0/1 a Fa0/4 | DHCP: 192.168.1.100 a .103 |
| Switch0 (2960-24TT) | – | sem IP |

- Pool do DHCP (`serverPool`): início 192.168.1.100, 50 usuários (até .149), gateway 192.168.1.1 e DNS 192.168.1.10.
- O gateway 192.168.1.1 não existe neste lab; ele fica na configuração para quando a rede ganhar um roteador.

## Arquivos

- `lab-dhcp.pkt`: o lab pronto (Packet Tracer 9.0.1).
- `lab-dhcp.ptc`: o mesmo lab montado por script, com o [PT Controle](https://github.com/helio-andrade/pt-controle).

## Passo a passo

- [Roteiro prático: laboratório de DHCP no Packet Tracer, passo a passo](https://cod3x.net/roteiro-packet-tracer-dhcp-interface/)
- [Laboratório de DHCP no Packet Tracer montado por script](https://cod3x.net/packet-tracer-laboratorio-dhcp-por-script/)
