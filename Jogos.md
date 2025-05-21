# 🎮 Tela - Lista de Jogos

## 📲 Funcionalidades
A tela **"Jogos"** do app permite com que o usuário:
- Visualize uma **lista de jogos** com informações como gênero, data e imagem.
- Pesquise jogos pelo nome (campo de busca no AppBar).
- Acessar mais detalhes de cada jogo clicando no card.

---

## 🧱 Estrutura de Interface

### 🔹 AppBar
- Ícone de voltar (`←`) no canto esquerdo
- Título: "Jogos"
- Ícone de pesquisa (`🔍`) no canto direito

### 🎮 Lista de Jogos
Cada item da lista inclui:
- Uma **imagem de capa**
- Gêneros e data de lançamento
- Nome do jogo
- Ícone de seta para mais detalhes

---

## 💡 Principais Widgets Utilizados

| Widget                  | Finalidade                                                                 |
|--------------------------|---------------------------------------------------------------------------|
| `Scaffold`              | Estrutura base da tela                                                     |
| `AppBar`                | Título "Jogos" com ícones de voltar e pesquisa                             |
| `ListView`              | Lista rolável contendo os jogos                                            |
| `Card`                  | Cada jogo é exibido em um card com sombra e bordas arredondadas            |
| `Row`                   | Organiza a imagem, informações e o ícone de seta na horizontal             |
| `Column`                | Organiza textos verticalmente dentro de cada item                          |
| `Image.network`         | Mostra a imagem de capa do jogo                                            |
| `Text`                  | Mostra título, gênero e data do jogo                                       |
| `Icon`                  | Ícone de seta para a próxima aba que detalha o jogo                        |
