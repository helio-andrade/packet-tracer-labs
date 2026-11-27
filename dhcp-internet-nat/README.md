# Lab: servidor DHCP, impressora com IP fixo e saída para a internet com NAT

Rede interna 192.168.10.0/24 com servidor DHCP dedicado, impressora com endereço fixo e dois PCs; um roteador com IP público e NAT leva a rede, por um modem DSL e uma nuvem, até um servidor que faz o papel da internet (HTTP e DNS).

| Dispositivo | Ligação | Endereço |
|---|---|---|
| Router0 (1941, hostname Operadora) | G0/1 no switch (Gig0/1); G0/0 no modem DSL | LAN 192.168.10.1/24; WAN 203.0.113.2/30 |
| Server0 (servidor DHCP) | Fa0/1 | 192.168.10.2/24 (fixo) |
| PC0 e PC1 | Fa0/2 e Fa0/3 | DHCP: 192.168.10.100 e .101 |
| Printer0 | Fa0/4 | 192.168.10.5/24 (fixo, fora do pool) |
| DSL Modem0 | Port 1 no roteador; Port 0 (telefone) na Modem4 da nuvem | – |
| Cloud0 | Modem4 ↔ Ethernet6 (Config > DSL) | – |
| Server1 (internet) | Ethernet6 da nuvem | 203.0.113.1/30; HTTP e DNS (`www.cod3x.net` → 203.0.113.1) |

- Pool do DHCP (`serverPool`): início 192.168.10.100, 100 usuários (até .199), gateway 192.168.10.1 e DNS 203.0.113.1.
- Os endereços 203.0.113.x são da faixa reservada para documentação (RFC 5737).
- A configuração do roteador está em `operadora.txt`.

## Testes

No PC0, em Desktop > Command Prompt: `ipconfig /all`, `ping 192.168.10.1`, `ping 192.168.10.5` e `ping www.cod3x.net`; em Desktop > Web Browser, `http://www.cod3x.net`. No roteador: `show ip nat translations`.

## Passo a passo

- [Servidor DHCP no Packet Tracer: lab com 2 PCs, impressora e saída para a internet](https://cod3x.net/servidor-dhcp-packet-tracer/)
