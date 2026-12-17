# Laboratório de Brute Force com Kali Linux e Medusa

## Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio da DIO. Durante as atividades, coloquei em prática alguns conceitos de segurança da informação, utilizando ferramentas de auditoria em um ambiente de laboratório controlado.

A proposta foi trabalhar com identificação de serviços, testes de autenticação, enumeração de usuários e análise de possíveis falhas de segurança.

Para isso, utilizei Kali Linux, Metasploitable 2, Medusa, DVWA e outras ferramentas. Os testes foram realizados em máquinas e serviços próprios, dentro de uma rede privada.

## Objetivos

- Configurar Kali Linux e Metasploitable 2 no VirtualBox.
- Realizar testes de força bruta em FTP utilizando o Medusa.
- Testar tentativas de login no formulário web do DVWA.
- Fazer enumeração de usuários em um serviço SMB.
- Realizar um teste de password spraying.
- Registrar os resultados e estudar formas de prevenção.

## Ambiente utilizado

| Componente | Utilização |
|---|---|
| Windows | Sistema principal |
| Oracle VirtualBox | Virtualização |
| Kali Linux | Máquina de auditoria |
| Metasploitable 2 | Máquina vulnerável para testes |
| DVWA v1.10 | Aplicação web em Docker |
| ftp-lab | Container FTP para testes |
| Nmap | Identificação de serviços e portas |
| Medusa 2.3 | Testes de autenticação |
| enum4linux, rpcclient e smbclient | Análise e validação SMB |
| curl e Chrome DevTools | Análise do formulário web |

## Configuração da rede

O laboratório foi configurado utilizando uma rede privada Host-only.

| Equipamento ou serviço | Endereço |
|---|---|
| Windows | 192.168.56.1 |
| DVWA | 192.168.56.1:8080 |
| FTP de laboratório | 192.168.56.1:2121 |
| Kali Linux | 192.168.56.101 |
| Metasploitable 2 | 192.168.56.102 |

O Kali também manteve um adaptador NAT para acesso à internet e atualizações.

A comunicação entre o Kali e o Metasploitable 2 foi testada com sucesso, com quatro respostas ao ping e nenhuma perda de pacotes.

A máquina Metasploitable 2 permaneceu isolada na rede Host-only, sem exposição direta à internet.

Mais detalhes estão disponíveis em `01-ambiente/README.md`.

## Testes realizados

### 1. FTP com Medusa

O primeiro teste foi realizado em um serviço FTP preparado em um container Docker chamado `ftp-lab`.

Utilizei o Nmap para identificar o serviço e o Medusa para realizar as tentativas de autenticação com uma pequena lista de senhas criada para o laboratório.

**Resultado:** o Medusa identificou a credencial de teste do usuário `labuser` no endereço `192.168.56.1:2121`.

Uma observação importante: o teste automatizado foi realizado no container FTP dedicado, e não no FTP nativo do Metasploitable 2.

A máquina Metasploitable 2 também possuía um serviço FTP ativo, que foi identificado e acessado manualmente durante a análise.

### 2. Formulário web DVWA

No segundo cenário, trabalhei com o DVWA, uma aplicação vulnerável utilizada para estudos de segurança.

Utilizei o Chrome DevTools para analisar o formulário de login e identificar os parâmetros utilizados na autenticação. Depois, realizei os testes com o módulo web-form do Medusa.

**Resultado:** a ferramenta retornou `ACCOUNT FOUND` para a conta de laboratório `admin`.

O teste foi realizado com o nível de segurança Low do DVWA.

### 3. Enumeração e password spraying SMB

No último cenário, analisei o serviço SMB do Metasploitable 2 utilizando ferramentas como Nmap, enum4linux, rpcclient e smbclient.

Durante a enumeração, foram identificadas 35 contas de usuário.

Depois, foi realizado um teste de password spraying utilizando uma única senha candidata contra a lista de usuários.

**Resultado:** foi identificada a conta de laboratório `msfadmin`. A autenticação também foi validada utilizando o smbclient.

## Wordlists e resultados

Durante os testes, foram utilizadas listas pequenas, criadas especificamente para o ambiente de laboratório.

Os arquivos estão organizados na pasta `wordlists/`:

- `senhas-ftp-lab.txt`
- `senhas-dvwa.txt`
- `usuarios-smb.txt`
- `senha-smb-spray.txt`

A pasta `resultados/` contém os registros dos testes realizados.

As evidências também foram separadas por cenário, incluindo capturas dos resultados e registros de diagnóstico. Informações de sessão, como PHPSESSID, foram ocultadas nas imagens destinadas à publicação.

## O que aprendi com o projeto

A realização desse laboratório me ajudou a entender melhor como funcionam os testes de força bruta e password spraying, além de proporcionar contato prático com ferramentas utilizadas em auditorias de segurança.

Também consegui trabalhar com diferentes serviços, analisar respostas de autenticação e entender a importância de manter ambientes de teste isolados.

Foi uma oportunidade de sair um pouco da teoria e acompanhar os resultados na prática.

## Medidas de prevenção

Durante os estudos, também observei algumas medidas importantes para evitar esse tipo de ataque:

**FTP**
- Preferir SFTP ou FTPS em vez de FTP sem criptografia.
- Desabilitar login anônimo quando não for necessário.
- Restringir o acesso por firewall.
- Utilizar senhas fortes e monitorar tentativas de autenticação.

**Aplicações web**
- Limitar tentativas de login.
- Aplicar bloqueios temporários e atrasos progressivos.
- Utilizar autenticação em dois fatores.
- Monitorar falhas consecutivas de autenticação.
- Utilizar HTTPS e proteger cookies de sessão.

**SMB**
- Desabilitar SMBv1.
- Manter os sistemas atualizados.
- Restringir portas 139 e 445 por firewall.
- Evitar senhas padrão e contas desnecessárias.
- Monitorar tentativas repetidas de autenticação.

## Estrutura do projeto

```text
laboratorio-br
