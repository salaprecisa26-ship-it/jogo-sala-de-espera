<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jogo da Sala Precisa - Divirta-se Enquanto Espera!</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f0f0f0;
            text-align: center;
            margin: 0;
            padding: 20px;
        }
        h1 {
            color: #333;
        }
        .game-container {
            max-width: 600px;
            margin: 0 auto;
            background-color: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
        .board {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
            margin: 20px 0;
        }
        .card {
            width: 100px;
            height: 100px;
            background-color: #007bff;
            border-radius: 5px;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            font-size: 24px;
            color: white;
            transition: background-color 0.3s;
        }
        .card.flipped {
            background-color: #28a745;
        }
        .card.matched {
            background-color: #ffc107;
            cursor: default;
        }
        .instagram-link {
            margin-top: 20px;
        }
        .instagram-link a {
            color: #e4405f;
            text-decoration: none;
            font-weight: bold;
        }
        .reset-btn {
            background-color: #dc3545;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 5px;
            cursor: pointer;
            margin-top: 10px;
        }
        .reset-btn:hover {
            background-color: #c82333;
        }
    </style>
</head>
<body>
    <h1>Bem-vindo ao Jogo da Sala Precisa!</h1>
    <p>Divirta-se com este jogo da memória enquanto espera. Encontre os pares e ganhe pontos!</p>
    
    <div class="game-container">
        <div id="score">Pontuação: 0</div>
        <div class="board" id="board"></div>
        <button class="reset-btn" onclick="resetGame()">Reiniciar Jogo</button>
    </div>
    
    <div class="instagram-link">
        <p>Siga-nos no Instagram para mais novidades: <a href="https://www.instagram.com/sala.precisa_/" target="_blank">@sala.precisa_</a></p>
    </div>

    <script>
        const board = document.getElementById('board');
        const scoreDisplay = document.getElementById('score');
        let cards = [];
        let flippedCards = [];
        let matchedPairs = 0;
        let score = 0;

        // Emojis relacionados à "Sala Precisa" (pode ser uma loja de móveis/decoração)
        const cardValues = ['🛋️', '🪑', '🛏️', '🪟', '🖼️', '🛒', '💡', '🔑'];

        function createBoard() {
            const shuffledValues = [...cardValues, ...cardValues].sort(() => Math.random() - 0.5);
            board.innerHTML = '';
            cards = [];
            shuffledValues.forEach(value => {
                const card = document.createElement('div');
                card.classList.add('card');
                card.dataset.value = value;
                card.addEventListener('click', flipCard);
                board.appendChild(card);
                cards.push(card);
            });
        }

        function flipCard() {
            if (flippedCards.length < 2 && !this.classList.contains('flipped') && !this.classList.contains('matched')) {
                this.classList.add('flipped');
                this.textContent = this.dataset.value;
                flippedCards.push(this);

                if (flippedCards.length === 2) {
                    setTimeout(checkMatch, 1000);
                }
            }
        }

        function checkMatch() {
            const [card1, card2] = flippedCards;
            if (card1.dataset.value === card2.dataset.value) {
                card1.classList.add('matched');
                card2.classList.add('matched');
                matchedPairs++;
                score += 10;
                scoreDisplay.textContent = `Pontuação: ${score}`;
                if (matchedPairs === cardValues.length) {
                    setTimeout(() => alert('Parabéns! Você venceu! Siga-nos no Instagram para mais diversão.'), 500);
                }
            } else {
                card1.classList.remove('flipped');
                card2.classList.remove('flipped');
                card1.textContent = '';
                card2.textContent = '';
            }
            flippedCards = [];
        }

        function resetGame() {
            matchedPairs = 0;
            score = 0;
            scoreDisplay.textContent = `Pontuação: ${score}`;
            createBoard();
        }

        createBoard();
    </script>
</body>
</html># jogo-sala-de-espera
