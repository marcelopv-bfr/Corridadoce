# 🏍️ Corrida Maluca até a Loja de Doces

Jogo arcade PWA (Progressive Web App) instalável no Chrome do tablet.

## Arquivos

- `index.html` — o jogo em si (touch controls + teclado)
- `manifest.json` — metadados do PWA (nome, ícones, cores)
- `sw.js` — service worker (permite jogar offline após instalar)
- `icon-192.png` e `icon-512.png` — ícones do app

## Como hospedar (obrigatório para instalar via Chrome)

O Chrome só permite instalar PWAs servidos via **HTTPS** (ou `localhost`). Não funciona abrindo o `index.html` direto do arquivo. Escolha uma opção:

### Opção 1 — GitHub Pages (grátis, recomendado)
1. Crie um repositório no GitHub (ex: `corrida-maluca`)
2. Faça upload dos 5 arquivos desta pasta
3. Vá em **Settings → Pages**, marque a branch `main` como fonte
4. Aguarde 1–2 minutos e acesse `https://SEU-USUARIO.github.io/corrida-maluca/`

### Opção 2 — Netlify Drop (mais rápido)
1. Acesse https://app.netlify.com/drop
2. Arraste a pasta inteira `corrida-maluca-doces`
3. Copie a URL gerada e abra no tablet

### Opção 3 — Teste local rápido
Abra o terminal na pasta e rode:
```
python3 -m http.server 8000
```
Depois acesse `http://localhost:8000` no navegador do próprio computador.

## Como instalar no tablet (Chrome Android/iPad)

Depois de hospedado com HTTPS:

1. Abra a URL no **Chrome** do tablet
2. Toque no botão verde **📲 Instalar** no canto superior direito
   - Ou use o menu ⋮ do Chrome → **"Instalar app"** / **"Adicionar à tela inicial"**
3. Confirme a instalação
4. Um ícone da moto aparece na tela inicial — abre em tela cheia, funciona offline

**No iPad (Safari):** botão **Compartilhar** → **"Adicionar à Tela de Início"**.

## Controles

- **Touch:** 4 botões redondos na tela (◀ ▶ ▲ ⏸)
- **Teclado (se conectado):** setas ← → ↑ ↓

## Recursos adicionados nesta versão

- ✅ Layout responsivo (tablet retrato ou paisagem)
- ✅ Botões touch grandes (70px) para dedos
- ✅ Bloqueio de scroll/zoom acidental
- ✅ Modo tela cheia quando instalado
- ✅ Funciona offline após primeiro carregamento
- ✅ Ícone personalizado com a moto do Pompom Pudim
