# Auditoria das calculadoras de IG + Plano de integração no Dr.web (ARia)

> Auditoria técnica e clínica das calculadoras de idade gestacional do repositório `GESTACAO`
> e plano para implementar a **IG avançada como primeiro módulo do pré-natal do Dr.web / ARia**.
> Data: 2026-07-08. Complementa `docs/estudo-pre-natal.md`.

---

## Parte 1 — Auditoria das calculadoras (repositório GESTACAO)

### 1.1 Inventário

| Módulo | Público | Arquivos | Papel |
|---|---|---|---|
| `IG-paciente/` | Gestante (PT-BR simples, Instagram) | usa `assets/js/core/calculos.js` + `formatacao.js` | Conversão semanas↔meses, timeline visual, exames |
| `IG-basica/` | Gestante / uso rápido | `app.js` + cópia própria de `lib/{biometria,ga-methods,timeline}.js` | Timeline de consultas, calendário, impressão/PDF |
| `IG-avancada/` | **Médico** | `assets/js/pages/ig-avancada.js` + `core/{biometria,ga-methods,timeline}.js` | 18 métodos de IG, escolha de fórmula, lock de IG, peso fetal, PWA |
| `protocolos/` | Referência | `data/{acog,barcelona,febrasgo,pessoal}.json` | Protocolos de exames por IG |
| `tests/` | Validação | `biometria-golden.json` + `biometria-test.html` | Testes golden no navegador |

### 1.2 O que está bem-feito (manter)

- **Arquitetura de núcleo limpa.** `ga-methods.js`, `biometria.js`, `timeline.js` são módulos IIFE puros, sem dependências, com dual-export (Node `module.exports` + browser `root.X`). Funções puras e determinísticas — fáceis de portar e testar.
- **Fórmulas conferem numericamente.** Rodei os goldens em Node: **42/42 passam**. Fiz também *sanity checks* clínicos independentes:
  - Peso a termo (HC 340 / AC 350 / FL 75): Hadlock 3C = 3565 g, Hadlock 4C = 3596 g, Intergrowth = 3447 g, p50 Stirnemann@40s = 3459 g — todos clinicamente coerentes.
  - Hadlock 3C a ~20 sem (HC 175 / AC 150 / FL 32) = 331 g — bate com p50 real (~330 g).
  - DBP esperado @20s = 48,4 mm (p5 44,7 / p95 52,2) — literatura ~47–48 mm. CF@20s = 31,3 mm. CA@20s = 147,7 mm. Corretos.
- **Lock/unlock de IG com trilha de auditoria** (`ig-avancada.js`): motivo obrigatório (≥5 chars), comparação antes/depois, histórico empilhado em `lock.history`, arquivo de destravamentos em `locks_archive`. Fiel à semântica "definir uma vez e travar" da planilha original.
- **UX médica sólida**: tabela consolidada com coluna Δ (diferença de DPP entre métodos), destaque de fórmulas fora de faixa (acinzentado + ⚠), dropdown de fórmula por parâmetro, peso fetal com percentil quando IG travada.
- **PWA real**: `sw.js` com cache-first para assets + network-first para HTML; `manifest.json` válido.
- **Bug `IGCCI`→`IGCCNI` do VBA já corrigido** no port (confirmado no código e nos docs).

### 1.3 Achados — ordenados por severidade

#### 🔴 Correção / arquitetura

**A1. Código de núcleo duplicado (duas cópias vivas).**
`IG-basica/lib/{biometria,ga-methods,timeline}.js` são **byte-a-byte idênticos** a `assets/js/core/`. Confirmado por `diff` (IDÊNTICOS). Duas cópias que precisam ser editadas em sincronia é a origem clássica de divergência silenciosa — uma corrige um coeficiente, a outra não. **Ação:** eleger `assets/js/core/` como fonte única e fazer `IG-basica` apontar para lá (ajustar os `<script src>`), ou introduzir um passo de build/cópia. Antes de portar para Python, isto precisa estar resolvido — senão viram **três** cópias.

**A2. Os golden tests são tautológicos.**
O `_meta` do `biometria-golden.json` declara: *"Valores calculados diretamente das fórmulas das referências"*. Ou seja, os valores esperados saíram das próprias fórmulas do código — o teste prova **JS == fórmula implementada**, mas **não** prova **fórmula implementada == fórmula publicada**. Um erro de transcrição de coeficiente do paper passaria despercebido. **Ação:** adicionar um punhado de casos-âncora com valores retirados de **tabelas publicadas** (Robinson 1973, tabela oficial Intergrowth-21st, Hadlock) — validação cruzada real contra a literatura, não contra si mesmo. Isto é o que garante segurança clínica quando a lib for reusada no Dr.web.

#### 🟡 Médio

**A3. `pesoEsperadoParaIG(ig)` extrapola para valores irreais fora do termo.**
A 20 semanas retorna **1016 g** (p50 real ≈ 330 g). O polinômio de Stirnemann é centrado em 40 sem e só vale perto do termo. Hoje está **exportado mas não consumido na UI** (a UI usa `percentilPesoHadlock`), então não causa dano atual — mas é uma bomba-relógio para quando a lib for reaproveitada no backend. **Ação:** adicionar guard de faixa (retornar `null`/aviso fora de ~24–42 sem) ou documentar explicitamente a faixa de validade na função.

**A4. Divergência de arredondamento assumida mas não caracterizada.**
`biometria.js` usa `Math.round` (half-away-from-zero) vs banker's rounding do VBA. O comentário diz "±1 dia aceitável", e a tolerância dos goldens é ±1 dia — o que **mascara** exatamente esse tipo de divergência. Não há teste que enumere os casos de borda onde diverge. **Ação:** ao portar para Python, fixar a regra de arredondamento explicitamente e ter ao menos alguns goldens com tolerância 0 nos pontos de borda conhecidos.

**A5. Duas implementações independentes de cálculo de datas.**
`assets/js/core/calculos.js` (usado por IG-paciente/IG-basica) e `ga-methods.js` (usado por IG-avancada) calculam datas de formas diferentes:
- `calculos.js`: `new Date(dataStr + 'T12:00:00')` (meio-dia, para driblar fuso) + `Math.floor` em `diferencaDias`.
- `ga-methods.js`: meia-noite local + `Math.round` em `difDias`.

São regras sutilmente diferentes que podem divergir 1 dia em bordas de horário/DST. **Ação:** convergir tudo para `ga-methods.js` (a implementação mais nova e testada) e aposentar as funções de data de `calculos.js`.

**A6. Regras de validação divergentes entre módulos.**
`ga-methods.porDPP` aceita faixa `0–315` dias; `calculos.validarDPP` rejeita DPP "há mais de 20 dias". Regras clínicas de aceitação de DPP inconsistentes entre as calculadoras. **Ação:** centralizar validação na lib de núcleo única.

#### 🟢 Menor / segurança

**A7. `functions/api/login.js` (Cloudflare Pages Function).** Comparação de senha via `.includes()` (não constant-time — timing marginal), CORS `*`, e o segredo do HMAC cai para `ADMIN_PASSWORD` se `TOKEN_SECRET` ausente. O token não tem `iat`/nonce (só expiração). Para ferramenta admin privada, risco baixo; anotar e endurecer se algum dia expor dado de paciente.

**A8. `timeline.statusDe`** — eventos pontuais nunca retornam `overdue` (só `past`); janelas viram `past` assim que passa do fim mesmo sem alternativa futura. Cosmético.

### 1.4 Veredito da auditoria

As calculadoras estão **clinicamente corretas e bem arquitetadas**. Os problemas são de **higiene de engenharia** (duplicação, testes que não validam contra a literatura, arredondamento não caracterizado) — exatamente os pontos que se tornam críticos no momento em que as fórmulas viram infraestrutura compartilhada com o Dr.web. Nenhum bug de cálculo encontrado; os riscos são de *manutenção e reprodutibilidade*, não de exatidão atual.

---

## Parte 2 — Estado atual do Dr.web / ARia (o que já existe)

A descoberta central: **grande parte da infraestrutura de pré-natal já existe** no Dr.web. Não estamos partindo do zero.

### 2.1 Já pronto

| Camada | Artefato | Situação |
|---|---|---|
| Rota FE | `frontend/src/App.tsx:63` `/prenatal` + `AppShell.tsx:26` (nav "Pre-Natal", ícone Baby, `requirePatient`) | ✅ registrada |
| Página FE | `frontend/src/pages/PrenatalPage.tsx` | ✅ existe — histórico obstétrico (GPCA), gestações, sorologias, import do ViewPoint. Tem grid **placeholder** "Próximas funcionalidades" listando *Curvas de Crescimento, Biometria Fetal, Peso Estimado, Cronograma Pré-Natal* — exatamente o que a IG-avancada faz |
| Modelo de dados | `backend/db/models.py`: `Gestacao(dum, dpp, num_fetos, corionicidade, dados JSONB)`, `Feto`, `Exame(data_exame, idade_gest_dias, dados)`, `Medida(codigo, valor, percentil, zscore)`, `MedidaCatalogo` | ✅ schema Postgres maduro |
| Biometria do VP | `backend/services/viewpoint_exams.py` (extrai BPD, HC, AC, FL, EFW, Doppler dos exames) | ✅ auto-pull existe |
| Serviço obstétrico | `backend/services/obstetric.py` (GPCA, `get_active_pregnancy`, dedup), `vp_obstetric.py`, `historia.py` router | ✅ |
| Camada IA (ARia) | `backend/services/historia_clinica_ai.py` (preenche gestações de transcrições/laudos), `modules/telegram_bot/assistant.py` (tool-use read-only) | ✅ |
| Questionários | `modules/questionnaires/schemas/pre_natal_v1.yaml`, `us_morfo_2t_v1.yaml` | ✅ |
| Padrão de API | axios (`frontend/src/api/client.ts`) com Bearer + interceptor 401→logout; routers FastAPI com `APIRouter(prefix, dependencies=[Depends(get_current_user)])` (ex.: `routers/carteira.py`) | ✅ padrão claro |

### 2.2 O que ARia é (para calibrar o design)

"ARIA" é o **Master Patient Index (MPI) do Dr.web no Postgres** — o registro-mestre que existe *sobre* o ViewPoint/Astraia (ver `frontend/src/api/aria.ts`, `PLANO_PACIENTES_ARIA_MPI.md`) — **mais** a camada de IA (histórico auto-preenchido, assistente com tool-use). Os modelos `Gestacao/Feto/Exame/Medida` fazem parte desse schema ARIA. Portanto o módulo de IG não é um app à parte: é **uma feature clínica sobre o paciente ARIA já existente**.

### 2.3 A lacuna

O que **falta** é justamente o coração da IG-avancada: o **cálculo de IG por múltiplos métodos + escolha de fórmula + o lock de "IG definida"** que trava a DPP e alimenta a timeline. Hoje `Gestacao` guarda `dum`/`dpp` mas não há o serviço que os computa a partir dos 18 métodos nem o objeto de lock auditável.

---

## Parte 3 — Plano de integração (IG avançada como 1º módulo do pré-natal)

Princípio-guia (do `estudo-pre-natal.md`, ainda válido): **uma biblioteca de fórmulas canônica**, com paridade JS↔Python garantida por goldens compartilhados. Ajuste face ao que já existe: **não reimplementar as fórmulas em TypeScript** — o frontend chama o backend. Evita a 3ª cópia.

### Fase 0 — Higiene (pré-requisito, ~0,5 dia) — no repo GESTACAO
Resolver **A1** (cópia única do núcleo) e **A2/A3** (goldens-âncora + guard de faixa) *antes* de portar. A lib que vai para o Dr.web tem que ser a versão limpa.

> **Aterrissagem no projeto:** o `CLAUDE.md` do Dr.web já prevê este trabalho como **"Pre-natal Stage 2"** — criar `modules/pre_natal/` e migrar `modules/obstetric/` (hoje em `services/`) para lá, seguindo a convenção nativa de módulos. O plano abaixo deve virar esse `modules/pre_natal/`, não um router solto. Já existe um helper de IG a ampliar: `backend/services/obstetric.py:66` `compute_ig_at_date(pregnancy, target)` (só DPD→DUM−280; o módulo novo o substitui com os 18 métodos).

### Fase 1 — Biblioteca de fórmulas em Python (o "primeiro módulo", ~2 dias)
- `backend/services/biometria.py` (ou `modules/pre_natal/biometria.py`) — port 1:1 de `assets/js/core/biometria.js` + `ga-methods.js`. Mesma regra de arredondamento (fixar explicitamente, ver A4).
- `backend/tests/test_biometria_golden.py` — carrega o **mesmo** `tests/biometria-golden.json` (copiado/versionado no Dr.web) e roda em pytest. JS e Python passam a validar contra o mesmo contrato. Qualquer alteração de fórmula quebra os dois lados.
- Menor risco possível, valor imediato, e é a fundação de tudo.

### Fase 2 — Serviço de IG + persistência do lock (~2–3 dias)
- `backend/services/prenatal_ig.py` — dada uma `Gestacao` + entradas (datas, US anteriores, biometria do último `Exame`/`Medida`), computa todos os métodos disponíveis (reusa Fase 1) e devolve a tabela consolidada + Δ.
- **Persistência do lock:** gravar o objeto "IG definida" (o mesmo shape do `estudo-pre-natal.md §5.1`) em `Gestacao.dados` JSONB (já existe!) + preencher `Gestacao.dpp`/`dum` derivados. Redefinição/destravamento com motivo obrigatório → registrar em `EventoAuditoria` (modelo já existe).
- `backend/routers/prenatal_ig.py` — seguindo o padrão de `carteira.py`:
  - `GET /api/prenatal/{gestacao_id}/ig` — estado atual (métodos + lock)
  - `POST /api/prenatal/{gestacao_id}/ig/set` — trava IG (motivo se redefinição)
  - `POST /api/prenatal/{gestacao_id}/ig/unlock` — destrava (motivo obrigatório)
- Registrar o router em `backend/main.py`.

### Fase 3 — UI dentro da PrenatalPage (~2–3 dias)
- Novo componente `frontend/src/components/prenatal/IgCalculatorCard.tsx`, inserido na `PrenatalPage.tsx` (acima/no lugar do placeholder de "Cronograma/Biometria").
- Consome os endpoints da Fase 2 via `api/client.ts` (padrão react-query já usado na página). **Zero fórmula em TS.**
- Auto-pull da biometria do último exame via `viewpoint_exams` / `Medida`.
- Timeline derivada da IG travada (a função `timeline.gerarTimeline` pode ser portada 1:1 para Python ou mantida como componente puro de apresentação alimentado por dados do backend).
- Reusa o design system do Dr.web (variáveis CSS `--accent-*`, lucide icons) — não trazer o CSS da IG-avancada.

### Fase 4 — Consolidação (~2 dias)
- Standalone `IG-avancada` continua como *quick-calc* sem login (uso externo/consultório), agora consumindo a **mesma** lib de núcleo higienizada (fonte única JS).
- Alertas contextuais (morfo 1T vencendo, vacina em janela) ligados à timeline.
- Templates de orientação/receita (escopo do estudo original).

### Sequenciamento e risco

```
Fase 0 (GESTACAO)  ──►  Fase 1 (lib Python + goldens)  ──►  Fase 2 (serviço + lock)  ──►  Fase 3 (UI)  ──►  Fase 4
   higiene              menor risco, base                  onde mora a regra de ouro     valor visível
```

O **"primeiro módulo"** que a solicitação pede é, na prática, **Fase 1 + Fase 2**: a biblioteca de fórmulas paritária e o serviço de IG com lock persistido em `Gestacao`. É a peça que falta, tem o menor risco de regressão e destrava todo o resto (curvas, peso, Doppler já listados no placeholder da PrenatalPage).

### Decisões — status

1. **Escopo v1** ✅ decidido: **só IG + lock + timeline**. Peso/curvas/Doppler ficam para fases seguintes (já no placeholder da PrenatalPage).
2. **Fonte da verdade das fórmulas** → recomendado: **JS (`assets/js/core`) canônico + Python como port validado por goldens**. Preserva o uso offline (PWA) da IG-avancada standalone; um único ponto de edição com rede de segurança automática.
3. **Onde ancorar a gestação e o lock** ⚠️ decisão real (mais sutil do que "JSONB vs colunas"). Existem **duas representações paralelas** de gestação:
   - **Caminho quente atual**: JSON de gestações via `/historia/{patient_id}/obstetric` com `patient_id` **inteiro** (identidade ViewPoint). É o que a `PrenatalPage.tsx` e o `obstetric.py` editam hoje. Travar o lock aqui = entrega imediata, mas amarra ao formato JSON legado.
   - **Caminho Postgres (ARIA/MPI)**: tabela `gestacao` (**UUID**, `dados` JSONB) já existe, populada por ETL, mas a tela ainda não lê dela (migração Strangler Fig em curso). Travar aqui = alinhado ao futuro MPI, porém exige que a UI passe a consumir o Postgres.
   - **Recomendação:** para a v1 de menor risco, ancorar no **caminho quente (JSON de história)** e projetar o objeto de lock de forma agnóstica (mesmo shape), de modo que a migração para `gestacao.dados` (UUID) na fase MPI seja um simples move, sem redesenho.
