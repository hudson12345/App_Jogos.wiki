
# 🎮 Tela - Lista de Jogos

## 📲 Funcionalidades
A tela **"Jogos"** do app permite com que o usuário:
- Visualize uma **lista de jogos**.
- Acessar mais detalhes de cada jogo clicando no card.

---

## 🧱 Estrutura de Interface

### 🔹 AppBar
- Título: "Jogos"

### 🎮 Lista de Jogos
Cada item da lista inclui:
- Uma **imagem de capa**
- Nome do jogo
- Ícone de seta para mais detalhes

---

## 💡 Principais Widgets Utilizados

| Widget                  | Finalidade                                                                 |
|--------------------------|---------------------------------------------------------------------------|
| `Scaffold`              | Estrutura base da tela                                                     |
| `AppBar`                | Título "Jogos"                                                             |
| `Card`                  | Cada jogo é exibido em um card com sombra e bordas arredondadas            |
| `Row`                   | Organiza a imagem, informações e o ícone de seta na horizontal             |
| `Column`                | Organiza textos verticalmente dentro de cada item                          |
| `Image.network`         | Mostra a imagem de capa do jogo                                            |
| `Text`                  | Mostra o título do jogo                                                    |
| `Icon`                  | Ícone de seta para a próxima aba que detalha o jogo                        |