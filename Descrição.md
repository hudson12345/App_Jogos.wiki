#  Tela - Detalhes do Jogo

![Tela Detalhes do Jogo](https://drive.google.com/uc?export=view&id=1j67-nIcVOIsh3wvwkBJyV0Rgl5Xb7787)

##  Funcionalidades  
A tela mostra informações completas do jogo escolhido, permitindo que o usuário:  
- Veja o **nome**, **sinopse** e **imagem de capa**  
- Acesse dados como **gênero do jogo**, **empresa** e **data de lançamento**  
- Abra o **trailer do jogo** em um link externo  
- Navegue para a aba de **galeria de imagens** do jogo  

---

##  Estrutura da Interface

###  AppBar  
- Mostra o título da tela (`Segunda Tela`)

###  Conteúdo Principal (Column)
- **Nome do jogo** 
- **Data de lançamento**
- **Empresa desenvolvedora**  
- **Gênero**  
- **Sinopse** descritiva  
- **Imagem do jogo** (`Image.asset`)  
- **Botão "Trailer!"** que abre o link externo usando `url_launcher`  
- **Botão "Galeria!"** que redireciona para uma nova tela com as imagens do jogo  

---

##  Principais Widgets Utilizados

| Widget           | Função                                                                 |
|------------------|------------------------------------------------------------------------|
| `Scaffold`       | Estrutura base da tela                                                 |
| `AppBar`         | Barra superior com título                                              |
| `Center`         | Centraliza o conteúdo na tela                                          |
| `Column`         | Organiza os widgets verticalmente                                      |
| `Text`           | Exibe o nome, data, empresa, gênero e sinopse                          |
| `Divider`        | Separa visualmente as seções da tela                                   |
| `Image.asset`    | Mostra a imagem de capa do jogo a partir dos arquivos locais           |
| `ElevatedButton` | Permite abrir o trailer ou navegar para a galeria                      |
| `Navigator.push` | Realiza a navegação para a tela de galeria                             |
| `url_launcher`   | Abre o trailer do jogo em uma nova aba do navegador                    |