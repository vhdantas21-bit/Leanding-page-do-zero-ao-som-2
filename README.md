# DO ZERO AO SOM — Landing Page

Landing page de vendas do curso de violão para iniciantes **DO ZERO AO SOM** (ACOUSTIC BY).

Página única, estática, sem dependências de build. Fontes (Geist + Manrope) carregadas via Google Fonts.

## Estrutura

```
index.html              → a landing page completa
images/
  logo.png              → logo ACOUSTIC BY (canto superior direito do hero)
  aluno-cutout.png      → foto recortada do violonista (hero)
  metodo-aluno.jpg      → foto da seção "O Método"
  acoustic-by-bg.png    → imagem de fundo da seção "Prova Social"
```

## Publicar no GitHub Pages

1. Crie um repositório e suba estes arquivos na raiz (o `index.html` precisa ficar na raiz).
2. No GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**.
3. Selecione a branch `main` e a pasta `/ (root)`. Salve.
4. Em ~1 minuto a página fica disponível em `https://<seu-usuario>.github.io/<repositorio>/`.

## Rodar localmente

Basta abrir o `index.html` no navegador. Para evitar bloqueios de CORS em alguns navegadores, pode servir com:

```bash
python3 -m http.server
# depois acesse http://localhost:8000
```

## Editar o conteúdo

- **Textos** (benefícios, depoimentos, FAQ): nos arrays `benefits`, `tests` e `faqs` dentro do `<script>` no fim do `index.html`.
- **Preço / oferta**: na seção `#oferta`.
- **Link do botão de compra**: troque o `href="#"` dos botões "QUERO GARANTIR MINHA VAGA" pela URL do seu checkout.
- **Cores da marca**: variáveis CSS `--navy` e `--gold` no topo do `<style>`.
