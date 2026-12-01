# GeoLead AI — Gestão Inteligente de Campanhas e Leads Regionais

<p align="center">
  <img src="docs/images/geolead_ai_logo.jpg" alt="Logomarca Oficial GeoLead AI" width="520" />
</p>

[![Salesforce](https://img.shields.io/badge/Salesforce-Enterprise%20CRM-00A1E0?logo=salesforce&logoColor=white)](https://salesforce.com)
[![Apex](https://img.shields.io/badge/Back--End-Apex%20%26%20Triggers-1798c1)](https://developer.salesforce.com)
[![LWC](https://img.shields.io/badge/Front--End-Lightning%20Web%20Components-0176D3)](https://developer.salesforce.com)
[![Integration](https://img.shields.io/badge/Integration-ViaCEP%20REST%20API-green)](https://viacep.com.br)
[![Jira](https://img.shields.io/badge/Agile-Jira%20Cloud-0052CC?logo=jira&logoColor=white)](https://geolead-ai.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog)
[![Capgemini](https://img.shields.io/badge/Parceria-Capgemini%20%7C%20Porto%20Digital-0070AD)](https://www.capgemini.com)

> **Solução Corporativa de Mercado** desenvolvida para o Desafio da Residência em Software & IA (Porto Digital & Capgemini).  
> **Tema 7:** Gestão de Campanhas e Leads Regionais.  
> **Slogan:** *Conectando validação geográfica, governança orçamentária e speed-to-lead para maximizar a conversão de vendas regionais.*

---

## Sumário Executivo

- [1. Diagnóstico de Mercado (Árvore de Problemas)](#1-diagnóstico-de-mercado-árvore-de-problemas)
- [2. A Solução: Plataforma GeoLead AI](#2-a-solução-plataforma-geolead-ai)
- [3. Conformidade com os Requisitos Obrigatórios do Edital](#3-conformidade-com-os-requisitos-obrigatórios-do-edital)
- [4. Organização da Equipe (Squads e Funções)](#4-organização-da-equipe-squads-e-funções)
- [5. Gestão Ágil no Jira & Convenção de Commits](#5-gestão-ágil-no-jira--convenção-de-commits)
- [6. Arquitetura do Repositório (`force-app`)](#6-arquitetura-do-repositório-force-app)
- [7. Como Fazer Deploy e Testar na Org](#7-como-fazer-deploy-e-testar-na-org)
- [8. Limitações Conhecidas e Próximos Passos](#8-limitações-conhecidas-e-próximos-passos)

---

## 1. Diagnóstico de Mercado (Árvore de Problemas)

Empresas com operação de vendas distribuída em múltiplas capitais e cidades do interior enfrentam 5 gargalos estruturais no funil de marketing e vendas:

```mermaid
graph TD
    ROOT["Gargalos de Mercado na Gestão de Campanhas e Leads Regionais"]

    ROOT --> E1["1. Ineficiência Orçamentária"]
    ROOT --> E2["2. Fragilidade de Dados e Territorialidade"]
    ROOT --> E3["3. Perda de Speed-to-Lead"]
    ROOT --> E4["4. Qualificação e Abordagem Frágil"]
    ROOT --> E5["5. Descarte Silencioso & Apagão de ROI"]

    E1 --> S1["Aprovações informais, custos ocultos de eventos e campanhas 'zumbis'"]
    E2 --> S2["Cidades com CEP -000, conflito de fronteira (Matriz vs. Filial) e praças sem cobertura"]
    E3 --> S3["Falta de SLA regional, leads mofando na fila (>30 min) e sobrecarga de telas"]
    E4 --> S4["Vendedor atendendo no 'feeling' (sem Lead Score) e pitch desconectado da cultura local"]
    E5 --> S5["Leads perdidos sem motivo registrado e diretoria sem visão do ROI real por canal"]
```

| Eixo de Problema | Subproblemas Operacionais | Impacto no Negócio |
| :--- | :--- | :--- |
| **1. Ineficiência Orçamentária** | • 1.1 Aprovações informais e ausência de alçadas.<br>• 1.2 Ilusão do CPL barato vs. Receita Real.<br>• 1.3 Custos ocultos e campanhas "zumbis" sem prazo. | Estouro de verba; corte equivocado de eventos lucrativos por falta de cálculo de ROI; alocação cega de recursos. |
| **2. Fragilidade Cadastral & Territorial** | • 2.1 Peculiaridades de CEP no Brasil (cidades com CEP `-000`).<br>• 2.2 Conflito de fronteira territorial (Matriz vs. Filial).<br>• 2.3 Leads fora da zona de atendimento logístico. | Disputa interna entre filiais; envio de leads para equipes do estado errado; cliente abordado em duplicidade. |
| **3. Perda de Speed-to-Lead** | • 3.1 Leads represados por ausência de SLA regional.<br>• 3.2 Ausência de escalonamento e transbordo automático.<br>• 3.3 Sobrecarga cognitiva do SDR (múltiplas telas). | Quanto mais tempo sem contato, menor a chance de conversão; o lead esfria e busca a concorrência (a janela de 30 min é uma premissa de negócio do projeto, não um dado medido). |
| **4. Qualificação & Abordagem Frágil** | • 4.1 Atendimento no "feeling" sem priorização (falta de Lead Scoring).<br>• 4.2 Ruptura sociocultural no pitch comercial. | SDR atende por ordem de chegada; contatos de alto valor ficam atrás de curiosos; pitch com jargão que afasta clientes do interior. |
| **5. Descarte Silencioso & Apagão de ROI** | • 5.1 Descarte de leads sem feedback para o Marketing.<br>• 5.2 Metas regionais opacas e falta de ROI consolidado. | Marketing segue gastando verba atraindo o perfil errado; diretoria só descobre perda de meta no fim do trimestre. |

---

## 2. A Solução: Plataforma GeoLead AI

O **GeoLead AI** é uma plataforma dentro do Salesforce para vendas regionais: controla a verba de campanhas, valida o CEP do lead, roteia para a praça certa, dá uma nota **explicável** e cobra o atendimento em até 30 minutos.

```mermaid
flowchart LR
    M1["1. Governança de Campanha<br/>(travas + aprovação)"] --> M2["2. Captura + ViaCEP<br/>(fallback CEP -000)"]
    M2 --> M3["3. Roteamento + Lead Score<br/>(regras explicáveis)"]
    M3 --> M4["4. Cockpit do SDR<br/>(SLA 30 min + transbordo)"]
    M4 --> M5["5. Conversão & ROI<br/>(histórico + roll-ups)"]
```

### O que está implementado no repositório

#### 1. Governança de campanha
* `Campanha_Regional__c` com canal (`Digital`, `Evento`, `Parceiro`), orçamento, custo real, receita, ROI real e `Dias_Restantes__c`.
* **Validation rules:** término depois do início, orçamento positivo, campanha ativa exige data de término, custo não pode passar de 110% do orçamento.
* **Trigger (`CampanhaTriggerHandler`):** para ficar `Ativa` a campanha precisa ter estado `Aprovada` antes e ao menos uma `Meta_Regional__c`.
* **Alçada de aprovação:** o campo `Alcada_Aprovacao__c` indica 1 nível (até R$ 15.000, Coordenador) ou 2 níveis (acima disso, Coordenador + Diretor). O *Approval Process* em si é configurado na org (ver `docs/GUIA_SALESFORCE.md`).

#### 2. Captura, ViaCEP e roteamento territorial
* **LWC `geoLeadCapture`:** o vendedor digita o CEP, o Apex (`ViaCEPService`) consulta o ViaCEP e preenche rua, bairro, cidade e UF.
* **Fallback CEP único (`-000`):** quando o município tem CEP único, cidade e UF vêm preenchidas e o logradouro vira campo manual obrigatório.
* **Duplicidade:** `GeoLeadCaptureController` bloqueia lead com mesmo e-mail ou CNPJ.
* **Reprocessamento assíncrono:** se um `Endereco_Integrado__c` é criado só com CEP (importação, por exemplo), `ViaCEPQueueable` consulta o ViaCEP depois, registra status e log, e dispara o roteamento.
* **Roteamento (`TerritorialRoutingService`):** casa UF + cidade com a `Regiao_Comercial__c`; se houver mais de uma na UF, prefere a cidade-polo e depois a maior taxa histórica.

#### 3. Lead Score explicável (regras, não LLM)
Nota 0-100 = **Canal 30% + Perfil do cargo 40% + Praça 30%** (`LeadScoringService`).

| Pilar | Como pontua |
| :--- | :--- |
| Canal (30%) | Evento 90, Parceiro 75, Digital 55 |
| Perfil (40%) | C-Level 100, Proprietário/Sócio 95, Gerente 75, Coordenador 55, Analista 30 |
| Praça (30%) | Taxa histórica da região (40% ou mais = 100) |

Faixas: **P1** (75 ou mais, atender em até 15 min), **P2** (40 a 74, até 30 min), **P3** (abaixo de 40, nutrição). O texto de explicabilidade lista cada fator com os pontos que ele deu, por exemplo `+30 pts: Cargo C-Level (nota 100 x 40%)`. Os pesos estão no código e são auditáveis.

#### 4. Cockpit do SDR e SLA
* **LWC `geoLeadCockpit`:** fila ordenada por score, semáforo de SLA (verde < 15 min, amarelo 15-30, vermelho > 30), botões de primeiro contato, converter (com valor estimado) e descartar (com **motivo obrigatório**), além de visão executiva com ROI por canal. Todos os números vêm da org; sem dados, a tela mostra estado vazio.
* **Flow `SLA_Transbordo_30min`:** 30 minutos após a criação, se não houve primeiro contato, marca o lead como "Transbordado por SLA" e cria uma tarefa de alta prioridade para o gestor da região.
* **Pitch:** texto gerado por *template* a partir de campanha, região e dor logística cadastrada. Não usa LLM nesta versão.

#### 5. Conversão e ROI
* **Flow `Conversao_Gera_Historico`:** ao converter, cria `Historico_Conversao__c` (receita, ciclo de vendas, speed-to-lead, vendedor).
* **Trigger `HistoricoConversaoTrigger`:** consolida receita na campanha e atingimento na `Meta_Regional__c`.
* **ROI real:** `(Receita - Custo real) / Custo real`, calculado em campo fórmula.

---

## 3. Conformidade com os Requisitos do Edital

Legenda: ✅ está no repositório e sobe com o deploy · 🛠 é configurado na org (passo a passo em [`docs/GUIA_SALESFORCE.md`](docs/GUIA_SALESFORCE.md)).

| Requisito | Como atendemos | Status |
| :--- | :--- | :---: |
| Segurança: perfis | Usamos **Permission Sets** por função (`GeoLead_AI_Manager`, `GeoLead_SDR`, `GeoLead_Auditor`) sobre um perfil padrão | ✅ |
| Segurança: papéis | Hierarquia SDR → Coordenador Regional → Diretor Comercial (`roles/`) | ✅ |
| Segurança: compartilhamento | Sharing rule por região | 🛠 |
| Dados: mínimo 5 objetos | **7 objetos customizados** | ✅ |
| Dados: relacionamentos | Master-Detail (Campanha → Interesse e Meta) e Lookups (Região, Endereço, Histórico, Score) | ✅ |
| Dados: fórmulas e roll-ups | `ROI_Real__c`, `Dias_Restantes__c`, `Alcada_Aprovacao__c`, `Score_Final__c`, `Total_Leads_Captados__c`, `Tempo_SLA_Minutos__c` etc. | ✅ |
| Dados: validation rules | 8 regras | ✅ |
| Dados: record types | Digital / Evento / Parceiro | 🛠 |
| Automação: flows | 2 Record-Triggered Flows (SLA/transbordo e histórico de conversão) | ✅ |
| Processo de aprovação | 2 níveis por alçada de valor, com bloqueio de registro | 🛠 |
| Apex: padrão de trigger | Trigger + Handler + Services | ✅ |
| Apex: integração | Callout REST ViaCEP, Queueable, Remote Site Setting | ✅ |
| Apex: testes | 8 classes de teste (com `HttpCalloutMock` para o ViaCEP). A cobertura real deve ser conferida na org com `sf apex run test -c` | ✅ |
| Interface: Lightning App | App `GeoLead AI` com abas dos objetos e do Cockpit | ✅ |
| Interface: LWCs | 2 LWCs: `geoLeadCockpit` e `geoLeadCapture` | ✅ |
| Analytics: dashboards | Relatórios e dashboards sobre os roll-ups | 🛠 |

---

## 4. Organização da Equipe (Squads e Funções)

Para garantir máxima produtividade sem conflitos de deploy, a equipe está organizada em **4 squads ágeis**:

```mermaid
graph TD
    subgraph S1 ["Squad 1: Dados & Métricas"]
        R1["Arquiteto de Dados<br/>(7 Objetos, Relacionamentos e Record Types)"]
        R2["Engenheiro de Métricas<br/>(Fórmulas, Roll-Ups e Validation Rules)"]
    end

    subgraph S2 ["Squad 2: Segurança & UX Declarativa"]
        R3["Especialista em Segurança<br/>(3 Permission Sets, Role Hierarchy e Sharing Rules)"]
        R4["Especialista em UX Declarativa<br/>(Dynamic Forms, Layouts e Dynamic Actions)"]
    end

    subgraph S3 ["Squad 3: Automações No-Code & Processos"]
        R5["Especialista em Flows<br/>(3 Record-Triggered Flows de Roteamento e SLA)"]
        R6["Especialista em Processos de Negócio<br/>(Aprovação em 2 Níveis )"]
    end

    subgraph S4 ["Squad 4: Liderança & Engenharia Full-Stack"]
        R7["Tech Lead & Engenheiro de Core Apex / QA<br/>(Liderança Geral, Triggers, ViaCEP REST e Testes >= 85%)"]
        R8["Co-Lead Técnico & Arquiteto de Soluções<br/>(Code Review, Governança, Suporte às Squads e DevOps)"]
        R9["Desenvolvedor Front-End & Interfaces LWC<br/>(2 LWCs, Dashboards Executivo/Operacional e Lightning App)"]
    end

    S1 --> S2
    S1 --> S3
    S2 & S3 --> S4
```

| Squad | Cargo / Função | Escopo Técnico de Entrega |
| :--- | :--- | :--- |
| **Squad 1: Dados & Métricas** | **Arquiteto de Dados** | 7 Objetos Customizados, Relacionamentos (Master-Detail/Lookup) e Record Types de Campanha. |
| | **Engenheiro de Métricas** | Campos Fórmulas (Score, ROI Real, Dias Restantes), Roll-Up Summaries e Regras de Validação. |
| **Squad 2: Segurança & UX Declarativa** | **Especialista em Segurança** | 3 Permission Sets (Manager, SDR, Auditor), Role Hierarchy (Hierarquia de Papéis) e Sharing Rules Territoriais. |
| | **Especialista em UX Declarativa** | Lightning Record Pages, Dynamic Forms e Dynamic Actions contextuais. |
| **Squad 3: Automações No-Code & Processos** | **Especialista em Flows** | 3 Record-Triggered Flows (Roteamento Territorial, SLA/Transbordo e Histórico na Conversão). |
| | **Especialista em Processos de Negócio** | Processo de Aprovação em 2 Níveis de Orçamento; a checagem de duplicidade fica no Apex da captura. |
| **Squad 4: Liderança & Engenharia Full-Stack** | **Tech Lead & Core Apex / QA** | Arquitetura Geral, Callout ViaCEP REST, Trigger Framework Corporativo e Testes Unitários ($\ge 85\%$). |
| | **Co-Lead Técnico & Arquiteto de Soluções** | Code Review de PRs, Alinhamento Técnico entre Squads, Homologação e DevOps SFDX. |
| | **Desenvolvedor Front-End & Interfaces LWC** | Construção dos 2 LWCs (Cockpit do SDR e Captura com ViaCEP), Dashboards e Lightning App. |

---

## 5. Gestão Ágil no Jira & Convenção de Commits

O projeto é gerenciado ativamente no **Jira Software Cloud**:  
**Painel do Jira:** [geolead-ai.atlassian.net](https://geolead-ai.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog)

### Estrutura de Sprints
* **Sprint 1 — Fundação:** Modelagem dos 7 Objetos, Fórmulas de ROI, Permission Sets e Role Hierarchy. *(Squad 1 e Segurança)*
* **Sprint 2 — Engenharia:** 2 Record-Triggered Flows, Processo de Aprovação em 2 Níveis, Dynamic Forms, Apex Callout ViaCEP e Triggers. *(Squad 2, Squad 3 e Squad 4)*
* **Sprint 3 — LWC & Analytics:** 2 Componentes LWC, Testes Unitários ($\ge 85\%$), Dashboards Executivo/Operacional e App GeoLead AI. *(Squad 4)*

### Convenção de Smart Commits (Rastreabilidade Git ➔ Jira)
Todos os commits devem referenciar a chave do card correspondente no Jira:

```bash
# Exemplo de feat para o ViaCEP (Card SCRUM-25):
git commit -m "SCRUM-25: feat(viacep) implementacao da classe Apex Callout REST com fallback"

# Exemplo de criação de objetos (Card SCRUM-9):
git commit -m "SCRUM-9: chore(schema) criacao dos 7 objetos customizados e master-detail"

# Exemplo de testes unitários (Card SCRUM-27):
git commit -m "SCRUM-27: test(apex) criacao de HttpCalloutMockFactory com cobertura 92%"
```

---

## 6. Arquitetura do Repositório (`force-app`)

```text
geolead-ai/
├── sfdx-project.json
├── scripts/apex/seed-data.apex            # Dados de demonstração
├── docs/GUIA_SALESFORCE.md                # Deploy e configuração na org
└── force-app/main/default/
    ├── applications/GeoLead_AI.app-meta.xml
    ├── classes/
    │   ├── ViaCEPService / ViaCEPQueueable         # Integração ViaCEP
    │   ├── TerritorialRoutingService               # Roteamento por UF/cidade
    │   ├── LeadScoringService                      # Score explicável
    │   ├── *TriggerHandler (Campanha, InteresseCaptado, EnderecoIntegrado, HistoricoConversao)
    │   ├── GeoLeadCockpitController / GeoLeadCaptureController   # Backend dos LWCs
    │   └── *Test, ViaCEPCalloutMock, GeoLeadTestDataFactory      # Testes
    ├── triggers/                  # 4 triggers (só delegam ao handler)
    ├── flows/                     # SLA_Transbordo_30min, Conversao_Gera_Historico
    ├── lwc/                       # geoLeadCockpit, geoLeadCapture
    ├── objects/                   # 7 objetos, campos, validation rules
    ├── permissionsets/            # Manager, SDR, Auditor
    ├── roles/                     # Diretor > Coordenador > SDR
    ├── remoteSiteSettings/        # ViaCEP
    └── tabs/
```

---

## 7. Como Fazer Deploy e Testar na Org

Resumo (detalhes e solução de erros em [`docs/GUIA_SALESFORCE.md`](docs/GUIA_SALESFORCE.md)):

```bash
sf org login web -a geolead
sf project deploy start -o geolead -d force-app/main/default/objects
sf project deploy start -o geolead -d force-app/main/default/classes -d force-app/main/default/triggers -d force-app/main/default/remoteSiteSettings
sf project deploy start -o geolead -d force-app/main/default/lwc -d force-app/main/default/applications -d force-app/main/default/tabs
sf project deploy start -o geolead -d force-app/main/default/permissionsets -d force-app/main/default/roles
sf project deploy start -o geolead -d force-app/main/default/flows
sf org assign permset -n GeoLead_AI_Manager -o geolead
sf apex run -f scripts/apex/seed-data.apex -o geolead
sf apex run test -c -r human -w 10 -o geolead
```

---

## 8. Limitações Conhecidas e Próximos Passos

* O código foi checado por análise estática (sintaxe Apex, compilação dos LWCs, XML válido). **Deploy e testes precisam ser rodados na org**; a cobertura real só se mede lá.
* O score é por regras com pesos fixos. Os valores de nota por canal/cargo são premissas de negócio, a calibrar com histórico real.
* O pitch é por template. Próximo passo: trocar por Prompt Builder / Einstein, mantendo o template como fallback.
* Sharing Rules e dashboards são configurados na org, não versionados aqui. Approval Process, Record Types e List Views estão versionados em `force-app` (ver `docs/GUIA_SALESFORCE.md`, seções 3.6, 3.7, 7.2 e 7.3).
* Roteamento por UF/cidade não trata conflito de fronteira entre filiais além da regra "cidade-polo, depois maior taxa".
* O ViaCEP é um serviço público sem SLA; em falha o lead entra com status "Erro na Consulta" e pode ser reprocessado.

---

*Desenvolvido pela equipe do GeoLead AI para a Residência em Software & IA — Porto Digital & Capgemini (2026).*
