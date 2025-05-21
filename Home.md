# 🏠 Tela Home - Mediaverse

## 📲 Funcionalidades
A tela **Home** é a pagina inicial do app **Mediaverse**, tendo como funcionalidades:
- Mostrar o destaque da semana
- Permitir a navegação para as abas de **Filmes** e **Jogos**

---

## 🧱 Estrutura de Interface

### 📌 Destaques da Semana
- Um **Card** centralizado mostra a imagem e o título do jogo em alta.
- A imagem é carregada com `Image.network`.
- Abaixo da imagem, o título é exibido com `Text`.

### 📂 Navegação por Categoria
- Dois botões (`ElevatedButton.icon`) são usados para navegar entre seções:
  - 🎬 Filmes
  - 🎮 Jogos
- Cada botão contém um ícone e um texto para descrever.

---

## 💡 Principais Widgets Utilizados

| Widget               | Funcionalidade                                                               |
|----------------------|------------------------------------------------------------------------------|
| `Scaffold`           | Base da tela, com suporte a `AppBar` e `Drawer`                              |
| `AppBar`             | Exibe o título da aplicação ("Mediaverse")                                   |
| `Drawer`             | Menu lateral para a navegação                                                |
| `Column`             | Organiza verticalmente os elementos na tela                                  |
| `Card`               | Destaque visual para o conteúdo da semana                                    |
| `Image.network`      | Carrega a imagem de capa do destaque a partir de uma URL                     |
| `Text`               | Mostra o título e a descrição do conteúdo                                    |
| `ElevatedButton.icon`| Botões com ícone e texto, deixando a navegação mais facil para outras seções |
