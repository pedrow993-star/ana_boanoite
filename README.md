# Boa noite, Ana ✦

Uma noite estrelada em página única — lua 3D crateirada, milhares de estrelas, estrelas cadentes que cruzam o céu, e a mais doce das bençãos.

## Como visualizar

Abrir o `index.html` direto no navegador (clique duas vezes) já funciona.

## Como hospedar no GitHub Pages

1. Crie um repositório no GitHub (sugestão: `boa-noite-ana`).
2. Faça upload de todos estes arquivos para a raiz do repositório:
   - `index.html`
   - `robots.txt`
   - `sitemap.xml`
   - `.nojekyll`
   - `README.md`
3. Vá em **Settings → Pages**.
4. Em **Source**, escolha o branch `main` e a pasta `/ (root)`. Salve.
5. Aguarde 1–2 minutos. O site estará no ar em:
   `https://SEU-USUARIO.github.io/boa-noite-ana/`
6. Edite `robots.txt` e `sitemap.xml` substituindo `SEU-USUARIO` pelo seu usuário do GitHub.

## Como personalizar

Tudo está em `index.html` (arquivo único).

- **Nome "Ana"**: procure por `<p class="name">Ana.</p>`
- **Saudação "boa noite,"**: classe `greeting`
- **Bênção "dorme com Deus"**: classe `blessing`
- **Assinatura "que os anjos guardem o seu sono"**: classe `signature`
- **Eyebrow "para Ana com carinho"**: classe `eyebrow`
- **Título "uma noite estrelada"**: classe `top-title`
- **Cores das estrelas**: array `starPalette` no `<script>`
- **Quantidade de estrelas**: variável `STAR_COUNT` (padrão `4500`)
- **Posição da lua**: `moonGroup.position.set(3.4, 1.6, -1.5)` — ajuste x/y/z
- **Tamanho da lua**: `new THREE.SphereGeometry(1.7, ...)` — primeiro número é o raio
- **Frequência das estrelas cadentes**: `nextSpawn = 3 + Math.random() * 5` (em segundos)

## Interação

- **Movimento do mouse / dedo**: paralaxe sutil — o céu se move com você.
- **Toque ou clique** em qualquer lugar: nasce uma estrela cadente que cruza o céu até o seu ponto, e um pequeno brilho de estrelas se espalha — um pedido às estrelas.
- **Estrelas cadentes automáticas**: cruzam o céu sozinhas a cada 3–8 segundos.

## Tecnologias

- HTML / CSS / JavaScript puros.
- Three.js via CDN (sem build, sem dependências locais).
- Fontes: Italiana + EB Garamond (Google Fonts).
- Lua, halo, textura de estrelas e rastro: tudo gerado proceduralmente em canvas.

---

✦
