<script setup>
// No hay lógica JavaScript necesaria para esta animación.
</script>

<template>
    <div class="background">
        <span></span>
        <span></span>
        <span></span>
        <span></span>
        <span></span>
        <span></span>
        <span></span>
        <span></span>
        <span></span>
        <span></span>
        <span></span>
        <span></span>
        <span></span>
        <span></span>
        <span></span>
        <span></span>
        <span></span>
        <span></span>
        <span></span>
        <span></span>
    </div>
</template>

<style scoped>
/* --- Animación de rotación y movimiento --- */
@keyframes move {
    100% {
        /* Gira el elemento 360 grados */
        transform: translate3d(0, 0, 1px) rotate(360deg);
    }
}

/* --- Contenedor Principal (El Fondo) --- */
.background {
    position: fixed; /* Fija la animación a la ventana del navegador */
    width: 100vw;
    height: 100vh;
    top: 0;
    left: 0;
    background: #3E1E68; /* Color de fondo principal: Púrpura Oscuro */
    overflow: hidden;
    z-index: -1; /* ¡CLAVE! Asegura que esté detrás de todo el contenido de la página */
}

/* --- Elementos de la Animación (Los Círculos) --- */
.background span {
    width: 20vmin;
    height: 20vmin;
    border-radius: 50%; /* Cambiado a 50% para círculos perfectos (20vmin era ambiguo) */
    backface-visibility: hidden;
    position: absolute;
    animation-name: move; /* Nombre de la animación */
    
    /* CORRECCIÓN DE SINTAXIS: Se añadió 's' (segundos) a la duración. */
    animation-duration: 45s; 
    
    animation-timing-function: linear;
    animation-iteration-count: infinite;
}

/* --- Estilos y Posicionamiento Individuales (Mantienen el efecto de "burbujas" con box-shadow) --- */

/* Nota: nth-child(0) no existe, el primer elemento es nth-child(1) */

.background span:nth-child(1) {
    color: #E45A84;
    top: 10%;
    left: 73%;
    animation-duration: 48s;
    animation-delay: -10s;
    transform-origin: 13vw 15vh;
    box-shadow: -40vmin 0 5.729898892603276vmin currentColor;
}
.background span:nth-child(2) {
    color: #FFACAC;
    top: 16%;
    left: 87%;
    animation-duration: 46s;
    animation-delay: -26s;
    transform-origin: -7vw 10vh;
    box-shadow: -40vmin 0 5.124148008027762vmin currentColor;
}
.background span:nth-child(3) {
    color: #FFACAC;
    top: 72%;
    left: 81%;
    animation-duration: 17s;
    animation-delay: -20s;
    transform-origin: 4vw -7vh;
    box-shadow: -40vmin 0 5.1470818438192545vmin currentColor;
}
.background span:nth-child(4) {
    color: #FFACAC;
    top: 2%;
    left: 44%;
    animation-duration: 7s;
    animation-delay: -14s;
    transform-origin: 13vw 7vh;
    box-shadow: 40vmin 0 5.041552325105509vmin currentColor;
}
.background span:nth-child(5) {
    color: #E45A84;
    top: 36%;
    left: 8%;
    animation-duration: 36s;
    animation-delay: -38s;
    transform-origin: -12vw 1vh;
    box-shadow: 40vmin 0 5.411035398349522vmin currentColor;
}
.background span:nth-child(6) {
    color: #E45A84;
    top: 97%;
    left: 25%;
    animation-duration: 52s;
    animation-delay: -30s;
    transform-origin: -15vw 22vh;
    box-shadow: 40vmin 0 5.391446309963568vmin currentColor;
}
.background span:nth-child(7) {
    color: #FFACAC;
    top: 13%;
    left: 34%;
    animation-duration: 39s;
    animation-delay: -14s;
    transform-origin: -18vw -13vh;
    box-shadow: 40vmin 0 5.268523288505288vmin currentColor;
}
.background span:nth-child(8) {
    color: #E45A84;
    top: 36%;
    left: 65%;
    animation-duration: 21s;
    animation-delay: -48s;
    transform-origin: 9vw 20vh;
    box-shadow: -40vmin 0 5.732979411204842vmin currentColor;
}
.background span:nth-child(9) {
    color: #583C87;
    top: 15%;
    left: 56%;
    animation-duration: 44s;
    animation-delay: -21s;
    transform-origin: 17vw 1vh;
    box-shadow: 40vmin 0 5.569810244154177vmin currentColor;
}
.background span:nth-child(10) {
    color: #583C87;
    top: 91%;
    left: 75%;
    animation-duration: 51s;
    animation-delay: -22s;
    transform-origin: 0vw -19vh;
    box-shadow: -40vmin 0 5.936718767017101vmin currentColor;
}
.background span:nth-child(11) {
    color: #E45A84;
    top: 8%;
    left: 7%;
    animation-duration: 22s;
    animation-delay: -34s;
    transform-origin: -8vw 23vh;
    box-shadow: 40vmin 0 5.172096437210627vmin currentColor;
}
.background span:nth-child(12) {
    color: #E45A84;
    top: 8%;
    left: 65%;
    animation-duration: 48s;
    animation-delay: -15s;
    transform-origin: -4vw 15vh;
    box-shadow: 40vmin 0 5.288433420710906vmin currentColor;
}
.background span:nth-child(13) {
    color: #E45A84;
    top: 4%;
    left: 50%;
    animation-duration: 34s;
    animation-delay: -26s;
    transform-origin: 6vw -5vh;
    box-shadow: -40vmin 0 5.150190215793254vmin currentColor;
}
.background span:nth-child(14) {
    color: #E45A84;
    top: 95%;
    left: 56%;
    animation-duration: 12s;
    animation-delay: -41s;
    transform-origin: -11vw -17vh;
    box-shadow: -40vmin 0 5.600008008600814vmin currentColor;
}
.background span:nth-child(15) {
    color: #583C87;
    top: 98%;
    left: 53%;
    animation-duration: 48s;
    animation-delay: -40s;
    transform-origin: -14vw 9vh;
    box-shadow: -40vmin 0 5.743620172312415vmin currentColor;
}
.background span:nth-child(16) {
    color: #FFACAC;
    top: 47%;
    left: 17%;
    animation-duration: 26s;
    animation-delay: -6s;
    transform-origin: 20vw -11vh;
    box-shadow: 40vmin 0 5.192801902779955vmin currentColor;
}
.background span:nth-child(17) {
    color: #FFACAC;
    top: 37%;
    left: 92%;
    animation-duration: 14s;
    animation-delay: -10s;
    transform-origin: 6vw 24vh;
    box-shadow: -40vmin 0 5.608223430999754vmin currentColor;
}
.background span:nth-child(18) {
    color: #FFACAC;
    top: 21%;
    left: 51%;
    animation-duration: 29s;
    animation-delay: -19s;
    transform-origin: -17vw -22vh;
    box-shadow: 40vmin 0 5.589900460263224vmin currentColor;
}
.background span:nth-child(19) {
    color: #583C87;
    top: 87%;
    left: 28%;
    animation-duration: 47s;
    animation-delay: -36s;
    transform-origin: -19vw 21vh;
    box-shadow: -40vmin 0 5.161403753737543vmin currentColor;
}
.background span:nth-child(20) {
    color: #583C87;
    top: 75%;
    left: 18%;
    animation-duration: 28s;
    animation-delay: -21s;
    transform-origin: 16vw 6vh;
    box-shadow: 40vmin 0 5.384875795422506vmin currentColor;
}
</style>