# caioschultz.com.br

Site pessoal de Caio Schultz. HTML e CSS estáticos, sem etapa de build. O Radar (radar.caioschultz.com.br) fica em outro repositório e aqui aparece só como link.

## Estrutura

```
/
├── index.html                  página principal            → /
├── auditoria-com-ia/index.html texto de método             → /auditoria-com-ia/
├── imposto-certo/index.html    calculadora Imposto Certo   → /imposto-certo/
├── tempo-de-execucao/index.html artigo sobre tempo de execução judicial → /tempo-de-execucao/
├── 404.html                    página de erro (usada automaticamente pelo Cloudflare Pages)
├── assets/
│   ├── css/site.css            visual do site: cores, tipografia, topo, cartões e rodapé
│   ├── img/                    favicon e ícones
│   └── og/                     imagens de compartilhamento (1200×630)
├── favicon.ico
├── site.webmanifest
├── robots.txt
├── sitemap.xml
├── _headers                    cabeçalhos de segurança e cache
└── _redirects                  redirecionamentos (endereços .html antigos → URLs limpas)
```

Cada página tem o próprio `<style>` com o que é só dela. A calculadora Imposto Certo tem CSS próprio, com a mesma paleta, e não usa `site.css`.

## Ver no computador

```bash
python3 -m http.server 8000
```

Depois abra http://localhost:8000. A página 404 e os redirecionamentos só funcionam no Cloudflare.

## Publicar no Cloudflare Pages

1. No painel da Cloudflare, abra **Workers & Pages → Create → Pages → Connect to Git** e escolha este repositório.
2. Branch de produção: `main`. Framework preset: **None**. Build command: deixe vazio. Build output directory: `/`.
3. Salve. Cada push no `main` publica o site; cada outro branch ganha um endereço de prévia `*.pages.dev`.

## Ligar o domínio

1. No projeto do Pages, abra **Custom domains → Set up a custom domain** e informe `caioschultz.com.br`. Com o DNS na Cloudflare, o registro é criado sozinho. Se já existir um registro para a raiz do domínio, ele precisa sair antes.
2. Repita para `www.caioschultz.com.br` e crie em **Rules → Redirect Rules** um redirecionamento 301 de `www.caioschultz.com.br/*` para `https://caioschultz.com.br/${1}`.
3. Não mexa no registro `radar`: ele aponta para o projeto do Radar.

## Ao mudar uma página

- Atualize a data em `sitemap.xml`.
- Página nova: crie uma pasta com `index.html`, inclua no `sitemap.xml` e, se for usar o visual do site, ligue `../assets/css/site.css` e as fontes Inter Tight e Inter.
