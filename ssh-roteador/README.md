# Lab: acesso remoto por SSH no roteador Cisco

Um PC de administração, um switch 2960 e um roteador 1941 com SSH versão 2, autenticação por usuário local (AAA) e linhas vty que só aceitam SSH.

| Dispositivo | Porta | Endereço |
|---|---|---|
| PC-ADMIN (PC-PT) | Fa0 → SWITCH Fa0/1 | 192.168.1.10/24, gateway 192.168.1.1 |
| SWITCH (2960-24TT) | Gi0/1 → ROTEADOR | sem IP |
| ROTEADOR (1941) | G0/0 → SWITCH Gi0/1 | 192.168.1.1/24 |

## Configuração do roteador

- Domínio `empresa.rede` e chaves RSA de 2048 bits (`crypto key generate rsa general-keys modulus 2048`).
- `ip ssh version 2`, `ip ssh time-out 30` e `ip ssh authentication-retries 3`.
- `aaa new-model` e `aaa authentication login default local`.
- Usuário `admin` (privilégio 15), senha `cisco@ssh`; `enable secret` = `Enable@2026`.
- `line vty 0 4`: `transport input ssh`, `login authentication default`, `exec-timeout 5 0` e `logging synchronous`.

As senhas são só deste lab. Numa rede de verdade, use outras.

## Como testar

No PC-ADMIN, em **Desktop > Command Prompt**:

```
C:\> ssh -l admin 192.168.1.1
Password:
ROTEADOR>enable
Password:
ROTEADOR#
```

O mesmo acesso funciona em **Desktop > Telnet / SSH Client**, com Connection Type SSH, host 192.168.1.1 e usuário admin. Um `telnet 192.168.1.1` chega a abrir a conexão, mas o roteador a encerra na hora (`[Connection to 192.168.1.1 closed by foreign host]`), porque as linhas vty só aceitam SSH.

## Observações do Packet Tracer 9.0.1

- A sintaxe `crypto key generate rsa modulus 2048` é recusada; use `crypto key generate rsa general-keys modulus 2048`, ou só `crypto key generate rsa` e responda 2048 à pergunta do tamanho.
- O usuário com `privilege 15` entra no modo usuário (`ROTEADOR>`): o simulador não aplica o `aaa authorization exec default local`. Por isso o lab tem `enable secret`; sem ele, o `enable` pela sessão SSH responde `% No password set.`
- Logo depois de abrir o lab, espere uns 30 s: o switch leva esse tempo para liberar as portas, e até lá o SSH dá `Connection timed out`.

## Arquivos

- `lab-ssh-roteador.pkt`: o lab pronto (Packet Tracer 9.0.1).
- `lab-ssh-roteador.ptc`: o mesmo lab montado e configurado por script, com o [PT Controle](https://github.com/helio-andrade/pt-controle).

## Passo a passo

- [Lab: acesso remoto com SSH em roteadores Cisco no Packet Tracer](https://cod3x.net/lab-configuracao-do-acesso-remoto-com-ssh-em-roteadores-cisco/)
- [Configuração de acesso SSH no Cisco IOS](https://cod3x.net/configuracao-de-acesso-ssh-no-cisco-ios/) (o mesmo assunto num lab com IOS no GNS3)
