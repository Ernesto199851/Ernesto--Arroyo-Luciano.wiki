
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>ESHAMEX - Bienestar en el corazón de cada espacio</title>
  <style>
    /* Reset básico */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }
    body {
      background-color: #f9f9f9;
      color: #333;
      line-height: 1.6;
    }
    header {
      background-color: #004d40;
      color: #fff;
      padding: 20px;
      text-align: center;
    }
    header img {
      max-height: 60px;
      margin-bottom: 10px;
    }
    header h1 {
      font-size: 1.8rem;
      margin-bottom: 5px;
    }
    header p {
      font-style: italic;
      font-size: 1.1rem;
      margin-bottom: 15px;
    }
    .btn-contacto {
      background-color: #00796b;
      color: white;
      padding: 12px 25px;
      border: none;
      border-radius: 30px;
      font-weight: 600;
      cursor: pointer;
      transition: background-color 0.3s ease;
      text-decoration: none;
      display: inline-block;
    }
    .btn-contacto:hover {
      background-color: #004d40;
    }
    main {
      max-width: 960px;
      margin: 40px auto;
      padding: 0 20px;
    }
    section {
      margin-bottom: 50px;
    }
    h2 {
      color: #004d40;
      margin-bottom: 20px;
      font-size: 1.8rem;
      border-bottom: 3px solid #00796b;
      padding-bottom: 5px;
    }
    ul {
      list-style: none;
      padding-left: 0;
    }
    ul li {
      margin-bottom: 12px;
      padding-left: 24px;
      position: relative;
      font-size: 1.1rem;
    }
    ul li::before {
      content: "✓";
      position: absolute;
      left: 0;
      color: #00796b;
      font-weight: bold;
    }
    .portfolio-images {
      display: flex;
      flex-wrap: wrap;
      gap: 15px;
      justify-content: center;
    }
    .portfolio-images img {
      width: 280px;
      border-radius: 8px;
      box-shadow: 0 3px 10px rgba(0,0,0,0.1);
    }
    blockquote {
      font-style: italic;
      color: #555;
      border-left: 4px solid #00796b;
      margin-left: 0;
      padding-left: 15px;
      max-width: 700px;
      margin: 0 auto;
      font-size: 1.1rem;
    }
    footer {
      text-align: center;
      background-color: #004d40;
      color: #fff;
      padding: 20px 10px;
      font-size: 0.9rem;
    }
    /* Formulario simple */
    form {
      max-width: 480px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 15px;
    }
    form input, form textarea {
      padding: 10px;
      border: 1px solid #ccc;
      border-radius: 5px;
      font-size: 1rem;
      resize: vertical;
    }
    form button {
      background-color: #00796b;
      color: white;
      border: none;
      padding: 12px;
      font-weight: 600;
      border-radius: 30px;
      cursor: pointer;
      transition: background-color 0.3s ease;
    }
    form button:hover {
      background-color: #004d40;
    }
    @media(max-width:600px){
      .portfolio-images img {
        width: 100%;
      }
    }
  </style>
</head>
<body>

<header>
  <!-- Cambia 'logo.png' por la ruta de tu logo -->
  <img src="logo.png" alt="ESHAMEX Logo" />
  <h1>ESHAMEX</h1>
  <p>Bienestar en el corazón de cada espacio</p>
  <a href="#contacto" class="btn-contacto">Solicita una cotización</a>
</header>

<main>
  <section id="sobre-nosotros">
    <h2>Sobre nosotros</h2>
    <p>En ESHAMEX nos especializamos en la <strong>dirección, gestión y construcción</strong> de proyectos residenciales y comerciales. Integramos diseño, técnica y pasión para crear espacios que generan bienestar.</p>
  </section>

  <section id="servicios">
    <h2>Nuestros servicios</h2>
    <ul>
      <li>Dirección de obra profesional</li>
      <li>Construcción residencial y comercial</li>
      <li>Remodelaciones y ampliaciones</li>
      <li>Gestión de permisos y trámites</li>
      <li>Colaboración con arquitectos y DROs</li>
    </ul>
  </section>

  <section id="por-que-elegirnos">
    <h2>¿Por qué elegirnos?</h2>
    <ul>
      <li>Transparencia en costos y tiempos</li>
      <li>Supervisión profesional y continua</li>
      <li>Red confiable de expertos</li>
      <li>Atención personalizada</li>
      <li>Compromiso con el bienestar del cliente</li>
    </ul>
  </section>

  <section id="portafolio">
    <h2>Portafolio</h2>
    <div class="portfolio-images">
      <img src="https://images.unsplash.com/photo-1501594907352-04cda38ebc29?auto=format&fit=crop&w=400&q=80" alt="Proyecto ejemplo 1" />
      <img src="https://images.unsplash.com/photo-1560448204-e02f11c3d0e2?auto=format&fit=crop&w=400&q=80" alt="Proyecto ejemplo 2" />
      <img src="https://images.unsplash.com/photo-1494526585095-c41746248156?auto=format&fit=crop&w=400&q=80" alt="Proyecto ejemplo 3" />
      <img src="https://images.unsplash.com/photo-1486308510493-cb37a0d04558?auto=format&fit=crop&w=400&q=80" alt="Proyecto ejemplo 4" />
    </div>
  </section>

  <section id="testimonios">
    <h2>Testimonios</h2>
    <blockquote>“Gracias a ESHAMEX logramos construir nuestra casa sin complicaciones. Cumplieron en tiempo y forma.” – Cliente satisfecho</blockquote>
  </section>

  <section id="contacto">
    <h2>Contacto</h2>
    <form action="mailto:tu-email@ejemplo.com" method="post" enctype="text/plain">
      <input type="text" name="nombre" placeholder="Tu nombre" required />
      <input type="email" name="email" placeholder="Tu correo electrónico" required />
      <textarea name="mensaje" rows="4" placeholder="Escribe tu mensaje" required></textarea>
      <button type="submit">Enviar mensaje</button>
    </form>
    <p style="text-align:center; margin-top:15px;">
      📞 WhatsApp: <a href="https://wa.me/52 2227159099" target="_blank" rel="noopener noreferrer">+52 1 234 567 890</a><br />
      📧 Email: <a href="mailto:contacto@eshamex.com">contacto@eshamex.com</a>
    </p>
  </section>
</main>

<footer>
  &copy; 2025 ESHAMEX. Todos los derechos reservados.
</footer>

</body>
</html>
