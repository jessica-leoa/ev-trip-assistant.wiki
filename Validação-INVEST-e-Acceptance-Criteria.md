## 3. Validação INVEST e Acceptance Criteria

### 📋 Critérios de Aceitação (BDD Format)

---

### RF01.1 – Busca por Coordenadas (Happy Path)

**DADO QUE** o usuário possui coordenadas válidas  
(latitude: `-23.5505`, longitude: `-46.6333`)  

**QUANDO** ele faz uma requisição `GET` para  
`/api/charging/stations` com parâmetros `lat` e `lon`  

**ENTÃO** o sistema deve retornar status **HTTP 200**  

**E** a resposta deve conter uma lista de estações de recarga  

**E** cada estação deve incluir:
- nome  
- endereço  
- tipo de conector  
- status  

**E** as estações devem estar ordenadas por proximidade  

---

### RF01.1 – Caso de Erro (Coordenadas Inválidas)

**DADO QUE** o usuário fornece coordenadas inválidas  
(latitude: `91.0`, longitude: `200.0`)  

**QUANDO** ele faz uma requisição `GET` para  
`/api/charging/stations`  

**ENTÃO** o sistema deve retornar status **HTTP 400**  

**E** a resposta deve conter a mensagem de erro:  
> `"Coordenadas geográficas inválidas"`  

**E** não deve consumir quota da API externa  

---

### RF02.1 – Planejamento de Rota  
**Edge Case: Autonomia Suficiente**

**DADO QUE** o usuário solicita uma rota de **200 km**  

**E** seu veículo tem autonomia de **400 km**  

**QUANDO** ele envia um `POST` para  
`/api/trip/plan` com origem, destino e autonomia  

**ENTÃO** o sistema deve retornar status **HTTP 200**  

**E** o campo `requiredStops` deve ser **0 (zero)**  

**E** o campo `distanceTotal` deve ser aproximadamente  
**200 km (±5%)**  

**E** o campo `routeGeometry` não deve estar vazio  

---

### RF02.2 – Planejamento com Paradas (Happy Path)

**DADO QUE** o usuário solicita uma rota de **800 km**  

**E** seu veículo tem autonomia de **250 km**  

**QUANDO** o sistema calcula o planejamento da viagem  

**ENTÃO** deve sugerir **pelo menos 2 paradas** para recarga  

**E** as paradas devem estar espaçadas regularmente  
(não concentradas apenas no início ou no final)  

**E** cada parada deve possuir estações de recarga disponíveis  
em um raio de **10 km**  

---

### RF04.1 – Chatbot IA  
**Happy Path com Contexto**

**DADO QUE** o usuário perguntou:  
> "Como economizar bateria?"  

**E** recebeu uma resposta sobre direção eficiente  

**QUANDO** ele faz a pergunta de seguimento:  
> "E em dias frios?"  

**ENTÃO** o sistema deve considerar o contexto anterior  

**E** a resposta deve incluir dicas específicas para clima frio  

**E** deve sugerir a ação:  
> "Calcular rota considerando clima"  

**E** o tempo de resposta deve ser **≤ 5 segundos** *(RNF01.4)*  

---

### RF03.2 – Cálculo de Custo  
**Edge Case: Dados Incompletos**

**DADO QUE** o usuário solicita uma estimativa de custo  

**QUANDO** ele fornece apenas a distância, sem % de bateria  

**ENTÃO** o sistema deve assumir valores padrão  
(bateria: **80%**)  

**E** deve calcular o custo com base na tarifa média regional  

**E** a resposta deve incluir o disclaimer:  
> "Estimativa baseada em valores médios"  

**E** deve sugerir a configuração de preferências para maior precisão  

---

### RF01.4 – Busca por Endereço Textual (Caso de Erro)

**DADO QUE** o usuário fornece um endereço inexistente:  
> "Rua dos Bobos, Nº 0"  

**QUANDO** ele busca estações de recarga por este endereço  

**ENTÃO** o sistema deve retornar status **HTTP 404**  

**E** deve sugerir endereços similares *(se disponível)*  

**E** deve manter o formato padronizado de erro *(RNF05.4)*  

**E** não deve expor detalhes internos do geocoder  

---

## ✅ Validação contra Critérios INVEST

### 🔹 Independente (Independent)
- ✅ Cada RF pode ser implementado e testado separadamente  
- ✅ Módulos *Charging*, *Trip* e *Chatbot* têm baixo acoplamento  
- ⚠️ RF03 (Eficiência) depende parcialmente de RF02 (Rota)  

### 🔹 Negociável (Negotiable)
- ✅ Critérios permitem ajustes conforme limitações técnicas  
- ✅ Range de busca (RF01.2) e limites de tempo (RNF01) são configuráveis  
- ✅ Estimativas podem usar valores padrão quando dados faltam  

### 🔹 Valioso (Valuable)
- ✅ Cada RF entrega valor direto ao usuário final  
- ✅ RF01 resolve dor imediata (encontrar recarga)  
- ✅ RF04 melhora a experiência com IA  
- ✅ RF03 apoia decisões financeiras  

### 🔹 Estimável (Estimable)
- ✅ RFs são granularizados para estimativas realistas  
- ✅ RF01.1, RF01.2 e RF01.3 são pequenos e claros  
- ✅ RF02 é mais complexo, porém decomponível  
- ⚠️ RF04 (Chatbot IA) possui maior variabilidade  

### 🔹 Pequeno (Small)
- ✅ Maioria dos RFs pode ser entregue em **1–2 sprints**  
- ✅ RF01.1–RF01.4 são atômicos  
- ✅ RF02.1–RF02.5 são relacionados, porém independentes  
- ✅ Cada sub-RF representa **1–3 dias de trabalho**  

### 🔹 Testável (Testable)
- ✅ Todos possuem critérios de aceitação mensuráveis  
- ✅ Métricas objetivas: tempo de resposta (RNF01), disponibilidade (RNF02)  
- ✅ APIs totalmente testáveis por automação  
- ✅ Chatbot testável com cenários de uso predefinidos  
