# PEND — Planejamento do 4º Semestre (2º sem/2026)

**UC:** Programação Front-End (PEND) — 150h
**Turma:** 1-2026-SESI_DEV_OC_2
**Docente:** Wagner de Campos Sabor Junior
**Período:** 28/07/2026 a 10/12/2026 — 20 encontros × 5 aulas = **100 aulas** (19 terças + reposição em 10/12)
**Projeto integrador:** Interface React para a **API de Notificações** construída pela turma no 3º semestre

---

# 📅 CRONOGRAMA

_Replanejado em 19/10/2026 (landing page e apresentação leve) e em 13/10/2026; conferido em 13/10/2026 contra `PEND-2026-10-09.xlsx` e o registro de aulas do sistema (55 aulas lançadas até 06/10). Esta seção é a referência diária — o restante do documento é contexto de apoio._

### Bloco 1 — Retomada e Design Responsivo (encontros 1–2 · 10 aulas)

| #   | Data  | Status | Conteúdo                                                                                                                                                  | Estratégia                              | Avaliação                                         |
| --- | ----- | ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- | ------------------------------------------------- |
| 1   | 28/07 | ✅     | Abertura do semestre · Contrato da API e validação das 8 APIs · Design Responsivo I: viewport, unidades relativas (%, rem, em, vw/vh, ch)                 | Exposição dialogada + Situação-problema | Diagnóstica: validação contra o contrato coletivo |
| 2   | 04/08 | ✅     | Design Responsivo II: media queries, breakpoints, mobile-first, Flexbox e Grid · Demonstração do produto-alvo · Atividade extra: mobile-first na prática | Situação-problema                       | Formativa: layout validado em 360, 768 e 1280 px  |

### Bloco 2 — UX e UI aplicados (encontros 3–4 · 10 aulas)

| #   | Data  | Status | Conteúdo                                                                                                                                                                                 | Estratégia                          | Avaliação                                      |
| --- | ----- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- | ---------------------------------------------- |
| 3   | 11/08 | ✅     | UX: aplicação, diagramas, fluxos, jornada do usuário e arquitetura da informação da central de notificações                                                                              | Estudo dirigido + Trabalho em grupo | Formativa: fluxograma de navegação e wireframe |
| 4   | 18/08 | ✅     | UI: affordance/signifier/mapeamento, heurísticas de Nielsen, hierarquia visual, geometria do design, tipografia e cor · Mini design system · Ícones (Font Awesome) e ilustrações (Undraw) | Workshop (Figma)                    | Formativa: protótipo navegável                 |

### Bloco 3 — Backend (JWT) + Frameworks / React (encontros 5–11 · 35 aulas)

| #   | Data  | Status | Conteúdo                                                                                                                    | Estratégia                              | Avaliação                                            |
| --- | ----- | ------ | --------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- | ---------------------------------------------------- |
| 5   | 25/08 | ✅     | **Extra — Autenticação JWT no back-end**: bcrypt, registro, login, middleware, rota protegida                               | Live coding conjunto                    | Formativa: teste triplo no Postman                   |
| 6   | 01/09 | ✅     | Frameworks: definição e tipos · Vite · JSX e primeiro componente · Tailwind CSS v4 · Repositório de front-end               | Exposição dialogada + Atividade prática | Formativa: projeto React rodando e versionado        |
| 7   | 08/09 | ✅     | Componentes, props e composição · Utilitários do Tailwind · `useState`, listas, formulários controlados, elevação de estado | Atividade prática + Situação-problema   | Formativa: componentes e formulário com dados locais |
| 8   | 15/09 | ✅     | _Continuação do encontro 7_ — conclusão dos componentes, listagem com filtros e formulário                                  | Situação-problema                       | Formativa: Pull Request mergeado                     |
| 9   | 22/09 | ✅     | `useEffect` · Consumo da API com `fetch`, estados de carregamento e erro · CORS                                             | Atividade prática                       | Formativa: listagem vinda da API                     |
| 10  | 29/09 | ✅     | Rotas (`react-router-dom`) · Context API + JWT · Rotas protegidas · CRUD                                                    | Estratégia desafiadora                  | Formativa: fluxo ponta a ponta                       |
| 11  | 06/10 | ✅     | **Avaliação Somativa I** — fechamento do CRUD e entrega da interface React integrada à API                                  | Situação-problema                       | **Somativa**: níveis de desempenho                   |
| —   | 13/10 | 🟥     | **Feriado — Dia do Professor** (antecipado de 15/10 para 13/10) · sem aula                                                  | —                                       | —                                                    |

### Bloco 4 — Fixação de React e Acessibilidade (encontros 12–13 · 10 aulas)

| #   | Data  | Status | Conteúdo | Estratégia | Avaliação |
| --- | ----- | ------ | -------- | ---------- | --------- |
| 12  | 20/10 | ⬜ | **Landing page individual em React** (evento fictício): Vite + Tailwind, componentização, props, listas com `map`, formulário controlado · checklist curto de acessibilidade desde o início | Atividade prática individual a partir de briefing | Formativa: landing page funcionando e versionada no GitHub do aluno |
| 13  | 27/10 | ⬜ | Acessibilidade: definição, recursos, categorias, WCAG · ARIA (roles, states, properties) · HTML semântico, teclado, foco e contraste | Auditoria da landing page com Lighthouse e axe → correção → reauditoria · mesmo checklist aplicado ao sistema de Notificações | Formativa: auditoria → correção → reauditoria |

### Bloco 5 — Web Apps / PWA e Canvas (encontros 14–15 · 10 aulas)

| #   | Data  | Status | Conteúdo | Estratégia | Avaliação |
| --- | ----- | ------ | -------- | ---------- | --------- |
| 14  | 03/11 | ⬜ | PWA: manifest, Service Worker, Cache API, funcionamento offline · Notificações: Notification API, permissões, notificação via Service Worker · Push API e Background Sync (conceito + demonstração) | Atividade prática + Demonstração | Formativa: app instalável, offline e com notificação |
| 15  | 10/11 | ⬜ | Canvas API: contexto 2D, coordenadas, formas e texto · Painel de métricas dentro de componente React | Atividade prática | Formativa: gráfico funcional e responsivo |

### Bloco 6 — Projeto, Apresentação e Encerramento (encontros 16–20 · 25 aulas)

| #   | Data         | Status | Conteúdo | Estratégia | Avaliação |
| --- | ------------ | ------ | -------- | ---------- | --------- |
| 16  | 17/11        | ⬜ | Projeto Integrador: consolidação do sistema de Notificações · _Aplicação 2 da prova prática de PSOF2_ | Trabalho autônomo por grupo, com roteiro deixado pelo docente | Formativa: checklist de conformidade |
| 17  | 24/11        | ⬜ | Carregamento: `preload`, `prefetch`, `dns-prefetch` · Build de produção · Deploy no Nginx da sala e na Vercel (landing page e sistema de Notificações) · Ajustes finais e ensaio da apresentação | Workshop | Formativa: aplicações publicadas + roteiro ensaiado |
| 18  | 01/12        | ⬜ | ★ **Avaliação Somativa II — somativa geral (PEND, PSOF2 e TSOF)**: apresentação leve do sistema de Notificações para a sala | ~5 min por grupo, roteiro único: login · criar notificação e vê-la na lista · celular · `npm test` · uma pergunta a cada integrante | **Somativa geral**: fez / não fez por item + resposta individual |
| 19  | 08/12        | ⬜ | Encerramento leve — retrospectiva do semestre e panorama de carreira | Roda de feedback, autoavaliação e devolutiva individual | Formativa: autoavaliação |
| 20  | 10/12 (qui)  | ⬜ | **Reserva** — reposição do feriado de 13/10 · pendências e apresentação de quem faltou · ⚠️ **data a confirmar** | Atendimento individual | Formativa: resumo do desempenho da UC |

**Legenda:** ✅ realizado · ⬜ a realizar · 🟥 feriado · ★ somativa

---

> **Nota de replanejamento (19/10):** para treinar mais React de forma individual, 20/10 passa a ser a construção de uma **landing page de evento fictício**, feita por cada aluno, e a **Acessibilidade vai para 27/10**, aplicada primeiro sobre a landing page (Lighthouse e axe) e depois, com o mesmo checklist, sobre o sistema de Notificações. PWA (03/11) e Canvas (10/11) voltam ao sistema de Notificações. Em 17/11 o trabalho no projeto continua autônomo (aplicação 2 de PSOF2), e o **deploy foi para 24/11**, junto com os ajustes finais. A banca formal virou uma **apresentação leve dos grupos para a sala em 01/12**, que vale como **somativa geral de PEND, PSOF2 e TSOF**; quem faltar apresenta na quinta 03/12 (horário de PSOF2/TSOF) ou na reserva de 10/12.

> **Nota de replanejamento (13/10):** o feriado do Dia do Professor foi antecipado de 15/10 para 13/10 e tirou um encontro do semestre. Para recompor as 100 aulas sem mexer nas datas da reta final, as duas aulas de PWA foram fundidas em um único encontro (27/10) — viável porque o push de servidor já era demonstração do professor, e para os grupos ficam manifest, Service Worker, offline e uma notificação local. A Acessibilidade foi para 20/10, e de 03/11 em diante as datas não mudam. A aula de reposição entra como reserva na quinta 10/12 (horário 7:00–11:00), **data ainda a confirmar**, quando as demais UCs já terão terminado.

> **Nota de replanejamento (30/09):** a fusão de "componentes/props" e "estado/formulários" em um único encontro (08/09) não coube e se estendeu a 15/09. Com isso, `useEffect`/`fetch` e Rotas/Context/CRUD foram realizados uma semana depois do previsto (22/09 e 29/09), e a somativa parcial de 29/09 foi retirada. A **Somativa I passou para 06/10**, avaliando o produto do Bloco 3 com o fechamento do CRUD em sala, e a **Acessibilidade foi condensada em um único encontro**. O push de servidor (chaves VAPID, `web-push`, assinatura persistida) virou demonstração do professor, sem entrega dos grupos.

> **A partir de 17/11 não há conteúdo técnico novo, exceto o deploy de 24/11.** O encontro 16 é trabalho no projeto; 17 é deploy e ajustes; 18 é a apresentação; 19 é deliberadamente leve; 20 é reserva. Em 17/11, a turma de PEND trabalha de forma autônoma enquanto o docente aplica a prova prática de PSOF2 (aplicação 2 de 3).

---

## Decisões de escopo

| Item                                     | Decisão                                                                                                    |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Design Responsivo (pendência do 3º sem.) | Compacto — 2 encontros (10 aulas)                                                                          |
| Framework                                | **React + Vite** + `react-router-dom`                                                                      |
| Estilização                              | **Tailwind CSS v4** (plugin do Vite + `@theme` no CSS)                                                     |
| Repositório                              | **Repositório separado** para o front-end; fluxo com branch individual e Pull Request escolhido pelo grupo |
| Deploy                                   | **1 container LXC com Nginx**, 8 builds estáticos nas portas 8081–8088 + comparação com Vercel             |
| Autenticação                             | JWT implementado ao vivo em 25/08 e consumido pelo front-end em 29/09                                      |
| Somativas                                | **I** em 06/10 (realizada, produto do Bloco 3) · **II** em 01/12: **apresentação leve** do sistema de Notificações para a sala, que vale como **somativa geral** (PEND, PSOF2 e TSOF), com pesos divididos entre as UCs; recuperação em 03/12 (PSOF2/TSOF) ou 10/12 |
| Web Apps                                 | Um único encontro (03/11): instalável, offline e notificação local; push de servidor como demonstração     |
| Reposição do feriado de 13/10            | Reserva em 10/12 (quinta, 7:00–11:00), data a confirmar                                                    |

## Restrições do contexto

| Restrição                                            | Consequência no planejamento                                                                                                                                                      |
| ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Sem tarefa de casa** — tudo é feito em sala        | Todo entregável fecha antes do fim do encontro. Não há sprint fora de aula.                                                                                                       |
| **Uso de celulares**                                 | Celulares pessoais não entram em sala, mas os **celulares da escola podem ser usados a qualquer momento**. No dia a dia, DevTools (modo responsivo) e extensão Mobile Simulator. |
| **APIs já em produção** no Proxmox (1 LXC por grupo) | Sem setup local. A API é consumida por URL desde o primeiro dia.                                                                                                                  |
| **APIs padronizadas** entre os 8 grupos              | Contrato único da turma, 8 front-ends distintos sobre a mesma base.                                                                                                               |
| **Turma concluinte** (SENAI + ensino médio SESI)     | Carga pesada concentrada até outubro. Aplicações publicadas em 24/11; sem conteúdo novo a partir de 17/11, exceto o deploy.                                                                         |

## Capacidades técnicas a desenvolver

- **1.6** Canvas
- **2.** Design Responsivo — definição, aplicação, media queries
- **3.** Frameworks — definição, tipos, instalação/config, bibliotecas de estilos, funcionalidades, ciclos de vida, aplicação
- **4.** Acessibilidade — definição, recursos, categorias, ARIA
- **5.** Web Apps — service worker, cache API, push notifications, background sync, carregamento (preload/prefetch/dns-prefetch)
- **6.** UX design — definição, aplicação, diagramas, fluxos
- **7.** UI design — definição, aplicação, usabilidade

## Princípio norteador

Nenhum tópico é ensinado isolado. Cada bloco é uma **camada aplicada sobre a mesma interface**:

```
Camada 1  Layout responsivo        →  a tela existe e se adapta
Camada 2  UX/UI                    →  a tela faz sentido para o usuário
Camada 3  React                    →  a tela é componentizada e consome a API
Camada 4  Acessibilidade           →  a tela serve para todo mundo
Camada 5  PWA                      →  a tela funciona offline e notifica
Camada 6  Canvas + performance     →  a tela informa e carrega rápido
```

## Estratégia de deploy (encontro 17 · 24/11)

React + Vite gera **arquivos estáticos** — HTML, CSS e JS. Não há processo Node em execução, o que permite servir os 8 front-ends de um único container.

```
LXC "frontends"  (1 container, Nginx)
  :8081 → /var/www/grupo1/dist
  :8082 → /var/www/grupo2/dist
  ...
  :8088 → /var/www/grupo8/dist

LXC "api-grupoN" (8 containers já existentes, Node + MySQL)
```

| Critério              | Ganho                                                            |
| --------------------- | ---------------------------------------------------------------- |
| Recursos              | 1 container em vez de 8                                          |
| Conceito              | Servidor estático × servidor de aplicação                        |
| CORS                  | Origem distinta da API — mesmo cenário vivido em 22/09           |
| Comparação com Vercel | "A Vercel faz isto, com CDN global, HTTPS e domínio automáticos" |

**Portas, não subpastas.** Servir em `/grupo1/` exigiria configurar `base` no `vite.config.js` e `basename` no react-router.

**Sequência:** build local → deploy no Nginx da sala → deploy na Vercel → comparação lado a lado.

## Alertas de planejamento

**1. Data da reposição a confirmar.** A quinta 10/12 foi escolhida porque as demais UCs já terão terminado, mas ainda depende de confirmação com a coordenação e do calendário de formatura. Se não for possível, as alternativas são absorver a reserva em 08/12 (encerramento + pendências no mesmo dia) ou outra data de reposição.

**2. Critérios de avaliação do Plano de Ensino.** As seções C e G do plano de referência listam capacidades de outra UC. Os critérios corretos de PEND precisam existir antes da apresentação de 01/12 — o roteiro único (fez / não fez) cobre isso. _(Decisão registrada: não editar o documento original — usar documento próprio.)_

**3. PWA em um encontro só.** O encontro de 03/11 ficou denso. Se os grupos não fecharem a notificação, priorizar app instalável e offline; a notificação pode ser concluída no trabalho de projeto de 17/11 e 24/11.

**4. Feriados.** 13/10 foi feriado (Dia do Professor, antecipado de 15/10). Nenhuma outra terça restante cai em feriado; confirmar apenas eventos internos (provas do SESI, formatura).

**5. ENEM.** Cai nos primeiros domingos de novembro, sobre os encontros 14 e 15 (PWA e Canvas) — conteúdo prático, sem avaliação somativa.

**6. Turma concluinte.** A partir de 17/11 não entra conteúdo novo. A apresentação de 01/12 é o último compromisso formal, propositalmente leve (época de ENEM, vestibulares e prova do Projeto Integrador); 08/12 é encerramento leve e 10/12, reserva.

**7. Tailwind CSS v4.** Configuração via plugin do Vite e bloco `@theme` no CSS — atenção se algum material futuro for adaptado de tutorial da v3.
