
#  Tela - Galeria de Imagens

![Tela Galeria de Imagens](https://drive.google.com/uc?export=view&id=1Mas0c-D2FketsDWbNEaaI36hbdyjpGHv)

##  Funcionalidades  
Essa tela mostra uma galeria com imagens adicionais do jogo escolhido.  
O usuário pode:  
- Visualizar até 3 imagens relacionadas ao jogo  

---

##  Estrutura da Interface

###  AppBar  
- Título fixo: `Galeria de Imagens`  
- Cor de fundo personalizada (`roxo`)

###  Conteúdo Principal (Column)
- As imagens são exibidas uma abaixo da outra
- Há `Dividers` entre as imagens para separação visual  

---

##  Principais Widgets Utilizados

| Widget           | Função                                                                 |
|------------------|------------------------------------------------------------------------|
| `Scaffold`       | Estrutura base da tela                                                 |
| `AppBar`         | Barra superior com título e cor personalizada                          |
| `Center`         | Centraliza o conteúdo                                                  |
| `Column`         | Organiza as imagens verticalmente                                      |
| `Image.asset`    | Exibe imagens da galeria a partir do caminho local fornecido pelo jogo |
| `Divider`        | Separa visualmente cada imagem na tela                                 |