# WB Tracking Leads - Base de Conhecimento Completa

## Visao Geral do Sistema

O **WB Tracking Leads** e um CRM focado em rastreamento de leads, atendimento via WhatsApp, e gestao de pipeline de vendas. O sistema integra Meta Ads, UTM tracking, chat multicanal e automacoes de marketing.

---

## ARQUITETURA DE MODULOS

O sistema e dividido em 3 grandes areas:

### 1. GESTAO
### 2. ATENDIMENTO
### 3. ADMINISTRACAO

---

## MODULO 1: GESTAO

### 1.1 Dashboard

**Funcionalidade:** Painel principal de analytics com metricas em tempo real.

**KPIs exibidos (cards superiores):**
- Investimento (R$) - destaque verde
- Leads (quantidade)
- CPL - Custo por Lead (R$)
- Vendas (quantidade)
- Receita (R$)
- ROI (%)

**KPIs secundarios (cards inferiores):**
- Impressoes
- Cliques
- CTR (%)
- CAC - Custo de Aquisicao (R$)
- Conversao (%)
- Receita Liquida (R$)

**Graficos/Secoes:**
- Pipeline: Funil de Conversao
- Fontes: Origem dos Leads
- Performance: Investimento vs Receita
- Ranking: Top Campanhas por Leads

**Filtros disponiveis:**
- Periodo: Hoje | 7 dias | 30 dias | Personalizado
- Instancias: Filtro por instancia WhatsApp
- Botao Atualizar

---

### 1.2 Rastreamento / Tracking Intelligence

**Funcionalidade:** Monitor de atribuicao em tempo real.

**KPIs superiores:**
- Total Leads
- Meta Ads
- Instagram
- UTM Links
- Organico

**Filtros:**
- Tabs: Todos | Ads | UTM Links | Organico
- Busca por nome ou numero
- Filtros avancados: Fonte, Meio, Data inicio, Data fim

**Tabela de leads mostra:**
- Avatar, Nome, Telefone, Fonte, Campanha, Dispositivo, Tipo de anuncio, Horario, Data

---

### 1.3 Links UTM

**Funcionalidade:** Criacao e gerenciamento de links com parametros UTM vinculados as instancias WhatsApp.

**KPIs:** Total, Com Source, Com Campanha, Instancias

**Tabela:** Nome, Instancia, Source, Campaign, Medium, Acoes

---

### 1.4 Meta Ads Intelligence

**Funcionalidade:** Integracao com Meta Ads para gerenciar campanhas e ver metricas em tempo real.

**Setup em 3 passos:**
1. Configure o Token
2. Account e Pixel
3. Ativar Webhook

---

### 1.5 Analytics

**Funcionalidade:** Inteligencia de negocios com metricas, insights e performance.

**KPIs:** Leads, Conversao, Investimento, Receita, CPL, Tempo Resposta

**Secoes:** Funil de Vendas, Insights, Performance de Campanhas, Performance de Atendentes

---

## MODULO 2: ATENDIMENTO

### 2.1 Chat / Conversas

**Funcionalidade:** Sistema de atendimento multicanal centralizado.

**Layout 3 colunas:**
- Caixas de canais (WhatsApp, Instagram, email, Telegram)
- Lista de conversas com busca e filtros
- Area de conversa/chat individual

**Filtros:** Fila | Meus | Arquivados

**Funcionalidades:** Enviar texto, arquivos, mensagens rapidas, transferir, encerrar conversa

---

### 2.2 Pipeline CRM

**Funcionalidade:** Kanban board para gestao do funil de vendas com drag and drop.

**Colunas:**
1. Novos Leads
2. Lead Entrou em Contato
3. Lead Contactado
4. Agendou Visita
5. Segundo Contato com o Cliente

**Card exibe:** Prioridade, Nome, Telefone, Data, Responsavel, Fonte, Valor

---

### 2.3 Tags / Etapas do Funil

**Funcionalidade:** Tags que representam etapas do funil vinculadas ao Kanban e eventos Facebook.

**Tags:** Agendou Visita, Comprou, Contato Interno, Lead Contactado, Lead Entrou em Contato, Lead Nao Respondeu, Negociacao e Proposta, Organico

---

### 2.4 Contatos

**Funcionalidade:** Base de dados de todos os contatos.

**KPIs:** Total Contatos, WhatsApp, Email, Segmentados

**Funcionalidades:** Busca, Exportar, Importar, Novo Contato, Selecao em massa

---

### 2.5 Agendamentos

**Funcionalidade:** Mensagens programadas para envio automatico.

**KPIs:** Total, Pendentes, Enviados, Cancelados

---

### 2.6 Mensagens Rapidas

**Funcionalidade:** Atalhos de mensagens pre-definidas para agilizar atendimentos.

---

### 2.7 Automacoes por Palavra-Chave

**Funcionalidade:** Disparar eventos automaticamente com base em mensagens recebidas.

**KPIs:** Total, Ativas, Execucoes

---

## MODULO 3: ADMINISTRACAO

### 3.1 Campanhas

**Funcionalidade:** Disparos em massa e automacoes de marketing via WhatsApp.

**Tabs:** Campanhas, Listas de Contatos, Configuracoes

**KPIs:** Total, Pendentes, Enviando, Finalizadas

---

### 3.2 Conexoes / Device Gateways

**Funcionalidade:** Gerenciamento de instancias WhatsApp conectados ao sistema.

**Cada conexao:** Nome, Numero, Status Online/Offline, Connected/Disconnected, Ativo/Inativo

---

### 3.3 Departamentos

**Funcionalidade:** Organizacao de equipes por departamento para roteamento.

---

### 3.4 Usuarios / Time

**Funcionalidade:** Gestao de usuarios e permissoes do sistema.

**Perfis:** ADMIN (acesso total) | USUARIO (operador/atendente)

---

## MODELO DE DADOS

**Company** - id, name, email, logo, plan, created_at
**User** - id, name, email, password, profile, status, company_id, department_id
**Contact** - id, name, phone, email, avatar, source, medium, campaign, device, tags, pipeline_stage, responsible_user_id, company_id
**Connection** - id, name, phone_number, status, connection_status, is_default, company_id
**Department** - id, name, color, status, integrations, company_id
**Pipeline** - id, name, company_id, is_default
**PipelineStage** - id, name, color, order, pipeline_id
**Deal** - id, contact_id, pipeline_stage_id, value, priority, responsible_user_id, source
**Tag** - id, name, color, icon, kanban_linked, facebook_event, company_id
**Ticket** - id, contact_id, connection_id, department_id, assigned_user_id, status, channel, last_message
**Message** - id, ticket_id, sender, content, type, read, created_at
**QuickMessage** - id, shortcut, content, company_id
**Schedule** - id, contact_id, connection_id, message, scheduled_at, status, company_id
**Campaign** - id, name, message, contact_list_id, connection_id, status, total_sent, company_id
**ContactList** - id, name, contacts, company_id
**KeywordTrigger** - id, keyword, action_type, action_config, status, executions_count, company_id
**UTMLink** - id, name, url, source, campaign, medium, connection_id, company_id, clicks_count
**TrackingEvent** - id, contact_id, source, campaign, medium, device, ad_type, connection_id
**MetaAdsConfig** - id, access_token, account_id, pixel_id, webhook_url, status, company_id

---

## INTEGRACOES

1. WhatsApp - via Device Gateway
2. Meta Ads - via API (token + account ID + pixel ID + webhook)
3. Facebook Pixel - Eventos de conversao
4. UTM Tracking - Links parametrizados

---

## FLUXO PRINCIPAL

1. Lead entra via Meta Ads, UTM Link, ou Organico
2. Sistema rastreia a origem (Tracking Intelligence)
3. Lead criado no CRM (Pipeline: Novos Leads)
4. Conversa aberta no Chat
5. Atendente responde e move lead pelo pipeline
6. Tags aplicadas conforme etapa
7. Eventos Facebook Pixel disparados
8. Analytics consolida dados

---

## PERMISSOES

**Admin:** Acesso total, gerenciar usuarios, departamentos, conexoes, integracoes, pipelines, tags, analytics

**Usuario:** Atender conversas, mover leads no pipeline, ver contatos atribuidos, mensagens rapidas, agendamentos
