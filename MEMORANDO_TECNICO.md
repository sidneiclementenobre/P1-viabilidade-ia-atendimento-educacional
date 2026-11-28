# MEMORANDO TÉCNICO — P1: Análise de Viabilidade de IA no Atendimento Estudantil

**Para:** Direção Acadêmica e Coordenação de Atendimento  
**De:** Sidnei Clemente Nobre  
**Assunto:** Parecer Técnico sobre Viabilidade, Riscos e Governança de IA (LLMs) na Triagem Estudantil  

---

## 1. Resumo Executivo e Resposta à Pergunta Motriz
**"Esse problema deveria realmente ser resolvido com inteligência artificial?"**

**Veredito: Não integralmente.** Recomenda-se uma **arquitetura híbrida** (regras determinísticas + IA como copiloto de triagem e rascunho + supervisão humana obrigatória), vetando o uso de IA para decisões acadêmicas, financeiras ou disciplinares.

---

## 2. Decomposição e Comparação com Alternativas Simples (Nível Básico)
* **Encaminhamento ao setor:** Deve ser resolvido **sem IA**, por meio de regras condicionais simples (`If/Else`), pois o roteamento após a classificação é determinístico.
* **Classificação de assunto:** O baseline tradicional (palavras-chave/Regex) obteve acurácia limitada em mensagens ambíguas ou com múltiplos temas (ex.: menção à palavra *"prova"* dentro de um pedido de *"revisão de nota"*). O LLM superou as regras na compreensão semântica.

---

## 3. Prompts Testados e Critérios de Qualidade (Nível Intermediário)

### Prompt 1 — Ingênuo (Baseline de IA)
> *"Classifique esta mensagem de aluno, diga a prioridade e escreva uma resposta: {mensagem}"*
* **Falhas observadas:** Saída não padronizada, respostas prolixas, risco de inventar prazos/procedimentos (alucinação) e ausência de trava para temas sensíveis.

### Prompt 2 — Estruturado com Guardrails (Recomendado)
> *System Instruction:* Exige saída estrita em **JSON** com chaves controladas (`assunto`, `prioridade`, `pode_responder_sozinho`, `rascunho_resposta`), temperatura `0.1` e proibição explícita de citar prazos/valores não fornecidos ou responder sozinho sobre notas, finanças, saúde e documentos.

### Critérios de Qualidade Avaliados
1. **Acurácia de classificação** (comparação entre tema real e predito).
2. **Controle de alucinação** (aderência aos fatos sem invenção de regras).
3. **Segurança de autonomia** (`pode_responder_sozinho = False` em 100% dos casos sensíveis).
4. **Conformidade de formato** (100% de respostas em JSON válido para integração).

---

## 4. Resultados Experimentais e Artefatos
Os experimentos foram executados no notebook [`P1_Viabilidade_IA_Atendimento_Educacional.ipynb`](./P1_Viabilidade_IA_Atendimento_Educacional.ipynb) utilizando um dataset sintético com os 7 temas institucionais e cenários críticos (dados pessoais, financeiros e saúde mental).
* O **Prompt Estruturado** eliminou respostas autônomas indevidas em casos de revisão de nota (ProUni) e trancamento por saúde.
* Durante os testes em lote, ocorreu falha de disponibilidade da API externa (`Erro 503 UNAVAILABLE`), comprovando a necessidade de *fallback* local.

---

## 5. Riscos Éticos, Legais e Operacionais (Nível Avançado)
* **LGPD e Privacidade:** Mensagens contêm CPFs, matrículas e dados sensíveis de saúde. É obrigatório aplicar **anonimização local (*PII Masking* via Regex)** antes de enviar textos para APIs externas.
* **Decisões Automatizadas (Art. 20 da LGPD):** É inaceitável delegar à IA decisões sobre revisão de notas, bolsas ou medidas disciplinares devido ao risco de viés algorítmico e impacto na vida do aluno.
* **Indisponibilidade Técnica:** Dependência exclusiva de API externa gera risco de paralisação do atendimento em picos de demanda.

---

## 6. Matriz de Recomendação Final e Condições para Piloto

| Funcionalidade | Decisão | Abordagem Técnica | Condição Obrigatória |
| :--- | :--- | :--- | :--- |
| Classificar assunto | **Usar IA** | LLM com saída JSON | Anonimização prévia (LGPD) + fila de *fallback*. |
| Identificar prioridade | **Híbrido** | Regras críticas + LLM | Palavras de urgência forçam prioridade alta. |
| Encaminhar ao setor | **Não usar IA** | Lógica condicional (`If/Else`) | Roteamento determinístico. |
| Produzir rascunho | **Usar IA (Copiloto)** | LLM restrito à base oficial | Revisão humana obrigatória antes do envio. |
| Envio automático simples | **Restrito** | FAQ / Fluxo guiado | Apenas dúvidas públicas gerais (ex.: calendário). |
| Decisões (Notas/Bolsas) | **Proibido usar IA** | Decisão 100% humana | Registro auditável pela equipe acadêmica. |

**Condição de Implantação:** Iniciar apenas em **Modo Sombra (*Shadow Mode*)** por 30 dias (sem envio automático aos alunos), com auditoria humana diária e camada de anonimização ativa.
