# Escala da Central (site)

Site da escala da Central de Agendamento. Público e sem nomes: cada pessoa aparece com um código (OP01, OP02...).

## Páginas

- `index.html`: o site (Hoje, Semana, Minha escala). Link de cada operador: `.../escala-central/#OP03`.
- `editar.html`: página da coordenação. Quem começa em cada posição, revezamento, folga fixa, suporte, quem não pode faltar junto, férias, ajustes de sábado e feriados. Botão "Salvar no site".

## Arquivos

- `config.json`: a configuração da escala (gerada pela página editar.html).
- `engine.js`: o cálculo da escala (rodízio de sábado, folgas, feriados, revezamento).
- `logo.png`: logo SegMob.

## Nomes

Os nomes ficam só no navegador da coordenação (lista `equipe-nomes.json`, guardada fora do GitHub). Nunca envie esse arquivo para este repositório.

## Salvar

- Com chave de acesso (token fine-grained só deste repositório, permissão Contents: Read and write): botão "Salvar no site".
- Sem chave: "Copiar config.json", abrir o config.json no GitHub, lápis, colar e "Commit changes".

O site atualiza em 1 a 2 minutos.
