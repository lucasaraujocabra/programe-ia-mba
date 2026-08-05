# DESIGN DNA — MBA em IA para Negócios (Programe IA)

Base de design para reconstrução no Figma. Referência master: **intuitivepixel.com.br** (Framer).
Direção: black como peso de sobriedade para empresários + acento violeta da referência + **dourado reservado exclusivamente ao Founding Member** (espelha o uso único de dourado que a referência faz no selo Figma Partner).

Preview navegável: `index.html` (abrir no browser, desktop 1440 e mobile 390 já validados).

---

## 1. DNA extraído da referência (o que foi aproveitado)

| Elemento da referência | Como entrou no site do Ely |
|---|---|
| Base black `#050505` / seções alternando `#0b0b0e` e `#121212` | Body `#060608`, seções alternadas `#0b0b0e` com hairlines de 1px |
| Hero centrado: grid sutil + partículas + glow violeta no horizonte | Hero idêntico em estrutura: badge pill, H1 com 1ª linha lilás, glow radial embaixo |
| Headline com palavras-chave em lilás `#b9a5fa` | Padrão de highlight `.hl` em todos os H2 |
| CTA pill com gradiente violeta + seta → | `.btn-primary` gradiente 135° `#8348f0 → #6236e0`, radius 999 |
| Seção full-purple quebrando o black (1x por página) | Seção "O fio do dinheiro" em gradiente `#6e46ec → #7a3ff0` |
| Cards escuros `#121212`, borda branca 6-8%, radius 12-16 | Todos os cards: `#111114`, borda `rgba(255,255,255,.08)`, radius 16 |
| Ícone em "chip" quadrado arredondado com fundo tintado | Chips 42-44px, fundo `rgba(144,79,247,.12)`, borda violeta 30%, radius 12 |
| Accordion (módulos/FAQ): linha escura + label caps + ícone `+` | FAQ com mesmo padrão, `+` rotaciona 45° ao abrir |
| Pill badge "BÔNUS" violeta | Pills "MÊS N" nos entregáveis e "MESES 1 A 4" nas etapas |
| Fonte manuscrita como anotação humana (Covered By Your Grace) | Caveat, usada 2x: anotação no fio ("12 entregáveis no caminho") e assinatura do Ely |
| Dourado usado UMA vez (selo Figma Partner) | Dourado usado só no plano Founding Member (borda, preço, badge, CTA) |
| Oferta: card claro com preço 12x gigante + garantia embaixo | Dupla de planos com preço display 3.1rem e nota de vagas |
| Depoimentos: cards escuros com avatar + nome + cargo | Mesmo padrão + 1 card destaque horizontal com slot de foto |
| Emojis na barra de features | **Substituídos por ícones Phosphor** (sobriedade p/ empresários) |

O que foi **rejeitado** da referência (por sobriedade): emojis, prints de WhatsApp em massa, estrelas de avaliação, excesso de eyebrows (limitei a 5 na página toda).

**Assinatura própria do site (não existe na referência):** o **"fio do dinheiro"** como motivo gráfico — linha de 1px com gradiente violeta que desce do hero, conecta as 3 etapas, e reaparece no CTA final. No Figma: linha vertical/horizontal 1px com gradient stops `transparent → #904ff7 → transparent`.

---

## 2. Tokens

### Cores
| Token | Valor | Uso |
|---|---|---|
| `bg` | `#060608` | fundo base (nunca #000 puro) |
| `bg-2` | `#0b0b0e` | seções alternadas |
| `surface` | `#111114` | cards |
| `surface-2` | `#17171b` | chips/hover |
| `line` | `rgba(255,255,255,.08)` | bordas de card |
| `line-soft` | `rgba(255,255,255,.05)` | hairlines de seção |
| `text` | `#f4f4f6` | títulos e texto forte |
| `muted` | `#a0a0ab` | corpo |
| `dim` | `#6e6e78` | labels, notas |
| `violet` | `#904ff7` | acento primário, ícones |
| `violet-deep` | `#6e46ec` | gradientes |
| `lilac` | `#b9a5fa` | highlights de headline |
| `pale` | `#e8d6ff` | detalhes sobre violeta |
| `gold` | `#e6c37f` | SÓ Founding Member |
| `gold-deep` | `#b98e45` | gradiente do CTA gold |

Gradientes: CTA primário `135° #8348f0 → #6236e0` · seção fio `160° #6e46ec → #7a3ff0 → #5c2fd6` · CTA gold `135° #f0d59a → #b98e45` (texto `#181205`).

### Tipografia
- **DM Sans** (Google Fonts) para tudo. Manuscrita: **Caveat** 600 (2 usos apenas).
- H1: 66px / weight 700 / line 1.06 / tracking -3% — 1ª linha em `lilac`
- H2: 45px / 700 / 1.12 / -2.5% — 1 a 3 palavras em `lilac` por headline
- H3 (card): 18.5px / 700
- Body: 16.5px / 400 / 1.65 / cor `muted`
- Eyebrow: 12px / 600 / caps / tracking 18% / cor `dim` — **máx. 5 na página** (hero, fio, entregáveis, mentores, investimento)
- Preço display: 50px / 800 / -3.5%
- Pill label: 11-12px / 700 / caps / tracking 12-14%

### Forma
- Cards: radius **16** · chips de ícone e inputs: **12** · botões e pills: **999** (regra travada na página toda)
- Botões: padding 17×30, fonte 15.5 / 600; hover sobe 1px; sombra violeta `0 12px 36px rgba(110,70,236,.36)` + highlight interno `inset 0 1px 0 rgba(255,255,255,.22)`
- Espaçamento de seção: 112px vertical (80 no mobile) · container 1200px c/ padding 32

### Ícones
Phosphor (regular, 256 viewBox, currentColor), stroke visual uniforme. Cor padrão `violet`/`lilac` em chips; `dim` para negativos (x, minus). Zero emojis.

---

## 3. Espec por seção (ordem da página)

1. **Nav fixa** 68px, fundo `rgba(6,6,8,.72)` + blur 14. Logo wordmark "Programe**IA**" (IA em violeta). Direita: ghost pill "Falar no WhatsApp".
2. **Hero** (100dvh, centrado): grid 76px mascarado radial + 6 partículas 3px + glow violeta no rodapé. Badge pill violeta caps → H1 3 linhas (1ª lilás) → sub 2 linhas → 2 CTAs lado a lado (primário gradiente + ghost) com nota de preço embaixo de cada → fio vertical 88px.
3. **Barra de credibilidade** (`bg-2` c/ hairlines): 4 colunas separadas por borda esquerda 1px; ícone violeta + título 15.5/700 + linha dim 13.5. Itens: Certificado MEC 360h · 12 disciplinas · Certificação "Negócio Programado" · Graduado ou não.
4. **Dor** (split 5/7): H2 sticky à esquerda ("Mas o negócio não mudou." em lilás); direita prosa com **bolds brancos** sobre muted + 5 linhas de dor com ícone minus. Fecho centralizado: "Não falta ~~ferramenta~~. / Falta **implementação**." (strike em dim, highlight lilás) + parágrafo de apoio.
5. **Rejeição** (`bg-2`, manifesto centrado 820px): H2 + 3 linhas "não é" com ícone X (cor `#5a4580`) + claim branco com highlight + parágrafo dim.
6. **Fio do dinheiro** (VIOLETA full-bleed, única quebra de tema): eyebrow branco 55% → H2 branco 2 linhas → diagrama: card glass "MÊS 1 · O ANTES" (fundo `rgba(10,8,20,.32)`, borda branca 22%, blur) ⟶ linha branca com 10 ticks + anotação Caveat em cima + label "D01 AO D12" embaixo ⟶ card "MÊS 12 · O DEPOIS". Fecho branco 86% centrado. No mobile o diagrama empilha e a linha vira vertical.
7. **Como funciona** (black): H2 centrado; 3 cards de etapa conectados por linha violeta atrás (top 54px); cada card: chip ícone + número fantasma 3.4rem branco 5% no canto + pill "MESES 1 A 4" + H3 + body. Abaixo: 3 mini-chips outline (100% online · Aulas gravadas · Entregas mensais).
8. **Os 12 entregáveis** (`bg-2`, seção mais visual): grid 4 colunas; **D01 span 2** com tinta violeta (`145° #181026 → #111114`); D02-D11 cards 1×1 (top: "D01" dim 800 + pill "MÊS N"; chip ícone; H3; body 13.8); **D12 span 4 horizontal** como finale: gradiente violeta 32%, chip medalha 64px, H3 1.45rem. Ícones: D01 map-trifold, D02 timer, D03 stack, D04 gauge, D05 lightning, D06 chart-bar, D07 megaphone, D08 whatsapp-logo, D09 robot, D10 trend-up, D11 puzzle-piece, D12 medal.
9. **Depoimentos** (black): H2 centrado; 3 cards (quote 15px c/ números em bold branco + avatar de iniciais 44px gradiente violeta + nome/cargo) + card destaque horizontal 340px de slot de foto (gradiente escuro, label "FOTO REAL AQUI") + aspas lilás + quote 1.18rem. ⚠️ Depoimentos são placeholder do copy: trocar por reais antes de publicar.
10. **Qualificação** (`bg-2`): 2 cards lado a lado "Para quem é" (checks violeta, leads em bold) / "Para quem não é" (X dim, fundo `bg-2`); bloco "Graduado ou não" com 2 mini-cards de diploma (chip + título + descrição); punch centrado 2 linhas com highlight; nota final hairline: "Programe IA é para founders... Programe IO."
11. **Mentores** (black): eyebrow + H2 + sub; grid 2×2; card: foto 92px (slot com iniciais + label FOTO) + nome 1.3rem + cargo lilás 13.5 + bio 14.5 muted em 2 parágrafos. Link choqueonline.com.br no Marcus.
12. **Investimento** (`bg-2` + glow violeta no topo): H2; 2 planos 510px. **Plano A**: surface, preço "12x de R$ 333" em lilás + "ou R$ 3.997 à vista", 6 checks violeta, CTA primário full-width "Quero meu negócio programado". **Plano B**: borda gold 38%, tinta dourada 7%, badge flutuante "RECOMENDADO" (pill gold, texto escuro), pill outline "03 DE 50 VAGAS PREENCHIDAS", preço gold "12x de R$ 233" + "ou R$ 2.797, 30% de desconto", crown no 1º item, CTA gold, nota "As 50 vagas... Não voltam."
13. **Compromisso** (black, 800px centrado): aspas lilás → quote 1.8rem com "nada" em lilás → body muted → assinatura "Ely Bezerra" em Caveat 2.1rem `pale` → cargo caps dim.
14. **FAQ** (`bg-2`, 820px): 8 accordions surface radius 16, pergunta 16/600 + ícone `+` (rotaciona 45° e fica lilás ao abrir), resposta muted 15.
15. **CTA final** (black): fio desce do topo; glow violeta no horizonte (espelho do hero); H2 3.3rem com linhas 2-3 em lilás; sub; mesmos 2 CTAs do hero com notas; link WhatsApp com ícone verde `#4ade80` e underline sutil.
16. **Footer**: hairline; logo + "MBA em IA para Negócios" dim; direita: Política de Privacidade / Termos de Uso.

---

## 4. Regras que travam a consistência

- **1 acento por contexto:** violeta na página inteira; dourado aparece apenas no universo Founding Member; verde apenas no ícone do WhatsApp.
- **Tema único black** — a única inversão é a seção violeta do fio (device deliberado, 1x).
- **2 intents de CTA, 1 label cada:** "Quero meu negócio programado" (hero, plano A, final) e "Entrar como Founding Member" (hero, plano B, final). WhatsApp = "Falar no WhatsApp" (nav + final).
- **Zero em-dash (—)** em qualquer texto. Middot (·) no máximo 1 por linha.
- **Máx. 5 eyebrows** na página (já mapeados acima). Demais seções: headline direto.
- Highlight de headline: itálico/bold/cor da MESMA fonte, nunca serifa misturada.
- Fotos pendentes (slots marcados): 4 mentores, 1 depoimento destaque. Avatares de depoimento podem virar foto real depois; hoje são iniciais.

## 5. Pendências de conteúdo (para o time)

1. **Preço do Plano A:** o PDF diz "12x de R$ 497" no destaque mas "12x de R$ 333" no botão e no hero (12×333 ≈ 3.997 ✓). Usei **R$ 333**. Confirmar com o Ely se 497 era typo.
2. Depoimentos são fictícios no copy original ("substituir por depoimentos reais").
3. Fotos: mentores (4), depoimento destaque (1).
4. Link real do WhatsApp e URLs de checkout dos 2 planos.
5. Logo oficial da Programe IA (hoje é wordmark tipográfico).
