# CLAUDE.md — Dashboard de Vendas · Trader Lucrativo (DTL) · Hermann Greb

> Lido automaticamente pelo Claude Code. Mantenha atualizado.
> Repositório: `scale-ag/dash-hermann-dtl-vendas` · Pages: `https://scale-ag.github.io/dash-hermann-dtl-vendas/`

## Configuração do cliente

- **Cliente:** Hermann Greb · **Produto principal:** “Trader Lucrativo - Método Hermann Greb” (Hotmart, R$ 297).
- **Funil:** tráfego direto (Meta Ads → página de vendas → checkout Hotmart). Campanhas com prefixo **`DTL`**.
- **Layout (desde 02/12/2026):** cópia do layout/engine da dashboard **"MPI · Vendas"** (`scaleagenciaaa/mpi-vendas-dash`,
  render em SVG puro, sem Chart.js), com as **cores da nossa dash** (pedido do cliente: layout e KPIs iguais, cores mantidas).
  Abas no topo: **Visão Geral · Consolidado · Meta Ads · ⚡ Otimização · Ciclo do Mês · Histórico**
  (ids `geral`/`consolidado`/`meta`/`v2`/`ciclo`/`historico`). Destaques pedidos: **ROAS front** e **take rate do upsell**.
- **Meta Ads:** planilha `1i2qU4Xwfy3M1bpThUyh7A8C4e5dGrbILPss_okqq-7E` — **3 abas SOMADAS** (`META_TABS` no build):
  aba original (gid `0`, conta que caiu em 24/11 — congelada com o histórico até 23/11) + abas **`BM1`** e **`BM2`**
  (contas novas, lidas pelo NOME via gviz). Colunas pelo nome (a ordem varia entre abas):
  `Day, Campaign Name, Ad Set Name, Ad Name, Amount Spent, Impressions, Link Clicks, Landing Page Views, Checkouts Initiated, Reach`
  (+ opcionais `Campaign ID, Ad Set ID, Ad ID`). Aba que repete ≥50% das linhas de outra é ignorada (sem gasto em dobro);
  aba extra que não carregar é ignorada com aviso no log (a original é obrigatória). Nova conta/BM = nova entrada em `META_TABS`.
- **Vendas:** planilha `1_Er3ILbAY4ntIWL6Dxw_bvqDSqDfl36yAquz_RkbBOE`, aba `hotmart`, gid `1313255428`
  (`Data, Produto, Nome, Telefone, Email, UTM Source/Medium/Campaign/Content, Status, Faturamento, SCK`).
  Se o gid não trouxer `Produto`/`Status`, o build lê a aba pelo nome (gviz).
- `TAX_FACTOR = 1.13806` (toggle "Imposto Meta" ligado por padrão).
- O sandbox do agente não alcança `docs.google.com`; o runner do Actions alcança.

## Regra de VENDA VÁLIDA (`build.py` → `process`)

1. Status `APPROVED`/`COMPLETED` (reembolso/chargeback/cancelamento anula a compra mais recente do mesmo e-mail+produto);
2. não é teste (produto “test postback”, e-mail @example/test/teste.com, nome “Teste…”);
3. **dedupe:** a Hotmart grava a mesma compra 2× (APPROVED + COMPLETED, mesmo horário) → 1 compra = (e-mail, produto, dia);
4. **Funil por COMPRADOR** (`product_role`): **front** = Trader Lucrativo (R$ 297) · **upsell** = DNA Expert 6 meses
   (R$ 697) · **downsell** = DNA Expert 3 meses (R$ 397) · **LTV** = qualquer outra compra posterior do comprador do
   front (ex.: Sala Educacional ~R$ 1.490, em média ~11 dias depois).
5. Upsell/downsell/LTV são **vinculados ao comprador do front** (mesmo e-mail; compra do front mais recente até
   10 min depois — `LINK_TOLERANCE_MIN`) e **herdam o anúncio do front** (`via='comprador'`), a não ser que a UTM
   da própria compra seja mais precisa. Sem compra de front antes: só entra se a UTM for de campanha DTL (`via='utm'`).

6. **Só vendas com UTM do Trader Lucrativo** (pedido do cliente): a dash usa apenas `src='meta'` (Meta Ads · campanhas
   DTL — UTM com nome, UTM antiga com ID ou `paid_metaads`). Upsell/downsell/Sala entram quando o **comprador** veio de
   UTM do TL. Orgânico (bio, WhatsApp, e-mail, YouTube), Hotmart e sem UTM ficam **fora** (`OUTSIDE` em `app.js`): só
   aparecem na KPI "Fora da dash" (Visão Geral) e no Gap de dados (Otimização), que mede o rastreio sobre TODAS as vendas.
   Upsell/downsell comprados no fluxo (até ~1h do front) trazem a mesma UTM DTL do front (mesmo anúncio); os comprados
   depois por recuperação (WhatsApp, webinário, página Hotmart) vêm sem UTM DTL e herdam o anúncio do comprador.

Métricas (`derive` em `app.js`): `vendas` = compradores do front (CPA) · **Back** = upsell + downsell + Sala
(tudo que o comprador do front compra depois) · **ROAS front** (só o produto de R$ 297) · **ROAS back** · **ROAS total**
(front + back) — estas três colunas aparecem no funil, na tabela diária, nas tabelas Campanha/Conjunto/Anúncio e nas
tabelas de decisão (versão "est." com o rateio do gap). AOV (front+upsell+downsell por comprador) = CPA de equilíbrio ·
take rate do upsell (upsells ÷ fronts) e do downsell (downsells ÷ quem recusou o upsell).

**Sala Educacional = evento de TODA TERÇA** (~R$ 1.490, pico às 21h). Entra no back na **data do front do comprador**
(coorte: `d` = data do front, `dp` = data real da compra), então o ROAS back/total de um período inclui a Sala que os
compradores daquele período compraram, mesmo numa terça seguinte (turmas recentes ainda maturam). Seção
"Sala Educacional · evento de terça" na Visão Geral: turma = compradores do front de qua→ter; conversão da turma;
vendas da Sala na semana do evento (ter→seg). `b` = id anônimo do comprador (inteiro sequencial, sem relação com o e-mail).

## UTM × Meta (cruzamento)

O padrão da UTM mudou em **14/11/2026**:
- **novo (nome):** `s=Meta-Ads|m={{adset.name}}|c={{campaign.name}}|co={{ad.name}}|t={{placement}}|utm_id={{campaign.id}}`
  → casamento **exato** Campanha + Conjunto + Anúncio (`lvl='ad'`).
- **antigo (ID):** `m=paid|s=ig|utm_id=<campanha>|co=<ID>|t=<ID>|c=<campanha>` → só a campanha é resolvida
  (`lvl='camp'`), pelo mapa ID→nome **aprendido** das vendas que trazem ID + nome + `CAMPAIGN_ID_MAP` manual.
- `CAMPAIGN_ID_MAP`: `120253321018810236` → *Teste de VSL ABERTA* (deduzido: única campanha, além da FECHADA que já tem
  ID próprio, ativa nos 16 dias com venda desse ID). `120253682500490236` segue sem mapa (5 vendas).
- **Para fechar o gap:** incluir `Campaign ID`, `Ad Set ID`, `Ad ID` na query do Meta — o build detecta as colunas e
  casa as vendas antigas por ID (testa `co` e `t` contra Ad ID e Ad Set ID).
- Origem: `meta` (UTM paga/ID/Meta-Ads), `organico` (link_in_bio, organic_*), `hotmart` (HOTMART_*), `sem_utm`.

### Mapeamento MPI → Trader Lucrativo (bloco de adaptação em `app.js`)
- "Order bump" do MPI = **Sala** (`ob` key `sala`); "upsell/downsell" do MPI = **DNA Expert 6m / 3m** (`up`/`down`).
- ROAS: **ROAS front** (só o produto de R$ 297) → **ROAS c/Up+Down** → **ROAS total** (+ Sala). No MPI o OB é alocado
  ∝ vendas; aqui upsell/downsell/Sala vêm com o anúncio do comprador (campos `up/dn/sl` no `grain`) → valores REAIS por linha.
- **Take Up** (upsells ÷ vendas do front) em todas as tabelas de campanha/conjunto/anúncio e nos KPIs.
- Sem Google, Criativos, Otimização Micro nem meta de investimento mensal (eram do MPI). Sem "rateio" estimado: venda sem
  anúncio identificado aparece como "— sem rastreio —" dentro da campanha.

### (antigo) Aba Otimização — layout "ROAS em selos" (`renderOtTable`) — substituído pela Otimização V2 do MPI
Três tabelas empilhadas **Campanhas → Conjuntos → Anúncios** (ids `oCampT`/`oSetT`/`oAdT`), ordenadas por Gasto ▼.
Colunas: Gasto · Faturamento (só front) · **ROAS** (front) · **ROAS c/UP** · **ROAS c/UP+DOWN** · **ROAS c/SALA** (total)
· Vendas · CPA · Decisão. ROAS em selo: verde ≥ meta ROAS do painel (padrão 1,00 = empate) · amarelo ≥ 80% · vermelho
abaixo · cinza = 0 · "—" sem gasto. Clique numa campanha filtra conjuntos/anúncios/sinais (`STATE.oSelC`), num conjunto
filtra anúncios (`oSelA`, chave camp+conjunto), num anúncio filtra os sinais (`oSelAd`); clique de novo limpa, Ctrl = várias.
Linha selecionada: fundo amarelado + "●". Valores = UTM + rateio do gap (estimado). Abaixo: Sinais · Gap de dados · Posicionamento.

### Rateio do gap (aba Otimização, `EST` em `app.js`)
Venda paga sem anúncio identificado → rateada entre os anúncios ativos **no mesmo dia** (dentro da campanha, se
conhecida) pela proporção de **checkouts iniciados** (fallback: views → cliques → gasto). Vira “Vendas est.”,
sempre rotulada como estimativa. A **decisão** (Escalar/Manter/Observar/Cortar) usa as vendas estimadas:
CPA ≤ meta → Escalar · até +30% → Manter · acima → Cortar · sem amostra (gasto < `SAMPLE_MIN_SPEND` e vendas <
volume mín.) → Observar · gastou o teto (meta×1,3) sem atingir o volume → Cortar. **Meta CPA padrão = CPA de
equilíbrio** (`EQ_CPA` = faturamento front+upsell+downsell ÷ compradores do front, todo o histórico — sem a Sala, que
ainda matura); o gestor pode fixar outra no painel (ou `META_CPA` no build). A Meta ROAS do painel compara com o ROAS total.

## Arquitetura

```
build/build.py            # lê as planilhas, dedupe, origem, cruzamento UTM×Meta (process) e converte p/ o formato
                          # do front (to_front): meta.daily, meta.grain (dia×campanha×conjunto×anúncio com front +
                          # upsell/downsell/Sala REAIS por anúncio), ob.daily (up/down/sala), extra.salaWeeks
build/template.html       # HTML do layout MPI (placeholders __STYLES__, __APP_JS__, __DATA_JSON__, __BUILD_ID__)
build/identidade-visual.css  # TODAS as cores (nomes de variável do MPI: --grn* = destaque azul nosso, --gold*, --good/--bad)
build/estilos.css         # layout/componentes do MPI (cores fixas já trocadas pela nossa paleta) + extras
build/app.js              # engine do MPI + BLOCO DE ADAPTAÇÃO (antes do BOOT) que redefine prep/accum/KPIs/card
                          # Upsell-Downsell-Sala/Consolidado/árvore/Otimização V2/cobertura p/ o nosso funil
build/relatorios.json     # Insights de Tráfego (vazio — sem Routine de IA)
.github/workflows/deploy.yml  # build + Pages (workflow_dispatch + schedule + push)
SETUP-CRON.md             # valores exatos do cron-job.org
```

**Regras das tabelas** (iguais ao modelo): cabeçalho sticky; ordenação tri-state; colunas redimensionáveis
(localStorage `dm_colw:<repo>`); “Total Geral” fixo; dimensão nunca truncada; seleção com Ctrl multi;
filtro cruzado bidirecional; tabela diária com último dia no topo; heatmap de cor fixa (Gasto · Vendas · ROAS).
Metas em `dm_metas:<repo>` (painel sincronizado entre Otimização e Insights).

## Rodar/testar local

```bash
python build/build.py --vendas-file hotmart.csv --meta-file queries.csv --out dist/index.html
```

## Publicação — problemas conhecidos
1. cron-job.org só funciona na `main`.
2. Pages em modo “GitHub Actions”.
3. **Token exposto em chat: revogar e gerar um novo** (fine-grained, só Actions: read/write neste repo).
