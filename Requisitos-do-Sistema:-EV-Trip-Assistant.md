## Requisitos

### Requisitos do Sistema: **EV Trip Assistant**

---

## 📌 Requisitos Funcionais (RF)

### RF01 – Gerenciamento de Pontos de Recarga
- **RF01.1:** O sistema deve permitir a busca de estações de recarga próximas através de coordenadas geográficas (latitude e longitude).
- **RF01.2:** O sistema deve filtrar estações de recarga por raio de busca configurável (em quilômetros).
- **RF01.3:** O sistema deve retornar informações detalhadas das estações, incluindo:
  - nome  
  - endereço completo  
  - tipo de conector  
  - status operacional
- **RF01.4:** O sistema deve permitir a busca de estações de recarga por endereço textual  
  *(ex.: "São Paulo, SP")*.

---

### RF02 – Planejamento de Rotas para VEs
- **RF02.1:** O sistema deve calcular rotas entre origem e destino considerando a autonomia do veículo elétrico.
- **RF02.2:** O sistema deve determinar o número necessário de paradas para recarga com base na autonomia e na distância total.
- **RF02.3:** O sistema deve sugerir localizações ótimas para paradas de recarga ao longo da rota.
- **RF02.4:** O sistema deve fornecer tempo estimado de viagem, incluindo paradas para recarga.
- **RF02.5:** O sistema deve retornar a geometria da rota para visualização em mapas.

---

### RF03 – Análise de Eficiência e Custos
- **RF03.1:** O sistema deve simular o consumo energético com base na distância e nas características do veículo.
- **RF03.2:** O sistema deve calcular o custo estimado de recarga considerando tarifas de energia locais.
- **RF03.3:** O sistema deve gerar dados para gráficos de consumo energético ao longo do tempo.
- **RF03.4:** O sistema deve fornecer métricas de eficiência (kWh/km) para diferentes tipos de veículo.

---

### RF04 – Assistente Virtual Inteligente
- **RF04.1:** O sistema deve processar perguntas em linguagem natural sobre manutenção de veículos elétricos.
- **RF04.2:** O sistema deve fornecer dicas personalizadas para otimização da autonomia.
- **RF04.3:** O sistema deve sugerir ações contextuais com base na pergunta do usuário.
- **RF04.4:** O sistema deve manter um histórico contextual limitado para melhorar as respostas.

---

### RF05 – Gerenciamento de Dados do Usuário
- **RF05.1:** O sistema deve permitir a configuração de parâmetros do veículo  
  *(autonomia, tipo de bateria)*.
- **RF05.2:** O sistema deve armazenar preferências de recarga  
  *(tipo de conector preferido)*.
- **RF05.3:** O sistema deve permitir o salvamento de rotas frequentes.

---

## 🎯 Requisitos Não-Funcionais (RNF)

### RNF01 – Desempenho
- **RNF01.1:** O tempo de resposta para consulta de estações de recarga deve ser **≤ 2 segundos (p95)**.
- **RNF01.2:** O cálculo de rotas deve ser concluído em **≤ 3 segundos** para distâncias de até **1000 km**.
- **RNF01.3:** A API deve suportar até **1000 requisições simultâneas** por endpoint.
- **RNF01.4:** O tempo de resposta do chatbot deve ser **≤ 5 segundos**, incluindo o processamento da IA.

---

### RNF02 – Confiabilidade e Disponibilidade
- **RNF02.1:** O sistema deve possuir **99,5% de disponibilidade (SLA)**.
- **RNF02.2:** Em caso de falha de API externa, o sistema deve retornar resposta degradada com dados cacheados, quando disponíveis.
- **RNF02.3:** O sistema deve implementar **circuit breaker** para APIs externas.
- **RNF02.4:** Backup automático de configurações críticas deve ocorrer diariamente.

---

### RNF03 – Segurança
- **RNF03.1:** Todas as comunicações devem utilizar **HTTPS com TLS 1.2+**.
- **RNF03.2:** Implementar **rate limiting** para prevenir abuso da API.
- **RNF03.3:** Validar e sanitizar todos os parâmetros de entrada para prevenir injeções.
- **RNF03.4:** Credenciais de APIs externas devem ser armazenadas de forma segura  
  *(environment variables / secret manager)*.
- **RNF03.5:** Logs não devem conter dados sensíveis  
  *(coordenadas exatas podem ser anonimizadas)*.

---

### RNF04 – Escalabilidade
- **RNF04.1:** A arquitetura deve permitir escalonamento horizontal dos serviços.
- **RNF04.2:** Implementar cache de respostas de APIs externas para reduzir latência e carga.
- **RNF04.3:** O sistema deve ser **stateless** para facilitar a escalabilidade.

---

### RNF05 – Usabilidade e Integração
- **RNF05.1:** A API deve seguir padrões **RESTful** com documentação **OpenAPI/Swagger**.
- **RNF05.2:** As respostas devem ser padronizadas com código HTTP apropriado e estrutura JSON consistente.
- **RNF05.3:** Suporte a **CORS** para integração com frontends web.
- **RNF05.4:** Mensagens de erro devem ser claras e informativas  
  *(sem exposição de detalhes internos em produção)*.

---

### RNF06 – Manutenibilidade
- **RNF06.1:** O código deve seguir princípios de **Clean Architecture** e **SOLID**.
- **RNF06.2:** Testes unitários devem cobrir **≥ 80%** do código de negócio.
- **RNF06.3:** Documentação de código utilizando **TypeScript** e **JSDoc**.
- **RNF06.4:** Configuração via variáveis de ambiente para diferentes ambientes.

---

### RNF07 – Compatibilidade
- **RNF07.1:** Suporte a **Node.js LTS (versão 18.x ou superior)**.
- **RNF07.2:** Compatibilidade com os principais navegadores web  
  *(Chrome, Firefox, Safari, Edge)*.
- **RNF07.3:** A API deve responder com  
  `Content-Type: application/json`.

---

### RNF08 – Limitações Externas
- **RNF08.1:** Dependência de quotas das APIs externas  
  *(OpenChargeMap, OSRM, Google Gemini)*.
- **RNF08.2:** A precisão dos dados de recarga depende da atualização da base do **OpenChargeMap**.
- **RNF08.3:** Cálculos de rota limitados pela precisão do **OSRM / OpenStreetMap**.