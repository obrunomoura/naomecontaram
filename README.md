# naomecontaram.com.br

Site do **Não Me Contaram** — *mas eu te conto!*

Página de links (estilo linktree) com as redes e o grupo de promoções. HTML e CSS puros, sem build, hospedado no **Cloudflare Pages**.

## Estrutura

```
public/            # tudo que vai pro ar (diretório de saída no Cloudflare Pages)
  index.html       # página principal (CSS embutido)
  404.html         # página de erro
  _redirects       # links curtos: /youtube, /instagram, /tiktok, /whatsapp, /grupo...
  _headers         # cache e cabeçalhos de segurança
  *.webp|png|ico   # logo, favicons e imagem de compartilhamento (og-image.jpg)
  fredoka-latin.woff2  # fonte Fredoka (auto-hospedada, licença OFL)
brand/             # arquivos originais da identidade visual
```

## Como editar um link

1. Abra `public/index.html` e troque o `href` do card.
2. Se for o convite do grupo do WhatsApp, troque também em `public/_redirects`.
3. Faça commit na branch `main`: o Cloudflare publica sozinho em ~30 segundos.

## Links curtos

| Caminho | Destino |
|---|---|
| `/whatsapp`, `/grupo`, `/promocoes` | Grupo de promoções no WhatsApp |
| `/telegram` | Canal de ofertas no Telegram |
| `/canal` | Canal de ofertas no WhatsApp |

## Links de entrada (para métricas)

Cada rede usa um link próprio que abre a mesma página. No Web Analytics,
o relatório **Paths** mostra quantas visitas vieram de cada um.

| Onde colocar | Link |
|---|---|
| Bio do Instagram | `naomecontaram.com.br/ig` |
| Bio do TikTok | `naomecontaram.com.br/tt` |
| Links do canal no YouTube | `naomecontaram.com.br/yt` |
| Descrição dos vídeos do YouTube | `naomecontaram.com.br/vd` |
| Descrição do grupo do WhatsApp | `naomecontaram.com.br/wa` |
| Descrição do canal do Telegram | `naomecontaram.com.br/tg` |

No Instagram e nos links do canal do YouTube, use o campo **Título** do link
com o texto `naomecontaram.com.br`: assim o caminho fica invisível no perfil.

## Deploy

- Cloudflare Pages conectado a este repositório, branch `main`.
- Build command: *(vazio)* · Output directory: `public`
- Analytics: Cloudflare Web Analytics (sem cookies).

## Cores

| | |
|---|---|
| Roxo (fundo) | `#2A124E` |
| Rosa | `#FA307A` |
| Amarelo | `#F5B02F` |
| Branco | `#FDFDFD` |
