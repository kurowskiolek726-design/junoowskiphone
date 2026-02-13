<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>junoowskiphone</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f2f2f2;
}

header {
    background: black;
    color: white;
    text-align: center;
    padding: 30px;
}

header h1 {
    margin: 0;
    font-size: 40px;
}

nav {
    background: #111;
    text-align: center;
    padding: 10px;
}

nav a {
    color: white;
    margin: 0 15px;
    text-decoration: none;
    font-weight: bold;
}

section {
    padding: 40px 20px;
    text-align: center;
}

.products {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 20px;
}

.card {
    background: white;
    width: 250px;
    padding: 15px;
    border-radius: 10px;
    box-shadow: 0 5px 15px rgba(0,0,0,0.1);
}

.card img {
    width: 100%;
    border-radius: 10px;
}

button {
    background: #00c853;
    color: white;
    border: none;
    padding: 10px;
    margin-top: 10px;
    border-radius: 5px;
    cursor: pointer;
}

footer {
    background: black;
    color: white;
    padding: 20px;
    text-align: center;
}
</style>
</head>

<body>

<header>
    <h1>junoowskiphone</h1>
    <p>Telefony • Serwis • Ogłoszenia</p>
</header>

<nav>
    <a href="#sklep">Mini Sklep</a>
    <a href="#serwis">Serwis</a>
    <a href="#vinted">Ogłoszenia</a>
</nav>

<section id="sklep">
    <h2>Mini Sklep Telefonów</h2>
    <div class="products">
        <div class="card">
            <img src="https://via.placeholder.com/250" alt="Telefon 1">
            <h3>iPhone 13</h3>
            <p>Od 1999 zł</p>
            <button>Zapytaj</button>
        </div>

        <div class="card">
            <img src="https://via.placeholder.com/250" alt="Telefon 2">
            <h3>Samsung S21</h3>
            <p>Od 1499 zł</p>
            <button>Zapytaj</button>
        </div>
    </div>
</section>

<section id="serwis">
    <h2>Serwis Telefonów</h2>
    <p>✔ Wymiana szybki</p>
    <p>✔ Wymiana baterii</p>
    <p>✔ Naprawa po zalaniu</p>
    <p>✔ Odblokowanie telefonów</p>
</section>

<section id="vinted">
    <h2>Moje Ogłoszenia</h2>
    <p>Tutaj wstaw screeny swoich ogłoszeń z Vinted 👇</p>
    <div class="products">
        <div class="card">
            <img src="https://via.placeholder.com/250" alt="Ogłoszenie 1">
            <h3>Ogłoszenie 1</h3>
        </div>

        <div class="card">
            <img src="https://via.placeholder.com/250" alt="Ogłoszenie 2">
            <h3>Ogłoszenie 2</h3>
        </div>
    </div>
</section>

<footer>
    © 2026 junoowskiphone | Kontakt: Instagram / Messenger
</footer>

</body>
</html>
