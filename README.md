# Receita · Consulta clínica

App de apoio à consulta (prescrições e medicamentos), feito para o celular. Funciona sem internet depois do primeiro acesso.

> Ferramenta de apoio. Não substitui o julgamento clínico. Confira dose, indicação e contraindicações em fonte atualizada.

## Publicar no GitHub Pages

1. Crie um repositório novo em github.com (no plano gratuito, o Pages exige repositório **público**).
2. Descompacte o pacote e, em **Add file → Upload files**, envie todos os arquivos para a raiz do repositório. Clique em **Commit changes**.
3. Em **Settings → Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
4. Após alguns minutos o endereço aparece nessa mesma página.

## Arquivos

| Arquivo | Função |
|---|---|
| `index.html` | O aplicativo, com a base de dados |
| `manifest.webmanifest` | Nome, cores e ícones |
| `sw.js` | Uso sem internet |
| `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` | Ícones |
| `.nojekyll` | Publica os arquivos sem processamento. Começa com ponto e pode ficar oculto no computador; o app funciona sem ele |

Favoritos, histórico e prescrições salvas ficam apenas no navegador do aparelho.
