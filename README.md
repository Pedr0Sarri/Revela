# Revela — editor de fotos (PWA)

Editor de fotos simples, instalável no celular e que funciona offline. A foto nunca sai do aparelho: todo o processamento é feito no navegador, com Canvas.

**Recursos:** exposição, contraste, realces, sombras, temperatura, matiz, saturação, desbotar, vinheta e granulação. Também tem 8 filtros prontos, girar e espelhar, comparação com o original (segurar o botão) e exportação em JPG de até 4096 px, com compartilhamento nativo no celular.

## Estrutura

```
index.html            app inteiro (HTML + CSS + JS, sem dependências)
manifest.webmanifest  nome, ícones e modo "standalone" do app
sw.js                 service worker (cache offline)
icons/                ícones 192, 512, apple-touch e favicon
```

## Publicar no GitHub Pages

1. Crie um repositório público no GitHub, por exemplo `revela`.
2. Envie os arquivos desta pasta para a raiz do repositório:
   ```bash
   git init
   git add .
   git commit -m "Revela: editor de fotos PWA"
   git branch -M main
   git remote add origin https://github.com/Pedr0Sarri/revela.git
   git push -u origin main
   ```
3. No repositório, vá em **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**.
4. Em cerca de 1 minuto o app fica em `https://pedr0sarri.github.io/revela/`.

## Instalar no celular

- **Android (Chrome):** abra o link e toque em **Instalar** (no app ou no menu ⋮ → "Instalar app").
- **iPhone (Safari):** Compartilhar → **Adicionar à Tela de Início**.

## Atualizar

Depois de mudar qualquer arquivo, troque `CACHE = 'revela-v1'` em `sw.js` (por exemplo, para `v2`) antes do push. Assim os celulares que já instalaram baixam a versão nova.

## Testar localmente

```bash
python3 -m http.server 8000   # abra http://localhost:8000
```
O service worker só é ativado em HTTPS (o GitHub Pages já usa HTTPS).
