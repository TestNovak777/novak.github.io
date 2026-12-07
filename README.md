
<!DOCTYPE html>
<html lang="cs">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Změna hesla</title>

<style>
body{
    font-family: Arial, sans-serif;
    background:#f5f5f5;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
}

.container{
    width:350px;
    background:white;
    padding:25px;
    border-radius:10px;
    box-shadow:0 2px 10px rgba(0,0,0,.1);
}

.timer{
    text-align:center;
    font-size:24px;
    font-weight:bold;
    color:#d9534f;
    margin-bottom:20px;
}

label{
    display:block;
    margin-bottom:5px;
}

input{
    width:100%;
    padding:10px;
    margin-bottom:15px;
    box-sizing:border-box;
}

button{
    width:100%;
    padding:12px;
    border:none;
    background:#007bff;
    color:white;
    cursor:pointer;
    border-radius:5px;
}

button:hover{
    background:#0069d9;
}

.message{
    margin-top:15px;
    text-align:center;
}
</style>
</head>
<body>

<div class="container">
    <div id="timer" class="timer">05:00</div>

    <label>Nove heslo</label>
    <input type="password" id="password">

    <label>Potvrďte heslo</label>
    <input type="password" id="confirmPassword">

    <button id="updateBtn">Aktualizovat</button>

    <div id="message" class="message"></div>
</div>

<script>
let timeLeft = 300;

const timerElement = document.getElementById("timer");
const password = document.getElementById("password");
const confirmPassword = document.getElementById("confirmPassword");
const button = document.getElementById("updateBtn");
const message = document.getElementById("message");

const countdown = setInterval(() => {
    const minutes = Math.floor(timeLeft / 60);
    const seconds = timeLeft % 60;

    timerElement.textContent =
        String(minutes).padStart(2, "0") +
        ":" +
        String(seconds).padStart(2, "0");

    if (timeLeft <= 0) {
        clearInterval(countdown);

        password.disabled = true;
        confirmPassword.disabled = true;
        button.disabled = true;

        message.innerHTML = "Platnost odkazu vypršela.";
    }

    timeLeft--;
}, 1000);

button.addEventListener("click", function () {

    if (!password.value || !confirmPassword.value) {
        message.innerHTML = "Vyplňte všechna pole.";
        return;
    }

    if (password.value !== confirmPassword.value) {
        message.innerHTML = "Hesla se neshodují.";
        return;
    }

    message.innerHTML = "Heslo bylo úspěšně změněno.";

    setTimeout(() => {
        window.location.href =
            "https://example.com/success";
    }, 1000);
});
</script>

</body>
</html>
