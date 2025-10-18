Welcome to the youssf- wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>عسلوير - Modern Clothing Store</title>
    <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500;700&display=swap">
    <style>
        /* Global Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Roboto', sans-serif;
            background-color: #121212;
            color: #ffffff;
            line-height: 1.6;
        }
        a {
            text-decoration: none;
            color: inherit;
        }
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header */
        header {
            background-color: #1e1e1e;
            padding: 10px 0;
            position: sticky;
            top: 0;
            z-index: 100;
        }
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .logo {
            font-size: 24px;
            font-weight: 700;
            color: #ffffff;
        }
        .search-bar {
            flex: 1;
            max-width: 400px;
            margin: 0 20px;
            display: flex;
        }
        .search-bar input {
            flex: 1;
            padding: 10px;
            border: none;
            border-radius: 4px 0 0 4px;
            background-color: #2a2a2a;
            color: #ffffff;
        }
        .search-bar button {
            padding: 10px 15px;
            border: none;
            background-color: #007bff;
            color: #ffffff;
            border-radius: 0 4px 4px 0;
            cursor: pointer;
        }
        nav ul {
            list-style: none;
            display: flex;
        }
        nav ul li {
            margin-left: 20px;
        }
        nav ul li a {
            padding: 10px;
            transition: background-color 0.3s;
        }
        nav ul li a:hover {
            background-color: #333;
            border-radius: 4px;
        }

        /* Main Content */
        main {
            display: flex;
            margin-top: 20px;
        }
        .featured-visual {
            flex: 1;
            margin-right: 20px;
        }
        .featured-visual img {
            width: 100%;
            height: auto;
            border-radius: 8px;
        }
        .products-section {
            flex: 2;
        }
        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
        }
        .product-card {
            background-color: #1e1e1e;
            border-radius: 8px;
            overflow: hidden;
            transition: transform 0.3s, box-shadow 0.3s;
        }
        .product-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.5);
        }
        .product-image {
            width: 100%;
            height: 200px;
            background-color: #333;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #aaa;
        }
        .product-info {
            padding: 15px;
        }
        .product-name {
            font-size: 18px;
            font-weight: 500;
            margin-bottom: 5px;
        }
        .product-description {
            font-size: 14px;
            color: #ccc;
            margin-bottom: 10px;
        }
        .whatsapp-btn {
            display: inline-block;
            background-color: #25d366;
            color: #ffffff;
            padding: 10px 15px;
            border-radius: 4px;
            transition: background-color 0.3s;
        }
        .whatsapp-btn:hover {
            background-color: #128c7e;
        }

        /* Footer */
        footer {
            background-color: #1e1e1e;
            padding: 20px 0;
            margin-top: 40px;
            text-align: center;
        }
        .footer-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
        }
        .contact-info {
            font-size: 14px;
            color: #ccc;
        }
        .copyright {
            font-size: 12px;
            color: #888;
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                align-items: stretch;
            }
            .search-bar {
                margin: 10px 0;
                max-width: none;
            }
            nav ul {
                justify-content: center;
                margin-top: 10px;
            }
            nav ul li {
                margin: 0 10px;
            }
            main {
                flex-direction: column;
            }
            .featured-visual {
                margin-right: 0;
                margin-bottom: 20px;
            }
            .products-grid {
                grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            }
            .footer-content {
                flex-direction: column;
                text-align: center;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="container header-content">
            <div class="logo">عسلوير</div>
            <div class="search-bar">
                <input type="text" placeholder="Search for products...">
                <button>Search</button>
            </div>
            <nav>
                <ul>
                    <li><a href="#mens">Men's Clothing</a></li>
                    <li><a href="#womens">Women's Clothing</a></li>
                    <li><a href="#accessories">Accessories</a></li>
                    <li><a href="#sale">Sale</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <main class="container">
        <div class="featured-visual">
            <img src="https://via.placeholder.com/400x600?text=Stylish+Man" alt="Stylish Man">
        </div>
        <div class="products-section">
            <h2>Featured Products</h2>
            <div class="products-grid">
                <div class="product-card">
                    <div class="product-image">Product Image</div>
                    <div class="product-info">
                        <div class="product-name">Classic T-Shirt</div>
                        <div class="product-description">Comfortable cotton t-shirt for everyday wear.</div>
                        <a href="https://wa.me/1234567890?text=Hi,%20I'm%20interested%20in%20the%20Classic%20T-Shirt" class="whatsapp-btn">Contact via WhatsApp</a>
                    </div>
                </div>
                <div class="product-card">
                    <div class="product-image">Product Image</div>
                    <div class="product-info">
                        <div class="product-name">Elegant Dress</div>
                        <div class="product-description">Stylish dress perfect for any occasion.</div>
                        <a href="https://wa.me/1234567890?text=Hi,%20I'm%20interested%20in%20the%20Elegant%20Dress" class="whatsapp-btn">Contact via WhatsApp</a>
                    </div>
                </div>
                <div class="product-card">
                    <div class="product-image">Product Image</div>
                    <div class="product-info">
                        <div class="product-name">Leather Belt</div>
                        <div class="product-description">High-quality leather belt for a polished look.</div>
                        <a href="https://wa.me/1234567890?text=Hi,%20I'm%20interested%20in%20the%20Leather%20Belt" class="whatsapp-btn">Contact via WhatsApp</a>
                    </div>
                </div>
                <div class="product-card">
                    <div class="product-image">Product Image</div>
                    <div class="product-info">
                        <div class="product-name">Casual Jeans</div>
                        <div class="product-description">Durable jeans for casual outings.</div>
                        <a href="https://wa.me/1234567890?text=Hi,%20I'm%20interested%20in%20the%20Casual%20Jeans" class="whatsapp-btn">Contact via WhatsApp</a>
                    </div>
                </div>
                <div class="product-card">
                    <div class="product-image">Product Image</div>
                    <div class="product-info">
                        <div class="product-name">Silk Scarf</div>
                        <div class="product-description">Luxurious silk scarf to elevate your style.</div>
                        <a href="https://wa.me/1234567890?text=Hi,%20I'm%20interested%20in%20the%20Silk%20Scarf" class="whatsapp-btn">Contact via WhatsApp</a>
                    </div>
                </div>
                <div class="product-card">
                    <div class="product-image">Product Image</div>
                    <div class="product-info">
                        <div class="product-name">Sneakers</div>
                        <div class="product-description">Comfortable sneakers for active lifestyles.</div>
                        <a href="https://wa.me/1234567890?text=Hi,%20I'm%20interested%20in%20the%20Sneakers" class="whatsapp-btn">Contact via WhatsApp</a>
                    </div>
                </div>
            </div>
        </div>
    </main>

    <footer>
        <div class="container footer-content">
            <div class="contact-info">
                Contact Us: info@aslwier.com | Phone: +1 (123) 456-7890
            </div>
            <div class="copyright">
                &copy; 2023 عسلوير. All rights reserved.
            </div>
        </div>
    </footer>

    <script>
        // Simple search functionality (placeholder)
        document.querySelector('.search-bar button').addEventListener('click', function() {
            const query = document.querySelector('.search-bar input').value;
            alert('Searching for: ' + query);
        });
    </script>
</body>
</html>