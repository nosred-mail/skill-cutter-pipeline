# Modo 3 — Padrão Editorial Alto-Contraste (`editorial`)

Use este modo para criar **cortes verticais de podcasts, entrevistas, IRL e conversas (`60s a 90s`)** no padrão *Viral Alto-Contraste Refinado* (validado no corte `split-payment-pix-raul-sena.mp4`), combinando cortes alternados de câmera em tela cheia, abertura *Cold Open Split 50/50*, cards editoriais P&B sem texturas artificiais, B-rolls contextuais em Split ou Tela Cheia, callouts numéricos minimalistas, legendas dinâmicas e mixagem sutil com SFX/BGM.

Consulte o exemplo declarativo completo em [examples/exemplo_editorial_spec.json](../examples/exemplo_editorial_spec.json).

---

## 1. Regras de Design & Anti-Padrões (Inegociáveis)

1. **PROIBIDO fundo quadriculado (CSS grid / blueprint):** nunca desenhe linhas de grade técnicas ou padrões artificiais em cards ou fundos. Cards editoriais e metades escuras do Split usam fundo sólido **`#0D0E12`**.
2. **PROIBIDO kicker/eyebrow acima de títulos:** manchetes principais (`PIX DE R$ 100... / RECEBE R$ 80`) devem carregar o próprio peso visual sem rótulo menor ou pílula acima do título.
3. **PROIBIDO cartões lotados em passagens rápidas (`< 4.5s`):** callouts que aparecem sobre a fala rápida devem conter estritamente **1 ícone vetorial SVG minimalista** (traço uniforme `stroke-width: 2.4`, sem emojis) + **no máximo 1 relação numérica curta** (ex.: `R$ 100 → -R$ 15`, `R$ 100 → R$ 80`, `R$ 3,00 → R$ 3,20`).
4. **Piso mínimo de tipografia:** nunca use texto menor que **`28px`** em `1080×1920`.
5. **Zonas Seguras Universais (`9:16` Shorts / Reels / TikTok):**
   - **Topo / Callouts / Cards:** `left: 120px`, `width: 768px`, `top >= 288px` (acima da linha divisória `y = 878px`).
   - **Legendas:** `left: 120px`, `top: 1120px` (`transform: translateY(-50%)`), `width: 660px` (evita sobreposição com ícones laterais à direita e UI inferior das plataformas).

---

## 2. Paleta Semântica & Tipografia

| Papel | Valor | Uso |
| :--- | :--- | :--- |
| **Fundo Editorial Sólido** | `#0D0E12` | Cold Open superior e Cards P&B full-frame |
| **Superfície Vidro Callout** | `rgba(13, 14, 18, 0.88)` + borda `1px solid rgba(244, 239, 230, 0.16)` | Pílulas rápidas de ícone + número |
| **Texto Principal (Ink)** | `#F4EFE6` | Títulos, legendas base e ícones neutros |
| **Destaque Fala / Ouro** | `#FFE500` | Palavra ativa na legenda, divisor Split B-roll e selo P&B |
| **Alerta / Perda / Crítico** | `#E51A2E` (legendas `#FF3347` / `#FF4D5E`) | Cifras de corte/perda, barra do Cold Open e `red_words` |

- **Display & Números-Âncora:** `Anton-Regular.ttf` (`62px` a `104px`, caixa alta).
- **Legendas & Apoio:** `Montserrat-ExtraBold.ttf` (`50px` nas legendas com `-webkit-text-stroke: 7px #090909`, `paint-order: stroke fill`, `text-shadow: 0 4px 10px rgba(0,0,0,0.85)`).

---

## 3. Anatomia Modular do Modo 3 (8 Camadas)

1. **Cold Open Split 50/50 no Frame 0 (`cold-open-split.html`):**
   - Topo (`1080×880`) com fundo sólido `#0D0E12`, retrato P&B sutil (`opacity: 0.22` com zoom lento), barra `#E51A2E` em `top: 878px` e manchete direta em 2 linhas (`hook-line-1` + `hook-line-2` em bloco vermelho), visível já no **Frame 0** (nunca inicia em `opacity: 0`).
   - Metade inferior (`top: 880px; height: 1040px`) exibe o falante entregando a frase-bomba do vídeo.
2. **Alternância Limpa de Câmeras + Movimento Dinâmico (`crops` e `camera_motion`):**
   - Cada falante e plano ganha um preset em `crops` (`raul_med`, `raul_close`, `igor_med`, `igor_close`, `split_bottom`), cortando logos/widgets laterais da transmissão original. Áudio normalizado em `-14 LUFS`, `30 fps`, keyframes `-g 15`.
   - Use **`camera_motion: "zoom_out"`** (`motion_from: 1.14`, `motion_to: 1.0`, `motion_dur: 0.85`) em frases de impacto para criar o *punch-out* dinâmico no rosto do personagem.
3. **Card Editorial P&B Sólido (`card-editorial-bw-*.html`):**
   - Entra por `2.5s–3.5s` como pausa/virada de argumento: fundo sólido `#0D0E12`, flash sutil (`0.14s`), retrato P&B `440×440`, título em `Montserrat 36px` e selo amarelo `#FFE500` em `Anton 62px`.
4. **Split 50/50 com B-roll de Arquivo/Contexto (`split-broll-*.html`):**
   - Topo (`1080×880`) exibe vídeo mudo ou imagem real com scrim escuro, barra divisória `#FFE500` em `top: 878px`, cifra/ano opcional (`98px`) e crédito de fonte discreto (`28px`, ex.: `ARQUIVO • O TEMPO`). O falante permanece embaixo (`split_bottom`).
5. **B-roll Fullscreen em J-Cut (`broll-full-*.html`):**
   - Inserção de vídeo mudo ou imagem em tela cheia (`1080×1920`, `z-index: 11`) por **`1.5s a 2.5s`** com leve Ken Burns (`scale 1.0 → 1.06`), mantendo a voz da Faixa 1 e as legendas (`z-index: 25`) contínuas por cima.
   - **Fontes de mídia recomendadas:** arquivos locais do projeto, trechos públicos verificados via `yt-dlp` ou busca via **Pixabay API** quando `PIXABAY_API_KEY` estiver configurada no `.env` do workspace.
6. **Memes Contextuais (`memes` → `meme-*.html`):**
   - Suporta **`split_top`** (meme `1080×880` no topo + barra `#FFE500` com o apresentador/reação em `split_bottom` embaixo) ou **`fullscreen_blur`** (meme 16:9 centralizado com fundo desfocado gerado via FFmpeg, `z-index: 13` abaixo das legendas).
7. **Callouts Minimalistas (`callout-*.html`):**
   - Ícones SVG embutidos prontos para uso sem configuração extra: `pix`, `car`, `bag`, `money`, `alert`, `chart`, `clock`, `flame` (ou `svg_paths` customizado com paths de traço uniforme em viewport `24×24`).
8. **Legendas Palavra por Palavra (`captions.html`):**
   - Remapeadas automaticamente do `transcript.json` para a timeline montada, com destaque ativo em `#FFE500` e palavras críticas listadas em `red_words` destacadas em `#FF3347`.
9. **Áudio em 2 Pistas + Final Seco:**
   - **Faixa 4 (SFX):** batidas pontuais (`impact_bass.mp3`, `whoosh.mp3`, `pop.mp3`, `cash_register.mp3`, etc.) **sem sobreposição de janelas**.
   - **Faixa 5 (BGM):** `bgm_bed.mp3` gerado em loop contínuo cobrindo toda a duração em volume sutil (`0.06`, `fade-in 0.25s`, `fade-out 0.60s`), encerrando seco `0.3s–0.5s` após a punchline.

### Densidade Recomendada de Inserções
- **Cortes didáticos / explicativos:** `1` estímulo visual novo (troca de câmera, callout, card P&B, split, meme ou B-roll fullscreen) a cada **`3s a 8s`**.
- **Storytelling emocional:** concentre `3 a 4` inserções contextuais nos primeiros `15s` para situar o tema e **segure o close-up facial** nos `8s–10s` do desabafo humano antes de abrir para planos abertos/aéreos.

---

## 4. Esquema do `editorial_spec.json`

| Campo | Obrigatório | Descrição |
| :--- | :--- | :--- |
| `title`, `source`, `transcript`, `idioma` | Sim (`source`) | Metadados, caminho/URL da fonte e transcrição (`transcript.json` gerado pelo `extract`). |
| `crops` | Sim | Dicionário de expressões FFmpeg por câmera (ex.: `"raul_med": "crop=640:1080:820:0,scale=1080:1920,setsar=1"`). |
| `segments` | Sim | Lista ordenada `{ id, src_start, src_end, crop, layout ("full" ou "split_bottom"), camera_motion? ("none"/"zoom_out"/"zoom_in"), motion_from?, motion_to?, motion_dur? ("full" ou segs), suppress_captions? }`. |
| `red_words` | Opcional | Lista de palavras que recebem destaque vermelho (`tone: "red"`) nas legendas. |
| `cold_open_split` | Opcional | `{ start, duration, line1, line2, icon, extract_bw_at_sec?, bw_crop?, image_path? }`. |
| `cards_bw` | Opcional | Lista de cards P&B `{ id, start, duration, title, stat, extract_bw_at_sec?, bw_crop?, image_path? }`. |
| `splits_broll` | Opcional | Lista de splits 50/50 `{ id, start, duration, media_path, src_start?, src_end?, stat?, credit? }`. |
| `brolls_fullscreen` | Opcional | Lista de B-rolls em tela cheia em J-cut `{ id, start, duration, media_path, src_start?, src_end?, ken_burns? }`. |
| `memes` | Opcional | Lista de memes `{ id, start, duration, media_path, src_start?, src_end?, mode ("split_top" ou "fullscreen_blur"), label?, keep_audio? }`. |
| `callouts` | Opcional | Lista de pílulas rápidas `{ id, start, duration, icon, left_text, right_text, right_tone ("danger" ou "accent"), svg_paths? }`. |
| `audio` | Opcional | Lista de SFX pontuais `{ id, src, start, duration, volume, track }`. |
| `bgm` | Opcional | `{ src, volume, fade_in, fade_out }` — gera automaticamente `assets/sfx/bgm_bed.mp3` em loop para toda a timeline. |

---

## 5. Passo a Passo de Execução

1. **Extrair trecho e transcrição (`extract`):**
   ```bash
   python "<SKILL_DIR>/scripts/cutter_pipeline.py" extract \
     --fonte "<URL-ou-video>" \
     --inicio "02:14:12" --fim "02:15:42" \
     --idioma pt \
     --saida-dir "references/<slug>"
   ```
   Inspecione `transcript_lines.txt` e `evidence/overview.jpg` para definir os crops exatos de cada câmera (`x:y:w:h`), garantindo margem anterior (`3s–5s`) e posterior (`2,5s–4s`).

2. **Escrever `editorial_spec.json` e montar o projeto (`editorial`):**
   ```bash
   python "<SKILL_DIR>/scripts/cutter_pipeline.py" editorial \
     --spec "edicao/hf_<slug>/editorial_spec.json" \
     --saida-dir "edicao/hf_<slug>"
   ```

3. **Validar, inspecionar frames e renderizar:**
   Dentro de `edicao/hf_<slug>`, com `HYPERFRAMES_BROWSER_PATH` configurado:
   ```bash
   <HF_CLI> check --json
   <HF_CLI> snapshot --at 0.8,5.5,23.5,33.0,46.0,52.5,65.0
   ```
   Abra o contact sheet gerado, confira ausência de cortes no rosto/legendas e renderize:
   ```bash
   <HF_CLI> render --quality delivery -o "cortes/<origem>/<slug>.mp4"
   ```

4. **Validar `.mp4` e gerar `.txt` de SEO:**
   Confira `ffprobe` + `volumedetect` no arquivo final e gere `cortes/<origem>/<slug>.txt` com `cutter_pipeline.py seo-txt` (ou adaptando às regras de campanhas como Viewx quando aplicável).


---

## 6. Remoção de Pausas de Fala (`pause_removal`) e Micro Zoom-In / Zoom-Out (`micro_zooms`)

Inspirado em edições de altíssima retenção estilo TikTok (`@investidor.anonimo07`), o Modo 3 suporta nativamente no `editorial_spec.json`:

### 6.1 Remoção Automática de Pausas (`pause_removal`)
Quando ativado, o motor analisa o `transcript` palavra-a-palavra e divide segmentos contínuos nos intervalos onde o silêncio entre palavras atingir `min_gap`:

```json
"pause_removal": {
  "enabled": true,
  "min_gap": 0.28,
  "pad_before": 0.08,
  "pad_after": 0.08,
  "min_chunk": 0.55,
  "alternate_jump_cut": true,
  "jump_scale": 1.07,
  "afade_edges": true
}
```

- **Segurança acústica:** cada corte recebe micro-fade de entrada/saída (`12–14ms`) para zero estalos de áudio.
- **Anti-jump-cut estranho:** com `"alternate_jump_cut": true`, cortes consecutivos no mesmo ângulo alternam sutilmente `1.00 <-> 1.07` (ou você pode usar `"remove_pauses": false` em segmentos curtos / Cold Open).
- **Âncora na fonte (`src_at` / `src_end_at`):** overlays (`splits_broll`, `brolls_fullscreen`, `memes`, `callouts`, `audio` e `micro_zooms`) podem usar `"src_at": "00:42.5"` no lugar de `"start"` — o pipeline converte automaticamente para o segundo exato na timeline já compactada!

### 6.2 Micro Zoom-In / Zoom-Out em Momentos Específicos (`micro_zooms`)
Permite aplicar pulsos cirúrgicos de escala ancorados na altura dos olhos (`transform-origin: 50% 34%`) dentro de qualquer segmento em momentos de ênfase, ironia ou punchline:

```json
"micro_zooms": [
  { "src_at": "01:43:10.0", "type": "pulse", "scale": 1.13, "in_dur": 0.34, "hold_dur": 0.30, "out_dur": 0.40 },
  { "src_at": "01:43:18.5", "type": "ramp_in", "scale": 1.16, "duration": 1.05 },
  { "src_at": "01:43:19.6", "type": "out", "scale": 1.00, "duration": 0.35 }
]
```

- Tipos aceitos: `"pulse"` / `"punch"` (empurra e volta suave), `"in"`, `"ramp_in"` (push progressivo até o clímax), `"out"` (retorno limpo para plano aberto), `"snap_in"` e `"snap_out"`.
- Também aceita `"micro_zooms": [...]` diretamente dentro de um objeto de `segments` (com `"offset"` relativo ao início do segmento, `"start"` ou `"src_at"`).


### 6.3 Tela Dividida Sem Corte de Rosto (`auto_split_bottom`) e Contact Sheet de Revisão
- **Regra obrigatória:** O motor aciona `auto_split_bottom: true` por padrão — sempre que `cold_open_split`, `splits_broll` ou `memes` (`mode: "split_top"`) estiver ativo sobre um segmento `full`, o pipeline fatia automaticamente o segmento naquela janela para `layout: "split_bottom"` usando o crop configurado (`split_crop` ou `split_bottom`), exibindo o rosto inteiro na metade inferior (`y=880..1920`) sem jamais ser cortado pela barra divisória.
- **Preservação do assunto no B-roll (`fit_mode`):** Utilize `"fit_mode": "blur_pad"` em B-rolls/memes horizontais quando o enquadramento `"cover"` cortar bordas importantes do assunto.
- **Suporte a Emojis:** As classes `.hook-l1` e `.hook-l2` do Cold Open incluem `'Segoe UI Emoji', 'Apple Color Emoji'` para renderização nativa de emojis em ganchos.
- **Contact Sheet completo:** Ao final da renderização de testes/cortes para revisão, gere e preserve uma contact sheet cobrindo 100% da duração do vídeo (ex.: `<slug>-sheet.jpg` com `fps=1/2`) junto ao `.mp4`.


## Variante Visual: Moldura Quadrada Arredondada + Gancho Persistente (`frame_style: "square_rounded"`)

Quando o corte pedir formato quadrado centralizado com bordas arredondadas sobre fundo preto (`#000000`) e gancho fixo acima do vídeo durante toda a duração:

- `"frame_style": "square_rounded"` (padrão continua `"vertical"`):
  - `"square_size": 1020`, `"square_top": 445`, `"square_radius": 72` (centralizado horizontalmente em `1080px`, mantendo `square_left: 30` por padrão).
  - `#square-stage` em `index.html` e `#sq-mask` em `splits_broll`, `brolls_fullscreen` e `memes` aplicam `border-radius` + `overflow: hidden` automaticamente nas mesmas dimensões.
  - `split_bottom` ocupa metade inferior do quadrado (`square_size x (square_size - square_size // 2)`) e `splits_broll` ocupa metade superior (`square_size x (square_size // 2)`), preservando zero sobreposição de rostos.
- `"persistent_hook"`:
  - `{"line1": "...", "line2": "...", "y": 150, "width": 940}` (opcional `start`, `duration`, `font_size1`, `font_size2`).
  - Renderiza `compositions/persistent-hook.html` (`z-index: 22`) na área preta superior (fora do quadrado) durante todo o vídeo (`0` até `total_dur`), usando `data-layout-allow-safe-zone`.
- `"captions_y"`: padrão ajustado para `1545` no modo `"square_rounded"`, posicionando as legendas na faixa preta inferior logo abaixo do quadrado sem conflitar com o vídeo nem com barras dos apps.
- `"broll_full_canvas": true` (ou `"full_canvas": true` por item em `brolls_fullscreen`): quando ativo junto de `"frame_style": "square_rounded"`, faz o B-roll ocupar a tela vertical completa (`1080×1920`, `z-index: 23`) cobrindo as faixas pretas e pausando/fatiando automaticamente o `persistent_hook` durante o B-roll (mantendo apenas as legendas em `z-index: 25`), retornando ao quadrado arredondado + gancho assim que volta para o falante.
