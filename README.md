<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Hallownest Wiki</title>

<style>
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    font-family: Arial, sans-serif;
    background: #080b12;
    color: #d9dce5;
}

/* CABECERA */
header {
    background: linear-gradient(180deg, #111827, #080b12);
    border-bottom: 1px solid #303746;
    padding: 20px;
    text-align: center;
}

.logo {
    font-family: Georgia, serif;
    font-size: 38px;
    color: #f1f4ff;
    letter-spacing: 4px;
}

.subtitle {
    color: #858da1;
    margin-top: 5px;
}

/* NAVEGACIÓN */
nav {
    background: #0d111a;
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 10px;
    padding: 12px;
    border-bottom: 1px solid #252b38;
}

nav button {
    background: #151b27;
    color: #cfd5e3;
    border: 1px solid #303746;
    padding: 9px 15px;
    border-radius: 5px;
    cursor: pointer;
}

nav button:hover {
    background: #242c3b;
}

/* BUSCADOR */
.search {
    max-width: 850px;
    margin: 25px auto;
    padding: 0 20px;
}

.search input {
    width: 100%;
    padding: 14px;
    background: #111722;
    border: 1px solid #343c4d;
    border-radius: 6px;
    color: white;
    outline: none;
}

/* CONTENEDOR */
.container {
    max-width: 1100px;
    margin: auto;
    padding: 20px;
}

.hero {
    background:
        linear-gradient(rgba(9,12,20,.8), rgba(9,12,20,.95)),
        radial-gradient(circle at center, #263248, #080b12 70%);
    border: 1px solid #303746;
    border-radius: 8px;
    padding: 45px 25px;
    text-align: center;
    margin-bottom: 25px;
}

.hero h1 {
    font-family: Georgia, serif;
    font-size: 42px;
    margin-bottom: 12px;
}

.hero p {
    max-width: 700px;
    margin: auto;
    color: #aeb5c4;
    line-height: 1.6;
}

/* TARJETAS */
.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 18px;
}

.card {
    background: #101620;
    border: 1px solid #2c3443;
    border-radius: 7px;
    padding: 20px;
    transition: .2s;
}

.card:hover {
    transform: translateY(-4px);
    border-color: #67748d;
}

.card .icon {
    font-size: 35px;
    margin-bottom: 12px;
}

.card h2 {
    font-family: Georgia, serif;
    margin-bottom: 8px;
    color: #e8ebf2;
}

.card p {
    color: #939cad;
    line-height: 1.5;
}

/* SECCIÓN */
section {
    margin-top: 35px;
}

section h2 {
    font-family: Georgia, serif;
    font-size: 28px;
    margin-bottom: 15px;
    border-bottom: 1px solid #303746;
    padding-bottom: 8px;
}

/* RESULTADOS */
#results {
    margin-top: 15px;
}

.result {
    background: #111722;
    padding: 15px;
    margin-bottom: 8px;
    border-left: 3px solid #77839a;
}

/* PIE */
footer {
    text-align: center;
    color: #687184;
    padding: 35px 15px;
    margin-top: 50px;
    border-top: 1px solid #252b38;
}

/* CELULAR */
@media(max-width:600px) {
    .logo {
        font-size: 28px;
    }

    .hero h1 {
        font-size: 32px;
    }

    nav {
        justify-content: flex-start;
        overflow-x: auto;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">HALLownest</div>
    <div class="subtitle">Wiki de Hollow Knight</div>
</header>

<nav>
    <button onclick="mostrar('inicio')">Inicio</button>
    <button onclick="mostrar('lugares')">Lugares</button>
    <button onclick="mostrar('jefes')">Jefes</button>
    <button onclick="mostrar('enemigos')">Enemigos</button>
    <button onclick="mostrar('amuletos')">Amuletos</button>
    <button onclick="mostrar('personajes')">Personajes</button>
</nav>

<div class="search">
    <input
        type="text"
        id="search"
        placeholder="Buscar en la wiki..."
        onkeyup="buscar()">
    <div id="results"></div>
</div>

<main class="container">

    <div class="hero" id="inicio">
        <h1>Bienvenido a Hallownest</h1>
        <p>
            Explora un reino olvidado, descubre sus secretos,
            conoce a sus habitantes y enfréntate a los peligros
            que se esconden bajo la superficie.
        </p>
    </div>

    <section>
        <h2>Explorar la Wiki</h2>

        <div class="grid">

            <div class="card" onclick="mostrar('lugares')">
                <div class="icon">🗺️</div>
                <h2>Lugares</h2>
                <p>
                    Descubre las diferentes regiones y zonas
                    del reino de Hallownest.
                </p>
            </div>

            <div class="card" onclick="mostrar('jefes')">
                <div class="icon">⚔️</div>
                <h2>Jefes</h2>
                <p>
                    Información sobre los grandes enemigos
                    que encontrarás durante tu aventura.
                </p>
            </div>

            <div class="card" onclick="mostrar('enemigos')">
                <div class="icon">👾</div>
                <h2>Enemigos</h2>
                <p>
                    Conoce las criaturas que habitan
                    las profundidades del reino.
                </p>
            </div>

            <div class="card" onclick="mostrar('amuletos')">
                <div class="icon">🧿</div>
                <h2>Amuletos</h2>
                <p>
                    Descubre diferentes combinaciones
                    para mejorar tus habilidades.
                </p>
            </div>

            <div class="card" onclick="mostrar('personajes')">
                <div class="icon">👤</div>
                <h2>Personajes</h2>
                <p>
                    Conoce a los habitantes que encontrarás
                    durante tu viaje.
                </p>
            </div>

            <div class="card">
                <div class="icon">📖</div>
                <h2>Historia</h2>
                <p>
                    Descubre los acontecimientos que marcaron
                    la historia de Hallownest.
                </p>
            </div>

        </div>
    </section>

    <section id="lugares">
        <h2>Lugares destacados</h2>

        <div class="grid">
            <div class="card">
                <h2>Bocasucia</h2>
                <p>Un pequeño asentamiento situado sobre las profundidades del reino.</p>
            </div>

            <div class="card">
                <h2>Cruces Olvidados</h2>
                <p>Una zona antigua que conecta diferentes partes de Hallownest.</p>
            </div>

            <div class="card">
                <h2>Ciudad de Lágrimas</h2>
                <p>Una enorme ciudad cubierta por una lluvia constante.</p>
            </div>

            <div class="card">
                <h2>Sendero Verde</h2>
                <p>Una región cubierta por vegetación y criaturas peligrosas.</p>
            </div>
        </div>
    </section>

    <section id="jefes">
        <h2>Jefes</h2>

        <div class="grid">
            <div class="card">
                <h2>Falso Caballero</h2>
                <p>Un guerrero enorme que protege las ruinas de su territorio.</p>
            </div>

            <div class="card">
                <h2>Madre Gruz</h2>
                <p>Una criatura voladora que se encuentra en las primeras zonas.</p>
            </div>

            <div class="card">
                <h2>Hornet</h2>
                <p>Una misteriosa guerrera que pondrá a prueba al Caballero.</p>
            </div>
        </div>
    </section>

    <section id="enemigos">
        <h2>Enemigos</h2>

        <div class="grid">
            <div class="card">
                <h2>Vengamosca</h2>
                <p>Pequeños enemigos voladores que aparecen en distintas zonas.</p>
            </div>

            <div class="card">
                <h2>Balder</h2>
                <p>Una criatura protegida por un caparazón resistente.</p>
            </div>

            <div class="card">
                <h2>Guerrero Musgo</h2>
                <p>Habitantes agresivos de las regiones cubiertas de vegetación.</p>
            </div>
        </div>
    </section>

    <section id="amuletos">
        <h2>Amuletos</h2>

        <div class="grid">
            <div class="card">
                <h2>Brújula Caprichosa</h2>
                <p>Ayuda a conocer la posición del Caballero en el mapa.</p>
            </div>

            <div class="card">
                <h2>Enjambre Recolector</h2>
                <p>Permite recuperar automáticamente parte de los Geo cercanos.</p>
            </div>

            <div class="card">
                <h2>Maestro de las Almas</h2>
                <p>Un amuleto relacionado con el uso de hechizos.</p>
            </div>
        </div>
    </section>

    <section id="personajes">
        <h2>Personajes</h2>

        <div class="grid">
            <div class="card">
                <h2>El Caballero</h2>
                <p>El protagonista de la aventura que explora las profundidades de Hallownest.</p>
            </div>

            <div class="card">
                <h2>Hornet</h2>
                <p>Una guerrera veloz que tiene un papel importante en la historia.</p>
            </div>

            <div class="card">
                <h2>Quirrel</h2>
                <p>Un viajero que recorre diferentes lugares del reino.</p>
            </div>
        </div>
    </section>

</main>

<footer>
    Wiki fan de Hollow Knight · Proyecto creado por fans
</footer>

<script>

function mostrar(id) {
    const elemento = document.getElementById(id);

    if (elemento) {
        elemento.scrollIntoView({
            behavior: "smooth"
        });
    }
}

const datos = [
    "Bocasucia",
    "Cruces Olvidados",
    "Ciudad de Lágrimas",
    "Sendero Verde",
    "Falso Caballero",
    "Madre Gruz",
    "Hornet",
    "Vengamosca",
    "Balder",
    "Guerrero Musgo",
    "Brújula Caprichosa",
    "Enjambre Recolector",
    "Maestro de las Almas",
    "El Caballero",
    "Quirrel"
];

function buscar() {

    const texto =
        document.getElementById("search").value.toLowerCase();

    const results =
        document.getElementById("results");

    results.innerHTML = "";

    if (texto === "") return;

    const encontrados = datos.filter(item =>
        item.toLowerCase().includes(texto)
    );

    encontrados.forEach(item => {

        const div = document.createElement("div");

        div.className = "result";

        div.textContent = item;

        results.appendChild(div);
    });
}

</script>

</body>
</html>
