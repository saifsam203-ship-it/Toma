# Toma
html_code = '''<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>مشويات السلطان | تجربة شواء فاخرة</title>
    <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@300;400;500;700;800;900&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #c0392b;
            --primary-dark: #a93226;
            --secondary: #f39c12;
            --dark: #1a1a2e;
            --darker: #0f0f1a;
            --light: #f8f9fa;
            --gray: #6c757d;
            --gold: #d4af37;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Tajawal', sans-serif;
            background: var(--darker);
            color: var(--light);
            overflow-x: hidden;
        }

        /* Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: var(--dark);
        }
        ::-webkit-scrollbar-thumb {
            background: var(--primary);
            border-radius: 4px;
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 20px 50px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            transition: all 0.3s ease;
            background: transparent;
        }

        nav.scrolled {
            background: rgba(15, 15, 26, 0.95);
            backdrop-filter: blur(10px);
            padding: 15px 50px;
            box-shadow: 0 5px 30px rgba(0,0,0,0.3);
        }

        .logo {
            font-size: 28px;
            font-weight: 900;
            color: var(--gold);
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo i {
            font-size: 32px;
        }

        .nav-links {
            display: flex;
            gap: 35px;
            list-style: none;
        }

        .nav-links a {
            color: var(--light);
            text-decoration: none;
            font-size: 16px;
            font-weight: 500;
            transition: color 0.3s ease;
            position: relative;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            right: 0;
            width: 0;
            height: 2px;
            background: var(--secondary);
            transition: width 0.3s ease;
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .nav-links a:hover {
            color: var(--secondary);
        }

        .mobile-menu {
            display: none;
            font-size: 24px;
            cursor: pointer;
            color: var(--light);
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            background: linear-gradient(135deg, rgba(26,26,46,0.9), rgba(15,15,26,0.95)), 
                        url('https://images.unsplash.com/photo-1544025162-d76694265947?w=1920') center/cover;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23c0392b' fill-opacity='0.03'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
            opacity: 0.5;
        }

        .hero-content {
            position: relative;
            z-index: 2;
            max-width: 800px;
            padding: 0 20px;
        }

        .hero-badge {
            display: inline-block;
            background: rgba(192, 57, 43, 0.2);
            border: 1px solid var(--primary);
            color: var(--secondary);
            padding: 8px 25px;
            border-radius: 50px;
            font-size: 14px;
            font-weight: 600;
            margin-bottom: 25px;
            animation: fadeInDown 1s ease;
        }

        .hero h1 {
            font-size: 72px;
            font-weight: 900;
            margin-bottom: 20px;
            line-height: 1.2;
            animation: fadeInUp 1s ease 0.2s both;
        }

        .hero h1 span {
            color: var(--secondary);
            display: block;
        }

        .hero p {
            font-size: 20px;
            color: var(--gray);
            margin-bottom: 40px;
            animation: fadeInUp 1s ease 0.4s both;
        }

        .hero-buttons {
            display: flex;
            gap: 20px;
            justify-content: center;
            animation: fadeInUp 1s ease 0.6s both;
        }

        .btn {
            padding: 15px 40px;
            border-radius: 50px;
            font-size: 16px;
            font-weight: 700;
            text-decoration: none;
            transition: all 0.3s ease;
            cursor: pointer;
            border: none;
            font-family: 'Tajawal', sans-serif;
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: white;
            box-shadow: 0 10px 30px rgba(192, 57, 43, 0.3);
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(192, 57, 43, 0.4);
        }

        .btn-outline {
            background: transparent;
            color: var(--light);
            border: 2px solid rgba(255,255,255,0.2);
        }

        .btn-outline:hover {
            border-color: var(--secondary);
            color: var(--secondary);
            transform: translateY(-3px);
        }

        /* Floating Elements */
        .floating-icons {
            position: absolute;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
        }

        .float-icon {
            position: absolute;
            font-size: 30px;
            color: rgba(243, 156, 18, 0.1);
            animation: float 6s ease-in-out infinite;
        }

        .float-icon:nth-child(1) { top: 20%; left: 10%; animation-delay: 0s; }
        .float-icon:nth-child(2) { top: 60%; right: 15%; animation-delay: 1s; }
        .float-icon:nth-child(3) { top: 30%; right: 25%; animation-delay: 2s; }
        .float-icon:nth-child(4) { bottom: 20%; left: 20%; animation-delay: 3s; }

        /* About Section */
        .about {
            padding: 120px 50px;
            background: var(--dark);
            position: relative;
        }

        .section-header {
            text-align: center;
            margin-bottom: 70px;
        }

        .section-header h2 {
            font-size: 48px;
            font-weight: 900;
            margin-bottom: 15px;
        }

        .section-header h2 span {
            color: var(--secondary);
        }

        .section-header p {
            color: var(--gray);
            font-size: 18px;
            max-width: 600px;
            margin: 0 auto;
        }

        .about-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            max-width: 1200px;
            margin: 0 auto;
            align-items: center;
        }

        .about-image {
            position: relative;
        }

        .about-image img {
            width: 100%;
            border-radius: 20px;
            box-shadow: 0 30px 60px rgba(0,0,0,0.4);
        }

        .about-image::before {
            content: '';
            position: absolute;
            top: -20px;
            right: -20px;
            width: 100%;
            height: 100%;
            border: 3px solid var(--primary);
            border-radius: 20px;
            z-index: -1;
        }

        .experience-badge {
            position: absolute;
            bottom: -20px;
            left: -20px;
            background: var(--primary);
            color: white;
            padding: 25px 35px;
            border-radius: 15px;
            text-align: center;
            box-shadow: 0 15px 40px rgba(192, 57, 43, 0.3);
        }

        .experience-badge .number {
            font-size: 42px;
            font-weight: 900;
            display: block;
        }

        .experience-badge .text {
            font-size: 14px;
            font-weight: 500;
        }

        .about-content h3 {
            font-size: 36px;
            font-weight: 800;
            margin-bottom: 20px;
            line-height: 1.3;
        }

        .about-content p {
            color: var(--gray);
            font-size: 17px;
            line-height: 1.8;
            margin-bottom: 30px;
        }

        .features-list {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }

        .feature-item {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .feature-item i {
            width: 40px;
            height: 40px;
            background: rgba(192, 57, 43, 0.1);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary);
            font-size: 18px;
        }

        /* Menu Section */
        .menu {
            padding: 120px 50px;
            background: var(--darker);
        }

        .menu-tabs {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-bottom: 60px;
            flex-wrap: wrap;
        }

        .menu-tab {
            padding: 12px 30px;
            background: rgba(255,255,255,0.05);
            border: 1px solid rgba(255,255,255,0.1);
            border-radius: 50px;
            color: var(--gray);
            cursor: pointer;
            transition: all 0.3s ease;
            font-family: 'Tajawal', sans-serif;
            font-size: 15px;
            font-weight: 600;
        }

        .menu-tab.active,
        .menu-tab:hover {
            background: var(--primary);
            color: white;
            border-color: var(--primary);
        }

        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 30px;
            max-width: 1200px;
            margin: 0 auto;
        }

        .menu-card {
            background: var(--dark);
            border-radius: 20px;
            overflow: hidden;
            transition: all 0.4s ease;
            border: 1px solid rgba(255,255,255,0.05);
        }

        .menu-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 30px 60px rgba(0,0,0,0.3);
            border-color: rgba(192, 57, 43, 0.3);
        }

        .menu-card-image {
            height: 220px;
            background-size: cover;
            background-position: center;
            position: relative;
        }

        .menu-card-image::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            height: 50%;
            background: linear-gradient(to top, var(--dark), transparent);
        }

        .menu-card-badge {
            position: absolute;
            top: 15px;
            right: 15px;
            background: var(--secondary);
            color: white;
            padding: 5px 15px;
            border-radius: 50px;
            font-size: 12px;
            font-weight: 700;
        }

        .menu-card-content {
            padding: 25px;
        }

        .menu-card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 10px;
        }

        .menu-card-header h4 {
            font-size: 22px;
            font-weight: 700;
        }

        .menu-price {
            font-size: 24px;
            font-weight: 900;
            color: var(--secondary);
        }

        .menu-card p {
            color: var(--gray);
            font-size: 15px;
            line-height: 1.6;
        }

        .menu-card-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 20px;
            padding-top: 20px;
            border-top: 1px solid rgba(255,255,255,0.05);
        }

        .rating {
            display: flex;
            gap: 3px;
            color: var(--secondary);
        }

        .order-btn {
            background: rgba(192, 57, 43, 0.1);
            color: var(--primary);
            padding: 8px 20px;
            border-radius: 50px;
            font-size: 14px;
            font-weight: 600;
            cursor: pointer;
            border: none;
            transition: all 0.3s ease;
            font-family: 'Tajawal', sans-serif;
        }

        .order-btn:hover {
            background: var(--primary);
            color: white;
        }

        /* Gallery Section */
        .gallery {
            padding: 120px 50px;
            background: var(--dark);
        }

        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 15px;
            max-width: 1200px;
            margin: 0 auto;
        }

        .gallery-item {
            position: relative;
            border-radius: 15px;
            overflow: hidden;
            cursor: pointer;
            height: 280px;
        }

        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }

        .gallery-item:hover img {
            transform: scale(1.1);
        }

        .gallery-item::after {
            content: '';
            position: absolute;
            inset: 0;
            background: rgba(192, 57, 43, 0);
            transition: background 0.3s ease;
        }

        .gallery-item:hover::after {
            background: rgba(192, 57, 43, 0.3);
        }

        .gallery-item.large {
            grid-column: span 2;
            grid-row: span 2;
            height: auto;
        }

        /* Reservation Section */
        .reservation {
            padding: 120px 50px;
            background: linear-gradient(135deg, rgba(26,26,46,0.95), rgba(15,15,26,0.98)),
                        url('https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=1920') center/cover fixed;
            position: relative;
        }

        .reservation-form {
            max-width: 800px;
            margin: 0 auto;
            background: rgba(26, 26, 46, 0.8);
            backdrop-filter: blur(10px);
            padding: 50px;
            border-radius: 25px;
            border: 1px solid rgba(255,255,255,0.1);
        }

        .form-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 25px;
        }

        .form-group {
            margin-bottom: 5px;
        }

        .form-group.full {
            grid-column: span 2;
        }

        .form-group label {
            display: block;
            margin-bottom: 10px;
            font-weight: 600;
            color: var(--light);
        }

        .form-group input,
        .form-group select,
        .form-group textarea {
            width: 100%;
            padding: 15px 20px;
            background: rgba(255,255,255,0.05);
            border: 1px solid rgba(255,255,255,0.1);
            border-radius: 12px;
            color: var(--light);
            font-family: 'Tajawal', sans-serif;
            font-size: 15px;
            transition: all 0.3s ease;
        }

        .form-group input:focus,
        .form-group select:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--primary);
            background: rgba(255,255,255,0.08);
        }

        .form-group input::placeholder,
        .form-group textarea::placeholder {
            color: var(--gray);
        }

        .form-group textarea {
            resize: vertical;
            min-height: 120px;
        }

        .submit-btn {
            width: 100%;
            padding: 18px;
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: white;
            border: none;
            border-radius: 12px;
            font-size: 18px;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.3s ease;
            font-family: 'Tajawal', sans-serif;
            margin-top: 10px;
        }

        .submit-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(192, 57, 43, 0.4);
        }

        /* Testimonials */
        .testimonials {
            padding: 120px 50px;
            background: var(--darker);
        }

        .testimonials-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 30px;
            max-width: 1200px;
            margin: 0 auto;
        }

        .testimonial-card {
            background: var(--dark);
            padding: 40px;
            border-radius: 20px;
            border: 1px solid rgba(255,255,255,0.05);
            transition: all 0.3s ease;
        }

        .testimonial-card:hover {
            transform: translateY(-5px);
            border-color: rgba(192, 57, 43, 0.2);
        }

        .testimonial-stars {
            color: var(--secondary);
            margin-bottom: 20px;
            font-size: 18px;
        }

        .testimonial-text {
            font-size: 16px;
            line-height: 1.8;
            color: var(--gray);
            margin-bottom: 25px;
        }

        .testimonial-author {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .author-avatar {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            font-size: 18px;
        }

        .author-info h5 {
            font-size: 16px;
            font-weight: 700;
        }

        .author-info span {
            font-size: 13px;
            color: var(--gray);
        }

        /* Contact Section */
        .contact {
            padding: 120px 50px;
            background: var(--dark);
        }

        .contact-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            max-width: 1200px;
            margin: 0 auto;
        }

        .contact-info h3 {
            font-size: 36px;
            font-weight: 800;
            margin-bottom: 20px;
        }

        .contact-info > p {
            color: var(--gray);
            margin-bottom: 40px;
            line-height: 1.8;
        }

        .contact-details {
            display: flex;
            flex-direction: column;
            gap: 25px;
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 20px;
        }

        .contact-icon {
            width: 55px;
            height: 55px;
            background: rgba(192, 57, 43, 0.1);
            border-radius: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary);
            font-size: 22px;
            flex-shrink: 0;
        }

        .contact-item div h4 {
            font-size: 16px;
            font-weight: 700;
            margin-bottom: 5px;
        }

        .contact-item div p {
            color: var(--gray);
            font-size: 15px;
        }

        .contact-map {
            background: var(--darker);
            border-radius: 20px;
            overflow: hidden;
            height: 100%;
            min-height: 400px;
            display: flex;
            align-items: center;
            justify-content: center;
            border: 1px solid rgba(255,255,255,0.05);
        }

        .map-placeholder {
            text-align: center;
            color: var(--gray);
        }

        .map-placeholder i {
            font-size: 60px;
            color: var(--primary);
            margin-bottom: 20px;
            opacity: 0.5;
        }

        /* Footer */
        footer {
            background: var(--darker);
            padding: 60px 50px 30px;
            border-top: 1px solid rgba(255,255,255,0.05);
        }

        .footer-grid {
            display: grid;
            grid-template-columns: 2fr 1fr 1fr 1fr;
            gap: 50px;
            max-width: 1200px;
            margin: 0 auto 50px;
        }

        .footer-brand h3 {
            font-size: 28px;
            font-weight: 900;
            color: var(--gold);
            margin-bottom: 15px;
        }

        .footer-brand p {
            color: var(--gray);
            line-height: 1.8;
            margin-bottom: 25px;
        }

        .social-links {
            display: flex;
            gap: 15px;
        }

        .social-links a {
            width: 45px;
            height: 45px;
            background: rgba(255,255,255,0.05);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--light);
            font-size: 18px;
            transition: all 0.3s ease;
            text-decoration: none;
        }

        .social-links a:hover {
            background: var(--primary);
            transform: translateY(-3px);
        }

        .footer-column h4 {
            font-size: 18px;
            font-weight: 700;
            margin-bottom: 25px;
            color: var(--light);
        }

        .footer-column ul {
            list-style: none;
        }

        .footer-column ul li {
            margin-bottom: 12px;
        }

        .footer-column ul li a {
            color: var(--gray);
            text-decoration: none;
            transition: color 0.3s ease;
            font-size: 15px;
        }

        .footer-column ul li a:hover {
            color: var(--secondary);
        }

        .footer-bottom {
            text-align: center;
            padding-top: 30px;
            border-top: 1px solid rgba(255,255,255,0.05);
            color: var(--gray);
            font-size: 14px;
        }

        /* Animations */
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes fadeInDown {
            from {
                opacity: 0;
                transform: translateY(-30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes float {
            0%, 100% {
                transform: translateY(0);
            }
            50% {
                transform: translateY(-20px);
            }
        }

        /* Scroll Animation */
        .reveal {
            opacity: 0;
            transform: translateY(50px);
            transition: all 0.8s ease;
        }

        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }

        /* Responsive */
        @media (max-width: 992px) {
            .about-grid,
            .contact-grid {
                grid-template-columns: 1fr;
            }
            .gallery-grid {
                grid-template-columns: repeat(2, 1fr);
            }
            .gallery-item.large {
                grid-column: span 2;
                grid-row: span 1;
            }
            .testimonials-grid {
                grid-template-columns: 1fr;
            }
            .footer-grid {
                grid-template-columns: 1fr 1fr;
            }
            .hero h1 {
                font-size: 48px;
            }
        }

        @media (max-width: 768px) {
            nav {
                padding: 15px 20px;
            }
            .nav-links {
                display: none;
            }
            .mobile-menu {
                display: block;
            }
            .hero h1 {
                font-size: 36px;
            }
            .hero-buttons {
                flex-direction: column;
                align-items: center;
            }
            .section-header h2 {
                font-size: 32px;
            }
            .about,
            .menu,
            .gallery,
            .reservation,
            .testimonials,
            .contact {
                padding: 80px 20px;
            }
            .features-list {
                grid-template-columns: 1fr;
            }
            .form-grid {
                grid-template-columns: 1fr;
            }
            .form-group.full {
                grid-column: span 1;
            }
            .reservation-form {
                padding: 30px 20px;
            }
            .gallery-grid {
                grid-template-columns: 1fr;
            }
            .gallery-item.large {
                grid-column: span 1;
            }
            .footer-grid {
                grid-template-columns: 1fr;
                gap: 30px;
            }
            .menu-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>

    <!-- Navigation -->
    <nav id="navbar">
        <a href="#" class="logo">
            <i class="fas fa-fire"></i>
            مشويات السلطان
        </a>
        <ul class="nav-links">
            <li><a href="#home">الرئيسية</a></li>
            <li><a href="#about">من نحن</a></li>
            <li><a href="#menu">القائمة</a></li>
            <li><a href="#gallery">معرض الصور</a></li>
            <li><a href="#reservation">الحجز</a></li>
            <li><a href="#contact">تواصل معنا</a></li>
        </ul>
        <div class="mobile-menu" onclick="toggleMenu()">
            <i class="fas fa-bars"></i>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="floating-icons">
            <i class="fas fa-drumstick-bite float-icon"></i>
            <i class="fas fa-fire float-icon"></i>
            <i class="fas fa-utensils float-icon"></i>
            <i class="fas fa-pepper-hot float-icon"></i>
        </div>
        <div class="hero-content">
            <div class="hero-badge">
                <i class="fas fa-star"></i> أفضل مطعم مشويات في المدينة
            </div>
            <h1>
                نكهات أصيلة
                <span>تجربة لا تُنسى</span>
            </h1>
            <p>استمتع بأشهى المشويات على الفحم الحي مع بهاراتنا السرية وأجواءنا الفاخرة</p>
            <div class="hero-buttons">
                <a href="#menu" class="btn btn-primary">
                    <i class="fas fa-book-open"></i> تصفح القائمة
                </a>
                <a href="#reservation" class="btn btn-outline">
                    <i class="fas fa-calendar-check"></i> احجز طاولتك
                </a>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section class="about" id="about">
        <div class="section-header reveal">
            <h2>قصتنا <span>المميزة</span></h2>
            <p>رحلة من العطاء والإبداع في عالم الشواء</p>
        </div>
        <div class="about-grid">
            <div class="about-image reveal">
                <img src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1?w=800" alt="مطعم مشويات">
                <div class="experience-badge">
                    <span class="number">+25</span>
                    <span class="text">سنة خبرة</span>
                </div>
            </div>
            <div class="about-content reveal">
                <h3>نحن نقدم لك تجربة شواء استثنائية منذ عام 1999</h3>
                <p>في مشويات السلطان، نؤمن بأن الشواء فن يتطلب إتقاناً وشغفاً. نختار أفضل اللحوم الطازجة، ونستخدم بهاراتنا السرية المتوارثة عبر الأجيال، ونشويها على فحم الجازورين الطبيعي لنمنحك نكهة لا تُضاهى.</p>
                <div class="features-list">
                    <div class="feature-item">
                        <i class="fas fa-check"></i>
                        <span>لحوم طازجة يومياً</span>
                    </div>
                    <div class="feature-item">
                        <i class="fas fa-check"></i>
                        <span>بهارات سرية أصيلة</span>
                    </div>
                    <div class="feature-item">
                        <i class="fas fa-check"></i>
                        <span>شواء على الفحم الحي</span>
                    </div>
                    <div class="feature-item">
                        <i class="fas fa-check"></i>
                        <span>أجواء فاخرة وراقية</span>
                    </div>
                    <div class="feature-item">
                        <i class="fas fa-check"></i>
                        <span>طاقم محترف وودود</span>
                    </div>
                    <div class="feature-item">
                        <i class="fas fa-check"></i>
                        <span>خدمة توصيل سريعة</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Menu Section -->
    <section class="menu" id="menu">
        <div class="section-header reveal">
            <h2>قائمة <span>الطعام</span></h2>
            <p>أشهى المشويات والأطباق التقليدية</p>
        </div>
        <div class="menu-tabs reveal">
            <button class="menu-tab active" onclick="filterMenu('all')">الكل</button>
            <button class="menu-tab" onclick="filterMenu('meat')">اللحوم</button>
            <button class="menu-tab" onclick="filterMenu('chicken')">الدجاج</button>
            <button class="menu-tab" onclick="filterMenu('appetizers')">المقبلات</button>
            <button class="menu-tab" onclick="filterMenu('desserts')">الحلويات</button>
        </div>
        <div class="menu-grid" id="menuGrid">
            <!-- Meat Items -->
            <div class="menu-card" data-category="meat">
                <div class="menu-card-image" style="background-image: url('https://images.unsplash.com/photo-1544025162-d76694265947?w=600')"></div>
                <div class="menu-card-content">
                    <div class="menu-card-header">
                        <h4>كباب مشوي</h4>
                        <span class="menu-price">85 ر.س</span>
                    </div>
                    <p>كباب غنم طازج مشوي على الفحم مع بهاراتنا السرية</p>
                    <div class="menu-card-footer">
                        <div class="rating">
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                        </div>
                        <button class="order-btn">اطلب الآن</button>
                    </div>
                </div>
            </div>

            <div class="menu-card" data-category="meat">
                <div class="menu-card-image" style="background-image: url('https://images.unsplash.com/photo-1603360946369-dc9bb6258143?w=600')"></div>
                <div class="menu-card-content">
                    <div class="menu-card-header">
                        <h4>ريش غنم</h4>
                        <span class="menu-price">120 ر.س</span>
                    </div>
                    <p>ريش غنم مشوي ببطء مع صلصة التمر الهندي</p>
                    <div class="menu-card-footer">
                        <div class="rating">
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star-half-alt"></i>
                        </div>
                        <button class="order-btn">اطلب الآن</button>
                    </div>
                </div>
            </div>

            <div class="menu-card" data-category="meat">
                <div class="menu-card-image" style="background-image: url('https://images.unsplash.com/photo-1594041680534-e8c8cdebd659?w=600')"></div>
                <div class="menu-card-content">
                    <div class="menu-card-header">
                        <h4>شيش طاووق</h4>
                        <span class="menu-price">65 ر.س</span>
                    </div>
                    <p>مكعبات لحم ضأن متبلة مع الخضار المشوي</p>
                    <div class="menu-card-footer">
                        <div class="rating">
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                        </div>
                        <button class="order-btn">اطلب الآن</button>
                    </div>
                </div>
            </div>

            <!-- Chicken Items -->
            <div class="menu-card" data-category="chicken">
                <div class="menu-card-image" style="background-image: url('https://images.unsplash.com/photo-1598103442097-8b74394b95c6?w=600')"></div>
                <div class="menu-card-content">
                    <div class="menu-card-header">
                        <h4>دجاج مشوي</h4>
                        <span class="menu-price">55 ر.س</span>
                    </div>
                    <p>دجاج كامل مشوي على الفحم مع الأعشاب العطرية</p>
                    <div class="menu-card-footer">
                        <div class="rating">
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="far fa-star"></i>
                        </div>
                        <button class="order-btn">اطلب الآن</button>
                    </div>
                </div>
            </div>

            <div class="menu-card" data-category="chicken">
                <div class="menu-card-image" style="background-image: url('https://images.unsplash.com/photo-1626082927389-6cd097cdc6ec?w=600')"></div>
                <div class="menu-card-content">
                    <div class="menu-card-header">
                        <h4>أجنحة دجاج حارة</h4>
                        <span class="menu-price">45 ر.س</span>
                    </div>
                    <p>أجنحة دجاج متبلة بالفلفل الحار والثوم</p>
                    <div class="menu-card-footer">
                        <div class="rating">
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star-half-alt"></i>
                        </div>
                        <button class="order-btn">اطلب الآن</button>
                    </div>
                </div>
            </div>

            <!-- Appetizers -->
            <div class="menu-card" data-category="appetizers">
                <div class="menu-card-image" style="background-image: url('https://images.unsplash.com/photo-1574484284002-952d92456975?w=600')"></div>
                <div class="menu-card-content">
                    <div class="menu-card-header">
                        <h4>حمص بالطحينة</h4>
                        <span class="menu-price">25 ر.س</span>
                    </div>
                    <p>حمص أصيل مع زيت الزيتون البكر والبابريكا</p>
                    <div class="menu-card-footer">
                        <div class="rating">
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                        </div>
                        <button class="order-btn">اطلب الآن</button>
                    </div>
                </div>
            </div>

            <div class="menu-card" data-category="appetizers">
                <div class="menu-card-image" style="background-image: url('https://images.unsplash.com/photo-1637949385162-e416fb15b2ce?w=600')"></div>
                <div class="menu-card-content">
                    <div class="menu-card-header">
                        <h4>متبل باذنجان</h4>
                        <span class="menu-price">20 ر.س</span>
                    </div>
                    <p>باذنجان مشوي مع الطحينة والرمان</p>
                    <div class="menu-card-footer">
                        <div class="rating">
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star-half-alt"></i>
                        </div>
                        <button class="order-btn">اطلب الآن</button>
                    </div>
                </div>
            </div>

            <!-- Desserts -->
            <div class="menu-card" data-category="desserts">
                <div class="menu-card-image" style="background-image: url('https://images.unsplash.com/photo-1519676867240-f03562e64548?w=600')"></div>
                <div class="menu-card-content">
                    <div class="menu-card-header">
                        <h4>كنافة نابلسية</h4>
                        <span class="menu-price">35 ر.س</span>
                    </div>
                    <p>كنافة بالجبنة مع قطر وسط (حلويات ساخنة)</p>
                    <div class="menu-card-footer">
                        <div class="rating">
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                        </div>
                        <button class="order-btn">اطلب الآن</button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Gallery Section -->
    <section class="gallery" id="gallery">
        <div class="section-header reveal">
            <h2>معرض <span>الصور</span></h2>
            <p>لحظات شهية من مطبخنا</p>
        </div>
        <div class="gallery-grid reveal">
            <div class="gallery-item large">
                <img src="https://images.unsplash.com/photo-1544025162-d76694265947?w=800" alt="مشويات">
            </div>
            <div class="gallery-item">
                <img src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1?w=400" alt="لحم مشوي">
            </div>
            <div class="gallery-item">
                <img src="https://images.unsplash.com/photo-1598103442097-8b74394b95c6?w=400" alt="دجاج">
            </div>
            <div class="gallery-item">
                <img src="https://images.unsplash.com/photo-1603360946369-dc9bb6258143?w=400" alt="ريش">
            </div>
            <div class="gallery-item">
                <img src="https://images.unsplash.com/photo-1626082927389-6cd097cdc6ec?w=400" alt="أجنحة">
            </div>
        </div>
    </section>

    <!-- Reservation Section -->
    <section class="reservation" id="reservation">
        <div class="section-header reveal">
            <h2>احجز <span>طاولتك</span></h2>
            <p>احجز الآن واستمتع بتجربة فاخرة</p>
        </div>
        <div class="reservation-form reveal">
            <form id="reservationForm">
                <div class="form-grid">
                    <div class="form-group">
                        <label><i class="fas fa-user"></i> الاسم الكامل</label>
                        <input type="text" placeholder="أدخل اسمك" required>
                    </div>
                    <div class="form-group">
                        <label><i class="fas fa-phone"></i> رقم الجوال</label>
                        <input type="tel" placeholder="05xxxxxxxx" required>
                    </div>
                    <div class="form-group">
                        <label><i class="fas fa-calendar"></i> التاريخ</label>
                        <input type="date" required>
                    </div>
                    <div class="form-group">
                        <label><i class="fas fa-clock"></i> الوقت</label>
                        <input type="time" required>
                    </div>
                    <div class="form-group">
                        <label><i class="fas fa-users"></i> عدد الأشخاص</label>
                        <select required>
                            <option value="">اختر العدد</option>
                            <option value="1">شخص واحد</option>
                            <option value="2">شخصان</option>
                            <option value="3-4">3-4 أشخاص</option>
                            <option value="5-6">5-6 أشخاص</option>
                            <option value="7+">7+ أشخاص</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label><i class="fas fa-chair"></i> نوع الطاولة</label>
                        <select required>
                            <option value="">اختر النوع</option>
                            <option value="regular">عادية</option>
                            <option value="vip">VIP</option>
                            <option value="family">عائلية</option>
                            <option value="outdoor">خارجية</option>
                        </select>
                    </div>
                    <div class="form-group full">
                        <label><i class="fas fa-comment"></i> ملاحظات خاصة</label>
                        <textarea placeholder="أي طلبات خاصة أو ملاحظات..."></textarea>
                    </div>
                </div>
                <button type="submit" class="submit-btn">
                    <i class="fas fa-calendar-check"></i> تأكيد الحجز
                </button>
            </form>
        </div>
    </section>

    <!-- Testimonials -->
    <section class="testimonials">
        <div class="section-header reveal">
            <h2>آراء <span>عملائنا</span></h2>
            <p>ماذا يقول ضيوفنا عنا</p>
        </div>
        <div class="testimonials-grid reveal">
            <div class="testimonial-card">
                <div class="testimonial-stars">
                    <i class="fas fa-star"></i>
                    <i class="fas fa-star"></i>
                    <i class="fas fa-star"></i>
                    <i class="fas fa-star"></i>
                    <i class="fas fa-star"></i>
                </div>
                <p class="testimonial-text">"أفضل مطعم مشويات جربته في حياتي! الكباب يذوب في الفم والبهارات رائعة. الخدمة ممتازة والأجواء فاخرة جداً."</p>
                <div class="testimonial-author">
                    <div class="author-avatar">أ</div>
                    <div class="author-info">
                        <h5>أحمد العلي</h5>
                        <span>زبون دائم</span>
                    </div>
                </div>
            </div>
            <div class="testimonial-card">
                <div class="testimonial-stars">
                    <i class="fas fa-star"></i>
                    <i class="fas fa-star"></i>
                    <i class="fas fa-star"></i>
                    <i class="fas fa-star"></i>
                    <i class="fas fa-star"></i>
                </div>
                <p class="testimonial-text">"الدجاج المشوي هنا لا يُضاهى! طلبت توصيل للمنزل ووصل ساخناً وطازجاً. أنصح الجميع بتجربة الأجنحة الحارة."</p>
                <div class="testimonial-author">
                    <div class="author-avatar">م</div>
                    <div class="author-info">
                        <h5>محمد السالم</h5>
                        <span>عميل جديد</span>
                    </div>
                </div>
            </div>
            <div class="testimonial-card">
                <div class="testimonial-stars">
                    <i class="fas fa-star"></i>
                    <i class="fas fa-star"></i>
                    <i class="fas fa-star"></i>
                    <i class="fas fa-star"></i>
                    <i class="fas fa-star-half-alt"></i>
                </div>
                <p class="testimonial-text">"احتفلت بعيد ميلادي هنا والتجربة كانت رائعة. الحجز سهل، الطعام لذيذ، والكنافة في النهاية كانت مثالية!"</p>
                <div class="testimonial-author">
                    <div class="author-avatar">ف</div>
                    <div class="author-info">
                        <h5>فهد الدوسري</h5>
                        <span>زائر من الرياض</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <div class="section-header reveal">
            <h2>تواصل <span>معنا</span></h2>
            <p>نحن هنا لخدمتك على مدار الساعة</p>
        </div>
        <div class="contact-grid">
            <div class="contact-info reveal">
                <h3>زورونا أو تواصلوا معنا</h3>
                <p>نحن نتطلع لاستقبالكم في مطعمنا. يمكنكم التواصل معنا للحجوزات أو الاستفسارات.</p>
                <div class="contact-details">
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-map-marker-alt"></i>
                        </div>
                        <div>
                            <h4>العنوان</h4>
                            <p>شارع الملك فهد، حي العليا، الرياض</p>
                        </div>
                    </div>
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-phone"></i>
                        </div>
                        <div>
                            <h4>الهاتف</h4>
                            <p>+966 50 123 4567</p>
                        </div>
                    </div>
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-envelope"></i>
                        </div>
                        <div>
                            <h4>البريد الإلكتروني</h4>
                            <p>info@sultan-grill.com</p>
                        </div>
                    </div>
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-clock"></i>
                        </div>
                        <div>
                            <h4>ساعات العمل</h4>
                            <p>يومياً: 12:00 ظهراً - 2:00 صباحاً</p>
                        </div>
                    </div>
                </div>
            </div>
            <div class="contact-map reveal">
                <div class="map-placeholder">
                    <i class="fas fa-map-marked-alt"></i>
                    <h3>خريطة الموقع</h3>
                    <p>يمكنك ربط خريطة Google Maps هنا</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="footer-grid">
            <div class="footer-brand">
                <h3><i class="fas fa-fire"></i> مشويات السلطان</h3>
                <p>نقدم لكم أشهى المشويات على الفحم الحي مع بهاراتنا السرية المتوارثة عبر الأجيال. تجربة لا تُنسى في أجواء فاخرة.</p>
                <div class="social-links">
                    <a href="#"><i class="fab fa-instagram"></i></a>
                    <a href="#"><i class="fab fa-twitter"></i></a>
                    <a href="#"><i class="fab fa-snapchat"></i></a>
                    <a href="#"><i class="fab fa-whatsapp"></i></a>
                </div>
            </div>
            <div class="footer-column">
                <h4>روابط سريعة</h4>
                <ul>
                    <li><a href="#home">الرئيسية</a></li>
                    <li><a href="#about">من نحن</a></li>
                    <li><a href="#menu">القائمة</a></li>
                    <li><a href="#gallery">معرض الصور</a></li>
                </ul>
            </div>
            <div class="footer-column">
                <h4>الخدمات</h4>
                <ul>
                    <li><a href="#">الحجز المسبق</a></li>
                    <li><a href="#">التوصيل</a></li>
                    <li><a href="#">المناسبات</a></li>
                    <li><a href="#">الشكاوى</a></li>
                </ul>
            </div>
            <div class="footer-column">
                <h4>الدعم</h4>
                <ul>
                    <li><a href="#">الأسئلة الشائعة</a></li>
                    <li><a href="#">سياسة الخصوصية</a></li>
                    <li><a href="#">شروط الاستخدام</a></li>
                    <li><a href="#contact">تواصل معنا</a></li>
                </ul>
            </div>
        </div>
        <div class="footer-bottom">
            <p>© 2024 مشويات السلطان. جميع الحقوق محفوظة.</p>
        </div>
    </footer>

    <script>
        // Navbar scroll effect
        window.addEventListener('scroll', function() {
            const navbar = document.getElementById('navbar');
            if (window.scrollY > 50) {
                navbar.classList.add('scrolled');
            } else {
                navbar.classList.remove('scrolled');
            }
        });

        // Smooth scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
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

        // Scroll reveal animation
        const revealElements = document.querySelectorAll('.reveal');
        const revealObserver = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('active');
                }
            });
        }, { threshold: 0.1 });

        revealElements.forEach(el => revealObserver.observe(el));

        // Menu filter
        function filterMenu(category) {
            const tabs = document.querySelectorAll('.menu-tab');
            const cards = document.querySelectorAll('.menu-card');
            
            tabs.forEach(tab => tab.classList.remove('active'));
            event.target.classList.add('active');
            
            cards.forEach(card => {
                if (category === 'all' || card.dataset.category === category) {
                    card.style.display = 'block';
                    card.style.animation = 'fadeInUp 0.5s ease';
                } else {
                    card.style.display = 'none';
                }
            });
        }

        // Form submission
        document.getElementById('reservationForm').addEventListener('submit', function(e) {
            e.preventDefault();
            alert('تم استلام طلب الحجز بنجاح! سنتواصل معك قريباً لتأكيد الحجز.');
            this.reset();
        });

        // Mobile menu toggle
        function toggleMenu() {
            const navLinks = document.querySelector('.nav-links');
            navLinks.style.display = navLinks.style.display === 'flex' ? 'none' : 'flex';
            navLinks.style.position = 'absolute';
            navLinks.style.top = '70px';
            navLinks.style.right = '20px';
            navLinks.style.flexDirection = 'column';
            navLinks.style.background = 'rgba(15, 15, 26, 0.98)';
            navLinks.style.padding = '20px';
            navLinks.style.borderRadius = '15px';
            navLinks.style.boxShadow = '0 10px 40px rgba(0,0,0,0.5)';
            navLinks.style.minWidth = '200px';
        }
    </script>

</body>
</html>'''

# Save the HTML file
with open('/mnt/agents/output/mashawiyat_sultan.html', 'w', encoding='utf-8') as f:
    f.write(html_code)

print("تم إنشاء الموقع بنجاح!")
print(f"عدد أسطر الكود: {len(html_code.splitlines())}")
