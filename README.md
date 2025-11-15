# landingpage
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Landing Page</title>
    <style>
        /* Reset and base styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            color: #333;
            background-color: #f4f4f4;
        }

        /* Header */
        header {
            background: #333;
            color: white;
            padding: 1rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        nav a {
            color: white;
            margin-left: 1rem;
            text-decoration: none;
        }

        /* Hero section */
        #hero {
            text-align: center;
            padding: 4rem 2rem;
            background: linear-gradient(to right, #ff7e5f, #feb47b);
            color: white;
        }

        #hero button {
            background: #fff;
            color: #333;
            padding: 0.5rem 1rem;
            border: none;
            cursor: pointer;
            margin-top: 1rem;
        }

        /* Features section */
        #features {
            padding: 2rem;
            background: white;
        }

        .container {
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
        }

        .feature {
            flex: 1;
            min-width: 250px;
            padding: 1rem;
            margin: 1rem;
            background: #e9e9e9;
            border-radius: 8px;
            text-align: center;
        }

        /* Footer */
        footer {
            background: #333;
            color: white;
            text-align: center;
            padding: 1rem;
        }

        /* Responsive design */
        @media (max-width: 768px) {
            .container {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>
    <header>
        <h1>My Brand</h1>
        <nav>
            <a href="#home">Home</a>
            <a href="#features">Features</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>
    
    <section id="hero">
        <h2>Welcome to My Awesome Site</h2>
        <p>Discover amazing things with us.</p>
        <button>Get Started</button>
    </section>
    
    <section id="features">
        <div class="container">
            <div class="feature">
                <h3>Feature 1</h3>
                <p>map</p>
            </div>
            <div class="feature">
                <h3>Feature 2</h3>
                <p>direction.</p>
            </div>
        </div>
    </section>
    
    <footer>
        <p>&copy; 2023 My Brand. All rights reserved.</p>
    </footer>
</body>
</html>
