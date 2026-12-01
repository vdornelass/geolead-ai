# 📄 Documento Oficial de Entrega Final | Residência em Software & IA

> **Status: ENTREGA FINAL.** Este documento reúne o desenho da solução e o que foi **efetivamente implementado e validado** em uma org Salesforce Developer Edition. Onde o desenho original diferiu da implementação, o texto abaixo foi ajustado para refletir o que existe de fato (veja a Seção 7, "Resultados da Implementação", e a Seção 8, "Limitações e Próximos Passos"). Detalhes técnicos: [README](README.md) e [guia de deploy](docs/GUIA_SALESFORCE.md).

**Programa:** Residência em Software & IA — Porto Digital & Capgemini (2026)  
**Tema 7:** Gestão de Campanhas e Leads Regionais  
**Solução Comercial:** **GeoLead AI** (*Plataforma Inteligente de Gestão de Campanhas e Distribuição Regional de Leads*)  
**Slogan:** *Conectando validação geográfica, governança orçamentária e speed-to-lead para maximizar a conversão de vendas regionais.*  
**Repositório Oficial:** [github.com/vdornelass/geolead-ai](https://github.com/vdornelass/geolead-ai)  
**Gestão Ágil no Jira:** [geolead-ai.atlassian.net](https://geolead-ai.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog)  

---

## 👥 Equipe do Projeto (8 Integrantes em 4 Squads Ágeis)

| Squad | Integrante | Papel Técnico & Responsabilidade |
| :--- | :--- | :--- |
| **Squad 1: Dados & Métricas** | **Mateus Lacerda** | **Arquiteto de Dados** (7 Objetos Customizados, Relacionamentos e Record Types) |
| | **Julio Cesar** | **Engenheiro de Métricas** (Fórmulas de ROI Real, Roll-Up Summaries e Validation Rules) |
| **Squad 2: Segurança & UX** | **Jhorge Araújo** | **Especialista em Segurança** (3 Perfis, Role Hierarchy e Sharing Rules Territoriais) |
| | **Caio Brayner** | **Especialista em UX Declarativa** (Lightning Pages, Dynamic Forms e Design System) |
| **Squad 3: Automações No-Code** | **Theo Monteiro** | **Especialista em Processos de Negócio** (Aprovação em 2 Níveis e Screen Flow com Subflow) |
| | **Matheus Chaves** | **Especialista em Flows** (3 Flows: Roteamento Territorial, SLA 30m e Conversão) |
| **Squad 4: Liderança & Engenharia** | **Larissa Almeida** | **Co-Lead Técnica & Arquiteta de Soluções** (Code Review de PRs, DevOps SFDX e Governança) |
| | **João Gabriel Vitorino** | **Tech Lead Full-Stack & Delivery Lead** (Arquitetura, Apex REST ViaCEP, Triggers, Testes $\ge 85\%$ e LWCs) |

---

## 1. Definição do Problema e Personas "IA-Augmented" (Critério 1 — 2,0 Pontos)

### 1.1. Descrição Sintética do Problema e Solução

* **● Problema (Limite $\le 250$ caracteres):**
> *Operações regionais perdem leads por falta de speed-to-lead, CEPs do interior que travam CRMs, verba aprovada informalmente, sem score de qualificação e sem visibilidade real de ROI por campanha.* (194 caracteres)

* **● Solução (Limite $\le 250$ caracteres):**
> *GeoLead AI: plataforma Salesforce com validação de CEP via ViaCEP, score automático 0-100, semáforo de SLA com transbordo em 30 min, pitch regional por template e dashboards de ROI.* (176 caracteres)

* **● Onde a IA Agrega Valor Real:**
A inteligência do **GeoLead AI** não é decorativa. Na versão entregue, ela é baseada em **regras explicáveis** (determinísticas), desenhadas para evoluir para IA generativa:
1. **Lead Scoring Explicável (baseado em regras):** Pondera sinais multivariados (Canal de Origem 30%, Perfil Cadastral/Cargo 40%, Histórico da Praça 30%) e explica ao vendedor exatamente por que o lead é prioritário (+38 pts Decisor C-Level, +28 pts Evento Presencial).
2. **Copiloto de Abordagem Hiperlocal (por template):** Monta roteiros conversacionais sem jargões corporativos de capitais, adaptando a linguagem e a dor regional da praça do cliente. A geração por LLM (Einstein/Agentforce) é o próximo passo.

---

### 1.2. Personas "IA-Augmented"

#### 👤 Persona 1: Lucas Ferreira (26 anos) — SDR Regional / Inside Sales (Operacional)
* **Perfil:** Atende dezenas de leads diários de diversas praças do Brasil em regime híbrido.
* **Dores Anteriores:** Perdia tempo ligando para curiosos enquanto decisores esfriavam na fila; usava termos corporativos de capitais que geravam atrito com clientes do interior.
* **Impacto da IA no Trabalho:** O Cockpit LWC entrega os contatos ordenados por pontuação com semáforo de tempo visual, e o Copiloto de Abordagem entrega um roteiro por template com argumentos específicos para o município do cliente.
* **Resultado:** Lucas faz mais ligações produtivas, fala a língua do cliente e fecha mais negócios sem sobrecarga de trabalho.

#### 👤 Persona 2: Mariana Albuquerque (38 anos) — Diretora Comercial Enterprise (Estratégica)
* **Perfil:** Responsável pelo P&L de vendas regionais, alocação de verba de marketing e cumprimento de cotas.
* **Dores Anteriores:** Verbas eram aprovadas informalmente no WhatsApp; leads ficavam represados sem atendimento; falta de visibilidade do ROI real de eventos vs. digital.
* **Impacto da IA no Trabalho:** Conta com travas no Salesforce (campanha só fica Ativa se estiver Aprovada e com meta), transbordo automático aos 30 minutos e visualiza o Painel Executivo de ROI por campanha.
* **Resultado:** Mariana governa a verba com rastreabilidade, zero descarte silencioso e ROI visível sem esperar o relatório semanal.

---

### 1.3. Relatório de Validação de Hipóteses com o Mentor

* **Data:** 15/09/2026 | **Entrevistado:** Mentor Técnico da Capgemini (Especialista Salesforce)
* **Metodologia:** Entrevista semiestruturada sobre gargalos operacionais e validação de arquitetura.

| Hipótese Testada | Resultado da Validação | Decisão Técnica Implementada na Solução |
| :--- | :--- | :--- |
| **1. Cidades com CEP Único (-000)** travam cadastros e geram perda de dados. | **VALIDADA.** Problema crítico no interior do Brasil onde a API retorna logradouro vazio. | Criação de serviço Apex Callout com fallback: preenche Cidade/UF no objeto `Endereco_Integrado__c` e libera a rua para digitação manual sem travar o lead. |
| **2. Speed-to-Lead:** Leads esfriam rápido sem contato (premissa de negócio: janela de 30 min). | **VALIDADA.** Tempo de resposta é o maior determinante de conversão em Inside Sales. | Semáforo visual de SLA no LWC e Record-Triggered Flow com caminho agendado de 30 min para o transbordo. |
| **3. Atrito de Linguagem:** Vendedores com jargões de capital afastam clientes regionais. | **VALIDADA.** Clientes de polos industriais e agro valorizam objetividade e foco em logística local. | Pitch contextualizado por região e dor logística, gerado por template no Cockpit (IA generativa fica como próximo passo). |

---

## 2. Backlog e Engenharia de Requisitos "AI-First" (Critério 2 — 2,0 Pontos)

### 2.1. Matriz MoSCoW de Requisitos

```text
[MUST HAVE] (Obrigatórios para o Edital e Operação Core)
├── [EP01] 7 Objetos Customizados, Master-Detail, Lookups, Fórmulas de ROI e Roll-Ups.
├── [EP02] 3 Permission Sets (Manager, SDR, Auditor) e Role Hierarchy (SDR, Coordenador, Diretor).   ✅ Entregue
├── [EP03] 2 Record-Triggered Flows (SLA 30 min e Histórico de Conversão) e validation rules.        ✅ Entregue
├── [EP04] Apex Callout ViaCEP com Fallback (-000), Queueable e Testes >= 85% (entregue: 99%).      ✅ Entregue
└── [EP05] 2 LWCs (Cockpit e Captura/ViaCEP) e Painel Executivo de ROI.                              ✅ Entregue

[SHOULD HAVE] (Altamente Recomendáveis — evolução)
├── Processo de Aprovação em 2 Níveis (alçada R$ 15 mil), Record Types por canal e List Views (metadados no repositório, deploy em `approvalProcesses`, `workflows` e `objects`).
├── Sharing Rules territoriais por região.
├── Dynamic Forms e Dynamic Actions nas Lightning Record Pages.
└── Notificações no sino do Salesforce no estouro do SLA.

[COULD HAVE] (Diferenciais Futuros)
├── Integração nativa com discador VoIP (Click-to-Call) via CTI.
└── Envio automático de mensagens pré-formatadas para o WhatsApp Business API.

[WON'T HAVE] (Fora do Escopo da Fase Atual)
└── Módulo de assinatura eletrônica de contratos (DocuSign/Adobe Sign).
```

### 2.2. Critérios de Aceite das Histórias de IA

| Funcionalidade de IA | Critério de Aceitação Funcional | Critério de Qualidade / Engenharia de IA |
| :--- | :--- | :--- |
| **Lead Scoring Explicável** | O sistema calcula nota de 0 a 100 e exibe 3 fatores de explicabilidade (Canal 30%, Perfil 40%, Praça 30%). | Cálculo determinístico em Apex (`LeadScoringService`), coberto por testes unitários. |
| **Copiloto de Pitch Hiperlocal** | O SDR visualiza gancho de conversa e contorno de objeções contextualizados com a praça do lead (por template). | Linguagem objetiva, sem jargões de capital. Evolução: geração por LLM com os prompts da Seção 5.1. |

---

## 3. UX/UI para Interfaces Inteligentes (Critério 3 — 2,0 Pontos)

O GeoLead AI foi projetado sob as diretrizes do **Salesforce Lightning Design System (SLDS)**, com foco em redução de carga cognitiva, alta densidade útil e consistência visual completa.

### 3.1. Telas da Solução

**Telas implementadas na org (versão final):** aba **1. Cockpit SDR** (fila priorizada, semáforo de SLA, explicabilidade do score, converter/descartar), aba **3. Captura & ViaCEP (-000)** (validação de CEP, duplicidade, roteamento) e **Painel "GeoLead - Executivo ROI"** (receita por campanha e custo executado). As imagens citadas abaixo são os **protótipos de design** que orientaram a construção; os valores numéricos dos protótipos são ilustrativos.

#### 📊 Tela 1: Painel de Eficiência Regional & Alocação de Verba (Dashboard Executivo)
* **Usuário:** Mariana Albuquerque (Diretora Comercial Enterprise).
* **Componentes Chave:**
  * 4 KPIs de topo: Receita Gerada (R$ 1.48M), Orçamento Executado (R$ 240k), ROI Real Médio (516%) e Atingimento de Meta (92.4%).
  * Insight Executivo por IA: *A Armadilha do CPL Barato vs. Geração Real de Receita*.
  * Gráficos comparativos de ROI por Canal (Eventos Presenciais 817%, Parceiros 522%, Digital 282%) e Atingimento por Praça Regional (Campinas, Curitiba, Recife, Goiânia, Manaus).
  * Tabela auditada de campanhas regionais com status de governança (*Aprovado Diretoria*).


---

#### 📱 Tela 2: Detalhes do Lead com Copiloto Regional & ViaCEP (Lightning Record Page)
* **Usuário:** Lucas Ferreira (SDR Regional) | **Lead:** Carlos Eduardo Mendonça (Caruaru - PE).
* **Componentes Chave:**
  * Painel Highlights: Lead Score 92 pts [Quente] e SLA 1º Contato 6 min (Meta < 15 min).
  * Coluna Esquerda: Dados cadastrais, endereço normalizado com badge verde `ViaCEP Validado` e mapa interativo de Caruaru/PE.
  * Card de Explicabilidade do Score: +38 pts Decisor C-Level, +28 pts Evento Presencial, +26 pts Praça de Alta Conversão.
  * Coluna Direita (Copiloto IA - Gemini Flash): Dor da praça identificada (PE-104 / BR-232), gancho de abertura conversacional e contorno de objeção local pronto com botão *Copiar Roteiro*.


---

#### 📝 Tela 3: Captura Guiada em Eventos com Verificação de Duplicidade (protótipo; implementada como LWC `geoLeadCapture`)
* **Cenário:** Captação no estande do *Feirão da Indústria Nordeste 2026* | **Lead:** Renato Guimarães Silveira.
* **Componentes Chave:**
  * Barra de progresso com 4 etapas: Dados Básicos ➔ Validação Geográfica ➔ Checagem Anti-Duplicidade ➔ Confirmação & Roteamento.
  * Validação Anti-Duplicidade: Badge verde `PASS` confirmando lead 100% novo por E-mail + CNPJ Raiz.
  * Busca ViaCEP em tempo real: CEP `55004-120` autopreenchendo Av. Agamenon Magalhães, Caruaru - PE.
  * Roteamento Omnichannel em tempo real para a Fila SDR Nordeste I com operador recomendado.


---

## 4. Arquitetura de Software e Stack de Desenvolvimento (Critério 4 — 2,0 Pontos)

```mermaid
graph TD
    subgraph Frontend ["Camada de Apresentação (Lightning Experience)"]
        LWC1["geoLeadCockpit (LWC)"]
        LWC2["geoLeadCapture (LWC)"]
        DASH["Painel Executivo de ROI"]
    end

    subgraph BusinessLayer ["Camada de Negócio e Automação (Salesforce Core)"]
        RT_FLOW["2 Record-Triggered Flows (SLA 30 min, Histórico de Conversão)"]
        RULES["Validation Rules, Fórmulas e Roll-Up Summaries"]
        SEC["3 Permission Sets + Role Hierarchy"]
    end

    subgraph BackendApex ["Camada de Engenharia Pro-Code"]
        TH["Triggers + Handlers (Interesse, Campanha, Endereço, Histórico)"]
        SCORE["LeadScoringService / TerritorialRoutingService"]
        SERVICE["ViaCEPService.cls (REST Client)"]
        QUEUE["ViaCEPQueueable.cls (Assíncrono)"]
        TESTS["58 testes unitários com HttpCalloutMock (99% de cobertura)"]
    end

    subgraph ExternalServices ["Serviços Externos"]
        VIACEP["API Pública ViaCEP (REST JSON)"]
    end

    LWC1 & LWC2 --> BackendApex
    BusinessLayer --> BackendApex
    SERVICE --> VIACEP
    DASH --> BusinessLayer
```

### 4.1. Resiliência e Tratamento de Falhas (Circuit Breaker & Fallback)

1. **Fallback para CEPs Únicos Municipais (`-000`):** Quando o webservice do ViaCEP retorna logradouro vazio em cidades do interior, o Apex captura a resposta 200, popula Cidade e Estado e desbloqueia a edição do campo de rua como manual, sem lançar exceções.
2. **Timeout e Indisponibilidade Externa:** Limite de timeout configurado para 10.000 ms. Em caso de erro 500 ou indisponibilidade da API, o sistema grava log de auditoria em `Endereco_Integrado__c` e enfileira a retentativa via `ViaCEPQueueable.cls`.

---

## 5. Relato do Processo e Engenharia de Prompt (Critério 5 — 2,0 Pontos)

### 5.1. Repositório de Prompts (Prompt Ops)

> Os prompts abaixo são a **especificação da evolução com IA generativa**. Na versão entregue, o score é calculado por regras em Apex e o pitch é gerado por template; os prompts definem o contrato (entrada, saída e parâmetros) para a futura integração com Einstein/Agentforce.

#### 📌 Prompt 01: Predição e Explicabilidade de Lead Scoring Regional
* **Parâmetros:** `Temperature: 0.1` | `Top_P: 0.9` | `Output: JSON Schema Strict`
* **Instrução:**
```markdown
Você é o motor de inteligência preditiva do GeoLead AI.
Analise os dados do lead e retorne um JSON com: lead_score (0-100), temperatura (FRIO/MORNO/QUENTE), faixa_prioridade e explicabilidade (fatores_positivos e fatores_risco).
Ponderação: Canal de Origem (30%), Perfil Cadastral/Cargo (40%), Histórico da Praça Regional (30%).
```
* **Exemplo de Retorno JSON:**
```json
{
  "lead_score": 92,
  "temperatura": "QUENTE",
  "faixa_prioridade": "P1 - Atendimento Imediato (<15 min)",
  "explicabilidade": {
    "fatores_positivos": [
      "Tomador de decisão C-Level (Diretor de Operações) (+38 pts)",
      "Captado presencialmente em evento regional industrial (+28 pts)",
      "Praça de alta conversão no interior de Pernambuco (+26 pts)"
    ],
    "fatores_risco": [
      "CEP único municipal requer validação manual de rua"
    ]
  }
}
```

#### 📌 Prompt 02: Assistente de Pitch Hiperlocal (Sales Pitch Assistant)
* **Parâmetros:** `Temperature: 0.3` | `Top_P: 0.85` | `Output: JSON Estruturado`
* **Instrução:**
```markdown
Você é o Copiloto Comercial Hiperlocal do GeoLead AI.
Gere um roteiro de vendas em 4 blocos para o SDR abordar o lead por telefone/WhatsApp:
1. Gancho de Abertura (sem jargões corporativos de capital, citando o evento e a cidade);
2. Conexão de Valor (relacionando a dor logística da praça com a oferta);
3. Contorno de Objeção Local (como responder à objeção de já ter fornecedor antigo);
4. Call to Action objetiva para demonstração de 15 min.
```

---

### 5.2. Relato do Processo de Desenvolvimento da Equipe

* **Metodologia de Trabalho:** A equipe operou no modelo Scrum em **4 squads ágeis**. O Tech Lead (**João Gabriel Vitorino**) e a Co-Lead (**Larissa Almeida**) orquestraram os épicos no Jira e a esteira de Git, permitindo que as duplas trabalhassem em paralelo (Dados, Segurança, Automações e Engenharia) sem conflitos de metadados.
* **Impacto das Ferramentas de IA:** O uso de IA generativa acelerou em mais de 70% a geração de massas de dados de teste realistas (`TestDataFactory`), a elaboração dos wireframes e a criação de personas baseadas no mercado brasileiro.
* **Dificuldades e Aprendizados:** O maior desafio técnico foi tratar a complexidade geográfica das cidades do interior (CEPs terminados em `-000`), resolvido com a implementação do padrão de Fallback no Apex e a separação de responsabilidades via Trigger Handlers.

---

## 6. Matriz de Conformidade com o Edital (Tema 7 — Capgemini)

| Categoria | Requisito Obrigatório do Edital | Implementação no GeoLead AI | Status |
| :--- | :--- | :--- | :---: |
| **Segurança** | Permission Sets + Role Hierarchy + Sharing Rules | `GeoLead_AI_Manager`, `GeoLead_SDR`, `GeoLead_Auditor`; Roles SDR ➔ Coordenador ➔ Diretor. Sharing Rules territoriais: próximo passo. | 🟡 Parcial (sem Sharing Rules) |
| **Dados** | Mínimo 5 Objetos Customizados | **7 Objetos:** `Campanha_Regional__c`, `Interesse_Captado__c`, `Lead_Score__c`, `Regiao_Comercial__c`, `Historico_Conversao__c`, `Meta_Regional__c` e `Endereco_Integrado__c`. | 🟢 Conforme |
| **Relacionamentos** | Master-Detail e Lookups | Master-Detail e Lookups entre Campanha, Interesse, Meta, Região, Endereço e Histórico. | 🟢 Conforme |
| **Fórmulas & Métricas** | Fórmulas, Roll-Ups e Record Types | Fórmulas e Roll-Ups (ex.: `Total_Leads_Captados__c`) entregues. Record Types `Digital`, `Evento` e `Parceiro` (restringem o `Canal de Aquisição`), com visibilidade nos 3 Permission Sets e 6 List Views. | 🟢 Conforme (deploy confirmado na org) |
| **Automação** | Flows | 2 Record-Triggered Flows ativos (SLA 30 min e Conversão); roteamento e duplicidade em Apex; 8 validation rules. | 🟢 Conforme |
| **Aprovação** | Processo de Aprovação em 2 Níveis | Governança por trigger (campanha só vai a Ativa se Aprovada e com Meta Regional). Processo de Aprovação em 2 níveis: nível 1 e nível 2 (Diretor) quando o orçamento passa de R$ 15 mil, com aprovadores definidos por usuário na org de demo; ações de status `Em Aprovação` / `Aprovada` / `Planejada`. | 🟢 Conforme (deploy confirmado na org) |
| **Pro-Code Apex** | Trigger Framework + Callout ViaCEP + Testes $\ge 85\%$ | `ViaCEPService.cls` (REST), `ViaCEPQueueable.cls`, Trigger Handlers e 58 testes com mocks, cobertura de 99%. | 🟢 Conforme |
| **Interfaces LWC** | 2 a 3 LWCs + Lightning App | `geoLeadCockpit`, `geoLeadCapture` e App `GeoLead_AI`. | 🟢 Conforme |
| **Analytics** | Dashboard Executivo e Operacional | Painel "GeoLead - Executivo ROI" (receita por campanha e custo executado), com 2 relatórios. Cockpit traz a visão operacional (SLA). | 🟢 Conforme |
| **Marca** | Nome comercial e identidade de mercado | Marca **GeoLead AI** com proposta de valor e interfaces. | 🟢 Conforme |

---

## 7. Resultados da Implementação

* **Org de validação:** Salesforce Developer Edition, com deploy de objetos, Apex, LWC, App, Permission Sets, Roles e Flows.
* **Testes:** 58 testes unitários aprovados (100% de aprovação) e **99% de cobertura** de Apex na org.
* **Integração ViaCEP:** validada ao vivo (CEP `50030-230` ➔ Cais do Apolo, Recife/PE).
* **Cenários validados na interface:**
  * Captura com roteamento: lead criado com região, fila, Lead Score e explicação (ex.: Score 83, P1, Grande Recife).
  * Bloqueio de **e-mail duplicado**, com aviso e sem criar novo registro.
  * **CEP único (`-000`)** (ex.: `55125-000`, Toritama/PE): cidade e UF preenchidas, logradouro obrigatório.
  * Descarte exige motivo e conversão exige valor (validation rules).
* **Painel de ROI:** receita por campanha (Feira Logística Recife R$ 45 mil, Digital Sudeste R$ 28 mil, total R$ 73 mil) e orçamento/custo executado por campanha, a partir dos dados do seed.

---

## 8. Limitações e Próximos Passos

**Limitações conhecidas:**
* O Lead Score é baseado em regras (não é um modelo de IA) e o pitch do Copiloto é por template.
* Sharing Rules territoriais não foram implementadas; o acesso por região depende da hierarquia de Roles.
* Page Layouts por Record Type e Screen Flow dedicado não foram criados; a captura é feita pelo LWC `geoLeadCapture`.
* Processo de Aprovação e Record Types foram entregues como metadados (API 61.0) e o deploy na org foi concluído com sucesso. Os aprovadores são definidos por usuário (a org de demo tem um usuário só); em produção devem ser trocados por fila ou grupo.
* O roteamento casa a cidade polo da região e, se não encontrar, usa a primeira região cadastrada para o mesmo estado (UF). As regiões do seed cobrem Recife, São Paulo e Salvador; por isso uma cidade do interior de PE, como Toritama, cai em Grande Recife.
* O transbordo do SLA dispara 30 minutos após o cadastro (caminho agendado do Flow).

**Próximos passos:**
1. Integrar Einstein/Agentforce (Prompt Builder) usando os prompts da Seção 5.1 sobre o score e o pitch.
2. Criar Page Layouts por Record Type e um Screen Flow de aprovação.
3. Criar Sharing Rules por região e novas regiões (ex.: Agreste).
4. Notificações no sino do Salesforce no estouro do SLA e mapa na página do lead.
