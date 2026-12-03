# 6. Resumo, glossário e próximos passos

## 6.1 O módulo em uma página

```text
AUDITAR = cobrir sistematicamente + evidenciar + priorizar + comprovar a correção

1. Escopo e autorização antes de tudo
2. Checklist por área, com estado (conforme, não conforme, parcial, N/A, não verificado)
3. Fluxo: reconhecer → mapear → requisições → entradas → autenticação → autorização
          → testes → achados → classificação → correção → reteste
4. Risco = probabilidade x impacto; falhas se encadeiam
5. Achado = título, local, passos, evidência, impacto, severidade, correção, reteste
6. Relatório para duas audiências: gestão (resumo) e equipe (detalhes)
```

## 6.2 A jornada do curso

```mermaid
flowchart LR
    M1["M1<br/>Entender"] --> M2["M2<br/>SQL Injection"]
    M2 --> M3["M3<br/>XSS e acesso"]
    M3 --> M4["M4<br/>Testar"]
    M4 --> M5["M5<br/>Defender"]
    M5 --> M6["M6<br/>Configurar e monitorar"]
    M6 --> M7["M7<br/>Auditar"]
    style M7 fill:#dcfce7,stroke:#16a34a,color:#000
```

| Módulo | O que você leva |
|---|---|
| 1 | Como uma aplicação web funciona e onde estão os riscos |
| 2 | OWASP Top 10 e SQL Injection: falha, impacto e correção |
| 3 | XSS e controle de acesso |
| 4 | Pensar e testar como quem avalia: HTTP, cookies, proxy, evidências |
| 5 | Validação, senhas, MFA e segurança de APIs |
| 6 | Configuração, criptografia, dependências e monitoramento |
| 7 | **Juntar tudo** em uma auditoria com relatório e reteste |

## 6.3 Mapa de risco do curso

```mermaid
mindmap
  root((Auditoria))
    Autenticação
      Senhas com hash e salt
      Limite de tentativas
      Sessão e cookies
      MFA
    Autorização
      Verificar em cada rota
      IDOR e BOLA
      BFLA
      Mass assignment
    Entrada
      Validação no servidor
      SQL parametrizado
      Escape e CSP
    Configuração
      Sem debug em produção
      Segredos fora do código
      Dependências atualizadas
    Comunicação
      HTTPS e HSTS
      Cookies seguros
    Monitoramento
      Logs úteis
      Sem dados sensíveis
      Alertas e resposta
```

## 6.4 Glossário

| Termo | Significado |
|---|---|
| **Auditoria** | Avaliação planejada e documentada dos controles de segurança de um sistema |
| **Escopo** | O que está dentro (e fora) da avaliação |
| **Achado** | Problema de segurança documentado, com evidência |
| **Evidência** | Prova reproduzível: requisição, resposta, captura, trecho de código |
| **Conformidade** | Estado de um controle em relação ao esperado |
| **Probabilidade** | Quão provável é a exploração |
| **Impacto** | O dano caso a falha seja explorada |
| **Severidade** | Resultado da combinação de probabilidade e impacto |
| **Falsos positivos** | Alertas que não são falhas reais |
| **Encadeamento** | Combinar falhas para obter um efeito maior |
| **Causa raiz** | A origem do problema, que a correção deve atacar |
| **Reteste** | Repetir o teste após a correção para comprovar que funciona |
| **IDOR/BOLA** | Acesso a objeto de outro usuário por troca do identificador |
| **BFLA** | Acesso a função de outro perfil (ex.: administrativa) |
| **Mass assignment (BOPLA)** | Alteração de campos que o usuário não deveria controlar |
| **CVSS** | Nota de severidade de vulnerabilidades conhecidas |
| **Resumo executivo** | Síntese do relatório, em linguagem não técnica |

## 6.5 Perguntas frequentes

**"Auditoria e pentest são a mesma coisa?"**
Não. O pentest tenta **explorar**; a auditoria **cobre** todas as áreas, verifica controles e produz recomendações priorizadas. A auditoria usa o pentest como técnica.

**"Posso marcar 'conforme' se li o código e parece certo?"**
Marque conforme só se **testou** o comportamento. Código que "parece certo" pode ser contornado.

**"Quantos achados são suficientes?"**
Não é uma contagem: é **cobertura** com **evidência**. Poucos achados bem documentados valem mais que uma lista longa e vaga.

**"E se eu achar algo crítico em um sistema real?"**
Pare, **não explore além do necessário**, preserve a evidência e **comunique imediatamente** o responsável, conforme as regras combinadas.

**"Preciso saber programar para auditar?"**
Ajuda muito para revisar código e propor correções, mas a maior parte da auditoria vem de **método**, curiosidade e rigor.

## 6.6 Próximos passos

| Para aprofundar | Recurso |
|---|---|
| Metodologia de testes web | **OWASP Web Security Testing Guide (WSTG)** |
| Requisitos de segurança verificáveis | **OWASP ASVS** |
| Riscos mais comuns | **OWASP Top 10** e **API Security Top 10** |
| Prática | PortSwigger Web Security Academy, OWASP Juice Shop, WebGoat |
| Desenvolvimento seguro | OWASP Cheat Sheet Series |
| Carreira | Certificações como CEH, eJPT e OSCP (conforme o objetivo) |

## 6.7 Encerramento

Você começou entendendo **como uma aplicação web funciona** e termina sendo capaz de **avaliá-la de ponta a ponta**: encontrar falhas, entender o impacto, priorizar, corrigir e provar que a correção funciona. Continue praticando **sempre com autorização**.
