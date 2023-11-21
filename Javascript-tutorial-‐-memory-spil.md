Færdigt spil: https://replit.com/@plolle/Memory-spil
Avanceret udgave: https://replit.com/@plolle/Memory-spil-2

Opret ny Repl. Vælg HTML, CSS, JS og giv den et navn - f.eks. Memory spil

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/8a4320d5-5b68-4aee-af09-c3009ff046f4/8150a2f9-df13-4ed9-9f40-5eff97825383/Untitled.png)

### **Trin 1: HTML-struktur**

I `**index.html**`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Memory Spil</title>
    <link rel="stylesheet" type="text/css" href="style.css">
</head>
<body>
    <div id="game-board" class="game-board"></div>
    <script src="script.js"></script>
</body>
</html>
```

### **Trin 2: CSS-styling**

I **`style.css`**:

```css
body {
    font-family: Arial, sans-serif;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    margin: 0;
}

.game-board {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 10px;
    width: 60%;
    max-width: 600px;
}

.card {
    background-color: #f0f0f0;
    border: 1px solid #ddd;
    border-radius: 10px;
    padding: 20px;
    text-align: center;
    font-size: 2em;
    cursor: pointer;
}
```

### **Trin 3: JavaScript-logik**

I **`script.js`**:

**Definer kortene**: Vi starter med en simpel version, hvor hvert kort bare har et nummer.

```jsx
const cards = [1, 1, 2, 2, 3, 3, 4, 4, 5, 5, 6, 6, 7, 7, 8, 8];
```

**Bland kortene**: For at spillet bliver sjovt, skal kortene blandes tilfældigt.

```jsx
function shuffle(array) {
    array.sort(() => Math.random() - 0.5);
}

shuffle(cards);
```

**Opret kortene på brættet**:

```jsx
function createBoard() {
    const board = document.getElementById('game-board');
    for (let i = 0; i < cards.length; i++) {
        const card = document.createElement('div');
        card.classList.add('card');
        card.setAttribute('data-id', i);
        card.addEventListener('click', flipCard);
        board.appendChild(card);
    }
}

createBoard();
```

**Håndter kortvending**:

```jsx
let cardChosen = [];
let cardChosenId = [];

function flipCard() {
    let cardId = this.getAttribute('data-id');
    cardChosen.push(cards[cardId]);
    cardChosenId.push(cardId);
    this.innerHTML = cards[cardId];
    if (cardChosen.length === 2) {
        setTimeout(checkForMatch, 500);
    }
}
```

**Tjek for match**:

```jsx
function checkForMatch() {
    const cards = document.querySelectorAll('.card');
    const firstChoice = cardChosenId[0];
    const secondChoice = cardChosenId[1];

    if (cardChosen[0] === cardChosen[1]) {
        alert('Du fandt et match!');
        cards[firstChoice].style.visibility = 'hidden';
        cards[secondChoice].style.visibility = 'hidden';
    } else {
        cards[firstChoice].innerHTML = '';
        cards[secondChoice].innerHTML = '';
    }

    cardChosen = [];
    cardChosenId = [];
}
```

### **Trin 4: Test og finjustering**

1. **Test spillet**
2. **Finjuster**: Juster CSS eller JavaScript efter behov for at forbedre brugeroplevelsen.

Dette giver en grundlæggende version af Memory-kortspillet. Du kan tilføje flere funktioner, som at holde styr på antal forsøg, vise billeder eller emojis i stedet for tal på kortene, eller tilføje en timer.