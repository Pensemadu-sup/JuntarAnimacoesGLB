# Juntar animações de GLB

Ferramenta de uma página só que junta todas as animações de um arquivo `.glb` em um clipe só.
Útil para o `<model-viewer>`, que toca uma animação por vez.

Tudo roda no navegador: o arquivo não é enviado para nenhum servidor.

## Como usar
1. Abra a página (ou o `index.html`).
2. Arraste o `.glb` que tem mais de uma animação.
3. Confira o resumo, escolha o nome do clipe e clique em **Baixar GLB com 1 animação**.

## Publicar no GitHub Pages
1. Suba o `index.html` e o `README.md` na raiz do repositório.
2. Em **Settings > Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. O site fica em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Observações
- O modelo (malhas, materiais, texturas) não é alterado, só a lista de animações.
- Se duas animações mexerem na mesma peça do mesmo jeito (mesma propriedade), vale a primeira.
- Cada animação mantém o seu próprio tempo. Para uma começar depois da outra, ajuste os quadros-chave no Blender.
