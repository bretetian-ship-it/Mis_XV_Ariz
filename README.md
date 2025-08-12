<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>XV Años Arizbeth</title>
  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', sans-serif;
      background-color: #000;
      color: #b78946;
      background-image: url('FONDO_NEGRO_DORADO.jpg.jpg');
      background-size: cover;
      background-position: center;
      overflow-x: hidden;
      text-align: center;
    }

    /* Decoraciones */
    .decoracion-00 {
      position: fixed;
      top: 0;
      left: 0;
      width: 120px;
      z-index: 1000;
    }
    .decoracion-000 {
      position: fixed;
      top: 0;
      right: 0;
      width: 120px;
      z-index: 1000;
    }
    .decoracion-0 {
      position: fixed;
      bottom: 0;
      left: 50%;
      transform: translateX(-50%);
      width: 150px;
      z-index: 500;
      opacity: 0.8;
    }

    .encabezado-imagen {
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 10px 0;
    }
    .encabezado-imagen img {
      max-height: 80px;
      width: auto;
    }

    .hero {
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      padding-top: 2rem;
    }

    .main-photo {
      position: relative;
      width: 230px;
      height: 230px;
      margin-bottom: 35px;
    }
    .main-photo img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      border-radius: 50%;
      z-index: 2;
      position: relative;
    }
    .main-photo::before {
      content: "";
      background-image: url('aro.webp');
      background-size: cover;
      background-position: center;
      position: absolute;
      width: 260px;
      height: 260px;
      top: -15px;
      left: -15px;
      z-index: 1;
    }

    .titulo-banner {
      width: 100%;
      background-image: url('banda_ancha.webp');
      background-size: cover;
      background-repeat: no-repeat;
      background-position: center;
      padding: 40px 0;
      margin-bottom: 20px;
      margin-top: 20px;
    }
    .titulo-banner h1,
    .titulo-sub {
      font-size: 3em;
      margin: 0;
      color: #b78946;
      text-shadow: 0 0 10px rgba(183,137,70,0.6);
    }
    @media (max-width: 600px) {
      .titulo-banner h1,
      .titulo-sub {
        font-size: 2em;
      }
    }

    .marco-texto {
      background-color: rgba(0, 0, 0, 0.5);
      padding: 15px;
      border-radius: 10px;
      box-shadow: 0 0 10px rgba(183,137,70,0.4);
      display: inline-block;
      max-width: 90%;
      text-align: center;
    }

    .countdown {
      display: flex;
      justify-content: center;
      gap: 20px;
      font-size: 2em;
    }
    .label {
      font-size: 0.5em;
    }

    .button {
      display: inline-block;
      background: #b78946;
      color: #000;
      padding: 15px 30px;
      text-decoration: none;
      border-radius: 5px;
      font-weight: bold;
      box-shadow: 0 0 10px rgba(183,137,70,0.6);
      margin: 20px auto;
    }

    .photo-gallery {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 20px;
      padding: 10px;
    }
    .photo-frame {
      border: 4px solid #b78946;
      box-shadow: 0 0 15px rgba(183,137,70,0.6);
      width: 100%;
      max-width: 250px;
    }
    .photo-frame img {
      width: 100%;
      display: block;
    }

    .input-nombre {
      padding: 10px;
      font-size: 1rem;
      border-radius: 5px;
      border: none;
      margin-top: 15px;
      width: 80%;
      max-width: 400px;
      text-align: center;
    }

    .confirmacion {
      text-align: center;
      margin-top: 20px;
    }
    .confirmacion .button {
      display: inline-block;
      margin-top: 10px;
    }

    .itinerario-item {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 15px;
      margin: 20px 0;
      flex-wrap: wrap;
    }
    .itinerario-item span {
      display: inline-block;
      text-align: center;
      max-width: 250px;
      font-size: 1.2em;
      font-style: italic;
    }
    .itinerario-item img {
      height: 3em;
      max-height: 90px;
      width: auto;
      background-color: #b78946;
      border-radius: 50%;
      padding: 10px;
      box-shadow: 0 0 10px rgba(183,137,70,0.9);
    }

    @media (max-width: 600px) {
      .countdown {
        flex-direction: column;
        gap: 10px;
      }
      .main-photo {
        width: 180px;
        height: 180px;
      }
    }
  </style>
</head>
<body>

  <!-- Decoraciones -->
  <img src="00.png" alt="Decoración esquina izquierda" class="decoracion-000">
  <img src="000.png" alt="Decoración esquina derecha" class="decoracion-00">

  <div class="encabezado-imagen">
    <img src="n.png" alt="Decoración encabezado">
  </div>

  <section class="hero">
    <div class="main-photo">
      <img src="3.jpeg" alt="Foto principal de Arizbeth">
    </div>
    <div class="titulo-banner">
      <h1>Arizbeth Velázquez Velázquez</h1>
    </div>
    <p class="marco-texto">
      Será un sueño hecho realidad, y quiero que tú formes parte de este capítulo único en mi vida.
    </p>
  </section>

  <div class="content">
    <!-- Countdown -->
    <div class="marco-texto countdown" id="countdown">
      <div><span id="days">0</span><div class="label">Días</div></div>
      <div><span id="hours">0</span><div class="label">Horas</div></div>
      <div><span id="minutes">0</span><div class="label">Minutos</div></div>
      <div><span id="seconds">0</span><div class="label">Segundos</div></div>
    </div>

    <!-- Padres y padrinos -->
    <div class="section">
      <div class="marco-texto">
        <h2><em>📅 30 de agosto de 2025</em></h2>
        <h2 class="titulo-sub">MADRE</h2>
        <p>María Lourdes Velázquez Velázquez</p>
        <h2 class="titulo-sub">PADRINOS</h2>
        <p>José de Jesús Velázquez Velázquez & María Del Carmen Arellano Casas</p>
      </div>
    </div>

    <!-- Galería -->
    <div class="photo-gallery">
      <div class="photo-frame"><img src="1.jpeg" alt="Arizbeth 1"></div>
      <div class="photo-frame"><img src="2.jpeg" alt="Arizbeth 2"></div>
      <div class="photo-frame"><img src="7.jpeg" alt="Arizbeth 3"></div>
      <div class="photo-frame"><img src="4.jpeg" alt="Arizbeth 4"></div>
    </div>

    <!-- Confirmación de asistencia -->
    <div class="confirmacion">
      <input id="nombreInvitado" class="input-nombre" type="text" placeholder="Escribe tu nombre completo aquí...">
      <a id="botonConfirmar" class="button" href="#">Confirmar Asistencia</a>
    </div>

    <script>
      document.getElementById("botonConfirmar").addEventListener("click", function(e) {
        e.preventDefault();
        let nombre = document.getElementById("nombreInvitado").value.trim();
        if (nombre === "") {
          alert("Por favor escribe tu nombre antes de confirmar.");
          return;
        }
        let mensaje = `Hola, soy ${nombre} confirmo mi asistencia a los XV de Arizbeth Velázquez con __ acompañantes`;
        let url = `https://wa.me/522212009038?text=${encodeURIComponent(mensaje)}`;
        window.open(url, "_blank");
      });
    </script>

    <!-- Itinerario -->
    <div class="marco-texto">
      <h2 class="titulo-sub">ITINERARIO</h2>
      <div class="itinerario-item"><span>MISA: 6:00 PM</span><img src="https://cdn-icons-png.flaticon.com/512/2300/2300538.png" alt="Misa"></div>
      <div class="itinerario-item"><span>RECEPCIÓN: 7:00 PM</span><img src="https://cdn-icons-png.flaticon.com/512/3848/3848453.png" alt="Recepción"></div>
      <div class="itinerario-item"><span>CENA: 9:00 PM</span><img src="https://cdn-icons-png.flaticon.com/512/1046/1046874.png" alt="Cena"></div>
      <div class="itinerario-item"><span>VALS: 10:00 PM</span><img src="https://cdn-icons-png.flaticon.com/512/2251/2251861.png" alt="Vals"></div>
      <div class="itinerario-item"><span>MAÑANITAS: 11:00 PM</span><img src="https://cdn-icons-png.flaticon.com/512/2454/2454313.png" alt="Mañanitas"></div>
      <div class="itinerario-item"><span>DESPEDIDA: 2:00 AM</span><img src="https://cdn-icons-png.flaticon.com/512/5578/5578938.png" alt="Fin"></div>
    </div>

    <!-- Ubicación Iglesia -->
    <div class="section">
      <div class="marco-texto">
        <p class="titulo-sub" style="font-size: 20px;">Acompáñanos a la ceremonia religiosa en:</p>
        <p><strong>Iglesia de San José Chapulco</strong></p>
        <img src="iglesia.jpeg" alt="Iglesia de San José Chapulco" style="width: 100%; max-width: 500px; border-radius: 10px; box-shadow: 0 0 10px rgba(183,137,70,0.6); margin-bottom: 20px;">
        <div style="margin-top: 15px;">
          <a href="https://maps.app.goo.gl/jdRLrqt1LKBSVNtv5?g_st=aw" target="_blank" class="button">📍 Ver ubicación en Google Maps</a>
        </div>
      </div>
    </div>

    <!-- Ubicación Recepción -->
    <div class="section">
      <div class="marco-texto">
        <p class="titulo-sub" style="font-size: 20px;">RECEPCIÓN</p>
        <p><strong>SALÓN JARDÍN LAS PALMAS</strong></p>
        <img src="salon.jpeg" alt="Salón" style="width: 100%; max-width: 500px; border-radius: 10px; box-shadow: 0 0 10px rgba(183,137,70,0.6); margin-bottom: 20px;">
        <div style="margin-top: 15px;">
          <a href="https://maps.app.goo.gl/9aWNt2qVhpQRmccz6" target="_blank" class="button">📍 Ver ubicación en Google Maps</a>
        </div>
      </div>
    </div>
  </div>

  <script>
    const eventDate = new Date("2025-08-30T00:00:00").getTime();
    const countdown = () => {
      const now = new Date().getTime();
      const distance = eventDate - now;
      const days = Math.floor(distance / (1000 * 60 * 60 * 24));
      const hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
      const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
      const seconds = Math.floor((distance % (1000 * 60)) / 1000);
      document.getElementById("days").innerText = days;
      document.getElementById("hours").innerText = hours;
      document.getElementById("minutes").innerText = minutes;
      document.getElementById("seconds").innerText = seconds;
    };
    setInterval(countdown, 1000);
  </script>
</body>
</html>
