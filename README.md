# Animemon

Fã-site não oficial do jogo **ANIMEMON** (Roblox): Animedex com onde pegar cada Animemon, mapas, guia de progressão, golpes, itens, tabela de tipos, chefes e raids, lojas, coleção pessoal e uma página de novidades.

- 5 idiomas: português, inglês, espanhol, francês e alemão
- Site estático em um único `index.html` (sem build)
- Fotos dos Animemons em `img/<nome>.webp`

## Publicar
Importe este repositório na Vercel (framework: **Other**, sem comando de build). Cada push na branch `main` publica de novo.


## Novidades (board)
A página Novidades é só para ver: visitantes não conseguem criar, mover nem apagar cartões. Os cartões de conteúdo ficam na lista `SEED` dentro do `index.html`, no formato `["coluna", [título pt,en,es,fr,de], [descrição pt,en,es,fr,de], "Conteúdo"]`. As colunas são `backlog` (Ideias), `afazer` (Em breve), `fazendo` (Em desenvolvimento), `testando` (Em teste) e `feito` (Disponível), e as colunas vazias não aparecem. Os cartões dos Animemons são gerados sozinhos a partir dos dados.
