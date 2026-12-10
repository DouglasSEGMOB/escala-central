# Escala da Central (site)

Site estático, só leitura, com a escala da Central de Agendamento por posição (P1 a P10). Não tem nomes de pessoas.

## Arquivos

- `index.html`: o site.
- `escala.json`: os dados da escala (gerados pelo painel da coordenação no Claude).
- `logo.png`: logo SegMob.
- `.nojekyll`: faz o GitHub Pages servir os arquivos como estão.

## Publicar pela primeira vez

1. No GitHub, crie um repositório (por exemplo `escala-central`).
2. Envie os 4 arquivos desta pasta para a raiz do repositório (botão "Add file" > "Upload files").
3. Em Settings > Pages, escolha "Deploy from a branch", branch `main`, pasta `/ (root)`, e salve.
4. Em 1 a 2 minutos o site fica em `https://<usuario>.github.io/escala-central/`.

Link de cada posição para enviar ao operador: `https://<usuario>.github.io/escala-central/#P3` (troque P3 pela posição).

## Atualizar a escala

1. No painel da coordenação (Claude), aba "Equipe e posições", clique em "Exportar para o site (escala.json)".
2. No GitHub, abra o repositório, "Add file" > "Upload files", envie o novo `escala.json` (substitui o anterior) e confirme o commit.
3. O site atualiza sozinho em 1 a 2 minutos. O rodapé mostra a data e a hora da escala publicada.

Atualize sempre que mudar posição, férias, sábado ou folga fixa.

## Atenção

- No GitHub Pages comum, o site é público: qualquer pessoa com o link consegue abrir. Por isso ele mostra só posições, sem nomes, e tem `noindex` para não aparecer em buscadores.
- Quem ocupa cada posição a coordenação informa diretamente ao operador.
- Proposta sujeita a validação do jurídico/RH.
