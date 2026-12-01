# GeoLead AI — Roteiro e falas da apresentação

Tempo total: ~12 min + perguntas. Segue o Roteiro de Apresentação (Negócio → Caso de Uso → Técnica → Encerramento).
As falas são um guia: fala com as suas palavras, não decorada.

## Antes de começar (5 min antes)
- Chrome já logado no org, com 3 abas abertas: **Cockpit GeoLead AI**, **Painéis > GeoLead - Executivo ROI** e o deck.
- Cria 1 ou 2 leads novos na aba 3 (os do seed já estão com SLA estourado e aparecem como "Transbordo").
- Dá Ctrl+F5 no Salesforce e confere que o Cockpit carrega.
- Anota ou deixa aberto: CEP `50030-230` (Recife) e `55125-000` (CEP único, Toritama).

---

## 1. NEGÓCIO (~2 min)

**Slide: capa (GeoLead AI + slogan)**
> "Boa tarde. A gente é o grupo [nome] e vai apresentar o GeoLead AI: uma plataforma no Salesforce que conecta validação geográfica, controle de orçamento e velocidade de atendimento pra converter mais leads regionais."

**Slide: negócio**
> "O cenário é uma empresa de vendas com times por região. Eles captam leads em eventos, parceiros e campanhas digitais, e cada região tem orçamento próprio."
> "O objetivo da solução é fazer o lead certo chegar rápido no vendedor certo da região certa, com a nota dele explicada e o dinheiro da campanha sob controle."
> Público-alvo: SDRs, coordenadores regionais e a diretoria comercial.

**Slide: problemas**
> "Três dores que a gente atacou: 1) lead esfria porque ninguém atende a tempo; 2) endereço digitado errado manda o lead pra região errada, e ainda duplica; 3) orçamento de campanha sem alçada, ninguém sabe o ROI."

**Slide: solução**
> "A resposta é: validar o CEP no ViaCEP na hora da captura, bloquear duplicados, calcular um Lead Score que dá pra explicar, rotear pra fila da região e escalar sozinho se o SDR não atender em 30 minutos."

---

## 2. CASO DE USO — demo ao vivo (~5 min)

**Slide: demo (troca pro Salesforce)**
> "Vou mostrar o fluxo de ponta a ponta, do lead entrando até virar receita."

### 2.1 Cockpit (30 s)
Abre a aba **1. Cockpit SDR**.
> "Essa é a tela do SDR. A fila vem ordenada por Lead Score, e o semáforo mostra o SLA: verde até 15 min, laranja até 30, vermelho acima disso, que é quando transborda pra outro."

Clica num lead (ex.: Mariana Costa, 93).
> "Aqui está a explicabilidade: o score é Canal 30%, Perfil 40% e Praça 30%. Em vez de uma nota caixa-preta, o SDR vê quantos pontos veio de cada fator."

### 2.2 Captura com ViaCEP (1 min 30 s)
Abre **3. Captura & ViaCEP**.
> "Agora um lead de evento presencial. Escolho a campanha, digito o CEP e consulto."

Digita `50030-230`, consulta.
> "O ViaCEP devolve o endereço, e isso já alimenta o roteamento."

Preenche nome, cargo (Gerente), e-mail, empresa. Salva.
> "O lead foi criado, caiu na região Grande Recife, fila Nordeste - Recife, e já tem score e explicação."

Volta pro Cockpit e mostra o lead novo na fila.

### 2.3 CEP único (45 s)
Na aba 3, digita `55125-000`, consulta.
> "Esse é um caso real que dá problema: CEP de cidade pequena termina em -000 e não tem rua. O sistema avisa, preenche cidade e UF, e **obriga** digitar o logradouro, em vez de salvar endereço incompleto."

Tenta salvar sem logradouro e mostra o campo vermelho.

### 2.4 Duplicidade (30 s)
Salva de novo o mesmo e-mail.
> "E se o mesmo lead for cadastrado duas vezes, ele bloqueia e avisa quem já está cadastrado. Nenhum registro novo é criado."

### 2.5 Conversão e descarte (1 min)
No Cockpit, seleciona um lead.
> "Pra descartar, o motivo é obrigatório."

Clica em Descartar sem motivo e mostra que não deixa.
> "E pra converter, informo o valor do negócio."

Converte um lead com valor.
> "Isso gera automaticamente um Histórico de Conversão e atualiza a receita da campanha. É o flow que faz isso."

### 2.6 Painel de ROI (45 s)
Abre o painel **GeoLead - Executivo ROI**.
> "E aqui a visão da diretoria: receita por campanha e o custo executado de cada uma. A Feira Logística Recife gerou 45 mil de receita com 9 mil de custo, que dá um ROI bem claro."

### Sobre IA (fala isso na demo ou na técnica)
> "O diferencial de IA hoje é o score explicável, que transforma regra de negócio em uma recomendação que o vendedor entende, e o Copilot do cockpit, que sugere o pitch. Hoje é baseado em regras e templates; o próximo passo é plugar Einstein ou Agentforce em cima desses dados."

---

## 3. TÉCNICA (~4 min)

**Slide: IA**
> "O score é calculado em Apex por uma classe de serviço, com pesos fixos por canal, cargo e praça. A explicação é gerada junto com a nota, e é isso que aparece na tela."

**Slide: objetos**
> "Modelamos 7 objetos: Região Comercial, Campanha Regional, Meta Regional, Interesse Captado (o lead), Endereço Integrado, Lead Score e Histórico de Conversão. Usamos Master-Detail onde o filho não existe sem o pai, e Lookup onde precisa de flexibilidade. Tem campos de fórmula e roll-up pra consolidar receita e custo."

**Slide: segurança**
> "A segurança é por Permission Sets: Manager, SDR e Auditor, cada um com permissões de campo diferentes. Também tem hierarquia de papéis: Diretor, Coordenador Regional e SDR."

**Slide: automação**
> "Dois flows. O primeiro é o de SLA: um flow disparado por registro com caminho agendado de 30 minutos, que cria a tarefa de transbordo. O segundo gera o histórico de conversão quando um lead converte. Também tem validation rules, tipo o motivo obrigatório no descarte."

**Slide: apex**
> "Em Apex, seguimos o padrão Trigger, Handler e Services. A integração com o ViaCEP é um Queueable com callout, com Remote Site Setting. Tem fallback pra CEP único. O front são 2 LWCs: o Cockpit e a captura, que conversam com Apex via `@AuraEnabled`. Temos 58 testes, com 99% de cobertura no org."

**Slide: desafios**
> "Três desafios: 1) teste com callout dava 'uncommitted work pending', resolvemos isolando o callout com `Test.startTest` e `stopTest`; 2) o deploy das roles falhou porque o acesso a Oportunidade ficava abaixo do padrão da org, ajustamos pra Edit; 3) o formulário perdia o nome ao salvar, então passamos a mandar os dados como JSON pro Apex."

---

## 4. ENCERRAMENTO (~1 min)

**Slide: fecho**
> **Benefícios:** atendimento mais rápido, lead com nota explicável, endereço validado, sem duplicidade, e ROI por campanha visível.
> **Limitações:** o score é baseado em regras, o pitch do Copilot é por template, e o processo de aprovação em 2 níveis e os record types estão desenhados no guia, mas não foram configurados.
> **Próximos passos:** Einstein/Agentforce em cima do score, processo de aprovação por alçada (acima de R$ 15 mil), sharing por região, e mais regiões, como o Agreste.
> "Obrigado, ficamos abertos a perguntas."

---

## Perguntas difíceis (ensaia essas)

**"Onde está a IA de verdade?"**
> "Hoje é um score explicável baseado em regras e um pitch por template. A gente foi honesto sobre isso. O que construímos é a base de dados e a arquitetura pra plugar Einstein/Agentforce, que é o próximo passo."

**"Por que o lead de Toritama caiu em Grande Recife?"**
> "Porque só cadastramos 3 regiões no seed (Recife, SP e Salvador). É só criar uma região Agreste e a regra de roteamento passa a usar ela."

**"Por que não usaram o Lead padrão do Salesforce?"**
> "Pra ter controle total do modelo (Praça, Canal, Score separados) e porque o desafio pedia objetos customizados com relacionamentos."

**"Como testam a integração com o ViaCEP?"**
> "Com HttpCalloutMock nos testes, e validamos ao vivo com o CEP 50030-230."

**"O que impede ativar uma campanha sem orçamento aprovado?"**
> "Uma trigger exige o status Aprovada e pelo menos uma Meta Regional antes de Ativa. O processo de aprovação com alçada está desenhado, mas ainda não configurado."

**"O que acontece se o SDR não atender em 30 min?"**
> "O flow com caminho agendado cria uma tarefa de transbordo pro gestor da região. O disparo real leva 30 minutos, por isso na demo eu explico a regra e mostro os leads já marcados como Transbordo."
