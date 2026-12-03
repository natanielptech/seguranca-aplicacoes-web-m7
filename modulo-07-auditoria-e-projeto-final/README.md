# Módulo 7 — Auditoria de Segurança e Projeto Final

**Carga horária:** 1 hora
**Pré-requisito:** Módulos 1 a 6 (HTTP, SQL Injection, XSS, controle de acesso, testes, desenvolvimento seguro, configuração e monitoramento)

> **Aviso:** a auditoria deste módulo deve ser feita **somente** no laboratório do curso ou em ambientes próprios, com autorização. Testar sistemas de terceiros sem permissão é crime.

---

## O que você vai aprender

Este é o módulo que **junta tudo**. Você deixa de tratar uma falha por vez e passa a **avaliar uma aplicação inteira**. Ao final você será capaz de:

- usar um **checklist de auditoria** por área (autenticação, autorização, entrada de dados, configuração, comunicação, monitoramento) e marcar cada item com **evidência**;
- seguir um **fluxo de auditoria** do reconhecimento ao reteste, sem pular etapas;
- **classificar e priorizar** achados por **probabilidade x impacto**;
- escrever um **relatório** que outra pessoa consegue entender, reproduzir e corrigir;
- **comprovar** que cada correção funcionou.

## Como estudar

```text
CONCEITO → EXEMPLO → DEMONSTRAÇÃO → ANÁLISE → CORREÇÃO → RETESTE → PROJETO
```

A diferença para os módulos anteriores: **ninguém diz onde está a falha**. Você descobre.

## Roteiro (1 hora)

| # | Arquivo | Conteúdo | Tempo |
|---|---|---|---:|
| 1 | [01-checklist-de-auditoria.md](01-checklist-de-auditoria.md) | O que é auditar, checklist por área e como verificar cada item | 12 min |
| 2 | [02-metodologia-de-auditoria.md](02-metodologia-de-auditoria.md) | Fluxo de 11 etapas, da visão geral ao reteste | 12 min |
| 3 | [03-classificacao-e-relatorio.md](03-classificacao-e-relatorio.md) | Risco, severidade, evidências e estrutura do relatório | 10 min |
| 4 | [04-demonstracao-auditoria-completa.md](04-demonstracao-auditoria-completa.md) | Auditoria completa de uma aplicação, partindo do zero | 12 min |
| 5 | [05-projeto-final.md](05-projeto-final.md) | Enunciado, entregáveis, critérios de avaliação | 9 min |
| 6 | [06-resumo-e-glossario.md](06-resumo-e-glossario.md) | Resumo do curso, glossário, próximos passos | 5 min |

Modelos prontos para usar no projeto: [`modelos/checklist-de-auditoria.md`](modelos/checklist-de-auditoria.md) e [`modelos/modelo-relatorio-auditoria.md`](modelos/modelo-relatorio-auditoria.md).

## Mapa do módulo

```mermaid
flowchart LR
    C["Checklist<br/>o que verificar"] --> M["Metodologia<br/>em que ordem"]
    M --> R["Classificação e relatório<br/>o que importa mais"]
    R --> D["Demonstração<br/>auditoria do zero"]
    D --> P["Projeto final<br/>sua auditoria"]
    P --> V["Reteste<br/>a correção funcionou?"]
    style P fill:#dcfce7,stroke:#16a34a,color:#000
```

## A ideia que conecta tudo

```text
Auditar não é "achar uma falha".
É responder, com evidência, se a aplicação está protegida e o que fazer primeiro.
```

| Pergunta de quem audita | Onde você aprendeu |
|---|---|
| O que essa aplicação faz e quais dados trata? | Módulo 1 |
| O servidor valida o que recebe? | Módulos 2, 3 e 5 |
| O usuário pode fazer essa operação? | Módulo 3 e módulo 5 (APIs) |
| Como observar e alterar uma requisição? | Módulo 4 |
| A configuração, os dados e as dependências estão seguros? | Módulo 6 |
| Como provar que a correção funcionou? | Todos (reteste) |

## O alvo da auditoria

O projeto final usa o laboratório do módulo 5, [`laboratorio-desenvolvimento-seguro`](https://github.com/natanielptech/seguranca-aplicacoes-web-m5), por ser o mais completo: tem **login, MFA, produtos, pedidos, perfil, comentários e API**, e cada recurso existe em versão vulnerável e segura. Você audita `/vulneravel/**` e, ao final, **reteste** contra `/seguro/**`.
