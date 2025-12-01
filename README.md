contacto.php
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contacto</title>
    <link rel="stylesheet" href="estilos.css">
</head>
<body>

<header>
    <h1>Formulario de Contacto</h1>
</header>

<section class="formulario">
    <form action="procesar.php" method="POST">
        <label>Nombre:</label>
        <input type="text" name="nombre" required>

        <label>Correo:campoverdejorge120@gmail.com</label>
        <input type="email" name="correo" required>

        <label>Mensaje:</label>
        <textarea name="mensaje" required></textarea>

        <button type="submit">Enviar</button>
            <a href="index.php" class="btn">regreso</a>
    </form>
</section>

<footer>
    <p>© 2025 - Jorge Campoverde</p>
</footer>


</body>
</html>

index.html
<section class="perfil">
    <img src="fotos/1.jpg.png" alt="Mi foto">
    <h2>Sobre mí</h2>
    <p>Hola mi nombre es Jorge Campoverde y soy un estudiante de la universidad de loja, estoy estudiando la carrera de Tecnologia de la informacion me gusta hacer deporte.</p>

    <h3>Hobbies</h3>
    <ul>
        <li>Deportes</li>
        <li>Videojuegos</li>
        <li>Lectura</li>
        <li>coleccionista</li>
    </ul>

    <a href="contacto.php" class="btn">Contáctame</a>
</section>

<footer>
    <p>© 2025 - Jorge Campoverde</p>
</footer>

</body>
</html>

Estilos.css
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
    background: #f2f2f2;
}

header, footer {
    background: #0066cc;
    color: white;
    text-align: center;
    padding: 15px 0;
}

.perfil, .formulario {
    width: 70%;
    margin: 20px auto;
    background: white;
    padding: 20px;
    border-radius: 8px;
}

img {
    width: 150px;
    border-radius: 50%;
    margin-bottom: 20px;
}

input, textarea {
    width: 100%;
    padding: 10px;
    margin-bottom: 15px;
}

button, .btn {
    background: #0066cc;
    color: white;
    padding: 10px 20px;
    text-decoration: none;
    border: none;
    cursor: pointer;
}

button:hover, .btn:hover {
    background: #004c99;
}
conexion.php
<?php

$host = "sql311.infinityfree.com"; // NO usar localhost
$user = "if0_40491638";
$pass = "Bmzh4mT4MBTKO3";
$db   = "if0_40491638_jorge15";

$conn = new mysqli($host, $user, $pass, $db);

if ($conn->connect_error) {
    die("Error de conexión: " . $conn->connect_error);
}
?>
<?php

$servername = "sql311.infinityfree.com";
$username = "if0_40491638";
$password = "Bmzh4mT4MBTKO3";
$dbname = "if0_40491638_jorge15";



// Verificar que los datos existan
if (!isset($_POST['nombre'], $_POST['correo'], $_POST['mensaje'])) {
    die("Error: Faltan datos.");
}

$nombre  = htmlspecialchars($_POST['nombre']);
$correo  = 
$mensaje = htmlspecialchars($_POST['mensaje']);

// Validar correo
if (!$correo) {
    die("Error: correo inválido.");
}
