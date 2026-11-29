# Morada Natalina · natal.moradamansa.com.br

Landing page estática (HTML + CSS + JS, sem framework). O pagamento acontece no checkout da Shopify da Morada Mansa, por link de carrinho (`https://moradamansa.com.br/cart/VARIANT_ID:QTD`).

Arquivos:
- `index.html`: a página. **Tudo que você edita está no bloco `MN_CONFIG`, no topo.**
- `CNAME`: domínio do GitHub Pages (`natal.moradamansa.com.br`).
- `favicon.svg`, `robots.txt`, `sitemap.xml`, `.nojekyll`.

Enquanto um campo tiver `{{...}}`, ele aparece com contorno tracejado e o botão de compra daquele produto fica bloqueado (avisa "produto ainda não configurado").

## O que falta preencher

| O quê | Onde | Observação |
|---|---|---|
| Produtos: nome, descrição, imagem, variantes, preço, variant ID | `MN_CONFIG.produtos` | Preço como número (`89.9`). Produto sem variação: `rotuloVariante: ""` |
| Kits: nome, itens, preço, preço avulso, variant ID | `MN_CONFIG.kits` | Cada kit é um produto próprio na Shopify. `mostrar:false` esconde a seção |
| Frete grátis acima de / prazo de entrega | `MN_CONFIG.frete` | Deixe `gratisAcimaDe: ""` se não houver frete grátis (o aviso some) |
| Máximo de parcelas | `MN_CONFIG.parcelamento` | |
| Data limite para chegar antes do Natal | `MN_CONFIG.natal.dataLimitePedido` | Hoje está `2026-12-15`. **Confirmar** com o prazo real dos fornecedores |
| Texto de segurança do pisca-pisca | procure `{{TEXTO_SEGURANCA_PISCA}}` | Ex.: certificação Inmetro, bivolt. Só o que for verdade |
| Resposta da voltagem | `MN_CONFIG.faq` (`{{RESPOSTA_VOLTAGEM}}`) | |
| Avaliações e fotos | `MN_CONFIG.avaliacoes` | **Só reais.** Até ter, `mostrar:false` |
| Pixel da Meta e GA4 | `MN_CONFIG.rastreio` | Pixel da loja: `1119954317333870`. Depois de preencher, `ativo:true` |
| WhatsApp, razão social, CNPJ, endereço | `MN_CONFIG.loja` | |
| Imagem de compartilhamento | `<meta property="og:image">` no `<head>` | 1200×630 px, URL absoluta |

Como achar o **variant ID**: Admin da Shopify → Produtos → abra o produto → clique na variante; o número no fim da URL (`.../variants/45123456789012`) é o ID. Produto sem variação: o mesmo caminho, na única variante.

## Produtos na Shopify (fora do catálogo da Morada Mansa)

1. Crie os produtos novos da Morada Natalina (não reaproveite os da loja).
2. Deixe-os **ativos no canal Loja virtual** (o link `/cart/` só funciona para produtos disponíveis nesse canal).
3. Para não aparecerem na loja principal: não coloque em coleções nem no menu. Se a sua Shopify mostrar o status **"Não listado"** (Unlisted), use-o: o produto some da busca e das coleções, mas continua comprável pelo link.
4. Cada kit vira um produto próprio, com o preço do kit.

## Publicar no subdomínio (GitHub Pages, grátis)

1. No GitHub (conta `Yato2041`), crie um repositório público, ex.: `morada-natalina`, e envie o conteúdo desta pasta.
2. Repositório → **Settings → Pages** → Source: `Deploy from a branch`, branch `main`, pasta `/ (root)`.
3. Em **Custom domain**, ponha `natal.moradamansa.com.br` (o arquivo `CNAME` já está aqui).
4. Na **Hostinger** → DNS de moradamansa.com.br → adicionar registro:
   `CNAME  natal  yato2041.github.io`  (TTL padrão)
   Não mexa nos registros `@` e `www` (são da Shopify).
5. Espere o DNS propagar (minutos a algumas horas) e marque **Enforce HTTPS** no GitHub Pages.
6. **Não** adicione `natal.moradamansa.com.br` como domínio na Shopify: lá ele redirecionaria para a loja principal.

## Depois de publicar

- Meta → Gerenciador de Eventos → Pixel → Configurações → **Lista de permissão de tráfego**: adicionar `natal.moradamansa.com.br`.
- Teste uma compra com o cupom de R$ 1 (como o teste #1004) para ver o fluxo e o evento Purchase.
- Os anúncios podem apontar para `https://natal.moradamansa.com.br/?utm_source=meta&utm_campaign=...`. A página repassa os `utm_*`, `fbclid` e `gclid` para o checkout, e o pedido sai com o atributo `origem = morada-natalina`.
- Google Search Console: adicionar a propriedade do subdomínio e enviar `sitemap.xml`.

## Editar depois

Abra `index.html`, altere o `MN_CONFIG`, envie para o GitHub (o Pages atualiza em ~1 minuto).
