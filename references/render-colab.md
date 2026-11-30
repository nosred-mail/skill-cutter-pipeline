# Renderização em Nuvem via Google Colab (`render-colab`)

Use este fluxo opcional quando quiser **liberar o seu PC local** durante a renderização pesada (`hyperframes render --quality delivery`) ou rodar transcrição Whisper em GPU na nuvem usando a sua própria conta do **Google Colab** (Free ou Pro).

> **Privacidade e Segurança:** o template [templates/colab_cutter_runner.ipynb](../templates/colab_cutter_runner.ipynb) contém apenas código genérico sem outputs, sem tokens, sem chaves e sem vínculo com nenhuma conta. Cada usuário importa o notebook para a **própria conta Google** e autoriza apenas o **próprio Google Drive** em tempo de execução (`drive.mount('/content/drive')`). **Nunca** salve arquivos `.env`, `cookies.txt` ou credenciais dentro da pasta da skill.

---

## 1. Preparação Única (na sua conta Google)

1. Abra [colab.research.google.com](https://colab.research.google.com) logado na **sua** conta Google.
2. Vá em **Arquivo → Fazer upload de notebook** e envie [templates/colab_cutter_runner.ipynb](../templates/colab_cutter_runner.ipynb).
3. *(Opcional, altamente recomendado)* Instale o **Google Drive para Computador** no Windows/macOS para que a pasta `Meu Drive/CutterColab/` apareça como pasta local no gerenciador de arquivos (ex.: `G:\Meu Drive\CutterColab\`). Assim o agente local pode copiar o `.zip` para `inbox/` e ler o `.mp4` pronto direto de `outbox/` sem upload manual.

---

## 2. Estrutura de Pastas Criada no Seu Google Drive

Ao executar a **Célula 1** no Colab, o notebook cria automaticamente no seu Drive:

```text
MyDrive/CutterColab/
├── inbox/          # Coloque aqui os projetos <slug>.zip para renderizar
│   └── _done/      # Para onde cada .zip é movido após o render concluir
└── outbox/         # Onde saem <slug>.mp4 e <slug>-sheet.jpg prontos
```

---

## 3. Como Empacotar um Projeto HyperFrames para a `inbox/`

Depois de montar e validar o projeto localmente (`edicao/hf_<slug>/`) com `hyperframes check --json` e `snapshot`, gere um `.zip` enxuto **excluindo** a pasta `.hyperframes/` (cache local):

```python
import pathlib, zipfile

proj = pathlib.Path("edicao/hf_<slug>")
out_zip = pathlib.Path("edicao/<slug>.zip")  # ou direto para G:\Meu Drive\CutterColab\inbox\<slug>.zip

with zipfile.ZipFile(out_zip, "w", compression=zipfile.ZIP_DEFLATED) as zf:
    for p in sorted(proj.rglob("*")):
        if not p.is_file():
            continue
        rel = p.relative_to(proj)
        if rel.parts[0] == ".hyperframes":
            continue
        zf.write(p, arcname=str(rel))
```

---

## 4. Executando as Células no Google Colab

1. **Célula 1 — Montar Google Drive e verificar GPU/CPU:** conecta `/content/drive` na **sua** conta e garante a criação de `MyDrive/CutterColab/{inbox,outbox,inbox/_done}`.
2. **Célula 2 — Instalar ambiente:** instala Node 22, FFmpeg, Google Chrome estável + wrapper `--no-sandbox`, `hyperframes@0.9.107`, `yt-dlp`, `faster-whisper` e OpenCV (~1 min por sessão nova).
3. **Célula 3 — Smoke Test *(opcional, apenas na 1ª vez)*:** valida `hyperframes check` e um render vertical de 2s para confirmar que o ambiente está operacional.
4. **Célula 4 — Worker de Render (`inbox/*.zip` → `outbox/`):**
   - Escolha `qualidade` (`delivery`, `looks` ou `draft`) e `workers` (`auto` recomendado).
   - Processa cada `.zip` pendente em `inbox/`, gera `<slug>.mp4` e a grade de conferência `<slug>-sheet.jpg` em `outbox/` e move o `.zip` finalizado para `inbox/_done/`.
5. **Célula 5 — Download + Whisper GPU *(opcional)*:** baixa trechos do YouTube e gera `transcript.json` + `transcript_lines.txt` usando GPU T4/CUDA diretamente em `outbox/<slug_saida>/`.

> **Dica de sessão:** se a VM do Colab desconectar após ficar ociosa, na próxima sessão basta rodar novamente **Célula 1 → Célula 2** e depois **Célula 4**.
