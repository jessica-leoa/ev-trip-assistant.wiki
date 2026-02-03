## Critérios de Aceitação (BDD Format) e Validação INVEST

---

## US-01 — Localizar Pontos de Recarga

### 🟢 Happy Path
**DADO QUE** o usuário informou uma localização válida  
**QUANDO** solicita estações de recarga  
**ENTÃO** o sistema deve retornar uma lista de postos com:
- nome  
- endereço  
- tipo de conector  
- status operacional  

ordenados por proximidade.

---

### 🔴 Caso de Erro
**DADO QUE** o usuário informa uma localização inválida  
**QUANDO** solicita estações de recarga  
**ENTÃO** o sistema deve exibir uma mensagem de erro clara  
**E** não deve consultar a API externa.

---

### ⚠ Edge Case
**DADO QUE** não existem estações no raio configurado  
**QUANDO** a busca é executada  
**ENTÃO** o sistema deve:
- informar que não há postos próximos  
- sugerir aumentar o raio de busca **ou**
- sugerir seguir por segmentos alternativos.

---

### 📊 Validação INVEST  
**INVEST:** ✓ I ✓ N ✓ V ✓ E ✓ S ✓ T

| Critério     | Atende? | Justificativa                                  | Sugestão |
|--------------|---------|-----------------------------------------------|----------|
| Independent  | Sim     | Funciona sem depender de outras stories        | —        |
| Negotiable  | Sim     | Raio de busca e filtros são ajustáveis         | —        |
| Valuable    | Sim     | Resolve a principal ansiedade do usuário       | —        |
| Estimable   | Sim     | Integração de API + UI clara                   | —        |
| Small       | Sim     | Funcionalidade bem delimitada                  | —        |
| Testable    | Sim     | Entradas e saídas objetivas                    | —        |

---

## US-02 — Planejar Viagem

### 🟢 Happy Path
**DADO QUE** o usuário informou origem, destino e autonomia  
**QUANDO** solicita o planejamento  
**ENTÃO** o sistema deve retornar:
- distância  
- tempo  
- número de paradas.

---

### 🔴 Caso de Erro
**DADO QUE** origem ou destino são inválidos  
**QUANDO** o usuário solicita o planejamento  
**ENTÃO** o sistema deve informar erro de geolocalização.

---

### ⚠ Edge Case
**DADO QUE** a autonomia é maior que a distância  
**QUANDO** a rota é calculada  
**ENTÃO** o sistema deve indicar **zero paradas**.

---

### 📊 Validação INVEST  
**INVEST:** ✓ I ✓ N ✓ V ✓ E ✓ S ✓ T

| Critério     | Atende? | Justificativa                         | Sugestão      |
|--------------|---------|--------------------------------------|---------------|
| Independent  | Parcial | Depende da API de mapas               | Usar mocks    |
| Negotiable  | Sim     | Parâmetros de cálculo podem mudar     | —             |
| Valuable    | Sim     | Permite planejamento real da viagem  | —             |
| Estimable   | Sim     | Escopo técnico conhecido              | —             |
| Small       | Sim     | Não inclui navegação em tempo real    | —             |
| Testable    | Sim     | Resultados numéricos                  | —             |

---

## US-03 — Dashboard de Eficiência

### 🟢 Happy Path
**DADO QUE** uma viagem foi planejada  
**QUANDO** o usuário abre o dashboard  
**ENTÃO** o sistema deve mostrar:
- gráficos de consumo  
- custo estimado.

---

### 🔴 Caso de Erro
**DADO QUE** não existem dados de viagem  
**QUANDO** o usuário abre o dashboard  
**ENTÃO** o sistema deve informar que não há dados disponíveis.

---

### ⚠ Edge Case
**DADO QUE** o consumo é zero  
**QUANDO** o dashboard é exibido  
**ENTÃO** o sistema deve indicar ausência de uso.

---

### 📊 Validação INVEST  
**INVEST:** ✓ I ✓ N ✓ V ✓ E ✓ S ✓ T

| Critério     | Atende? | Justificativa                          | Sugestão              |
|--------------|---------|---------------------------------------|-----------------------|
| Independent  | Parcial | Depende de dados do planejamento       | Definir dados default |
| Negotiable  | Sim     | Métricas podem mudar                  | —                     |
| Valuable    | Sim     | Ajuda decisão financeira              | —                     |
| Estimable   | Sim     | Baseado em cálculos simples            | —                     |
| Small       | Sim     | Apenas visualização                   | —                     |
| Testable    | Sim     | Valores e gráficos verificáveis       | —                     |

---

## US-04 — Chatbot Especialista

### 🟢 Happy Path
**DADO QUE** o usuário envia uma pergunta  
**QUANDO** o chatbot recebe a mensagem  
**ENTÃO** o sistema deve retornar uma resposta técnica em linguagem natural.

---

### 🔴 Caso de Erro
**DADO QUE** a API da IA está indisponível  
**QUANDO** o usuário envia uma pergunta  
**ENTÃO** o sistema deve informar falha temporária.

---

### ⚠ Edge Case
**DADO QUE** o usuário envia uma pergunta vaga  
**QUANDO** o chatbot processa  
**ENTÃO** o sistema deve pedir esclarecimento.

---

### 📊 Validação INVEST  
**INVEST:** ✓ I ✓ N ✓ V ✓ E ✓ S ✓ T

| Critério     | Atende? | Justificativa               | Sugestão                 |
|--------------|---------|-----------------------------|--------------------------|
| Independent  | Sim     | Funciona isoladamente       | —                        |
| Negotiable  | Sim     | Prompt pode mudar           | —                        |
| Valuable    | Sim     | Suporte direto ao usuário   | —                        |
| Estimable   | Parcial | IA tem variabilidade        | Criar testes fixos       |
| Small       | Sim     | Apenas chat                 | —                        |
| Testable    | Parcial | Respostas são qualitativas  | Criar cenários padrão    |
