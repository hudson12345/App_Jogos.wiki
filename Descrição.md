# 🕹️ Tela - Detalhes do Jogo

## 📲 Funcionalidades  
Esta tela exibe informações completas do jogo selecionado, permitindo que o usuário:  
- Veja o **nome**, **sinopse** e **imagem de capa**  
- Acesse dados como **gênero**, **empresa**, e **data de lançamento**  
- Abra o **trailer do jogo** em um link externo  
- Navegue para a **galeria de imagens** do jogo  

---

## 🧱 Estrutura de Interface

### 🔹 AppBar  
- Exibe o título da tela (`Segunda Tela`) com cor personalizada  

### 🖼️ Conteúdo Principal (Column)
- **Nome do jogo** com destaque  
- **Data de lançamento** formatada como `dd/mm/aaaa`  
- **Empresa desenvolvedora**  
- **Gênero**  
- **Sinopse** descritiva  
- **Imagem do jogo** (`Image.asset`)  
- **Botão "Trailer!"** que abre o link externo usando `url_launcher`  
- **Botão "Galeria!"** que redireciona para uma nova tela com as imagens do jogo  

---

## 💡 Principais Widgets Utilizados

| Widget           | Função                                                                 |
|------------------|------------------------------------------------------------------------|
| `Scaffold`       | Estrutura base da tela                                                 |
| `AppBar`         | Barra superior com título e cor personalizada                          |
| `Center`         | Centraliza o conteúdo na tela                                          |
| `Column`         | Organiza os widgets verticalmente                                      |
| `Text`           | Exibe o nome, data, empresa, gênero e sinopse                          |
| `Divider`        | Separa visualmente as seções da tela                                   |
| `Image.asset`    | Mostra a imagem de capa do jogo a partir dos arquivos locais           |
| `ElevatedButton` | Permite abrir o trailer ou navegar para a galeria                      |
| `Navigator.push` | Realiza a navegação para a tela de galeria                             |
| `url_launcher`   | Abre o trailer do jogo em uma nova aba do navegador                    |