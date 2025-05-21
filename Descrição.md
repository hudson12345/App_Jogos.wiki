# 🕹️ Tela - Detalhes do Jogo

## 📲 Funcionalidades
A tela de detalhes mostra as informações completas sobre o jogo selecionado da lista. O usuário pode:
- Ver imagem e sinopse do jogo
- Ler informações como produtor, gênero, data de lançamento e estúdio
- Ver imagens do jogo
- Acessar os links externos do trailer e do site oficial


---

## 🧱 Estrutura de Interface

### 🔹 AppBar
- Ícone de voltar (`←`) para retornar à lista
- Ícone de menu (`⋮`) para ações extras como favoritar ou compartilhar

### 🖼️ Conteúdo principal
- **Imagem de capa** grande do jogo
- **Título** e **descrição** detalhada
- Informações adicionais:
  - Produção/Desenvolvimento
  - Gênero
  - Lançamento
  - Estúdio
- Lista horixontal de imagens do jogo
- Botões: `Trailer` e `Site Oficial` onde o usuário é redirecionado

---

## 💡 Principais Widgets Utilizados

| Widget                    | Função                                                                 |
|---------------------------|------------------------------------------------------------------------|
| `Scaffold`                | Estrutura da tela                                                      |
| `AppBar`                  | Barra superior com título e ações                                      |
| `Column`                  | Organiza os elementos verticalmente                                    |
| `Card`                    | Destaque visual para o conteúdo principal                              |
| `Image.network`           | Exibe a imagem principal do jogo                                       |
| `Text`                    | Mostra título, descrição e detalhes                                    |
| `Row` + `Image.network`   | Linha com imagens do jogo                                              |
| `ElevatedButton`          | Botões para ações para redirecionar ao trailer ou site oficial         |  