# Lab: configuração básica de roteador Cisco

Um roteador 1941, um switch 2960 e dois PCs. O PC-ADMIN também fica ligado ao console do roteador, para a configuração inicial; o PC2 testa o acesso pela rede (ping, Telnet e SSH).

| Dispositivo | Porta | Endereço |
|---|---|---|
| R1 (1941) | G0/0 → SW1 G0/1 | 192.168.0.254/24 |
| PC-ADMIN (PC-PT) | Fa0 → SW1 Fa0/1; RS 232 → R1 Console | 192.168.0.1/24, gateway 192.168.0.254 |
| PC2 (PC-PT) | Fa0 → SW1 Fa0/2 | 192.168.0.2/24, gateway 192.168.0.254 |
| SW1 (2960-24TT) | | sem IP |

## Configuração do roteador

- Nome `R1`, `no ip domain-lookup`, `enable secret` e `security passwords min-length 8`.
- Console com senha, `login`, `exec-timeout 5 0` e `logging synchronous`.
- `service password-encryption` e `banner motd`.
- G0/0 com 192.168.0.254/24.
- SSH versão 2 com chaves RSA de 2048 bits, usuário local `admin`, vty com `login local` e `transport input ssh`.
- ACL 10 nas vty (`access-class 10 in`) e `login block-for 120 attempts 3 within 60`.

Os comandos, na ordem das aulas, estão em [`comandos-r1.txt`](comandos-r1.txt). Para aplicar tudo de uma vez, cole [`config-completa-r1.txt`](config-completa-r1.txt) no console do roteador zerado (em `Router>`); o resultado esperado está em [`show-run-final-r1.txt`](show-run-final-r1.txt). As senhas são só deste lab: `Enable@2026` (enable), `Console@2026` (console) e `admin` / `Admin@2026` (SSH).

## Arquivos

- `lab-config-basica-roteador.pkt`: o lab com o roteador já configurado (Packet Tracer 9.0.1). Para praticar do zero, no console do R1: `erase startup-config` e `reload`.
- `comandos-r1.txt`: a configuração do R1, na ordem das aulas.
- `config-completa-r1.txt`: a configuração completa, sem os comandos do Telnet, para colar de uma vez.
- `show-run-final-r1.txt`: o `show running-config` do R1 depois de colar o script (1.289 bytes).

## Como testar

No PC2, em **Desktop > Command Prompt**:

```
C:\> ping 192.168.0.254
C:\> ssh -l admin 192.168.0.254
Password:
R1>enable
Password:
R1#
```

O `telnet 192.168.0.254` abre a conexão, mas o roteador a fecha na hora, porque as linhas vty só aceitam SSH. Três senhas erradas em 60 segundos bloqueiam os logins por 120 segundos (`show login` mostra o modo silencioso).

## Observações do Packet Tracer 9.0.1

- A sintaxe `crypto key generate rsa modulus 2048` é recusada; use `crypto key generate rsa general-keys modulus 2048`.
- O `exec-timeout 10 0` das vty e o `ip ssh authentication-retries 3` não aparecem no `show running-config`: são os valores padrão.
- O `erase startup-config` não apaga as chaves RSA: ao gerar de novo, o IOS avisa `% You already have RSA keys defined` e as substitui.
- Logo depois de abrir o lab, espere uns 30 s: o switch leva esse tempo para liberar as portas.

## Passo a passo

- [Seção "Configuração básica de roteadores Cisco"](https://cod3x.net/c/24881/) do curso Laboratórios de Redes de Computadores, em 14 aulas, começando por [Topologia do laboratório](https://cod3x.net/c/24881/a/24928/). A aula [Configuração completa](https://cod3x.net/c/24881/a/24948/) reúne o script inteiro e a configuração final.
