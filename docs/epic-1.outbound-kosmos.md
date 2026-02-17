# EPIC-1: Sistema de Outbound Automatizado Kosmos

**Status:** Planning
**Owner:** Vinicius Leveron
**Created:** 2026-02-17

## Objective

Construir um sistema automatizado de prospecção outbound que processa 5-10 leads/dia, integrando Apify (scraping), Claude (análise/geração), e SendPulse (CRM/WhatsApp/Email), gerando 4-6 novos clientes/mês com mínimo esforço manual.

## Business Value

- Automatizar 80%+ do trabalho de prospecção outbound
- Escalar aquisição de clientes sem contratar SDR
- Personalizar abordagem em escala usando IA
- Manter pipeline visível e previsível via CRM
- Reduzir custo de aquisição de cliente (CAC)

## Stakeholders

- Vinicius Leveron (Fundador, operador principal)

## Scope

### In Scope

- Scraping automatizado de perfis Instagram, links, YouTube via Apify
- Análise de leads e geração de conteúdo personalizado via Claude
- CRM completo no SendPulse com pipeline customizado
- Comentário automatizado no Instagram (com cautela: 3-5/dia)
- Sequência de nutrição via WhatsApp e Email (D3-D14)
- Reativação automática de leads frios (D21+)
- Notificações de leads quentes em tempo real
- Sourcing de leads via lista manual + scraping de hashtags
- Cron jobs para orquestração de todos os fluxos
- Persistência em Supabase (Postgres)

### Out of Scope

- Interface administrativa completa (v1 = API + CRM)
- Chatbot de vendas automatizado
- Integração com outros canais além de IG/WA/Email
- Multi-tenant (sistema é single-user)
- Pagamentos e billing

## Stories

| ID | Title | Priority | Status |
|----|-------|----------|--------|
| [Story 1.1](./stories/1.1.project-setup.md) | Setup do Projeto e Infraestrutura | Alta | Draft |
| [Story 1.2](./stories/1.2.apify-client.md) | Cliente Apify para Scraping | Alta | Draft |
| [Story 1.3](./stories/1.3.claude-client.md) | Cliente Claude para Análise e Geração | Alta | Draft |
| [Story 1.4](./stories/1.4.sendpulse-client.md) | Cliente SendPulse CRM | Alta | Draft |
| [Story 1.5](./stories/1.5.lead-processor.md) | Pipeline de Processamento de Leads | Alta | Draft |
| [Story 1.6](./stories/1.6.d0-comentario.md) | Fluxo D0: Comentário Inicial | Alta | Draft |
| [Story 1.7](./stories/1.7.d1-qualificacao.md) | Fluxo D1: DM e Qualificação | Alta | Draft |
| [Story 1.8](./stories/1.8.sequencia-whatsapp.md) | Sequência Automática WhatsApp | Alta | Draft |
| [Story 1.9](./stories/1.9.sequencia-email.md) | Sequência Automática Email | Média | Draft |
| [Story 1.10](./stories/1.10.reativacao.md) | Fluxo de Reativação D21+ | Média | Draft |
| [Story 1.11](./stories/1.11.conversao-notificacoes.md) | Conversão e Notificações | Alta | Draft |
| [Story 1.12](./stories/1.12.cron-orquestracao.md) | Cron Jobs e Orquestração | Alta | Draft |
| [Story 1.13](./stories/1.13.sourcing-leads.md) | Sourcing de Leads | Média | Draft |
| [Story 1.14](./stories/1.14.testes-golive.md) | Testes End-to-End e Go Live | Alta | Draft |

## Sprint Planning

### Sprint 1 — Fundação
**Goal:** Projeto configurado + módulos base de integração funcionando isoladamente
**Stories:** 1.1, 1.2, 1.3, 1.4

### Sprint 2 — Pipeline Core
**Goal:** Fluxo completo de processamento de lead funcionando (scraping → análise → CRM)
**Stories:** 1.5, 1.6, 1.7

### Sprint 3 — Nutrição e Sequências
**Goal:** Sequências de nutrição WhatsApp e Email automatizadas
**Stories:** 1.8, 1.9, 1.13

### Sprint 4 — Automação Completa e Go Live
**Goal:** Reativação, conversão, cron jobs e go live gradual
**Stories:** 1.10, 1.11, 1.12, 1.14

## Success Criteria

- [ ] Sistema processa 5-10 leads/dia automaticamente (Métrica: leads_processados/dia ≥ 5)
- [ ] Integração completa Apify + Claude + SendPulse (Métrica: zero erros de integração em 7 dias)
- [ ] Pipeline CRM com visibilidade de cada estágio (Métrica: 100% dos leads rastreados)
- [ ] Notificações automáticas de leads quentes (Métrica: latência < 5 min)
- [ ] Taxa de conversão lead→cliente ≥ 2% (Métrica: clientes/leads_processados)

## Technical Requirements

- **Runtime:** Node.js + TypeScript
- **APIs:** Apify (scraping), Claude API (análise), SendPulse REST API (CRM/WA/Email)
- **Database:** Supabase (Postgres) para filas, agendamentos, logs
- **Hosting:** Railway ou VPS
- **Scheduler:** node-cron ou Bull para jobs
- **Automação Simples:** Make/N8N para notificações e lembretes (abordagem híbrida)

## Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| Ban de conta IG por comentários automatizados | Alto | Limitar a 3-5/dia, delays longos (30-60min), horário comercial |
| Templates WhatsApp rejeitados pela Meta | Médio | Preparar templates alternativos, iniciar aprovação cedo |
| Rate limits Apify/Claude | Médio | Implementar retry com backoff, respeitar quotas |
| Baixa taxa de resposta em DMs | Médio | Iterar copies com base em dados, A/B testing |
| Custo de APIs acima do esperado | Baixo | Monitorar gastos diários, definir limites |

## Dependencies

**Depends on:**
- Conta Apify configurada com scrapers instalados
- Conta Anthropic com API key e créditos
- Conta SendPulse com CRM + WhatsApp Business configurados
- Aprovação de templates WhatsApp pela Meta
- Conta Instagram dedicada para comentários

**Blocks:**
- Nenhum epic dependente (v1 standalone)

## Documentation

| Type | Location | Status |
|------|----------|--------|
| PRD | docs/prd/ | Pending |
| Architecture | docs/architecture/ | Pending |
| Stories | docs/stories/ | In Progress |

## Progress

- **Total Stories:** 14
- **Completed Stories:** 0
- **Progress:** 0%

## Change Log

| Date | Version | Description | Author |
|------|---------|-------------|--------|
| 2026-02-17 | 1.0 | Epic criado com 14 stories | AIOS |
