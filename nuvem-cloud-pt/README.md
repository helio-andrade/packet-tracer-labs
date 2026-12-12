# Labs: a nuvem do Packet Tracer (Cloud-PT)

Três laboratórios com a nuvem do Packet Tracer, a Cloud-PT, fazendo o papel da rede da operadora. Juntos, eles cobrem o maior número de variações que a nuvem aceita, para servir de referência a outros labs.

| Arquivo | Lab | Variações |
|---|---|---|
| `lab1-nuvem-acesso.pkt` | provedor de internet com quatro clientes | DSL com DHCP; DSL com PPPoE no PC; DSL com PPPoE num 1941 (Dialer); cabo com roteador doméstico; TV a cabo com divisor |
| `lab2-nuvem-frame-relay.pkt` | MATRIZ e quatro filiais em Frame Relay | interface física com Inverse ARP; subinterfaces ponto a ponto e multiponto; LMI Cisco, ANSI e Q.933a; encapsulamento IETF; mapas estáticos; OSPF em rede NBMA |
| `lab3-nuvem-discada.pkt` | acesso discado | modems nos PCs (PT-HOST-NM-1AM) e no roteador (WIC-2AM); números de telefone na nuvem; usuário e senha; duas ligações ao mesmo tempo |

## Lab 1: a nuvem como rede de acesso

| Dispositivo | Interface | Endereço | Papel |
|---|---|---|---|
| PROVEDOR (2911) | Gi0/0 → Ethernet6 da NUVEM | 100.64.1.1/24 | rede DSL: DHCP (pool DSL) e servidor PPPoE |
| PROVEDOR (2911) | Gi0/1 → FastEthernet8 da NUVEM | 100.64.2.1/24 | rede de cabo: DHCP (pool CABO) |
| PROVEDOR (2911) | Gi0/2 → SITE | 203.0.113.1/24 | gateway do SITE; pool PPPoE 100.64.10.10–50 |
| SITE (Server-PT) | Fa0 | 203.0.113.10/24 | DNS (`www.example.com`) e HTTP |
| PC-A | Fa0 → MODEM-A → Modem4 | 100.64.1.10 (DHCP) | cliente A |
| PC-B | Dialer1 (Fa0 → MODEM-B → Modem5) | 100.64.10.x/32 (PPPoE) | cliente B: usuário `casab`, senha `cisco123`, DNS à mão |
| EMPRESA-D (1941) | Dialer1 (Gi0/0 → MODEM-D → Modem9) | 100.64.10.x/32 (PPPoE) | cliente D: usuário `empresad`, senha `cisco123` |
| CASA-C (HomeRouter-PT-AC) | Internet → MODEM-C → divisor → Coaxial7 | 100.64.2.10 (DHCP) | cliente C; LAN 192.168.0.0/24 com NAT |
| TV-C (TV-PT) | Port 0 → divisor | - | canais em `tv/` (TV Settings da nuvem) |

Na nuvem: módulos PT-CLOUD-NM-1CFE (encaixe 8) e PT-CLOUD-NM-1AM (encaixe 9); **Connections > DSL** com Modem4, Modem5 e Modem9 para Ethernet6; **Connections > Cable** com Coaxial7 para FastEthernet8; Provider Network da Ethernet6 em DSL e da FastEthernet8 em Cable.

Depois de abrir o arquivo, o PC-B precisa de um novo **Connect** em **Desktop > PPPoE Dialer**. Ao abrir, as imagens da TV podem não ser achadas no seu computador: escolha de novo os arquivos de `tv/` em **Config > TV Settings** da NUVEM.

## Lab 2: Frame Relay pela nuvem

| Porta da nuvem | Roteador | LMI | DLCI | PVC |
|---|---|---|---|---|
| Serial0 | MATRIZ S0/0/0 | Cisco | 102, 103 | 102 ↔ 201, 103 ↔ 301 |
| Serial1 | FILIAL1 S0/0/0 (10.1.12.2/30) | Cisco | 201 | física, Inverse ARP |
| Serial2 | FILIAL2 S0/0/0.301 (10.1.13.2/30) | ANSI | 301 | subinterface ponto a ponto |
| Serial3 | MATRIZ S0/0/1 | Q933a | 104, 105 | 104 ↔ 401, 105 ↔ 501 |
| Serial8 | FILIAL3 S0/0/0 (10.1.100.3/29) | Cisco | 401 | IETF, mapas estáticos |
| Serial9 | FILIAL4 S0/0/0 (10.1.100.4/29) | Cisco | 501 | mapas no mesmo DLCI |

A MATRIZ (10.1.12.1, 10.1.13.1 e 10.1.100.1) usa subinterfaces ponto a ponto na S0/0/0 e uma multiponto na S0/0/1. O OSPF roda na área 0, com `neighbor` na MATRIZ e prioridade 0 nas filiais 3 e 4. As LANs são 192.168.10.0/24 (MATRIZ) a 192.168.14.0/24 (FILIAL4), com um PC `.10` em cada.

## Lab 3: acesso discado

| Dispositivo | Porta | Telefone | Endereço |
|---|---|---|---|
| CENTRAL (2811 + WIC-2AM) | Modem0/0/0 → Modem8 | 5552000 | 10.10.1.1/24 |
| CENTRAL (2811 + WIC-2AM) | Modem0/0/1 → Modem9 | 5552001 | 10.10.2.1/24 |
| CENTRAL | Fa0/0 → SRV | - | 172.16.1.1/24 |
| CASA-1 (PC + PT-HOST-NM-1AM) | Modem0 → Modem4 | 5551001 | 10.10.1.2/24, disca 5552000 com `casa1` / `cisco1` |
| CASA-2 (PC + PT-HOST-NM-1AM) | Modem0 → Modem5 | 5551002 | 10.10.2.2/24, disca 5552001 com `casa2` / `cisco2` |
| SRV (Server-PT) | Fa0 | - | 172.16.1.10/24 |

Depois de abrir o arquivo, disque de novo em **Desktop > Dial-up** nas duas casas.

## Como testar

- Lab 1: `ping www.example.com` nos PCs A, B e C; `ping 203.0.113.10` na EMPRESA-D; `show pppoe session` no PROVEDOR; o navegador do PC-C em `http://www.example.com`.
- Lab 2: `show frame-relay map`, `show frame-relay pvc`, `show frame-relay lmi` e `show ip ospf neighbor`; `tracert 192.168.14.10` no PC-3.
- Lab 3: `ping 172.16.1.10` nas casas e `ping 10.10.1.2` na CASA-2.

## Arquivos

- `lab1-nuvem-acesso.pkt`, `lab2-nuvem-frame-relay.pkt`, `lab3-nuvem-discada.pkt`: os labs prontos (Packet Tracer 9.0.1).
- `cfg/`: a configuração de cada roteador, em texto, para colar na CLI.
- `tv/`: as imagens dos dois canais de TV do lab 1.

Os endereços de fora são das faixas reservadas para documentação (RFC 5737) e para a rede interna das operadoras (RFC 6598), e `example.com` é reservado para exemplos (RFC 2606).

## Passo a passo

- [A nuvem do Packet Tracer: DSL, cabo, PPPoE, Frame Relay e discagem em três labs](https://cod3x.net/nuvem-cloud-pt-packet-tracer/)
