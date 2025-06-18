#  Tela - Home (Lista de Jogos)

![Descrição da imagem](https://drive.google.com/uc?export=view&id=1acg4sePFG9-kcC-1UFSUmu012TZvnoZ9)

##  Função

Essa é a primeira tela do app, onde o usuário encontra uma **lista de jogos**. dando para **navegar entre os cards** e, ao tocar em algum deles, o app leva para uma nova tela com **detalhes daquele jogo**: trailer, descrição, imagens...

---

##  Organização da tela

###  Barra Superior (AppBar)
- Mostra o título "**App Jogos**", centralizado.
- Tem um fundo roxo.

###  Lista de Jogos
Cada jogo aparece num **card**, com:

- Uma imagem de capa (em formato circular)
- O nome do jogo em destaque
- O nome da empresa que produziu o jogo
- Um toque no card abre a página com todos os detalhes

---

##  principais widgets usados para montar a interface no Flutter:

| Widget             | Função                                                        |
|--------------------|---------------------------------------------------------------|
| `MaterialApp`       | É a base da aplicação Flutter                                |
| `Scaffold`          | Estrutura geral da tela                                      |
| `AppBar`            | A barra no topo com o título do app                          |
| `Center`            | Centraliza os elementos na tela                              |
| `Column`            | Organiza os elementos verticalmente                          |
| `Expanded`          | Faz a lista ocupar o espaço necessário                       |
| `ListView.builder`  | Cria a lista de forma dinâmica com base nos dados dos jogos  |
| `Card`              | cria um card para organização de cada item                   |
| `ListTile`          | Estrutura de cada item (imagem, textos, ação ao clicar)      |
| `CircleAvatar`      | Mostra a imagem do jogo em formato circular                  |
| `Navigator.push`    | Leva para a próxima tela quando o usuário toca em um card    |
