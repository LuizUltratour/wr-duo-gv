# Galeria Moderna — Calper

Galeria de imagens para injeção via script no 3DVista, hospedada no AWS S3.

## Arquivos

| Arquivo | Descrição |
|---------|-----------|
| `index.html` | Galeria completa (auto-suficiente, vai dentro do iframe) |
| `inject.js`  | Script leve que cria o overlay no 3DVista |
| `assets/`    | Pasta com todas as imagens organizadas por categoria |

---

## Estrutura de pastas (`assets/`)

```
assets/
├── fachada/
├── areas-comuns/
├── apartamentos/
│   ├── garden-studio/
│   ├── studio-design/
│   └── studio-duplex/
└── plantas/
    ├── garden-studio/
    ├── studio-design/
    └── studio-duplex/
        ├── 1/   ← tipologia 1 (Pavimento Inferior + Superior)
        ├── 2/
        ├── 3/
        ├── 4/
        ├── 5/
        └── 6/
```

---

## Como funciona

### Dois modos de galeria

A galeria aceita um parâmetro `?mode=` na URL:

| Modo | URL | O que exibe |
|------|-----|-------------|
| `imagens` | `index.html?mode=imagens` | Fachada, Áreas Comuns, Apartamentos |
| `plantas` | `index.html?mode=plantas` | Garden Studio, Studio Design, Studio Duplex (plantas) |
| `all` | `index.html` | Tudo (uso local / testes) |

### Filtros

- **Modo imagens**: filtros principais = Fachada, Áreas Comuns, Apartamentos. Apartamentos tem sub-filtros por tipologia.
- **Modo plantas**: filtros principais = Garden Studio, Studio Design, Studio Duplex. Cada filtro mostra as plantas daquela tipologia.
- Sem botão "Todos" — galeria já abre filtrada (Fachada para imagens, Garden Studio para plantas).

### Card duplex (Studio Duplex)

Cards de plantas Studio Duplex usam `type: 'cobertura-plan'`:
- Abas **Pavimento Inferior / Pavimento Superior** para alternar
- Label flutuante sobre a imagem indicando o pavimento
- Botão **"Ver ambos os pavimentos"** abre lightbox lado a lado

### Lightbox

- Navegação por setas (desktop) ou swipe horizontal (mobile/touch)
- Tecla `Esc` fecha; setas do teclado navegam
- Dual-view no mobile empilha verticalmente

### Responsividade

| Tela | Colunas na grade |
|------|-----------------|
| > 1100px | 4 colunas |
| 701–1100px | 3 colunas |
| 421–700px | 2 colunas |
| ≤ 420px | 1 coluna |

---

## Configurar as imagens

Abra `index.html` e edite o objeto `GALLERY_CONFIG.items`.

```js
{ id:1, type:'image', category:'fachada', title:'Fachada Principal',
  src: 'assets/fachada/NOME-DO-ARQUIVO.jpg' },
```

Para plantas com dois pavimentos:

```js
{ id:30, type:'cobertura-plan', category:'plantas', subCategory:'pl-studio-duplex',
  title:'Studio Duplex', area:'', floors:[
    { label:'Pavimento Inferior', src:'assets/plantas/studio-duplex/1/PAVIMENTO INFERIOR.jpg' },
    { label:'Pavimento Superior', src:'assets/plantas/studio-duplex/1/PAVIMENTO SUPERIOR.jpg' },
]},
```

---

## Deploy na AWS S3

### URL do bucket

```
s3://skylineip/Tour Virtual/sas-calper/ferramentas/modern-galery-feel/
```

### Upload completo (primeira vez)

```bash
aws s3 sync . "s3://skylineip/Tour Virtual/sas-calper/ferramentas/modern-galery-feel/" \
  --exclude ".git/*" --exclude "*.md" \
  --content-type "text/html" --include "*.html"

aws s3 sync assets/ "s3://skylineip/Tour Virtual/sas-calper/ferramentas/modern-galery-feel/assets/"
```

### Atualizar só os arquivos principais

```bash
aws s3 cp index.html "s3://skylineip/Tour Virtual/sas-calper/ferramentas/modern-galery-feel/index.html" \
  --content-type "text/html"

aws s3 cp inject.js "s3://skylineip/Tour Virtual/sas-calper/ferramentas/modern-galery-feel/inject.js" \
  --content-type "application/javascript"
```

### URLs resultantes

```
https://skylineip.s3.amazonaws.com/Tour%20Virtual/sas-calper/ferramentas/modern-galery-feel/index.html
https://skylineip.s3.amazonaws.com/Tour%20Virtual/sas-calper/ferramentas/modern-galery-feel/inject.js
```

---

## Integração 3DVista

### Passo 1 — Carregar o script (Custom HTML no Skin Editor)

```html
<script>
(() => {
  const scriptUrl = 'https://skylineip.s3.amazonaws.com/Tour%20Virtual/sas-calper/ferramentas/modern-galery-feel/inject.js';
  if (document.querySelector(`script[src="${scriptUrl}"]`)) return;
  const s = document.createElement('script');
  s.src = scriptUrl;
  document.head.appendChild(s);
})();
</script>
```

### Passo 2 — Acionar a galeria nos hotspots

```js
// Abre galeria de imagens
setTimeout(() => { GaleriaImagens(1); }, 300);

// Fecha galeria de imagens
GaleriaImagens(0);

// Abre galeria de plantas
setTimeout(() => { GaleriaPlantas(1); }, 300);

// Fecha galeria de plantas
GaleriaPlantas(0);
```

> O `setTimeout` garante que o script já foi carregado antes de chamar a função.

---

## Cores e tipografia

| Token | Valor |
|-------|-------|
| Background | `#F1EBE4` |
| Texto / escuro | `#1E1D1B` |
| Acento | `#8B7355` |
| Fonte titulos | Cormorant Garamond |
| Fonte UI | Inter |
