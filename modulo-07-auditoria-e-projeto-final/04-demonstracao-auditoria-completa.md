# 4. Demonstração: auditoria completa, do zero

Nesta demonstração você acompanha como um profissional **pensa** durante uma auditoria do laboratório do módulo 5 (`/vulneravel/**`). Rode junto, na sua máquina:

```bash
cd seguranca-aplicacoes-web-m5/modulo-05-desenvolvimento-seguro/laboratorio-desenvolvimento-seguro
mvn spring-boot:run          # http://localhost:8080
```

> Se a porta 8080 estiver ocupada, use `--server.port=8081` e ajuste os comandos.
>
> Aguarde a mensagem de que a aplicação iniciou **e mais alguns segundos**: os usuários de teste são criados com BCrypt logo após o início, e antes disso o login ainda não funciona.

## 4.1 As perguntas que conduzem tudo

```mermaid
flowchart TD
    Q1["O que essa aplicação faz?"] --> Q2["Quais informações ela recebe?"]
    Q2 --> Q3["Como são processadas?"]
    Q3 --> Q4["O servidor valida isso?"]
    Q4 --> Q5["O usuário tem autorização para a operação?"]
    Q5 --> Q6["Existe forma de manipular esse comportamento?"]
    Q6 --> Q7["Como corrigir?"]
    Q7 --> Q8["Como comprovar que a correção funcionou?"]
```

## 4.2 Passos 1 e 2: reconhecimento e mapeamento

**O que faz?** Uma loja: login, produtos, pedidos, perfil e comentários. Perfis: visitante, usuário e administrador. **Dado valioso:** credenciais e pedidos.

Mapa de rotas (observado na interface e nas requisições):

| Rota | Método | Perfil esperado |
|---|---|---|
| `/vulneravel/auth/login` | POST | Visitante |
| `/vulneravel/cadastro` | POST | Visitante |
| `/vulneravel/produtos` | GET | Visitante |
| `/vulneravel/pedidos`, `/pedidos/{id}` | POST, GET | Usuário |
| `/vulneravel/perfil` | PUT | Usuário |
| `/vulneravel/comentarios`, `/comentarios.html` | POST, GET | Usuário/Visitante |
| `/vulneravel/admin/usuarios` | GET | **Administrador** |

## 4.3 Passos 3 e 4: requisições e pontos de entrada

```bash
curl -si -c cookies.txt -H 'Content-Type: application/json' \
     -d '{"username":"maria","password":"abc123"}' localhost:8080/vulneravel/auth/login
```

Observações:

1. A resposta traz o objeto do usuário **com o campo `password`**.
2. O cookie de sessão é emitido: conferir atributos.
3. Entradas controladas pelo cliente: `busca`, `ordenar`, `direcao`, `{id}`, JSON de perfil (inclui `role`), `texto` do comentário.

## 4.4 Passos 5 e 6: autenticação e autorização

**Autenticação**

```bash
# 10 tentativas erradas seguidas
for i in $(seq 1 10); do
  curl -s -o /dev/null -w "%{http_code} " -H 'Content-Type: application/json' \
       -d '{"username":"maria","password":"errada'$i'"}' localhost:8080/vulneravel/auth/login
done; echo
```

Resultado: `401` dez vezes, **nenhum bloqueio ou atraso**. Achado: sem proteção contra tentativas excessivas.

**Autorização**

```bash
# a) pedido de OUTRO usuário (101 é do joao), logada como maria
curl -s -b cookies.txt localhost:8080/vulneravel/pedidos/101

# b) rota administrativa SEM login
curl -s localhost:8080/vulneravel/admin/usuarios

# c) escalar privilégio pelo perfil
curl -s -b cookies.txt -X PUT -H 'Content-Type: application/json' \
     -d '{"email":"maria@lab.local","role":"ADMIN"}' localhost:8080/vulneravel/perfil
```

Resultados: (a) devolve o pedido de outro usuário; (b) lista **todos os usuários com senha**, sem login; (c) aceita `role` e promove a conta.

```mermaid
sequenceDiagram
    participant A as Auditor logado como maria
    participant S as Servidor vulnerável
    A->>S: GET /pedidos/101
    S-->>A: 200, pedido de joao
    A->>S: PUT /perfil com role ADMIN
    S-->>A: 200, role agora é ADMIN
    A->>S: GET /admin/usuarios
    S-->>A: 200, todos os usuários e senhas
    Note over A,S: Três falhas de autorização encadeadas
```

## 4.5 Passo 7: testes de entrada

```bash
# SQL: um apóstrofo e a resposta de erro
curl -s "localhost:8080/vulneravel/produtos?busca='"

# SQL na estrutura: ORDER BY controlado pelo cliente
curl -s "localhost:8080/vulneravel/produtos?ordenar=-preco"

# XSS armazenado
curl -s -b cookies.txt -H 'Content-Type: application/json' \
     -d '{"autor":"maria","texto":"<img src=x onerror=alert(1)>"}' localhost:8080/vulneravel/comentarios
curl -s localhost:8080/vulneravel/comentarios.html
```

Resultados: o apóstrofo gera **erro com detalhes internos**; `ordenar` altera a consulta (estrutura concatenada); o HTML do comentário volta **sem escape** na página.

## 4.6 Passo 8: achados consolidados

| ID | Achado | Onde | Severidade |
|---|---|---|---|
| A-01 | Endpoint administrativo sem autenticação e com senhas | `GET /admin/usuarios` | **Crítica** |
| A-02 | Senhas em texto puro (banco e respostas) | login, `admin/usuarios` | **Crítica** |
| A-03 | Escalada de privilégio por mass assignment | `PUT /perfil` | **Alta** |
| A-04 | IDOR em pedidos | `GET /pedidos/{id}` | **Alta** |
| A-05 | SQL Injection (valor e `ORDER BY`) | `GET /produtos` | **Alta** |
| A-06 | XSS armazenado | `/comentarios.html` | **Média/Alta** |
| A-07 | Sem limite de tentativas de login | `POST /auth/login` | **Média** |
| A-08 | Erros com detalhes internos | exceções | **Média** |
| A-09 | Cabeçalhos que revelam tecnologia, console do banco aberto, SQL em `DEBUG` | configuração | **Baixa/Média** |

```mermaid
flowchart TD
    A01["A-01 Admin sem login"] --> X["Atacante lê todas as senhas<br/>A-02 senha em texto puro"]
    A03["A-03 role por mass assignment"] --> Y["Qualquer usuário vira administrador"]
    A05["A-05 SQL Injection"] --> Z["Leitura de qualquer tabela"]
    X --> R["Comprometimento total<br/>do sistema"]
    Y --> R
    Z --> R
    style R fill:#fee2e2,stroke:#ef4444,color:#000
```

> **Prioridade:** A-01, A-02, A-03 e A-05 **primeiro**. Elas se **encadeiam** e levam ao comprometimento total.

## 4.7 Passos 9 a 11: corrigir e reter­estar

A versão `/seguro/**` já traz as correções. O reteste é repetir **as mesmas requisições**:

```bash
# login seguro (guarde o cookie)
curl -s -c cookies-seg.txt -H 'Content-Type: application/json' \
     -d '{"username":"maria","password":"abc123"}' localhost:8080/seguro/auth/login

curl -si -b cookies-seg.txt localhost:8080/seguro/pedidos/101 | head -1   # esperado: 404
curl -si localhost:8080/seguro/admin/usuarios | head -1                    # esperado: 401 ou 403
curl -s "localhost:8080/seguro/produtos?busca='"                           # esperado: sem erro interno
```

| Achado | Correção na versão segura | Resultado esperado no reteste |
|---|---|---|
| A-01 | Autenticação e papel verificados no servidor | `401`/`403` |
| A-02 | BCrypt, e a resposta não devolve a senha | Sem campo de senha |
| A-03 | DTO sem `role`; perfil alterado só pelo admin | `role` ignorado ou `400` |
| A-04 | Consulta filtra por dono; `404` se não for dele | `404` |
| A-05 | Consulta parametrizada e *allowlist* no `ORDER BY` | Sem efeito, sem erro |
| A-06 | Escape (e sanitização quando HTML é permitido) e CSP | Texto inerte |
| A-07 | Limite de tentativas | `429` após o limite |
| A-08 | Erro genérico | Sem pilha nem SQL |

Reteste também a **função legítima**: o pedido 100 da própria maria deve continuar `200`.

## 4.8 O que esta demonstração ensina

1. O **fluxo** transformou "tentar coisas" em **cobertura**.
2. Os achados **se encadeiam**: classificar um a um subestima o risco.
3. O reteste é a **mesma requisição**, o que torna a prova objetiva.
4. A auditoria olha **o conjunto**: lógica, entrada, configuração e logs.
