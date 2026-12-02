# Animemon

Fã-site não oficial do jogo **ANIMEMON** (Roblox): Animedex com onde pegar cada Animemon, mapas, guia de progressão, golpes, itens, tabela de tipos, chefes e raids, lojas, coleção pessoal e um board estilo Trello (só leitura).

- 5 idiomas: português, inglês, espanhol, francês e alemão
- Site estático em um único `index.html` (sem build)
- Fotos dos Animemons em `img/<nome>.webp`

## Publicar
Importe este repositório na Vercel (framework: **Other**, sem comando de build). Cada push na branch `main` publica de novo.


## Board
O board é só para ver: visitantes não conseguem criar, mover nem apagar cartões. Os cartões de tarefa ficam na lista `SEED` dentro do `index.html` (formato `["coluna","título","descrição","etiqueta"]`, colunas `backlog`, `afazer`, `fazendo`, `testando`, `feito`). Os cartões dos Animemons são gerados sozinhos a partir dos dados.
