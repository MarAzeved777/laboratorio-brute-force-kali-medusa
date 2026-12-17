# Laboratório de Brute Force com Kali Linux e Medusa — Desafio DIO

Projeto prático realizado em ambiente local controlado para exercitar reconhecimento de serviços, força bruta em FTP, automação de tentativas em formulário web (DVWA), enumeração de usuários SMB e password spraying, conforme a proposta do desafio da DIO.

> **Escopo e autorização:** todos os testes foram executados somente em ambientes de laboratório próprios (VirtualBox e Docker), em rede privada Host-only. Não utilize as técnicas em sistemas de terceiros sem autorização explícita.

## Objetivos do desafio

- Configurar Kali Linux e Metasploitable 2 no VirtualBox em rede Host-only.
- Simular força bruta em FTP com Medusa.
- Automatizar tentativas em um formulário web do DVWA.
- Enumerar usuários SMB e executar password spraying.
- Registrar wordlists, comandos, validações e recomendações de mitigação.
- Organizar evidências para publicação no GitHub.

## Ambiente utilizado

| Componente | Configuração/uso |
|---|---|
| Host | Windows |
| Virtualização | Oracle VirtualBox |
| Máquina de auditoria | Kali Linux |
| Máquina vulnerável | Metasploitable 2 |
| Aplicação web | DVWA v1.10 em Docker no host Windows |
| FTP para teste Medusa | Container Docker `ftp-lab` |
| Ferramentas | Nmap, Medusa 2.3, enum4linux, rpcclient, smbclient, curl e Chrome DevTools |

### Topologia de rede observada

```text
Windows (Host-only: 192.168.56.1)
  ├── Docker DVWA:      192.168.56.1:8080
  └── Docker FTP lab:   192.168.56.1:2121

VirtualBox — rede Host-only 192.168.56.0/24
  ├── Kali Linux:       192.168.56.101 (eth1)
  └── Metasploitable 2: 192.168.56.102 (eth0)

Kali também manteve um adaptador NAT para acesso de saída/atualizações.
```

A conectividade Kali ↔ Metasploitable 2 foi confirmada por `ping -c 4 192.168.56.102`, com quatro respostas e 0% de perda. A VM Metasploitable 2 permaneceu em Host-only; não deve ser colocada em Bridge nem exposta à internet.

Detalhes: [01 — Preparação do ambiente](01-ambiente/README.md).

## Cenários realizados e resultados

| Cenário | Ferramentas | Resultado comprovado |
|---|---|---|
| FTP — força bruta | Nmap + Medusa | O Medusa encontrou a credencial de laboratório `labuser` no container FTP `192.168.56.1:2121`. |
| Web — formulário DVWA | Chrome DevTools + Medusa `web-form` | O Medusa reportou `ACCOUNT FOUND` para `admin` no módulo Brute Force do DVWA. |
| SMB — enumeração + spraying | Nmap + enum4linux + rpcclient + Medusa `smbnt` + smbclient | Foram enumeradas 35 contas; o spraying com uma senha identificou `msfadmin`, e o acesso foi validado com smbclient. |

### Nota importante sobre o cenário FTP

O ataque FTP com Medusa foi executado contra um container Docker dedicado (`ftp-lab`, `192.168.56.1:2121`) configurado para o exercício. A VM Metasploitable 2 também tinha FTP ativo em `192.168.56.102:21` (vsftpd 2.3.4), serviço que foi identificado e acessado manualmente. A captura de `ACCOUNT FOUND` do Medusa corresponde ao container FTP dedicado, não ao FTP nativo da Metasploitable 2. Essa distinção é mantida aqui para que a documentação represente exatamente o que foi executado.

## Resultados detalhados

### 1. FTP com Medusa

- Alvo do teste automatizado: `192.168.56.1:2121`.
- Serviço identificado: vsftpd 3.0.2.
- Usuário de teste: `labuser`.
- Wordlist: quatro senhas de laboratório.
- Resultado: `ACCOUNT FOUND` / `SUCCESS` para `labuser`.
- Evidências e comandos: [02 — FTP com Medusa](02-ftp-medusa/README.md).

### 2. Formulário web DVWA

- Alvo: `http://192.168.56.1:8080/vulnerabilities/brute/`.
- Método: GET; parâmetros `username`, `password` e `Login`.
- Nível DVWA: Low.
- Módulo: `web-form` do Medusa.
- Resultado: `ACCOUNT FOUND` / `SUCCESS` para a conta de laboratório `admin`.
- Evidências: [03 — DVWA Web Brute Force](03-dvwa-web-medusa/README.md).

### 3. Enumeração e Password Spraying SMB

- Alvo: `192.168.56.102`, portas 139/445.
- Serviço: Samba 3.0.20-Debian; SMBv1 identificado; assinatura SMB desabilitada.
- Enumeração: 35 contas com enum4linux/RPC.
- Password spraying: uma senha candidata contra a lista de usuários.
- Resultado: `ACCOUNT FOUND` para `msfadmin`; autenticação confirmada pelo smbclient.
- Evidências: [04 — SMB](04-smb-enumeracao-password-spraying/README.md).

## Wordlists e arquivos de resultado

- `wordlists/senhas-ftp-lab.txt` — lista curta usada no teste FTP.
- `wordlists/senhas-dvwa.txt` — lista curta usada no formulário DVWA.
- `wordlists/usuarios-smb.txt` — 35 nomes enumerados no SMB.
- `wordlists/senha-smb-spray.txt` — arquivo de uma entrada incluído para reproduzir o candidato; na execução capturada, a senha foi passada diretamente pelo parâmetro `-p`.
- `resultados/` — resumos textuais dos resultados observados, sem cookies ou tokens.

As senhas incluídas são exclusivamente credenciais descartáveis do laboratório. Não as reutilize em serviços reais.

## Mitigações recomendadas

### FTP

- Preferir SFTP/FTPS em vez de FTP sem criptografia.
- Desabilitar login anônimo quando não for necessário.
- Restringir acesso por firewall/rede e monitorar falhas consecutivas.
- Usar senhas fortes e únicas e desativar serviços de teste fora do laboratório.

### Formulário web

- Aplicar rate limiting e atrasos progressivos; usar bloqueios temporários ou controles adaptativos.
- Adotar MFA, política de senhas e monitoramento de falhas.
- Evitar transmitir credenciais em query strings; usar POST sobre HTTPS. POST sozinho não impede brute force.
- Proteger cookies com `HttpOnly`, `Secure` em HTTPS e `SameSite`.

### SMB

- Desabilitar SMBv1 e atualizar Samba/Windows SMB.
- Desabilitar Guest/anônimo quando não for necessário.
- Aplicar menor privilégio aos compartilhamentos e restringir portas 139/445 por firewall.
- Habilitar assinatura SMB quando aplicável.
- Remover senhas padrão, exigir credenciais exclusivas e monitorar padrões de password spraying.

## Estrutura do repositório

```text
.
├── README.md
├── 01-ambiente/
│   ├── README.md
│   └── evidencias/sucesso/
├── 02-ftp-medusa/
│   ├── README.md
│   └── evidencias/{sucesso,diagnostico}/
├── 03-dvwa-web-medusa/
│   ├── README.md
│   └── evidencias/{sucesso,diagnostico}/
├── 04-smb-enumeracao-password-spraying/
│   ├── README.md
│   └── evidencias/{sucesso,diagnostico}/
├── wordlists/
└── resultados/
```

Os prints foram separados entre evidências de sucesso e registros de diagnóstico. Os valores de `PHPSESSID` foram ocultados nas imagens publicadas.

## Checklist de entrega DIO

- [x] Configuração do laboratório com Kali Linux e Metasploitable 2 em rede Host-only.
- [x] Simulação de força bruta FTP com Medusa.
- [x] Automação de tentativas no formulário web DVWA.
- [x] Enumeração de usuários SMB.
- [x] Password spraying SMB com Medusa.
- [x] Wordlists e comandos organizados.
- [x] Evidências e recomendações de mitigação documentadas.
- [ ] Conferir/confirmar que todas as videoaulas obrigatórias foram assistidas.
- [ ] Criar ou atualizar o repositório público no GitHub com os arquivos deste pacote.
- [ ] Enviar o link do repositório e a descrição na entrega do projeto na plataforma DIO.

## Publicação no GitHub

1. Extraia o ZIP do projeto.
2. Crie um repositório público no GitHub.
3. Envie o conteúdo desta pasta mantendo a estrutura de diretórios.
4. Confira se as imagens aparecem no README e se nenhum cookie/token pessoal foi incluído.
5. Copie o link do repositório e envie na atividade da DIO.

## Segurança e uso responsável

Este repositório contém exemplos de técnicas de auditoria exclusivamente para fins educacionais. Os endereços IP pertencem à rede privada usada no laboratório. Não execute os comandos contra redes, serviços ou contas de terceiros sem autorização expressa. Não publique cookies, tokens, arquivos de sessão ou credenciais pessoais.
