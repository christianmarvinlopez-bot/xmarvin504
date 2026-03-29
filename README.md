<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Marvin504</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #0a0f1f;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}

/* Contenedor */
.container {
    background: #11182e;
    border-radius: 20px;
    padding: 40px;
    text-align: center;
    box-shadow: 0 0 30px #00aaff;
    width: 350px;
}

/* Título */
h1 {
    color: #00aaff;
    margin-bottom: 30px;
}

/* Input */
input {
    width: 100%;
    padding: 15px;
    border-radius: 10px;
    border: 2px solid #00aaff;
    background: transparent;
    color: white;
    font-size: 16px;
    text-align: center;
}

/* Botón */
button {
    margin-top: 20px;
    padding: 15px 30px;
    border: none;
    border-radius: 10px;
    background: linear-gradient(45deg, #0077ff, #00ccff);
    color: white;
    font-size: 18px;
    cursor: pointer;
    transition: 0.3s;
}

button:hover {
    transform: scale(1.05);
}

/* Panel oculto */
.panel {
    display: none;
    margin-top: 20px;
}

.option {
    background: #1a2240;
    border: 1px solid #00aaff;
    padding: 10px;
    border-radius: 10px;
    margin: 10px 0;
}
</style>

</head>

<body>

<div class="container">
    <h1>Marvin504</h1>

    <input type="password" id="password" placeholder="Ingrese la contraseña">
    <button onclick="login()">Entrar</button>

    <div class="panel" id="panel">
        <div class="option">✔ Activar Aimbot</div>
        <div class="option">✔ No Recoil</div>
        <div class="option">✔ Aumentar precisión</div>
        <div class="option">✔ Ignorar derribados</div>
    </div>
</div>

<script>
function login() {
    let pass = document.getElementById("password").value;

    if(pass === "Marvin504HN") {
        document.getElementById("panel").style.display = "block";
    } else {
        alert("Contraseña incorrecta");
    }
}
</script>

</body>
</html>
