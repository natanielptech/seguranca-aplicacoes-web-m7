# 2. Metodologia de auditoria

## 2.1 O fluxo completo

Auditar sem método vira "tentar coisas ao acaso". O fluxo abaixo garante **cobertura** e **ordem**:

```mermaid
flowchart TD
    A["1. Reconhecimento"] --> B["2. Mapeamento da aplicação"]
    B --> C["3. Análise das requisições"]
    C --> D["4. Pontos de entrada"]
    D --> E["5. Autenticação"]
    E --> F["6. Autorização"]
    F --> G["7. Testes de segurança"]
    G --> H["8. Identificação das vulnerabilidades"]
    H --> I["9. Classificação e priorização por risco"]
    I --> J["10. Correção"]
    J --> K["11. Reteste"]
    K -. "falhou ou surgiu algo novo" .-> G
    style I fill:#fef3c7,stroke:#f59e0b,color:#000
    style K fill:#dcfce7,stroke:#16a34a,color:#000
```

O reteste pode devolver você ao passo 7: **correção que não passa no reteste não é correção**.

## 2.2 Etapa por etapa

### 1. Reconhecimento

**Objetivo:** entender o contexto antes de tocar em qualquer coisa.

- O que a aplicação faz? Quem a usa? Que dados trata (pessoais, financeiros, credenciais)?
- Que tecnologias aparecem? (cabeçalhos `Server`, mensagens de erro, páginas padrão)
- O que está no escopo?

**Saída:** uma descrição de 5 linhas e a lista do que é mais valioso proteger.

### 2. Mapeamento da aplicação

**Objetivo:** listar **tudo** que existe.

- Navegue como usuário e anote páginas, formulários e funções.
- Anote os **perfis** (visitante, usuário, administrador).
- Olhe o código-fonte da página e os arquivos estáticos em busca de rotas escondidas.

**Saída:** um mapa de rotas/funções por perfil.

```mermaid
flowchart LR
    V["Visitante"] --> P1["/produtos, /cadastro, /auth/login"]
    U["Usuário logado"] --> P2["/pedidos, /perfil, /comentarios"]
    A["Administrador"] --> P3["/admin/usuarios"]
```

### 3. Análise das requisições

**Objetivo:** ver o que realmente trafega (módulo 4).

- Use DevTools, `curl` ou o proxy (ZAP/Burp) e observe método, caminho, parâmetros, cabeçalhos, cookies e corpo.
- Compare a requisição com o que a tela mostra: o que viaja **a mais**?

**Saída:** exemplos de requisição por função, com os campos que o cliente controla.

### 4. Pontos de entrada

**Objetivo:** listar **tudo que o atacante controla**.

| Origem | Exemplos |
|---|---|
| Caminho | `/pedidos/{id}` |
| Query string | `?busca=`, `?ordenar=` |
| Corpo | JSON de login, de pedido, de perfil |
| Cabeçalhos e cookies | `Cookie`, `Authorization`, `Content-Type` |
| Arquivos | Uploads |

**Saída:** uma tabela "entrada → onde é usada" (SQL? HTML? arquivo? log?).

### 5. Análise de autenticação

Teste login, senha fraca, tentativas excessivas, recuperação de acesso, sessão, logout, MFA e resposta a usuário inexistente (a mensagem entrega quais usuários existem?).

### 6. Análise de autorização

Para cada rota, monte uma **matriz perfil x recurso** e teste as células "proibidas":

| Rota | Visitante | Usuário (dono) | Usuário (outro) | Admin |
|---|---|---|---|---|
| `GET /pedidos/{id}` | deve negar | deve permitir | **deve negar** | conforme regra |
| `GET /admin/usuarios` | deve negar | **deve negar** | n/a | deve permitir |
| `PUT /perfil` | deve negar | permitir só e-mail | n/a | n/a |

As células em **negrito** são onde as falhas costumam aparecer.

### 7. Testes de segurança

Execute os testes dos módulos 2 a 6 contra cada ponto de entrada: injeção, XSS, IDOR, mass assignment, força bruta, erros, cabeçalhos.

> **Regra:** teste **uma coisa por vez** e registre **cada** requisição. Sem registro, não há evidência.

### 8. Identificação das vulnerabilidades

Transforme cada teste bem-sucedido em um **achado**: título, onde, como reproduzir, o que acontece, qual o impacto. Descarte falsos positivos **verificando manualmente**.

### 9. Classificação e priorização

Veja o tópico [3](03-classificacao-e-relatorio.md): **probabilidade x impacto**.

### 10. Correção

Corrija a **causa**, não o sintoma (ex.: consulta parametrizada em vez de filtrar aspas). Prefira o controle **no servidor**.

### 11. Reteste

Repita **exatamente** a requisição que provou a falha e confirme que agora ela é **bloqueada**; verifique também que a **função legítima** continua funcionando.

```mermaid
sequenceDiagram
    participant Au as Auditor
    participant App as Aplicação
    Au->>App: Requisição que explorava a falha, antes da correção
    App-->>Au: 200 e dado indevido
    Note over App: Correção aplicada
    Au->>App: A MESMA requisição, depois da correção
    App-->>Au: 403 ou 404, sem dado
    Au->>App: Requisição legítima
    App-->>Au: 200 e funcionamento normal
```

## 2.3 Registro durante a auditoria

Mantenha um **diário de auditoria**: hora, requisição, resultado, observação.

| Hora | Teste | Requisição | Resultado | Achado? |
|---|---|---|---|---|
| 14:02 | IDOR em pedidos | `GET /vulneravel/pedidos/101` (logado como maria) | 200 com pedido de outro usuário | Sim, A-01 |
| 14:10 | Força bruta | 10 × `POST /vulneravel/auth/login` | 401 em todas, sem bloqueio | Sim, A-02 |

## 2.4 Resumo

- Siga o fluxo, **do geral ao específico**: contexto → mapa → requisições → entradas → autenticação/autorização → testes.
- Cobertura vem do **mapeamento** e da **matriz de autorização**, não da sorte.
- Todo teste deixa **registro**; todo achado tem **evidência**.
- Correção só vale depois do **reteste**.
