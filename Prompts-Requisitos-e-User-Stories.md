Modelo de IA utilizado: Deepseek V3.2
# Prompts Requisitos e User Stories


## 🟢 Fase 1: Fundação e Estrutura do Projeto

### 1. O Prompt Inicial (Kick-off)

**Solicitação do Usuário:**
> "Olá bom dia, estou trabalhando em um projeto de IA generativa...  
> Eu vou te passar o que eu já tenho, no momento não vou querer que vc gere nada apenas, para voce entender o projeto..."

---

### Contexto Recebido

- **Ideia do projeto:** Assistente de Viagem Inteligente para Veículos Elétricos
- **Descrição:** Sistema web integrado com IA generativa para planejamento de viagens em EVs
- **Componentes:**
  - Módulo de planejamento de rotas
  - Chatbot especializado
- **Diferencial:** Explicar decisões técnicas sobre eficiência energética

---

### Lógica de Análise

- Identificação de um caso de uso real e relevante  
  *(ansiedade de autonomia em EVs)*
- Reconhecimento da combinação inteligente:
  - calculadora prática
  - educador especializado
- Posicionamento correto como **“copiloto”** e não competidor direto de navegadores
- Compreensão da estrutura documentada:
  - Visão
  - Persona
  - Objetivos
  - Cenário competitivo

---

### 2. Definição das User Stories

**Solicitação do Usuário:**
- Apresentação de um template para geração de user stories com **ChatGPT 5.2 Free**

**Resposta da IA Anterior:**
- Geração de 3 user stories:
  - **US-01:** Planejamento Inteligente de Viagem para EV
  - **US-02:** Chatbot Especialista em Eficiência Energética
  - **US-03:** Recomendações de Preservação da Bateria

**Minha Análise Crítica:**
- **Problema identificado:** US-03 não atendia ao critério **INVEST (Independente)**
- **Decisão:** Sugestão de reavaliação da US-03 para maior independência
- **Ação:** Manutenção das histórias iniciais aguardando refinamento

---

## 🟡 Fase 2: Elicitação e Refinamento de Requisitos

### 3. Análise de Requisitos Funcionais e Não-Funcionais

**Solicitação do Usuário:**
> "Analise este contexto e extraia:  
> 1. requisitos funcionais  
> 2. requisitos não-funcionais  
> 3. pontos ambíguos"

---

### Pontos Ambíguos Identificados

- **PA-01:** Como calcular distância? API real ou simulação?
- **PA-02:** Estações reais ou cálculo teórico?
- **PA-03:** Modelo de consumo linear ou complexo?
- **PA-04:** Suporte a diferentes modelos de EVs?
- **PA-05:** Chatbot com LLM puro ou RAG?
- **PA-06:** Chatbot com memória de contexto?
- **PA-07:** Sistema demonstrativo ou realista?
- **PA-08:** Aproximação ou engenharia correta?

---

### 4. Esclarecimento dos Pontos Ambíguos

**Solicitação do Usuário:**  
Fornecimento das decisões técnicas:

- **PA-01:** API do Google Maps
- **PA-02:** Estações reais (Open Charge Map)
- **PA-03:** Consumo de bateria simulado
- **PA-04:** 10 modelos específicos de EVs
- **PA-05:** Gemini API (apenas conhecimento do LLM)
- **PA-06:** Memória temporária do próprio aparelho
- **PA-07:** Sistema com precisão simulada, não real
- **PA-08:** Aproximação educacional

---

### 5. Validação de Requisitos por Outra IA

**Solicitação do Usuário:**
> "Baseado na nossa conversa, valide os requisitos gerados por IA.  
> Não quero que você reescreva eles, se achar alguma inconsistência,  
> quero a explicação do que está errado e porquê."

---

### Minha Análise Crítica  
**Principais Inconsistências Identificadas:**

- **RF-03 × RF-08 × RNF-08:** Conflito de modelagem de consumo
- **RF-14:** Implementação complexa não especificada  
  *(acesso do chatbot aos dados da viagem)*
- **RF-06 vs RF-05:** Redundância no cálculo de paradas
- **RNF-04 e RNF-05:** Métricas sem contexto de infraestrutura
- **Falta crítica:** Tratamento de conexão simultânea de múltiplas APIs
- **Contradição:** PA-06 vs RF-13 sobre implementação de memória

**Decisão:**  
Solicitação de permissão para reescrever os requisitos com correções

---

### 6. Refatoração Completa dos Requisitos

**Solicitação do Usuário:**
> "Poderia reescrever os requisitos com as correções que você mencionou?"

**Principais Correções Aplicadas:**
- Especificação detalhada do modelo de simulação por veículo
- Definição clara de *fallbacks* para cada API
- Especificação da tecnologia de memória (`sessionStorage`)
- Adição de validações explícitas de entrada
- Contextualização das métricas de performance
- Clarificação dos requisitos acadêmicos

---

## 🟣 Fase 3: Critérios de Aceitação e INVEST

### 7. Geração de Critérios de Aceitação BDD

**Solicitação do Usuário:**
> "Para cada story: Gere 2-3 acceptance criteria detalhados usando o formato BDD..."

---

### Implementação Realizada

Para cada uma das **3 user stories originais**:

- **Cenário 1:** Happy Path (fluxo principal)
- **Cenário 2:** Caso de erro (resiliência do sistema)
- **Cenário 3:** Edge Case (cenários limite)

**Validação INVEST:**  
Análise detalhada de cada critério

**Problema identificado na US-03:**  
Não atendia ao critério **“Independente”** do INVEST

---

## 🔴 Principais Desafios Técnicos Resolvidos

### 1. Balanceamento entre Especificidade e Flexibilidade
- **Desafio:** Requisitos muito vagos vs. excessivamente rígidos
- **Solução:** Identificação de pontos ambíguos + esclarecimentos
- **Resultado:** Requisitos refinados com justificativas técnicas

---

### 2. Validação contra Metodologias (INVEST, BDD)
- **Desafio:** Garantir qualidade das user stories
- **Solução:** Análise crítica e sugestões de melhoria
- **Resultado:** Histórias mais maduras e implementáveis

---

## 📊 Métricas do Processo

- Total de iterações de arquitetura: **4 versões**
- Requisitos funcionais refinados: **17 → 13**
- Pontos ambíguos esclarecidos: **8/8**
- User stories analisadas contra INVEST: **3/3**
- Cenários BDD gerados: **4 por user story**
- Diagramas arquiteturais refinados: **3 versões até a final**

---

## 🎯 Aprendizados do Processo

- Importância de validar suposições antes de soluções completas
- Valor da iteração rápida baseada em feedback específico
- Necessidade de alinhamento com a stack tecnológica real
- Eficácia da análise crítica mesmo quando não solicitada
- Utilidade de frameworks como **INVEST** e **BDD**

---

## 📝 Checklist de Entrega Atual

- ✅ Documentação de requisitos refinada e validada  
- ✅ User stories com critérios de aceitação BDD  
- ✅ Arquitetura técnica alinhada com stack real  
- ✅ Diagramas visuais focados no backend TypeScript  
- ✅ Validação metodológica (INVEST, BDD)  
- ✅ Logbook de desenvolvimento com decisões técnicas  
