# Diário da Calma — página de vendas (GitHub Pages)

Página em imagens profissionais empilhadas (7 seções; ~280 KB em telas comuns,
~680 KB em telas retina, carregamento preguiçoso abaixo da primeira seção),
venda direta sem gratuito: completo R$27 no Pix / R$37 no cartão,
garantia de 7 dias, aviso de que não é terapia.

## Estrutura
```
index.html                  ← página inteira (edite só a CONFIGURAÇÃO no topo)
assets/
  secao-01-hero.webp
  secao-02-dor.webp
  secao-03-mecanismo-pagina-guiada.webp
  secao-04-progressao-4-semanas.webp
  secao-05-pilha-de-valor.webp
  secao-06-preco-e-garantia.webp
  secao-07-faq-e-aviso.webp
  *-540.webp                ← versões leves para telas comuns (srcset)
  capa-compartilhamento.jpg ← imagem que aparece ao compartilhar o link
```

## Antes de publicar (2 linhas no index.html)
No bloco `CONFIGURAÇÃO`, no topo do `index.html`:
1. `CHECKOUT_URL` — cole o link de checkout do gateway. Os 4 botões verdes
   da página passam a apontar para ele (enquanto estiver o texto de exemplo,
   o clique mostra um aviso e não vende).
2. `PIXEL_ID` — cole o ID do pixel da Meta quando a Metinha mandar.
   O PageView dispara sozinho e o clique no botão dispara InitiateCheckout.
   (O evento de Compra é configurado no gateway, só com pagamento confirmado.)

## Publicar no GitHub Pages
1. Crie um repositório novo no GitHub (ex.: `diario-da-calma`).
2. Envie o conteúdo desta pasta para a raiz do repositório
   (o `index.html` precisa ficar na raiz, junto da pasta `assets/`).
3. No repositório: **Settings → Pages → Build and deployment**:
   Source = *Deploy from a branch*, Branch = `main`, pasta = `/ (root)`. Salve.
4. Em 1–2 minutos a página fica no ar em
   `https://SEU-USUARIO.github.io/diario-da-calma/`
5. Domínio próprio (opcional): Settings → Pages → Custom domain,
   e aponte o DNS do domínio conforme as instruções do GitHub.

## Observações
- Não renomeie os arquivos de `assets/` sem atualizar o `index.html`.
- As áreas clicáveis dos botões ficam sobre os botões desenhados nas imagens
  (classes `.cta-hero`, `.cta-pilha`, `.cta-preco`, `.cta-faq` no CSS).
- Criativos ficam por último, do zero, já em venda direta (decisão do dono).
