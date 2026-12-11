# Lab: NAT na rede da empresa

A rede do [lab de VLANs](../vlans-empresa/) com saída para a internet. O MODEM faz NAT com sobrecarga (PAT): as cinco VLANs (192.168.0.0/16) saem com o endereço público 198.51.100.2, separadas pela porta. No lugar da nuvem, um roteador PROVEDOR e um servidor SITE fazem o papel da internet. O PROVEDOR não tem rota para as redes 192.168.x: sem o NAT, a resposta não volta.

| Dispositivo | Interface | Endereço | Papel |
|---|---|---|---|
| MODEM (1941) | Gi0/0 → PROVEDOR Gi0/0 | 198.51.100.2/30 | NAT outside; rota padrão via 198.51.100.1 |
| MODEM (1941) | Gi0/1 → SW-CORE Gi0/1 | 203.0.113.1/24 | NAT inside; rota para 192.168.0.0/16 via 203.0.113.2 |
| PROVEDOR (1941) | Gi0/0 / Gi0/1 | 198.51.100.1/30 / 192.0.2.1/24 | roteador do provedor, sem rota para 192.168.x |
| SITE (Server-PT) | Fa0 → PROVEDOR Gi0/1 | 192.0.2.10/24, gateway 192.0.2.1 | DNS (`www.example.com` → 192.0.2.10) e HTTP |
| SERVIDOR (Server-PT) | Fa0 → SW-CORE Fa0/1 | 192.168.100.10/24 | DHCP: um pool por VLAN, DNS 192.0.2.10 |

As VLANs, os troncos e o roteamento no SW-CORE são os mesmos do lab de VLANs. Os endereços de fora são das faixas reservadas para documentação (RFC 5737), e `example.com` é reservado para exemplos (RFC 2606).

## NAT no MODEM

```
access-list 1 permit 192.168.0.0 0.0.255.255
interface GigabitEthernet0/1
 ip nat inside
interface GigabitEthernet0/0
 ip nat outside
ip nat inside source list 1 interface GigabitEthernet0/0 overload
ip route 0.0.0.0 0.0.0.0 198.51.100.1
```

## Como testar

No RH-01, em **Desktop > Command Prompt**:

```
C:\> ping 192.0.2.10
C:\> nslookup www.example.com
```

Em **Desktop > Web Browser**, abra `http://www.example.com`. No MODEM, `show ip nat translations` mostra os PCs das três VLANs saindo pelo 198.51.100.2, e `show ip nat statistics`, os lados de cada interface.

## Arquivos

- `lab-nat-empresa.pkt`: o lab pronto (Packet Tracer 9.0.1).
- `lab-nat-empresa.ptc`: as mesmas mudanças por script, com o [PT Controle](https://github.com/helio-andrade/pt-controle), a partir de uma cópia do `lab-vlans-empresa.pkt`.
- `cfg/`: a configuração de cada roteador e switch, em texto, para colar na CLI.

## Passo a passo

- [NAT na rede da empresa: os PCs das VLANs chegam à internet no Packet Tracer](https://cod3x.net/nat-rede-empresa-packet-tracer/)
