# Guia: colocar o GeoLead AI na sua conta Salesforce

Tempo estimado: 40-60 min na primeira vez. Faça os passos **na ordem**.

> Importante: o código foi validado por análise estática (sintaxe Apex, compilação dos LWCs, XML válido), mas **nunca foi deployado numa org real**. Por isso o deploy é em etapas: se algo falhar, você sabe exatamente onde. A seção 9 lista os erros mais prováveis e como resolver.

## 0. Qual org usar

Use uma **Developer Edition** (grátis): https://developer.salesforce.com/signup. É a mais segura para o deploy (sem restrições de org compartilhada). Trailhead Playground também funciona, mas Developer Edition é mais estável.
Anote seu usuário e a URL de login (`https://login.salesforce.com` para Developer Edition e Production).

## 1. Instalar as ferramentas (uma vez)

1. **Salesforce CLI**: https://developer.salesforce.com/tools/salesforcecli (instalador para Windows). Confirme no terminal: `sf --version`.
2. **VS Code** + extensão **Salesforce Extension Pack** (opcional, mas ajuda a ver os arquivos).
3. **Git**: `git --version`.
4. Clone o repositório:
```bash
git clone https://github.com/vdornelass/geolead-ai.git
cd geolead-ai
```
Se as mudanças desta entrega ainda não estiverem no GitHub, use a pasta que eu enviei (zip) no lugar do clone.

## 2. Conectar na org

```bash
sf org login web -a geolead
```
Abre o navegador; faça login e clique em **Permitir**. Confira: `sf org display -o geolead`.

## 3. Deploy em etapas

Rode um comando por vez e só avance quando der **Succeeded**.

```bash
# 3.1 Modelo de dados: objetos, campos, regras de validação
sf project deploy start -o geolead -d force-app/main/default/objects

# 3.2 Apex + Remote Site (ViaCEP)
sf project deploy start -o geolead -d force-app/main/default/classes -d force-app/main/default/triggers -d force-app/main/default/remoteSiteSettings

# 3.3 Interface: LWCs, App, abas
sf project deploy start -o geolead -d force-app/main/default/lwc -d force-app/main/default/tabs -d force-app/main/default/applications

# 3.4 Segurança
sf project deploy start -o geolead -d force-app/main/default/permissionsets -d force-app/main/default/roles

# 3.5 Flows
sf project deploy start -o geolead -d force-app/main/default/flows

# 3.6 Atualizações de campo do workflow (usadas pelo Processo de Aprovação)
sf project deploy start -o geolead -d force-app/main/default/workflows

# 3.7 Processo de Aprovação (por último, isolado)
sf project deploy start -o geolead -d force-app/main/default/approvalProcesses
```

> Os **Record Types** (Digital, Evento, Parceiro) e as **List Views** vão no passo 3.1, dentro de `objects`. A visibilidade dos Record Types vai no passo 3.4 (Permission Sets), que precisa rodar depois do 3.1.
> O Processo de Aprovação (3.7) usa o usuário da demo como aprovador nos dois níveis (`<name>` no XML). Se for outra org, troque o username pelo seu antes do deploy.

> O passo 3.2 roda os testes Apex junto em algumas orgs. Se reclamar de cobertura, vá para a seção 5 e depois repita.

## 4. Dar acesso ao seu usuário

```bash
sf org assign permset -n GeoLead_AI_Manager -o geolead
```
Depois, na org: **Setup > Users > seu usuário > Role** e escolha **GeoLead Diretor Comercial** (para a demo, um usuário só já enxerga tudo).

## 5. Rodar os testes

```bash
sf apex run test -c -r human -w 10 -o geolead
```
Meta: todos passando e cobertura de cada classe acima de 75% (o edital pede 85%). Para ver a cobertura por classe, olhe a tabela no final do resultado.
Se um teste falhar, copie a mensagem de erro inteira (me mande que eu ajusto).

## 6. Carregar dados de demonstração

```bash
sf apex run -f scripts/apex/seed-data.apex -o geolead
```
Cria 3 regiões (Recife, São Paulo, Salvador), 3 campanhas ativas com metas, 4 leads já roteados e pontuados, e 2 conversões. Rode **uma vez só**; se rodar de novo, vai duplicar.
Se der erro de validação, a mensagem diz qual regra bloqueou.

## 7. Configurações feitas pela tela (não ficam no código)

### 7.1 Remote Site Setting do ViaCEP (conferir)
**Setup > Remote Site Settings**: deve existir `ViaCEP` com `https://viacep.com.br` ativo. Foi deployado no passo 3.2.

### 7.2 Processo de aprovação (2 níveis): já no repositório
Vem pronto em `approvalProcesses/Campanha_Regional__c.Aprovacao_Orcamento_Campanha.approvalProcess-meta.xml` (deploy no passo 3.7). Resumo:
- Entrada: `Status da Campanha` = `Planejada`.
- Nível 1: aprovador definido por usuário (o Salesforce não aceita Role como aprovador direto; na demo é o usuário admin, e em produção troque por usuário, fila ou grupo de Coordenadores).
- Nível 2: aprovador definido por usuário (Diretor na demo), só se `Orçamento Planejado` > 15000. Abaixo disso o registro é aprovado direto após o nível 1 (na última etapa, não atender ao critério aprova o registro).
- Ações (atualizações de campo em `workflows/`): submeter ➔ `Em Aprovação`; aprovação final ➔ `Aprovada`; rejeição final e recall ➔ `Planejada`.
- Edição do registro: administrador ou aprovador atual. Histórico de aprovação visível.

**Para testar:** como dono da campanha (status `Planejada`), use o botão **Submit for Approval**. Se o botão não aparecer, adicione-o em Setup > Object Manager > Campanha Regional > Page Layouts > Mobile & Lightning Actions e salve o layout.
Depois de aprovada, o usuário muda o status para `Ativa` (a trigger exige Aprovada antes e pelo menos uma Meta Regional).

> Plano B (se o deploy falhar): crie pela tela, Setup > Approval Processes > Campanha Regional > Jump Start Wizard, com as mesmas regras acima.

### 7.3 Record Types (Digital, Evento, Parceiro): já no repositório
Ficam em `objects/Campanha_Regional__c/recordTypes/` (deploy no passo 3.1). Cada um restringe o campo `Canal de Aquisição` ao próprio valor (Digital, Evento ou Parceiro) e mantém os 6 valores de `Status da Campanha`. A visibilidade é liberada nos 3 Permission Sets (passo 3.4). Ao criar uma campanha, o usuário escolhe o tipo, e o canal já vem preenchido.
Para o seu usuário admin, se o tipo não aparecer, confira em Setup > Object Manager > Campanha Regional > Record Types se está ativo e se seu Permission Set está atribuído.

### 7.4 Gestor regional nas regiões
Se o seed rodou, já tem seu usuário como gestor. Em regiões novas, preencha `Gestor Regional` para o Flow de SLA criar a tarefa de transbordo.

### 7.5 Sharing rule por região (opcional)
**Setup > Sharing Settings > Interesse Captado Sharing Rules**: regra por critério (`Região Comercial` ...) compartilhando com o papel do Coordenador. Precisa estar com o modelo Private nesse objeto (o padrão atual é ReadWrite; para a demo, pode explicar a regra sem ativar).

### 7.6 Relatórios e dashboards
Crie em **Reports > New Report**:
- **Campanhas x ROI**: tipo `Campanhas Regionais`, colunas Nome, Canal, Orçamento, Custo Real, Receita Gerada, ROI Real. Agrupe por Canal.
- **Leads por SLA**: tipo `Interesses Captados`, colunas Nome, Status, Tempo de SLA (min), Região. Filtre Status != Convertido.
- **Metas**: tipo `Metas Regionais`, colunas Meta de Receita, Receita Atingida, % Atingimento.
Depois **Dashboards > New**: Executivo (ROI por canal, metas) e Operacional (leads por status, SLA).

### 7.7 Abrir o app
App Launcher (nove pontinhos) > **GeoLead AI** > aba **Cockpit GeoLead AI**.

## 8. Roteiro de demo (5 min)

1. **Cockpit**: mostrar a fila ordenada por score, o semáforo de SLA e a explicação da nota de um lead.
2. **Captura**: aba de captura, digitar `50030-230`, consultar CEP, preencher nome/e-mail/cargo, salvar. Mostrar região, fila, score e a explicação. Repetir com um CEP de município de CEP único (ex.: `xxxxx-000` de cidade pequena) para mostrar o fallback.
3. **Duplicidade**: salvar o mesmo e-mail de novo e mostrar o bloqueio.
4. **Conversão**: no Cockpit, converter um lead informando valor; abrir Histórico de Conversão e a Campanha (receita e ROI atualizados).
5. **Descarte**: tentar descartar sem motivo e mostrar que não deixa.
6. **Governança**: tentar ativar campanha sem aprovação (erro) e mostrar o processo de aprovação.
7. **SLA/transbordo**: criar um lead e mostrar o flow agendado (Setup > Scheduled Jobs/Paused Flow Interviews) ou explicar a regra; o disparo real leva 30 min.

## 9. Se der erro

| Sintoma | Causa provável | O que fazer |
| :--- | :--- | :--- |
| `Invalid field/Entity` ao deployar classes | Etapa 3.1 não concluiu | Rode 3.1 de novo e veja o erro do objeto/campo |
| Erro numa validation rule/fórmula | Sintaxe de fórmula | Copie a mensagem e me envie; ou remova o arquivo da regra e deploy de novo |
| Falha no flow (3.5) | XML de flow é o item mais sensível a versão | **Pule os flows** e crie manualmente (7.8 abaixo); o resto funciona |
| Callout não funciona (`Unauthorized endpoint`) | Remote Site ausente | Conferir 7.1 |
| LWC não aparece na aba | Permission set não atribuído | Passo 4 |
| Papéis falham com "Opportunity access level below organization default" | Níveis de acesso do papel abaixo do padrão da org | Os papéis do repositório já usam Edit |
| `INSUFFICIENT_ACCESS` ao rodar seed | Usuário sem role/permset | Passo 4 |

### 7.8 Criar os flows manualmente (só se o deploy do flow falhar)
**Setup > Flows > New Flow > Record-Triggered Flow**.
- **SLA 30 min**: objeto `Interesse Captado`, disparo ao **criar**, condição `Status = Novo - Aguardando SDR`, *Run asynchronously/Scheduled Path* com 30 min após a criação. Decisão: `Data/Hora do 1º Contato` vazio → Update Records (Status = `Transbordado por SLA`) → Get Records da Região → se `Gestor Regional` não vazio, Create Records de `Task` (assunto "SLA estourado", prioridade Alta, dono = gestor, relacionado ao lead).
- **Conversão**: objeto `Interesse Captado`, disparo ao **atualizar** quando `Status` muda para `Convertido`. Create Records de `Histórico de Conversão` com campanha, região, interesse, receita = `Valor Estimado do Negócio`, data = hoje, speed-to-lead = `Tempo de SLA (min)`, vendedor = último modificador.
