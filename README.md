Examen tipo 01
Ejercicio 1 – Cambiar el color del círculo
HTML
<section id="ejercicio1">
    <h2>Ejercicio 1</h2>

    <div id="circulo"></div>

    <p>Haz clic para cambiar el color de la caja:</p>

    <button onclick="cambiarColor('green')">Verde</button>
    <button onclick="cambiarColor('blue')">Azul</button>
    <button onclick="cambiarColor('red')">Rojo</button>
</section>


CSS
#ejercicio1 {
    text-align: center;
    padding: 30px;
}

#circulo {
    width: 70px;
    height: 70px;
    background-color: green;
    border-radius: 50%;
    margin: 20px auto;
}


JavaScript
function cambiarColor(color) {
    document.getElementById("circulo").style.backgroundColor = color;

    if (color == "green") {
        console.log("Se pulsó el botón verde");
    }

    if (color == "blue") {
        console.log("Se pulsó el botón azul");
    }

    if (color == "red") {
        console.log("Se pulsó el botón rojo");
    }
}


Ejercicio 2 – Frases con likes
HTML
<section id="ejercicio2">
    <h2>Ejercicio 2</h2>
    <p>Los botones + y - añaden/quitan likes</p>

    <div id="frases"></div>
</section>


CSS
#ejercicio2 {
    text-align: center;
    padding: 20px;
}

.frase {
    background-color: cyan;
    border: 1px solid black;
    border-radius: 10px;
    margin: 15px;
    padding: 10px;
}


JavaScript
let frases = [
    {"phrase": "Más vale pájaro en mano que ciento volando", "likes": 1},
    {"phrase": "Más vale prevenir que curar", "likes": 2},
    {"phrase": "Es más sabio el diablo por viejo que por sabio", "likes": 3}
];

function mostrarFrases() {
    let contenido = "";

    for (let i = 0; i < frases.length; i++) {
        contenido += `
            <div class="frase">
                <p>${frases[i].phrase}</p>
                <p>(${frases[i].likes} likes)</p>
                <button onclick="sumarLike(${i})">+</button>
                <button onclick="restarLike(${i})">-</button>
            </div>
        `;
    }

    document.getElementById("frases").innerHTML = contenido;
}

function sumarLike(i) {
    console.log("Se pulsó el botón + de la frase " + i);
    frases[i].likes++;
    mostrarFrases();
}

function restarLike(i) {
    console.log("Se pulsó el botón - de la frase " + i);

    if (frases[i].likes > 0) {
        frases[i].likes--;
    }

    mostrarFrases();
}

mostrarFrases();



Examen tipo 02
Ejercicio 1 – Cambiar el color de la caja y la sección
HTML
<section id="ejercicio1">
    <h2>Ejercicio 1</h2>

    <div id="caja"></div>

    <p>Haz clic para cambiar el color de la caja y de la sección:</p>

    <button onclick="cambiarColor()">Cambiar</button>
</section>


CSS
#ejercicio1 {
    text-align: center;
    background-color: white;
    padding: 30px;
}

#caja {
    width: 60px;
    height: 60px;
    background-color: green;
    border-radius: 10px;
    margin: 20px auto;
}


JavaScript
let verde = false;

function cambiarColor() {
    let seccion = document.getElementById("ejercicio1");
    let caja = document.getElementById("caja");

    if (verde == false) {
        seccion.style.backgroundColor = "green";
        caja.style.backgroundColor = "white";

        console.log("Se pulsó el botón para cambiar el color del fondo a green");

        verde = true;
    } else {
        seccion.style.backgroundColor = "white";
        caja.style.backgroundColor = "green";

        console.log("Se pulsó el botón para cambiar el color del fondo a white");

        verde = false;
    }
}


Ejercicio 2 – Añadir equipos de fútbol
HTML
<section id="ejercicio2">
    <h2>Ejercicio 2</h2>

    <label for="equipo">Equipo:</label>
    <input type="text" id="equipo">

    <label for="puntos">Puntos:</label>
    <input type="number" id="puntos">

    <button onclick="anadirEquipo()">Añadir Equipo</button>

    <div id="equipos"></div>
</section>


CSS
#ejercicio2 {
    text-align: center;
    padding: 20px;
}

.equipo {
    background-color: cyan;
    border: 1px solid black;
    border-radius: 10px;
    margin: 15px;
    padding: 10px;
}


JavaScript
let equipos = [
    {"team": "UD Las Palmas", "points": 30},
    {"team": "Real Madrid", "points": 25},
    {"team": "Barcelona", "points": 20}
];

function mostrarEquipos() {
    let contenido = "";

    for (let i = 0; i < equipos.length; i++) {
        contenido += `
            <div class="equipo">
                <p>${equipos[i].team}</p>
                <p>(${equipos[i].points} puntos)</p>
            </div>
        `;
    }

    document.getElementById("equipos").innerHTML = contenido;
}

function anadirEquipo() {
    let equipo = document.getElementById("equipo").value;
    let puntos = document.getElementById("puntos").value;

    if (equipo == "" || puntos == "") {
        console.log("Faltan datos");
    } else {
        equipos.push({
            "team": equipo,
            "points": Number(puntos)
        });

        console.log("Se ha añadido el equipo " + equipo);

        mostrarEquipos();

        document.getElementById("equipo").value = "";
        document.getElementById("puntos").value = "";
    }
}

mostrarEquipos();
