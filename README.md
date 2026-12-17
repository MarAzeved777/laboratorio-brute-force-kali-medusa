# Laboratório de Brute Force com Kali Linux e Medusa

## Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio da DIO. A ideia foi colocar em prática alguns conceitos de segurança da informação, utilizando ferramentas de auditoria em um ambiente de laboratório controlado.

Durante os testes, trabalhei com Kali Linux, Metasploitable 2, Medusa e DVWA. O objetivo foi entender melhor como funcionam as tentativas de força bruta, a identificação de serviços e a enumeração de usuários.

Todos os testes foram realizados em máquinas e serviços próprios, dentro de uma rede privada, sem envolver sistemas de terceiros.

## Objetivos

- Configurar o Kali Linux e o Metasploitable 2 no VirtualBox.
- Realizar testes de força bruta em um serviço FTP com o Medusa.
- Testar tentativas automatizadas em um formulário de login do DVWA.
- Fazer enumeração de usuários em um serviço SMB.
- Simular password spraying em ambiente controlado.
- Registrar os resultados e estudar formas de prevenção.

## Ambiente utilizado

| Componente | Utilização |
|---|---|
| Windows | Sistema principal |
| VirtualBox | Virtualização |
| Kali Linux | Máquina de auditoria |
| Metasploitable 2 | Máquina vulnerável para testes |
| DVWA v1.10 | Aplicação web em Docker |
| ftp-lab | Container FTP para testes |
| Nmap | Identificação de serviços e portas |
| Medusa 2.3 | Testes de autenticação |
| enum4linux, rpcclient e smbclient | Enumeração e validação SMB |
| curl e Chrome DevTools | Análise do formulário web |

## Organização da rede

O laboratório foi configurado utilizando uma rede privada Host-only.

- Windows: `192.168.56.1`
- DVWA: `192.168.56.1:8080`
- FTP de laboratório: `192.168.56.1:2121`
- Kali Linux: `192.168.56.101`
- Metasploitable 2: `192.168.56.102`

O Kali também utilizou um adaptador NAT para acesso à internet e atualizações.

A comunicação entre o Kali e o Metasploitable 2 foi testada com sucesso, sem perda de pacotes. A máquina vulnerável permaneceu isolada em Host-only, sem exposição à internet.

## Testes realizados

### 1. Teste FTP com Medusa

Foi utilizado o Nmap para identificar o serviço FTP e o Medusa para realizar tentativas de autenticação com uma pequena lista de senhas criada para o laboratório.

**Resultado:** o Medusa identificou a credencial de teste do usuário `labuser` no container FTP, no endereço `192.168.56.1:2121`.

Uma observação importante: esse teste automatizado foi realizado no container `ftp-lab`, e não no FTP nativo do Metasploitable 2.

### 2. Teste de força bruta no DVWA

Utilizei o Chrome DevTools para analisar o formulário de login do DVWA e identificar os parâmetros utilizados na autenticação.

Depois, o Medusa foi utilizado para testar tentativas de login no módulo Brute Force da aplicação.

**Resultado:** a ferramenta retornou `ACCOUNT FOUND` para a conta de laboratório `admin`.

O teste foi realizado com o nível de segurança Low do DVWA.

### 3. Enumeração e password spraying SMB

Nesse cenário, utilizei ferramentas como enum4linux, rpcclient e smbclient para analisar o serviço SMB do Metasploitable 2.

Durante a enumeração, foram identificadas 35 contas de usuário. Em seguida, foi realizado um teste de password spraying com uma única senha candidata.

**Resultado:** foi identificada a conta de laboratório `msfadmin`, e a autenticação foi validada utilizando o smbclient.

## Resultados e evidências

Os testes foram documentados separadamente, com registros dos resultados e imagens das etapas realizadas.

O projeto também possui listas de teste e arquivos com os resultados observados:

- `senhas-ftp-lab.txt`
- `senhas-dvwa.txt`
- `usuarios-smb.txt`
- `senha-smb-spray.txt`

Os arquivos de resultado estão organizados na pasta `resultados/`.

As evidências foram separadas entre testes bem-sucedidos e registros de diagnóstico. Informações de sessão, como PHPSESSID, foram ocultadas nas imagens destinadas à publicação.

## O que aprendi

Com esse laboratório, consegui praticar a identificação de serviços, entender melhor o funcionamento do Medusa e observar como tentativas automatizadas de autenticação podem comprometer serviços que não possuem proteções adequadas.

Também pude trabalhar com diferentes ferramentas de análise e perceber a importância de manter ambientes de teste isolados e documentar cada etapa.

## Medidas de prevenção

Durante o projeto, também estudei algumas formas de reduzir os riscos desses ataques:

- Utilizar senhas fortes e diferentes para cada serviço.
- Aplicar limites de tentativas de login e bloqueios temporários.
- Utilizar autenticação em dois fatores sempre que possível.
- Desabilitar serviços e protocolos antigos, como SMBv1.
- Restringir o acesso a serviços por meio de firewall.
- Monitorar tentativas repetidas de autenticação.
- Manter sistemas e aplicações atualizados.

## Uso responsável

Este projeto tem finalidade exclusivamente educacional. Todos os testes foram realizados em ambiente próprio e controlado, utilizando endereços de rede privada.

As técnicas apresentadas não devem ser utilizadas contra sistemas, redes ou contas de terceiros sem autorização expressa.
