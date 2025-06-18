
#  Tela - Galeria de Imagens

##  Funcionalidades  
Esta tela exibe uma galeria com imagens adicionais do jogo selecionado.  
O usuário pode:  
- Visualizar até 3 imagens relacionadas ao jogo  
- Navegar de forma simples pelo conteúdo visual, mantendo o foco na arte/estética do jogo  

---

##  Estrutura de Interface

###  AppBar  
- Título fixo: `Galeria de Imagens`  
- Cor de fundo personalizada (`roxo`) para manter a identidade visual do app

###  Conteúdo Principal (Column)
- As imagens são exibidas uma abaixo da outra  
- Cada imagem possui largura e altura fixas (300x200)  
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
| `ModalRoute`     | Recupera os dados do jogo passado como argumento de rota               |