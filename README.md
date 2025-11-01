<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Polirovka Style - Профессиональный детейлинг в Набережных Челнах</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #000000;
            --secondary: #ffffff;
            --accent: #e30613;
            --gray: #f5f5f5;
            --dark-gray: #333333;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Montserrat', sans-serif;
            line-height: 1.6;
            color: var(--dark-gray);
            background: var(--secondary);
            overflow-x: hidden;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header */
        header {
            background: var(--secondary);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        .header-top {
            background: var(--primary);
            color: var(--secondary);
            padding: 10px 0;
            font-size: 0.9rem;
        }

        .header-top .container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .contact-info {
            display: flex;
            gap: 2rem;
        }

        .contact-info a {
            color: var(--secondary);
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .social-links {
            display: flex;
            gap: 1rem;
        }

        .social-links a {
            color: var(--secondary);
            text-decoration: none;
            font-size: 1.1rem;
        }

        .header-main {
            padding: 1rem 0;
            background: var(--secondary);
        }

        .header-main .container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .logo img {
            height: 50px;
        }

        .logo-text {
            display: flex;
            flex-direction: column;
        }

        .logo-text h1 {
            font-size: 1.8rem;
            font-weight: 800;
            color: var(--primary);
            margin: 0;
        }

        .logo-text span {
            font-size: 0.9rem;
            color: var(--accent);
            font-weight: 600;
        }

        .nav-menu {
            display: flex;
            gap: 2rem;
        }

        .nav-menu a {
            text-decoration: none;
            color: var(--primary);
            font-weight: 600;
            font-size: 0.95rem;
            text-transform: uppercase;
            transition: color 0.3s;
        }

        .nav-menu a:hover {
            color: var(--accent);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.7)), url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" width="1200" height="600" viewBox="0 0 1200 600"><rect fill="%23333" width="1200" height="600"/></svg>');
            background-size: cover;
            background-position: center;
            color: var(--secondary);
            padding: 180px 0 100px;
            text-align: center;
        }

        .hero h2 {
            font-size: 3.5rem;
            font-weight: 800;
            margin-bottom: 1.5rem;
            text-transform: uppercase;
        }

        .hero p {
            font-size: 1.3rem;
            margin-bottom: 3rem;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
        }

        .btn {
            display: inline-block;
            padding: 15px 35px;
            background: var(--accent);
            color: var(--secondary);
            text-decoration: none;
            font-weight: 700;
            text-transform: uppercase;
            border-radius: 5px;
            transition: all 0.3s;
            border: 2px solid var(--accent);
        }

        .btn:hover {
            background: transparent;
            color: var(--accent);
        }

        .btn-secondary {
            background: transparent;
            border-color: var(--secondary);
            margin-left: 1rem;
        }

        .btn-secondary:hover {
            background: var(--secondary);
            color: var(--primary);
        }

        /* Services */
        .services {
            padding: 100px 0;
            background: var(--gray);
        }

        .section-title {
            text-align: center;
            margin-bottom: 4rem;
        }

        .section-title h2 {
            font-size: 2.5rem;
            font-weight: 800;
            color: var(--primary);
            margin-bottom: 1rem;
            text-transform: uppercase;
        }

        .section-title p {
            font-size: 1.1rem;
            color: var(--dark-gray);
            max-width: 600px;
            margin: 0 auto;
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }

        .service-card {
            background: var(--secondary);
            padding: 2.5rem 2rem;
            text-align: center;
            border-radius: 10px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.1);
            transition: transform 0.3s;
        }

        .service-card:hover {
            transform: translateY(-10px);
        }

        .service-card i {
            font-size: 3rem;
            color: var(--accent);
            margin-bottom: 1.5rem;
        }

        .service-card h3 {
            font-size: 1.3rem;
            font-weight: 700;
            margin-bottom: 1rem;
            color: var(--primary);
        }

        .service-card p {
            color: var(--dark-gray);
            margin-bottom: 1.5rem;
        }

        .price {
            font-size: 1.5rem;
            font-weight: 800;
            color: var(--accent);
        }

        /* About */
        .about {
            padding: 100px 0;
            background: var(--secondary);
        }

        .about-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
        }

        .about-text h2 {
            font-size: 2.5rem;
            font-weight: 800;
            margin-bottom: 2rem;
            color: var(--primary);
        }

        .about-text p {
            margin-bottom: 1.5rem;
            font-size: 1.1rem;
            line-height: 1.8;
        }

        .about-image {
            background: var(--gray);
            height: 400px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 4rem;
            color: var(--accent);
        }

        /* Gallery */
        .gallery {
            padding: 100px 0;
            background: var(--gray);
        }

        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 1.5rem;
        }

        .gallery-item {
            height: 250px;
            background: var(--dark-gray);
            border-radius: 10px;
            overflow: hidden;
            position: relative;
        }

        .gallery-item::before {
            content: '🚗';
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 3rem;
            color: var(--secondary);
        }

        /* Advantages */
        .advantages {
            padding: 100px 0;
            background: var(--secondary);
        }

        .advantages-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
        }

        .advantage-card {
            text-align: center;
            padding: 2rem;
        }

        .advantage-card i {
            font-size: 3rem;
            color: var(--accent);
            margin-bottom: 1.5rem;
        }

        .advantage-card h3 {
            font-size: 1.3rem;
            font-weight: 700;
            margin-bottom: 1rem;
            color: var(--primary);
        }

        /* Contact */
        .contact {
            padding: 100px 0;
            background: var(--primary);
            color: var(--secondary);
        }

        .contact-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
        }

        .contact-info h2 {
            font-size: 2.5rem;
            font-weight: 800;
            margin-bottom: 2rem;
        }

        .contact-details {
            margin-bottom: 2rem;
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 1rem;
            margin-bottom: 1.5rem;
            font-size: 1.1rem;
        }

        .contact-item i {
            color: var(--accent);
            font-size: 1.3rem;
            width: 20px;
        }

        .contact-form {
            background: var(--secondary);
            padding: 3rem;
            border-radius: 10px;
        }

        .contact-form h3 {
            color: var(--primary);
            font-size: 1.5rem;
            font-weight: 700;
            margin-bottom: 2rem;
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            color: var(--primary);
            font-weight: 600;
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 1rem;
            font-family: 'Montserrat', sans-serif;
        }

        .form-group textarea {
            height: 120px;
            resize: vertical;
        }

        .btn-dark {
            background: var(--primary);
            color: var(--secondary);
            border-color: var(--primary);
        }

        .btn-dark:hover {
            background: transparent;
            color: var(--primary);
        }

        /* Footer */
        footer {
            background: var(--dark-gray);
            color: var(--secondary);
            padding: 3rem 0;
            text-align: center;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-bottom: 2rem;
        }

        .footer-section h3 {
            font-size: 1.3rem;
            margin-bottom: 1.5rem;
            color: var(--accent);
        }

        .footer-bottom {
            border-top: 1px solid #555;
            padding-top: 2rem;
            font-size: 0.9rem;
        }

        /* Mobile Menu */
        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            font-size: 1.5rem;
            color: var(--primary);
            cursor: pointer;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .header-top .container {
                flex-direction: column;
                gap: 1rem;
                text-align: center;
            }

            .contact-info {
                flex-direction: column;
                gap: 1rem;
            }

            .header-main .container {
                flex-direction: column;
                gap: 1rem;
            }

            .nav-menu {
                flex-direction: column;
                text-align: center;
                gap: 1rem;
            }

            .mobile-menu-btn {
                display: block;
            }

            .hero h2 {
                font-size: 2.5rem;
            }

            .about-content {
                grid-template-columns: 1fr;
            }

            .contact-grid {
                grid-template-columns: 1fr;
            }

            .btn-secondary {
                margin-left: 0;
                margin-top: 1rem;
                display: block;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="header-top">
            <div class="container">
                <div class="contact-info">
                    <a href="tel:+79963358603">
                        <i class="fas fa-phone"></i>
                        8 (996) 335-86-03
                    </a>
                    <a href="https://wa.me/79963358603" target="_blank">
                        <i class="fab fa-whatsapp"></i>
                        WhatsApp
                    </a>
                    <a href="#">
                        <i class="fas fa-map-marker-alt"></i>
                        Набережные Челны, ГСК Гренада
                    </a>
                </div>
                <div class="social-links">
                    <a href="https://www.instagram.com/polirovka_style?igsh=N2V2enpjY2pmOGl5" target="_blank">
                        <i class="fab fa-instagram"></i>
                    </a>
                    <a href="https://t.me/polirovka_style" target="_blank">
                        <i class="fab fa-telegram"></i>
                    </a>
                    <a href="https://vk.com/polirovka_style" target="_blank">
                        <i class="fab fa-vk"></i>
                    </a>
                </div>
            </div>
        </div>
        <div class="header-main">
            <div class="container">
                <div class="logo">
                    <div class="logo-text">
                        <h1>POLIROVKA STYLE</h1>
                        <span>Профессиональный детейлинг</span>
                    </div>
                </div>
                <nav class="nav-menu">
                    <a href="#services">Услуги</a>
                    <a href="#about">О нас</a>
                    <a href="#gallery">Работы</a>
                    <a href="#advantages">Преимущества</a>
                    <a href="#contact">Контакты</a>
                </nav>
                <button class="mobile-menu-btn">
                    <i class="fas fa-bars"></i>
                </button>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="container">
            <h2>ПРОФЕССИОНАЛЬНЫЙ ДЕТЕЙЛИНГ</h2>
            <p>Вернем вашему автомобилю идеальный вид с использованием премиальных материалов и передовых технологий в Набережных Челнах</p>
            <div>
                <a href="#contact" class="btn">Записаться онлайн</a>
                <a href="#services" class="btn btn-secondary">Наши услуги</a>
            </div>
        </div>
    </section>

    <!-- Services -->
    <section id="services" class="services">
        <div class="container">
            <div class="section-title">
                <h2>НАШИ УСЛУГИ</h2>
                <p>Полный спектр услуг по детейлингу и защите вашего автомобиля</p>
            </div>
            <div class="services-grid">
                <div class="service-card">
                    <i class="fas fa-spray-can"></i>
                    <h3>Полировка кузова</h3>
                    <p>Восстановление ЛКП, удаление царапин и swirl-маркировок</p>
                    <div class="price">от 15 000 ₽</div>
                </div>
                <div class="service-card">
                    <i class="fas fa-shield-alt"></i>
                    <h3>Керамическое покрытие</h3>
                    <p>Защита кузова на 2-3 года с гарантией от сколов и царапин</p>
                    <div class="price">от 35 000 ₽</div>
                </div>
                <div class="service-card">
                    <i class="fas fa-car-side"></i>
                    <h3>Полный детейлинг</h3>
                    <p>Комплексная обработка кузова и салона с защитой всех поверхностей</p>
                    <div class="price">от 25 000 ₽</div>
                </div>
                <div class="service-card">
                    <i class="fas fa-soap"></i>
                    <h3>Химчистка салона</h3>
                    <p>Глубокая очистка салона с нанесением защитных составов</p>
                    <div class="price">от 12 000 ₽</div>
                </div>
            </div>
        </div>
    </section>

    <!-- About -->
    <section id="about" class="about">
        <div class="container">
            <div class="about-content">
                <div class="about-text">
                    <h2>О КОМПАНИИ POLIROVKA STYLE</h2>
                    <p>Мы - команда профессионалов с многолетним опытом в сфере детейлинга автомобилей. Наша миссия - вернуть вашему автомобилю первоначальный вид и обеспечить ему надежную защиту.</p>
                    <p>Используем только сертифицированные материалы премиум-класса и современное оборудование. Каждый проект для нас - это возможность продемонстрировать высочайший уровень качества.</p>
                    <p>Работаем с автомобилями любых марок и годов выпуска. Гарантируем индивидуальный подход к каждому клиенту.</p>
                </div>
                <div class="about-image">
                    🚗
                </div>
            </div>
        </div>
    </section>

    <!-- Gallery -->
    <section id="gallery" class="gallery">
        <div class="container">
            <div class="section-title">
                <h2>НАШИ РАБОТЫ</h2>
                <p>Результаты, которые говорят сами за себя</p>
            </div>
            <div class="gallery-grid">
                <div class="gallery-item"></div>
                <div class="gallery-item"></div>
                <div class="gallery-item"></div>
                <div class="gallery-item"></div>
                <div class="gallery-item"></div>
                <div class="gallery-item"></div>
            </div>
        </div>
    </section>

    <!-- Advantages -->
    <section id="advantages" class="advantages">
        <div class="container">
            <div class="section-title">
                <h2>НАШИ ПРЕИМУЩЕСТВА</h2>
                <p>Почему выбирают именно нас</p>
            </div>
            <div class="advantages-grid">
                <div class="advantage-card">
                    <i class="fas fa-award"></i>
                    <h3>Гарантия качества</h3>
                    <p>Даем гарантию на все виды работ и используемые материалы</p>
                </div>
                <div class="advantage-card">
                    <i class="fas fa-clock"></i>
                    <h3>Работаем быстро</h3>
                    <p>Соблюдаем agreed сроки без потери качества</p>
                </div>
                <div class="advantage-card">
                    <i class="fas fa-shield-alt"></i>
                    <h3>Премиум материалы</h3>
                    <p>Используем только проверенные материалы премиум-класса</p>
                </div>
                <div class="advantage-card">
                    <i class="fas fa-user-tie"></i>
                    <h3>Опытные мастера</h3>
                    <p>Команда профессионалов с многолетним опытом</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact -->
    <section id="contact" class="contact">
        <div class="container">
            <div class="contact-grid">
                <div class="contact-info">
                    <h2>КОНТАКТЫ</h2>
                    <div class="contact-details">
                        <div class="contact-item">
                            <i class="fas fa-map-marker-alt"></i>
                            <span>г. Набережные Челны, ГСК Гренада</span>
                        </div>
                        <div class="contact-item">
                            <i class="fas fa-phone"></i>
                            <span>8 (996) 335-86-03</span>
                        </div>
                        <div class="contact-item">
                            <i class="fas fa-clock"></i>
                            <span>Пн-Пт: 9:00-21:00<br>Сб-Вс: 10:00-20:00</span>
                        </div>
                    </div>
                    <div class="social-links">
                        <a href="https://www.instagram.com/polirovka_style?igsh=N2V2enpjY2pmOGl5" target="_blank" class="btn">
                            <i class="fab fa-instagram"></i> Instagram
                        </a>
                        <a href="https://wa.me/79963358603" target="_blank" class="btn" style="background: #25D366; border-color: #25D366; margin-left: 1rem;">
                            <i class="fab fa-whatsapp"></i> WhatsApp
                        </a>
                    </div>
                </div>
                <div class="contact-form">
                    <h3>ОНЛАЙН-ЗАПИСЬ</h3>
                    <form id="bookingForm">
                        <div class="form-group">
                            <label for="name">Ваше имя</label>
                            <input type="text" id="name" name="name" required>
                        </div>
                        <div class="form-group">
                            <label for="phone">Телефон</label>
                            <input type="tel" id="phone" name="phone" required>
                        </div>
                        <div class="form-group">
                            <label for="car">Марка и модель авто</label>
                            <input type="text" id="car" name="car" required>
                        </div>
                        <div class="form-group">
                            <label for="service">Услуга</label>
                            <select id="service" name="service" required>
                                <option value="">Выберите услугу</option>
                                <option value="polish">Полировка кузова</option>
                                <option value="ceramic">Керамическое покрытие</option>
                                <option value="detailing">Полный детейлинг</option>
                                <option value="cleaning">Химчистка салона</option>
                            </select>
                        </div>
                        <button type="submit" class="btn btn-dark" style="width: 100%;">Отправить заявку</button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <h3>POLIROVKA STYLE</h3>
                    <p>Профессиональный детейлинг автомобилей в Набережных Челнах. Вернем вашему авто идеальный вид!</p>
                </div>
                <div class="footer-section">
                    <h3>КОНТАКТЫ</h3>
                    <p>📞 8 (996) 335-86-03</p>
                    <p>📍 Набережные Челны, ГСК Гренада</p>
                    <p>🕒 Ежедневно 9:00-21:00</p>
                </div>
                <div class="footer-section">
                    <h3>УСЛУГИ</h3>
                    <p>Полировка кузова</p>
                    <p>Керамическое покрытие</p>
                    <p>Детейлинг салона</p>
                    <p>Химчистка</p>
                </div>
            </div>
            <div class="footer-bottom">
                <p>&copy; 2024 Polirovka Style. Все права защищены.</p>
            </div>
        </div>
    </footer>

    <script>
        // Mobile menu
        const mobileMenuBtn = document.querySelector('.mobile-menu-btn');
        const navMenu = document.querySelector('.nav-menu');

        mobileMenuBtn.addEventListener('click', () => {
            navMenu.style.display = navMenu.style.display === 'flex' ? 'none' : 'flex';
        });

        // Form handling
        document.getElementById('bookingForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const formData = {
                name: document.getElementById('name').value,
                phone: document.getElementById('phone').value,
                car: document.getElementById('car').value,
                service: document.getElementById('service').value
            };
            
            alert('Спасибо! Ваша заявка принята. Мы свяжемся с вами в течение 15 минут для подтверждения записи.');
            this.reset();
        });

        // Smooth scrolling
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Auto-fill phone
        document.getElementById('phone').addEventListener('focus', function() {
            if (!this.value) {
                this.value = '+7 (996) 335-86-03';
            }
        });
    </script>
</body>
</html>
