# Chess System Java

Jogo de xadrez para dois jogadores, executado no terminal e desenvolvido em Java com orientação a objetos.

Projeto baseado no curso de Java do professor [Nelio Alves](https://www.udemy.com/user/nelio-alves/).

## Funcionalidades

- Tabuleiro 8x8 exibido no console, com peças brancas e pretas em cores diferentes
- Movimentos de todas as peças: Peão, Torre, Cavalo, Bispo, Rainha e Rei
- Destaque em azul dos movimentos possíveis da peça selecionada
- Controle de turno e de jogador da vez
- Lista de peças capturadas por cor
- Detecção de **xeque** e **xeque-mate**
- Bloqueio de jogadas que deixam o próprio rei em xeque
- Movimentos especiais:
  - **Roque** (lado do rei e lado da rainha)
  - **En passant**
  - **Promoção do peão** (B, N, R ou Q)
- Tratamento de exceções para entradas e jogadas inválidas

## Tecnologias

- Java (JDK XX)
- Programação orientada a objetos
- Console com códigos ANSI para cores

## Estrutura do projeto

```
src/
├── application/          # Interface com o usuário
│   ├── App.java          # Classe principal (loop do jogo)
│   └── UI.java           # Impressão do tabuleiro e leitura das posições
├── boardgame/            # Camada genérica de jogo de tabuleiro
│   ├── Board.java
│   ├── Piece.java
│   └── Position.java
├── chess/                # Regras do xadrez
│   ├── ChessMatch.java
│   ├── ChessPiece.java
│   ├── ChessPosition.java
│   ├── Color.java
│   └── pieces/           # Bishop, King, Knight, Pawn, Queen, Rook
└── services/
    └── exceptions/       # BoardException, ChessException
```

O projeto é dividido em camadas: `boardgame` não conhece as regras do xadrez, `chess` implementa essas regras e `application` cuida apenas da interação com o usuário.

## Como executar

Pré-requisito: ter o [JDK](https://www.oracle.com/java/technologies/downloads/) instalado.

```bash
# Clone o repositório
git clone https://github.com/Mendesqw/chess-system-Java.git

# Entre na pasta do projeto
cd chess-system-Java

# Compile (a partir da pasta src)
javac -d bin -sourcepath src src/application/App.java

# Execute
java -cp bin application.App
```

> Use um terminal com suporte a cores ANSI (Windows Terminal, Git Bash, terminal do VS Code etc.). Também é possível abrir o projeto em uma IDE (Eclipse, IntelliJ, VS Code) e executar a classe `application.App`.

## Como jogar

1. Informe a posição da peça em **Source**: coluna (letra minúscula de `a` a `h`) seguida da linha (`1` a `8`), sem espaço. Exemplo: `e2`.
2. O tabuleiro mostra em azul os movimentos possíveis dessa peça.
3. Informe a casa de destino em **Target**. Exemplo: `e4`.
4. Os jogadores se alternam, começando pelas brancas.
5. Se um peão chegar ao fim do tabuleiro, escolha a peça de promoção: `B` (bispo), `N` (cavalo), `R` (torre) ou `Q` (rainha).
6. A partida termina em xeque-mate.

```
8 R N B Q K B N R
7 P P P P P P P P
6 - - - - - - - -
5 - - - - - - - -
4 - - - - - - - -
3 - - - - - - - -
2 P P P P P P P P
1 R N B Q K B N R
  A B C D E F G H
```

| Letra | Peça    |
|-------|---------|
| P     | Peão    |
| R     | Torre   |
| N     | Cavalo  |
| B     | Bispo   |
| Q     | Rainha  |
| K     | Rei     |

## Conceitos praticados

- Encapsulamento e modificadores de acesso
- Herança, polimorfismo e classes abstratas
- Sobrescrita (`toString`) e sobrecarga de métodos
- Enums e composição
- Matrizes e listas
- Tratamento de exceções personalizadas
- Arquitetura em camadas
- Streams e expressões lambda

## Autor

Feito por **Mateus Mendes Santos**, a partir do curso de Java do professor Nelio Alves.
