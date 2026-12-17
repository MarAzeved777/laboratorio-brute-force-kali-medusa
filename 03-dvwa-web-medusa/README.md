# 03 — Automação de tentativas no formulário web do DVWA

## Objetivo

Inspecionar o formulário de autenticação Brute Force do DVWA e executar um teste controlado com o módulo `web-form` do Medusa.

## Ambiente

- DVWA v1.10 em Docker no host Windows.
- URL: `http://192.168.56.1:8080`.
- Caminho do módulo: `/vulnerabilities/brute/`.
- Security Level: `Low`.
- Ferramentas: Chrome DevTools, curl e Medusa 2.3.

## 1. Inspecionar o formulário

O DevTools confirmou:

| Propriedade | Valor observado |
|---|---|
| Método HTTP | `GET` |
| Caminho | `/vulnerabilities/brute/` |
| Campo de usuário | `username` |
| Campo de senha | `password` |
| Botão | `Login` |
| Sinal de falha | `Username and/or password incorrect.` |

A resposta HTTP `200 OK` observada em tentativas inválidas indica que a página foi processada; não é uma confirmação de autenticação. A decisão sobre sucesso foi baseada no conteúdo de resposta e no resultado reportado pelo módulo Medusa.

## 2. Wordlist

A lista curta do laboratório tinha quatro entradas:

```text
123456
admin
password
qwerty
```

O arquivo está em `wordlists/senhas-dvwa.txt` (execute o comando a partir da raiz do repositório).

## 3. Executar o teste com Medusa

O comando observado no laboratório foi:

```bash
medusa -h 192.168.56.1 -n 8080 \
  -u admin -P wordlists/senhas-dvwa.txt \
  -M web-form \
  -m FORM:"/vulnerabilities/brute/" \
  -m FORM-DATA:"GET?username=&password=&Login=Login" \
  -m DENY-SIGNAL:"Username and/or password incorrect." \
  -m CUSTOM-HEADER:"Cookie: PHPSESSID=SEU_PHPSESSID_ATUAL; security=low" \
  -t 1 -f -v 6
```

Execute a partir da raiz do repositório e substitua `SEU_PHPSESSID_ATUAL` por um cookie novo obtido na sessão local do DVWA. Nunca publique o valor real. Os cookies usados durante a conversa foram expostos e devem ser considerados inválidos: faça logout e autentique novamente antes de repetir o exercício.

## 4. Resultado

O Medusa reportou `ACCOUNT FOUND` / `SUCCESS` para a conta de laboratório:

| Campo | Resultado |
|---|---|
| Usuário | `admin` |
| Senha de laboratório encontrada | `password` |
| Wordlist | 4 entradas |
| Resultado | `SUCCESS` |

A imagem `evidencias/sucesso/05-medusa-account-found-sucesso.png` registra o sucesso com o valor do cookie ocultado.

## 5. Diagnóstico

A primeira execução recebeu HTTP `302`, associada a sessão não autenticada/desatualizada. Depois de atualizar a sessão e o cabeçalho `Cookie`, o Medusa identificou a credencial de teste. As imagens da pasta `diagnostico` registram a tentativa inicial e a análise de rede.

## 6. Recomendações de mitigação

- Limitar tentativas de autenticação por conta e origem, com atrasos progressivos.
- Implementar bloqueio temporário ou controles adaptativos contra tentativas repetidas.
- Exigir senhas fortes e bloquear senhas comuns/reutilizadas.
- Adotar MFA.
- Monitorar picos de falhas de login e alertar sobre password guessing.
- Não transportar credenciais em query strings: usar POST sobre HTTPS, evitando exposição em histórico, logs e cabeçalhos Referer. POST isoladamente não impede força bruta.
- Configurar cookies com atributos apropriados (`HttpOnly`, `Secure` em HTTPS e `SameSite`).

## Evidências

### Sucesso

- `01-dvwa-aberto-devtools.png` — DVWA e módulo Brute Force.
- `02-requisicao-brute-force-network.png` — requisição do formulário no Network.
- `03-cabecalho-cookie-redigido.png` — cabeçalho com cookie ocultado.
- `04-requisicao-com-cookie-redigido.png` — detalhes da requisição com cookie ocultado.
- `05-medusa-account-found-sucesso.png` — resultado `ACCOUNT FOUND` com cookie redigido.

### Diagnóstico

- `01-primeira-tentativa-http-302.png` — primeira tentativa com erro de sessão/redirecionamento.
- `02-network-antes-de-recarregar.png` — captura de diagnóstico da aba Network.

## Aviso de segurança

Não adicione cookies, tokens ou credenciais pessoais ao GitHub. Os arquivos de evidência incluídos ocultam os valores de sessão conhecidos.
