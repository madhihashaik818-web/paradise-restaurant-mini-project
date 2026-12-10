<html>
<head>
    <title>Food Paradise Restaurant</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background-color: #fffaf2;
        }

        /* Navigation */
        header {
            background-color: #25150e;
            color: white;
            padding: 20px 8%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
        }

        header h1 {
            color: #ffb347;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 12px;
            font-size: 16px;
        }

        nav a:hover {
            color: #ffb347;
        }

        /* Home */
        .home {
            height: 450px;
            background: linear-gradient(
                rgba(0,0,0,0.5),
                rgba(0,0,0,0.5)
            ), url("https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=1400");

            background-size: cover;
            background-position: center;
            display: flex;
            justify-content: center;
            align-items: center;
            text-align: center;
            color: white;
        }

        .home h2 {
            font-size: 45px;
            margin-bottom: 15px;
        }

        .home p {
            font-size: 20px;
        }

        .home button {
            background-color: #ff9f1c;
            color: white;
            padding: 12px 25px;
            border: none;
            margin-top: 20px;
            cursor: pointer;
            border-radius: 5px;
        }

        /* About */
        .about {
            text-align: center;
            padding: 50px 20px;
        }

        .about h2, .menu h2, .contact h2 {
            color: #8b3a16;
            font-size: 32px;
            margin-bottom: 20px;
        }

        .about p {
            font-size: 17px;
            line-height: 1.7;
            max-width: 750px;
            margin: auto;
        }

        /* Menu */
        .menu {
            text-align: center;
            padding: 45px 8%;
            background-color: #fff1df;
        }

        .food-container {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 25px;
        }

        .food {
            background-color: white;
            width: 260px;
            padding: 15px;
            border-radius: 12px;
            box-shadow: 0 3px 12px #0002;
        }

        .food img {
            width: 100%;
            height: 170px;
            object-fit: cover;
            border-radius: 10px;
        }

        .food h3 {
            margin: 12px 0;
            color: #542510;
        }

        .food p {
            color: #555;
            margin-bottom: 10px;
        }

        .price {
            color: #d35400;
            font-size: 20px;
            font-weight: bold;
        }

        /* Contact */
        .contact {
            text-align: center;
            padding: 50px 20px;
        }

        .contact p {
            margin: 12px;
            font-size: 17px;
        }

        /* Footer */
        footer {
            background-color: #25150e;
            color: white;
            text-align: center;
            padding: 20px;
        }

        /* Responsive */
        @media(max-width: 600px) {
            header {
                justify-content: center;
                gap: 15px;
            }

            nav {
                text-align: center;
            }

            nav a {
                display: inline-block;
                margin: 7px;
            }

            .home h2 {
                font-size: 30px;
            }

            .food {
                width: 100%;
                max-width: 320px;
            }
        }
    </style>
</head>

<body>

    <!-- Header -->
    <header>
        <h1>Food Paradise</h1>

        <nav>
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#menu">Menu</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <!-- Home Section -->
    <section class="home" id="home">
        <div>
            <h2>Welcome to Food Paradise</h2>
            <p>Delicious Food, Beautiful Moments!</p>
            <button onclick="location.href='#menu'">
                Explore Menu
            </button>
        </div>
    </section>

    <!-- About Section -->
    <section class="about" id="about">
        <h2>About Our Restaurant</h2>

        <p>
            Welcome to Food Paradise Restaurant.
            We serve delicious, fresh and healthy food
            prepared with love and quality ingredients.
            Enjoy amazing food with your family and friends.
        </p>
    </section>

    <!-- Menu Section -->
    <section class="menu" id="menu">
        <h2>Our Special Menu</h2>

        <div class="food-container">

            <div class="food">
                <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=600">
                <h3>Cheese Burger</h3>
                <p>Delicious cheesy burger</p>
                <div class="price">₹149</div>
            </div>

            <div class="food">
                <img src="https://images.unsplash.com/photo- pizza?w=600"
                     alt="Pizza">
                <h3>Italian Pizza</h3>
                <p>Fresh and tasty pizza</p>
                <div class="price">₹249</div>
            </div>

            <div class="food">
                <img src="https://images.unsplash.com/photo-155 pasta?w=600"
                     alt="Pasta">
                <h3>White Sauce Pasta</h3>
                <p>Creamy and delicious pasta</p>
                <div class="price">₹199</div>
            </div>

        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <h2>Contact Us</h2>

        <p>📍 Location: Hyderabad, India</p>
        <p>📞 Phone: +91 9876543210</p>
        <p>✉ Email: foodparadise@gmail.com</p>
        <p>🕒 Opening Hours: 10 AM - 10 PM</p>
    </section>

    <!-- Footer -->
    <footer>
        <p>© 2026 Food Paradise Restaurant. All Rights Reserved.</p>
    </footer>

</body>
</html>
