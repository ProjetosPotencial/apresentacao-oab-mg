# OAB/MG · Plataforma de Parcelamento de Guias e Custas

Apresentação institucional (white-label) da **Parcele Aqui** para a **OAB/MG** — proposta de parceria para parcelamento de guias e custas.

Site **100% estático**, em um único `index.html` autocontido: favicon, logo da OAB (base64) e símbolo/logotipo Parcele Aqui (SVG) estão embutidos no próprio arquivo. As fontes (Kufam + DM Sans) vêm do Google Fonts via CDN. **Não há build** — o Vercel serve direto.

## Estrutura

```
oabmg-parcele-aqui/
├── index.html      # a apresentação (tudo embutido)
├── vercel.json     # headers de segurança + cleanUrls
├── .gitignore
└── README.md
```

## Subir para o Git

```bash
cd oabmg-parcele-aqui
git init
git add .
git commit -m "OAB/MG · apresentação Parcele Aqui"
git branch -M main
git remote add origin git@github.com:SEU_USUARIO/oabmg-parcele-aqui.git
git push -u origin main
```

## Deploy no Vercel

### Opção A — Dashboard (recomendado)
1. Acesse https://vercel.com/new
2. **Import** o repositório do GitHub.
3. Framework Preset: **Other** (deixe como detectado — é estático, sem build).
4. Build Command / Output Directory: deixe **em branco** (raiz).
5. **Deploy**. O `index.html` será servido em `/`.

### Opção B — Vercel CLI
```bash
npm i -g vercel
cd oabmg-parcele-aqui
vercel          # preview
vercel --prod   # produção
```

## Domínio personalizado

No projeto do Vercel → **Settings → Domains**, adicione por exemplo:

```
oabmg.parceleaqui.com.br
```

e crie no DNS um **CNAME** apontando para `cname.vercel-dns.com` (ou siga as instruções exibidas pelo Vercel para o registro escolhido).

## Editar conteúdo

Todo o conteúdo, estilos e scripts estão em `index.html`. Para trocar textos, números do simulador ou seções, edite diretamente esse arquivo e faça novo commit — o Vercel publica automaticamente a cada push na branch `main`.
