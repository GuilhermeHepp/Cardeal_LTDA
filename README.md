# Projeto de Infraestrutura — Cardeal Ltda

Projeto, implementação e validação de uma infraestrutura de rede corporativa interna para a empresa hipotética **Cardeal Ltda**, desenvolvido para a disciplina de **Redes de Computadores** (Ciência da Computação — UFPel).

O ambiente foi montado no **VirtualBox** com três máquinas virtuais executando **Debian 13** sem interface gráfica, isolando a rede local (`192.168.50.0/24`) da rede externa (WAN) por meio de um gateway com roteamento e NAT.

## Topologia

![Topologia da infraestrutura da Cardeal Ltda](topologia/topologia.png)

## Plano de endereçamento IP

| Dispositivo / Escopo | Hostname | Interface | Endereço IP | Serviços / Função |
| --- | --- | --- | --- | --- |
| Rede externa (WAN) | — | — | `10.0.2.0/24` | Rede NAT do VirtualBox |
| VM1 | `vm1-gateway` | `enp0s3` (WAN) | `10.0.2.15` | Saída para Internet (DHCP do VirtualBox) |
| VM1 | `vm1-gateway` | `enp0s8` (LAN) | `192.168.50.1/24` | Gateway (NAT com `nftables`) e DHCP (`isc-dhcp-server`) |
| VM2 | `vm2-web` | `enp0s3` (LAN) | `192.168.50.10/24` | Servidor web (Apache) e arquivos (Samba/SMB) |
| VM3 | `vm3-dns` | `enp0s3` (LAN) | `192.168.50.11/24` | DNS autoritativo/forwarder (BIND) e e-mail (Postfix/Dovecot) |
| Clientes (DHCP) | — | LAN | `192.168.50.100` – `192.168.50.200` | Máscara `/24`, GW `.1`, DNS `.11`, domínio `cardeal.local` |

### Registros DNS (`cardeal.local`)

| Nome | Tipo | Valor |
| --- | --- | --- |
| `cardeal.local.` | `NS` | `ns1.cardeal.local.` |
| `ns1.cardeal.local.` | `A` | `192.168.50.11` |
| `www.cardeal.local.` | `A` | `192.168.50.10` |
| `mail.cardeal.local.` | `A` | `192.168.50.11` |
| `cardeal.local.` | `MX` | `10 mail.cardeal.local.` |

## Serviços e versões

| Serviço | Software | Versão | VM | Protocolo / Porta |
| --- | --- | --- | --- | --- |
| Roteamento e NAT | `nftables` | 1.1.3 | VM1 | IPv4 |
| DHCP | `isc-dhcp-server` | 4.4.3-P1 | VM1 | UDP 67/68 |
| Servidor web | Apache | 2.4.71 | VM2 | TCP 80 (HTTP) |
| Servidor de arquivos | Samba | 4.22.11 | VM2 | TCP 445 (SMB) |
| DNS | BIND | 9.20.30 | VM3 | UDP 53 |
| E-mail (envio) | Postfix | 3.10.13 | VM3 | TCP 25 (SMTP) |
| E-mail (recebimento) | Dovecot | 2.4.1 | VM3 | TCP 143 (IMAP) |

## Estrutura do repositório

```text
Cardeal_LTDA/
├── README.md
├── arquivos/
│   └── smb.conf
├── dhcp/
│   ├── dhcp-log.txt
│   ├── dhcpd.conf
│   └── isc-dhcp-server
├── dns/
│   ├── db.cardeal.local
│   ├── interfaces-vm3
│   ├── named.conf.local
│   └── named.conf.options
├── email/
│   ├── 99-cardeal.conf
│   ├── mailname
│   └── main.cf
├── gateway/
│   ├── 99-ipforward.conf
│   ├── interfaces
│   └── nftables.conf
├── relatorio/
│   └── relatorio_cardeal_ltda.pdf
├── topologia/
│   └── topologia.png
├── web/
│   ├── cardeal.conf
│   ├── index.html
│   └── interfaces-vm2
└── wireshark/
    ├── dhcp.pcapng
    ├── dns.pcapng
    ├── email.pcapng
    └── http.pcapng
```

## Relatório e capturas

* **Relatório completo:** [`relatorio/relatorio_cardeal_ltda.pdf`](relatorio/relatorio_cardeal_ltda.pdf)
* **Capturas de pacotes (`wireshark/`):**
  * `dhcp.pcapng` — troca completa DORA (Discover, Offer, Request, ACK) sobre UDP 67/68.
  * `dns.pcapng` — consultas e respostas autoritativas para `www.cardeal.local` e `mail.cardeal.local` sobre UDP 53.
  * `http.pcapng` — handshake TCP, requisição `GET / HTTP/1.1`, resposta `200 OK` e encerramento da sessão na porta 80.
  * `email.pcapng` — sessão SMTP completa de `ana@cardeal.local` para `bruno@cardeal.local` na porta 25.

## Autor

**Guilherme Hepp da Fonseca** — Universidade Federal de Pelotas (UFPel)