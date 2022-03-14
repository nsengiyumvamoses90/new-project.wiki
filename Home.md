HTML TAG
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rock Paper Scissors project</title>
</head>
<body>
  
    <h2 style="color:brown">Computer Choice:<span id="computer-choice"></span></h2>
    <h2 style="color:blue">Your Choice:<span id="user-choice"></span></h2>
    <h2 style="color:green">Result:<span id="result"></span></h2>

    <button id="rock">rock</button>
    <button id="paper">paper</button>
    <button id="scissors">scissors</button>

    <script src="project/js/script.js"></script>

</body>
</html>

JAVASCRIPT

const computerChoiceDisplay = document.getElementById("computer-choice")
const userChoiceDisplay = document.getElementById("user-choice")
const resultDisplay = document.getElementById("result")
const possibleChoices = document.querySelectorAll("button")
let userChoice
let computerChoice
let result

possibleChoices.forEach(possibleChoice => possibleChoice.addEventListener("click",(e) => {
    userChoice = e.target.id
    userChoiceDisplay.innerHTML = userChoice
    generateComputerChoice()
    getResult()

}))

function generateComputerChoice() {
    const randomNumber = Math.floor(Math.random()*3) + 1
    if (randomNumber === 1) {
        computerChoice = "rock"
    }
    if (randomNumber === 2) {
        computerChoice = "scissors"
    }
    if (randomNumber === 3 ) {
        computerChoice = "paper"
    }
    computerChoiceDisplay.innerHTML = computerChoice

}

function getResult() {
    if (computerChoice === userChoice) {
        result = "its is draw!!"

    }
    if (computerChoice === "rock" && userChoice === "paper") {
        result = "you win!"

    }
    if (computerChoice === "paper" && userChoice === "scissors") {
        result = "you win!"

    }
    if (computerChoice === "paper" && userChoice === "rock") {
        result = "you lose!"

    }
    if (computerChoice === "scissors" && userChoice === "rock") {
        result = "you win!"
    }
    if (computerChoice === "scissors" && userChoice === "paper") {
        result = "you lose!"

    }
    resultDisplay.innerHTML = result
 

}
## 

