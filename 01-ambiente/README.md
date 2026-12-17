# 01 — Preparação do laboratório

## Objetivo

Preparar um ambiente local isolado para os cenários FTP, formulário web (DVWA) e SMB propostos no desafio da DIO.

## Componentes observados

- Host: Windows.
- Virtualização: Oracle VirtualBox.
- Máquina de auditoria: Kali Linux.
- Máquina vulnerável: Metasploitable 2.
- Aplicação web: DVWA em container Docker no host Windows.
- Serviço FTP dedicado para o ensaio com Medusa: container `ftp-lab` no host Windows.

## Rede

A topologia utilizada foi uma rede Host-only do VirtualBox, com o Kali também mantendo um adaptador NAT para atualizações. Endereços observados durante os testes:

| Equipamento/interface | Endereço | Uso |
|---|---:|---|
| Windows — interface Host-only | `192.168.56.1` | Acesso aos serviços Docker publicados |
| Kali — interface Host-only (`eth1`) | `192.168.56.101/24` | Máquina de testes |
| Metasploitable 2 — `eth0` | `192.168.56.102/24` | Alvo SMB e serviços de laboratório |
| Kali — interface NAT (`eth0`) | `10.0.2.15/24` | Acesso de saída/atualizações |

A conectividade entre Kali e Metasploitable 2 foi validada com `ping -c 4 192.168.56.102`, com 4 respostas e 0% de perda.

> O adaptador de rede da VM Metasploitable 2 foi mantido em Host-only. Não use Bridge nem exponha essa VM vulnerável à rede pública.

## Serviços Docker no host

O DVWA foi publicado em `192.168.56.1:8080` (porta 8080 do host encaminhada à porta 80 do container). O FTP de laboratório usado no cenário Medusa foi publicado em `192.168.56.1:2121`.

Comandos utilizados no Windows para verificar/iniciar o DVWA:

```powershell
docker ps -a
docker start dvwa-lab
```

Verificação da porta do DVWA:

```powershell
Test-NetConnection 192.168.56.1 -Port 8080
```

No Kali, a conectividade com o DVWA também foi verificada com:

```bash
curl -I --max-time 5 http://192.168.56.1:8080/
```

Uma resposta HTTP `302 Found` para `login.php` foi considerada evidência de que o servidor respondeu e redirecionou para autenticação; não significa, por si só, login bem-sucedido.

## Evidências

- `evidencias/sucesso/01-dvwa-docker-e-porta-8080.webp` — container DVWA em execução e conectividade TCP do host.
- `evidencias/sucesso/02-metasploitable-ftp-porta-21-identificada.webp` — serviço FTP da VM Metasploitable 2 identificado pelo Nmap.

Os endereços são privados e representam a topologia deste laboratório; podem mudar em outra instalação.
