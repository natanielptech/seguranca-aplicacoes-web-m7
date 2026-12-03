# 5. Projeto final: auditoria de uma aplicação web

## 5.1 Enunciado

Você é a pessoa contratada para fazer a **auditoria de segurança** da aplicação do laboratório e entregar um **relatório** com achados priorizados, correções e reteste.

- **Alvo:** o laboratório do módulo 5, `laboratorio-desenvolvimento-seguro`, em `/vulneravel/**`.
- **Ambiente:** sua máquina (`mvn spring-boot:run`). Nada fora do escopo.
- **Tempo sugerido:** 2 a 3 horas, fora de sala.
- **Formato:** individual ou em duplas.

> O professor pode substituir o alvo por outro laboratório do curso (por exemplo, o do módulo 2 ou 3), mantendo o mesmo método.

## 5.2 Fluxo de trabalho

```mermaid
flowchart TD
    A["Preparar<br/>subir o laboratório e ler o escopo"] --> B["Reconhecer e mapear<br/>rotas, perfis e dados"]
    B --> C["Analisar requisições<br/>e pontos de entrada"]
    C --> D["Testar<br/>autenticação, autorização e entrada"]
    D --> E["Revisar<br/>configuração, dependências e logs"]
    E --> F["Registrar achados<br/>com evidência"]
    F --> G["Classificar<br/>probabilidade x impacto"]
    G --> H["Propor correção<br/>e validar em /seguro"]
    H --> I["Reteste<br/>mesma requisição"]
    I --> J["Entregar o relatório"]
```

## 5.3 Entregáveis

| # | Entregável | Descrição |
|---|---|---|
| 1 | **Checklist preenchido** | [`modelos/checklist-de-auditoria.md`](modelos/checklist-de-auditoria.md) com estado e evidência para **todos** os itens |
| 2 | **Diário de testes** | Tabela hora x teste x requisição x resultado |
| 3 | **Relatório de auditoria** | Seguindo o [`modelo`](modelos/modelo-relatorio-auditoria.md): resumo executivo, achados, plano de correção, reteste |
| 4 | **Mínimo de 6 achados** | Cobrindo **pelo menos 4 das 6 áreas** do checklist |
| 5 | **Reteste** | Para cada achado, a requisição repetida contra `/seguro/**` e o resultado |

## 5.4 Regras

1. **Só o escopo.** Teste apenas o laboratório.
2. **Sem evidência, sem achado.** Cada achado tem requisição e resposta.
3. **Não copie o gabarito:** descubra. Consultar os módulos anteriores é permitido e incentivado.
4. **Mascare** dados sensíveis nas evidências, mesmo sendo de laboratório (é treino de prática profissional).
5. **Um achado, uma causa raiz.**

## 5.5 Dicas

- Comece pela **matriz de autorização** (perfil x rota): é onde há mais falhas.
- Olhe o que a **resposta devolve a mais** do que a tela mostra.
- Use o **painel do laboratório** para relembrar casos, mas **reproduza com `curl` ou proxy** para ter evidência sua.
- Procure falhas **encadeáveis** e destaque-as no resumo executivo.
- Reserve tempo para o **reteste**: é o que diferencia auditoria de lista de problemas.

## 5.6 Critérios de avaliação

| Critério | Peso | O que se espera |
|---|---:|---|
| **Cobertura** | 20% | Todas as áreas do checklist avaliadas; nada marcado "conforme" sem teste |
| **Qualidade dos achados** | 25% | Título claro, passos reproduzíveis, evidência real, causa raiz correta |
| **Classificação** | 15% | Probabilidade e impacto justificados; ordem de correção coerente; falhas encadeadas notadas |
| **Correções propostas** | 15% | Atacam a **causa**, no servidor, com exemplo de código ou configuração |
| **Reteste** | 15% | Mesma requisição antes e depois; função legítima conferida |
| **Relatório** | 10% | Resumo executivo claro para a gestão; organização; linguagem objetiva |

**Conceitos**

| Faixa | Descrição |
|---|---|
| **Excelente** | Cobertura completa, 8 ou mais achados bem evidenciados, encadeamento identificado e reteste de todos |
| **Bom** | 6 ou 7 achados, evidências corretas, reteste da maioria |
| **Regular** | Achados corretos, mas com pouca evidência ou sem reteste |
| **Insuficiente** | Lista de falhas sem reprodução, classificação ou correção |

## 5.7 Autoavaliação antes de entregar

- [ ] Qualquer pessoa consegue **reproduzir** cada achado só com o relatório?
- [ ] Cada item do checklist tem **estado e evidência**?
- [ ] A **ordem de correção** está justificada?
- [ ] O resumo executivo cabe em **uma página** e **sem jargão**?
- [ ] Há reteste com **a mesma requisição**?
- [ ] Mascarei senhas, tokens e dados pessoais?
- [ ] Reconheci também o que está **conforme**?

## 5.8 Para ir além (opcional)

- Corrija **uma** falha no código do laboratório (em uma cópia) e escreva um teste automatizado que a impeça de voltar.
- Rode o **OWASP ZAP** em varredura passiva e compare com seus achados: o que ele achou que você não achou, e vice-versa?
- Reescreva o resumo executivo para um público **não técnico** em 5 linhas.
