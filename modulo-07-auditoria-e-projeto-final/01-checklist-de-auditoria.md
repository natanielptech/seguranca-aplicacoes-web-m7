# 1. Checklist de auditoria

## 1.1 O que é uma auditoria de segurança?

Uma **auditoria de segurança de aplicação** é uma avaliação **planejada e documentada** que responde a uma pergunta: *"esta aplicação está protegida contra os riscos relevantes, e como sabemos?"*

| | Teste de intrusão (módulo 4) | Auditoria (este módulo) |
|---|---|---|
| **Pergunta** | "Consigo invadir?" | "Os controles existem, funcionam e estão evidenciados?" |
| **Foco** | Explorar falhas | Cobrir **todas as áreas** de forma sistemática |
| **Resultado** | Falhas exploradas | Itens **conformes**, **não conformes** e **recomendações priorizadas** |
| **Técnicas** | Intercepção, payloads | Pentest **+** revisão de configuração, de código e de processo |

A auditoria **usa** o pentest como uma das técnicas. Por isso o módulo 4 vem antes.

```mermaid
flowchart TD
    A["Auditoria de segurança"] --> B["Testes dinâmicos<br/>pentest, requisições, ferramentas"]
    A --> C["Revisão de configuração<br/>headers, cookies, segredos, erros"]
    A --> D["Revisão de código<br/>validação, SQL, autorização"]
    A --> E["Revisão de dependências<br/>versões, CVEs"]
    A --> F["Revisão de logs e monitoramento"]
```

## 1.2 Antes de começar: escopo e autorização

Sem isto, não há auditoria, há invasão:

- **Escopo:** quais URLs, ambientes, contas e horários estão incluídos? O que está **fora**?
- **Autorização:** quem autorizou, por escrito?
- **Regras:** pode testar com dados reais? Pode derrubar o serviço? Quem avisar se achar algo crítico?
- **Ambiente:** teste em **homologação** sempre que possível.

> No projeto final o escopo é o laboratório do curso, na sua máquina.

## 1.3 Como usar o checklist

Para cada item, a resposta **não é "sim" ou "não"**: é um **estado com evidência**.

| Estado | Significa |
|---|---|
| ✅ **Conforme** | O controle existe e foi **testado** com sucesso |
| ❌ **Não conforme** | O controle não existe ou foi **contornado** |
| ⚠️ **Parcial** | Existe, mas tem lacuna (ex.: valida no cliente, não no servidor) |
| ➖ **Não se aplica** | O recurso não existe nesta aplicação |
| ❔ **Não verificado** | Faltou acesso ou tempo. **Nunca** marque como conforme sem testar |

```mermaid
flowchart LR
    I["Item do checklist"] --> V["Verificar<br/>testar, ler, inspecionar"]
    V --> E["Registrar evidência<br/>requisição, resposta, print, trecho"]
    E --> S{"Resultado"}
    S --> OK["Conforme"]
    S --> NC["Não conforme<br/>vira achado"]
    S --> P["Parcial"]
```

## 1.4 Checklist por área, com a forma de verificar

### Autenticação

| Item | Como verificar | Módulo |
|---|---|---|
| Senhas estão protegidas? | Ver o banco/respostas: há senha em texto puro ou hash rápido? | 5 |
| Existe proteção contra tentativas excessivas? | Errar o login 10 vezes: há `429`, bloqueio ou atraso? | 5 |
| Sessões são protegidas? | Cookie com `HttpOnly`, `Secure`, `SameSite`; id novo após login | 4 |
| Existe expiração de sessão? | Ficar inativo e reutilizar o cookie; testar o logout | 4 |
| MFA é utilizado quando necessário? | Contas privilegiadas exigem segundo fator? | 5 |

### Autorização

| Item | Como verificar | Módulo |
|---|---|---|
| Cada recurso verifica permissões? | Chamar cada rota **sem login** e com perfil errado | 3 |
| Um usuário acessa dados de outro? | Logado como A, pedir o id de B (IDOR/BOLA) | 3 e 5 |
| Recursos administrativos estão protegidos? | Chamar `/admin/**` como usuário comum (BFLA) | 5 |
| O usuário pode alterar campos que não deveria? | Enviar `role` no perfil (BOPLA/mass assignment) | 5 |

### Entrada de dados

| Item | Como verificar | Módulo |
|---|---|---|
| Dados são validados? | Enviar vazio, gigante, tipo errado, negativo | 5 |
| SQL Injection está protegido? | Aspas e `UNION` em parâmetros, incluindo `ORDER BY` | 2 e 5 |
| XSS está protegido? | `<script>`/atributos em campos que voltam na página | 3 e 5 |
| APIs validam seus dados? | Corpo JSON com campos extras e tipos trocados | 5 |

### Configuração

| Item | Como verificar | Módulo |
|---|---|---|
| Debug está desativado em produção? | Provocar erro; olhar logs `DEBUG`, console do banco | 6 |
| Informações sensíveis estão protegidas? | Endpoints de diagnóstico, respostas com campos demais | 6 |
| Segredos estão fora do código? | Procurar senhas e chaves no repositório | 6 |
| Mensagens de erro não expõem informações? | Pilha, SQL, caminhos ou versões na resposta | 6 |
| Dependências estão atualizadas? | Inventário de versões e CVEs conhecidas | 6 |

### Comunicação

| Item | Como verificar | Módulo |
|---|---|---|
| HTTPS está habilitado? | Acessar por `http://`; há redirecionamento e HSTS? | 4 e 6 |
| Cookies possuem atributos de segurança? | DevTools → Application → Cookies | 4 |
| Dados sensíveis são protegidos no transporte? | Senha ou token em URL, em log de proxy ou em texto claro | 4 |

### Monitoramento

| Item | Como verificar | Módulo |
|---|---|---|
| Existem logs? | Fazer ações e procurar os registros | 6 |
| Eventos de segurança são registrados? | Login falho, acesso negado, mudança de perfil aparecem? | 6 |
| Existem mecanismos de alerta? | Simular força bruta: alguém seria avisado? | 6 |
| Os logs não vazam dados? | Senha, token ou dado pessoal gravados? | 6 |

## 1.5 Armadilhas de quem audita

- **Marcar "conforme" porque a tela esconde o botão.** Esconder não é proteger: teste a **requisição**.
- **Testar só o caminho feliz.** A falha está na entrada que ninguém previu.
- **Parar no primeiro achado.** Uma auditoria cobre **todas** as áreas.
- **Achado sem evidência.** Sem como reproduzir, ninguém corrige.
- **Misturar achado com opinião.** "Eu não gosto desta biblioteca" não é achado.

## 1.6 Resumo

- Auditar é **cobrir sistematicamente** e **evidenciar**, não só "invadir".
- Comece pelo **escopo e pela autorização**.
- Cada item termina em um **estado com evidência**, nunca em "achei que sim".
- O checklist tem 6 áreas; os módulos 2 a 6 ensinaram como verificar cada uma.
