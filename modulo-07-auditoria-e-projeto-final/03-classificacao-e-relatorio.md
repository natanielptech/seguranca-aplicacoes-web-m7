# 3. Classificação, priorização e relatório

## 3.1 Por que classificar?

Uma auditoria costuma achar **muitas** falhas e a equipe tem **tempo limitado**. Classificar responde: **o que corrigir primeiro?**

## 3.2 Risco = probabilidade x impacto

| | Impacto baixo | Impacto médio | Impacto alto |
|---|---|---|---|
| **Probabilidade alta** | Médio | Alto | **Crítico** |
| **Probabilidade média** | Baixo | Médio | Alto |
| **Probabilidade baixa** | Baixo | Baixo | Médio |

```mermaid
quadrantChart
    title Matriz de risco
    x-axis Probabilidade baixa --> Probabilidade alta
    y-axis Impacto baixo --> Impacto alto
    quadrant-1 Corrigir primeiro
    quadrant-2 Planejar com urgência
    quadrant-3 Monitorar
    quadrant-4 Corrigir rápido
    "IDOR em pedidos": [0.85, 0.75]
    "Senha em texto puro": [0.55, 0.92]
    "Cabeçalho Server": [0.9, 0.12]
    "Falta de HSTS": [0.35, 0.3]
```

**Como estimar:**

| Pergunta | Aumenta a **probabilidade** | Aumenta o **impacto** |
|---|---|---|
| Quem consegue explorar? | Qualquer visitante, sem login | Afeta **todos** os usuários |
| Que habilidade exige? | Uma requisição simples | Dado sensível ou financeiro |
| Está exposto? | Internet | Permite **escalar** privilégio |
| Há ferramenta pública? | Sim | Dano **permanente** (vazamento) |

> **CVSS** (módulo 6) dá uma nota numérica para falhas conhecidas. Em auditoria de aplicação própria, a matriz acima costuma bastar. Use as duas coisas quando houver CVE.

## 3.3 Severidade e prazo

| Severidade | Significa | Prazo típico |
|---|---|---|
| **Crítica** | Comprometimento total ou vazamento em massa, fácil de explorar | Imediato (horas/dias) |
| **Alta** | Acesso indevido a dados ou funções importantes | Dias |
| **Média** | Exige condições específicas ou tem impacto limitado | Semanas |
| **Baixa** | Endurecimento, boa prática | Próximo ciclo |
| **Informativa** | Observação sem risco direto | A critério |

Fatores que **elevam** a prioridade: dado pessoal (LGPD), exposição à Internet, falha **encadeável** (duas médias que viram uma crítica), exploração pública.

## 3.4 Anatomia de um bom achado

```mermaid
flowchart LR
    T["Título<br/>claro e específico"] --> L["Onde<br/>rota, parâmetro, arquivo"]
    L --> R["Como reproduzir<br/>passos exatos"]
    R --> E["Evidência<br/>requisição e resposta"]
    E --> I["Impacto<br/>o que o atacante ganha"]
    I --> S["Severidade<br/>probabilidade x impacto"]
    S --> C["Correção<br/>recomendada"]
    C --> V["Como verificar<br/>reteste"]
```

### Exemplo

```text
A-01  Acesso a pedidos de outros usuários (IDOR / BOLA)
Severidade: ALTA  (probabilidade alta x impacto médio-alto)
Onde: GET /vulneravel/pedidos/{id}

Como reproduzir:
 1. Autenticar como maria (id 2).
 2. Requisitar GET /vulneravel/pedidos/101 (pedido do usuário joao).

Evidência: resposta 200 com os dados do pedido 101.

Impacto: qualquer usuário autenticado lê pedidos de todos os outros
(basta variar o número), expondo compras e valores.

Correção: filtrar por dono no servidor (id do pedido E id do usuário da
sessão) e responder 404 quando não for dele.

Reteste: a mesma requisição em /seguro/pedidos/101 retorna 404; o
pedido 100 (da própria maria) continua retornando 200.
```

Note: **título específico**, **passos reproduzíveis**, **evidência**, **impacto em linguagem de negócio** e **como verificar**.

## 3.5 Estrutura do relatório

| Seção | Para quem | Conteúdo |
|---|---|---|
| **Resumo executivo** | Gestão | 1 página: o que foi avaliado, risco geral, 3 a 5 prioridades, **sem jargão** |
| **Escopo e método** | Todos | O que entrou e saiu, datas, ambiente, abordagem |
| **Resumo dos achados** | Todos | Tabela: id, título, severidade, status |
| **Achados detalhados** | Quem corrige | Um bloco por achado, como no exemplo |
| **Checklist preenchido** | Auditoria | Conforme, não conforme, parcial, não verificado |
| **Plano de correção** | Gestão e equipe | Ordem sugerida, responsáveis, prazos |
| **Reteste** | Todos | Resultado de cada correção |

O modelo está em [`modelos/modelo-relatorio-auditoria.md`](modelos/modelo-relatorio-auditoria.md).

## 3.6 Boas práticas de escrita

- **Fatos antes de opinião:** "a resposta contém o campo `password`" e não "o sistema é inseguro".
- **Um achado, uma causa.** Se dois testes têm a mesma causa raiz, é um achado só.
- **Linguagem do leitor:** impacto para a gestão, passos para a equipe.
- **Reconheça o que está bom.** Controles conformes também fazem parte do resultado.
- **Dados sensíveis nas evidências:** mascare senhas, tokens e dados pessoais reais.
- **Seja construtivo:** o objetivo é melhorar a aplicação, não culpar pessoas.

## 3.7 Resumo

- Risco = **probabilidade x impacto**; a severidade define a **ordem de correção**.
- Um achado precisa de **título, local, passos, evidência, impacto, severidade, correção e reteste**.
- O relatório tem **duas audiências**: gestão (resumo) e equipe técnica (detalhes).
