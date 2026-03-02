# WIEBE-S.A.
WIEBE. S.Y.C.A.
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>WIEBE S.Y.C.A</title>
    <style>
        /* Grundfarben */
        body {
            font-family: 'Arial', sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f5f5f5;
            color: #222;
        }

        header {
            background-color: #333;
            color: #fff;
            padding: 20px 0;
            text-align: center;
        }

        header h1 {
            margin: 0;
            font-size: 2em;
            letter-spacing: 2px;
        }

        header p {
            margin: 5px 0 0 0;
            font-size: 1.1em;
        }

        nav {
            background-color: #444;
            display: flex;
            justify-content: center;
            gap: 30px;
            padding: 10px 0;
        }

        nav a {
            color: #fff;
            text-decoration: none;
            font-weight: bold;
            transition: color 0.3s;
        }

        nav a:hover {
            color: #ffcc00;
        }

        section {
            max-width: 900px;
            margin: 40px auto;
            padding: 0 20px;
        }

        h2 {
            color: #333;
            border-bottom: 2px solid #333;
            display: inline-block;
            padding-bottom: 5px;
        }

        p {
            line-height: 1.7;
            margin-top: 15px;
        }

        .contact {
            background-color: #222;
            color: #fff;
            text-align: center;
            padding: 30px 20px;
        }

        .contact a {
            color: #ffcc00;
            text-decoration: none;
            font-weight: bold;
        }

        footer {
            text-align: center;
            padding: 15px;
            background-color: #333;
            color: #fff;
        }

        @media (max-width: 600px) {
            nav {
                flex-direction: column;
                gap: 15px;
            }
        }
    </style>
</head>
<body>
    <header>
        <h1>WIEBE S.I.C.A</h1>
        <p>Teléfono: <a href="tel:+5950983822331" style="color: #ffcc00;">0983 822 331</a></p>
    </header>

    <nav>
        <a href="#about">Sobre Nosotros</a>
        <a href="#services">Servicios</a>
        <a href="#contact">Contacto</a>
    </nav>

    <section id="about">
        <h2>Sobre Nosotros</h2>
        <p>
            Somos una empresa chaqueña dedicada al desarrollo de diversos servicios, incluyendo trabajos de construcción menor, tales como corte de paredes, pisos y adecuaciones en general.
        </p>
        <p>
            Asimismo, ofrecemos el servicio de construcción de viviendas para nuevos hogares, adaptándonos a las necesidades y preferencias de cada cliente.
        </p>
        <p>
            Nos caracterizamos por brindar un servicio responsable, transparente y personalizado, acompañando al cliente en cada etapa del proceso.
        </p>
    </section>

    <section id="services">
        <h2>Servicios y Requisitos</h2>
        <p>
            Para el inicio de cada obra, el cliente deberá presentar la documentación y habilitación de construcción correspondiente. A partir de ello, realizamos un presupuesto general de la obra, de acuerdo con el proyecto solicitado, el tipo de construcción y el lugar donde se ejecutará.
        </p>
        <p>
            Brindamos servicios de construcción menor, adecuaciones y construcción de viviendas, con atención personalizada y seguimiento en cada etapa.
        </p>
        <p>
            <strong>Horario de atención:</strong> Lunes a Viernes, 08:00 - 18:00
        </p>
    </section>

    <section id="contact" class="contact">
        <h2>Contacto</h2>
        <p>Teléfono: <a href="tel:+598983822331">0983 822 331</a></p>
        <p>Email: <a href="mailto:info@wiebe.com.py">info@wiebe.com.py</a></p>
        <p>Dirección: Loma Plata, Chaco, Paraguay</p>
    </section>

    <footer>
        &copy; 2026 WIEBE S.I.C.A - Todos los derechos reservados
    </footer>
</body>
</html>
