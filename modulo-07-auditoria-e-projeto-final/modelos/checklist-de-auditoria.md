# Checklist de auditoria (modelo para o projeto final)

**Aplicação:** ______________  **Auditor(a):** ______________  **Data:** ____/____/______

Estados: **C** conforme · **NC** não conforme · **P** parcial · **NA** não se aplica · **NV** não verificado

## Autenticação

| Item | Estado | Evidência (requisição/resposta, trecho) | Achado |
|---|:---:|---|---|
| Senhas estão protegidas? | | | |
| Há proteção contra tentativas excessivas? | | | |
| Sessões são protegidas (cookie, id novo no login)? | | | |
| Existe expiração de sessão e logout efetivo? | | | |
| MFA é utilizado quando necessário? | | | |

## Autorização

| Item | Estado | Evidência | Achado |
|---|:---:|---|---|
| Cada recurso verifica permissões? | | | |
| Um usuário acessa dados de outro? | | | |
| Recursos administrativos estão protegidos? | | | |
| O usuário altera campos que não deveria? | | | |

## Entrada de dados

| Item | Estado | Evidência | Achado |
|---|:---:|---|---|
| Dados são validados no servidor? | | | |
| SQL Injection está protegido (valor e estrutura)? | | | |
| XSS está protegido? | | | |
| APIs validam seus dados? | | | |

## Configuração

| Item | Estado | Evidência | Achado |
|---|:---:|---|---|
| Debug e console do banco desativados em produção? | | | |
| Informações sensíveis estão protegidas? | | | |
| Segredos estão fora do código? | | | |
| Mensagens de erro não expõem informações? | | | |
| Dependências sem CVE conhecida? | | | |

## Comunicação

| Item | Estado | Evidência | Achado |
|---|:---:|---|---|
| HTTPS habilitado (e HSTS)? | | | |
| Cookies com `HttpOnly`, `Secure`, `SameSite`? | | | |
| Dados sensíveis protegidos no transporte? | | | |

## Monitoramento

| Item | Estado | Evidência | Achado |
|---|:---:|---|---|
| Existem logs? | | | |
| Eventos de segurança são registrados? | | | |
| Existem mecanismos de alerta? | | | |
| Logs não contêm senhas, tokens ou dados pessoais? | | | |

**Resumo:** C = ___ · NC = ___ · P = ___ · NA = ___ · NV = ___
