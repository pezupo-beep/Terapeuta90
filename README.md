<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Terapeuta Club 90° - Clube de Serviços Colaborativos</title>
    <meta name="description" content="Junte-se ao clube exclusivo para terapeutas e parceiros colaboradores. Implementação de estratégia, mentorias, lives e ferramentas prontas.">
    
    <!-- Meta tags -->
    <meta property="og:title" content="Terapeuta Club 90° - Clube de Serviços Colaborativos">
    <meta property="og:description" content="Clube exclusivo para terapeutas e parceiros com estratégia implementada, mentorias e ferramentas prontas.">
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://terapeutaclub90.com.br">
    
    <!-- Favicon e fontes -->
    <link rel="icon" href="/favicon.ico">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script src="https://cdn.tailwindcss.com"></script>
    
    <style>
        :root {
            /* CORES PRIMÁRIAS */
            --primary: #0d9488;        /* Teal principal */
            --primary-light: #14b8a6;   /* Teal mais claro */
            --primary-dark: #0f766e;    /* Teal mais escuro */
            --primary-darker: #115e59;  /* Teal muito escuro */
            
            /* CORES SECUNDÁRIAS */
            --secondary: #d97706;       /* Âmbar mais escuro */
            --secondary-light: #fbbf24; /* Âmbar claro */
            --secondary-dark: #b45309;  /* Âmbar muito escuro */
            
            /* COR DE DESTAQUE */
            --accent: #8b5cf6;         /* Roxo para elementos especiais */
            --accent-light: #c4b5fd;   /* Roxo claro */
            
            /* CORES NEUTRAS */
            --gray-50: #f9fafb;
            --gray-100: #f3f4f6;
            --gray-200: #e5e7eb;
            --gray-300: #d1d5db;
            --gray-400: #9ca3af;
            --gray-500: #6b7280;
            --gray-600: #4b5563;
            --gray-700: #374151;
            --gray-800: #1f2937;
            --gray-900: #111827;
            
            /* CORES DE STATUS */
            --success: #10b981;
            --warning: #f59e0b;
            --error: #ef4444;
            --info: #3b82f6;
            
            /* CORES DO CLUBE */
            --club-gold: #f59e0b;
            --club-silver: #6b7280;
            --club-bronze: #92400e;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Poppins', sans-serif;
            color: var(--gray-700);
            overflow-x: hidden;
            background-color: var(--gray-50);
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* Header do Clube */
        .club-header {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
            z-index: 1000;
            transition: all 0.3s ease;
        }
        
        .club-header.scrolled {
            background: rgba(13, 148, 136, 0.95);
            backdrop-filter: blur(10px);
        }
        
        .club-logo {
            display: flex;
            align-items: center;
            text-decoration: none;
        }
        
        .club-logo-icon {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background: white;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-right: 15px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
        }
        
        .club-logo-text {
            font-size: 1.8rem;
            font-weight: 800;
            background: linear-gradient(135deg, var(--secondary) 0%, var(--club-gold) 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            line-height: 1;
        }
        
        .club-subtitle {
            font-size: 0.8rem;
            color: rgba(255, 255, 255, 0.9);
            margin-top: -2px;
            letter-spacing: 2px;
            text-transform: uppercase;
        }
        
        /* Navegação */
        .club-nav {
            display: flex;
            align-items: center;
            gap: 1rem;
        }
        
        .club-nav-link {
            color: rgba(255, 255, 255, 0.9);
            text-decoration: none;
            font-weight: 500;
            padding: 0.5rem 1rem;
            border-radius: 2rem;
            transition: all 0.3s ease;
            position: relative;
        }
        
        .club-nav-link:hover {
            background: rgba(255, 255, 255, 0.1);
            color: white;
        }
        
        .club-nav-link.active {
            background: rgba(255, 255, 255, 0.2);
            color: white;
        }
        
        .club-nav-link::after {
            content: '';
            position: absolute;
            bottom: -2px;
            left: 50%;
            width: 0;
            height: 2px;
            background: var(--club-gold);
            transition: all 0.3s ease;
            transform: translateX(-50%);
        }
        
        .club-nav-link.active::after {
            width: 70%;
        }
        
        /* Botões de CTA */
        .club-cta {
            padding: 0.75rem 1.5rem;
            border-radius: 2rem;
            font-weight: 600;
            text-decoration: none;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            transition: all 0.3s ease;
            cursor: pointer;
            border: none;
            font-size: 0.9rem;
        }
        
        .club-cta-primary {
            background: var(--club-gold);
            color: white;
            box-shadow: 0 4px 15px rgba(245, 158, 11, 0.3);
        }
        
        .club-cta-primary:hover {
            background: var(--secondary-light);
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(245, 158, 11, 0.4);
        }
        
        .club-cta-secondary {
            background: transparent;
            color: white;
            border: 2px solid white;
        }
        
        .club-cta-secondary:hover {
            background: white;
            color: var(--primary);
        }
        
        /* Hero Section */
        .club-hero {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
            min-height: 100vh;
            display: flex;
            align-items: center;
            position: relative;
            overflow: hidden;
            padding: 120px 0 80px;
        }
        
        .club-hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: 
                radial-gradient(circle at 20% 30%, rgba(139, 92, 246, 0.1) 0%, transparent 50%),
                radial-gradient(circle at 80% 70%, rgba(245, 158, 11, 0.1) 0%, transparent 50%);
            animation: float 20s infinite linear;
        }
        
        @keyframes float {
            0% { transform: translate(0, 0) rotate(0deg); }
            33% { transform: translate(30px, -30px) rotate(120deg); }
            66% { transform: translate(-20px, 20px) rotate(240deg); }
            100% { transform: translate(0, 0) rotate(360deg); }
        }
        
        .club-hero-content {
            position: relative;
            z-index: 2;
        }
        
        .club-badge {
            display: inline-block;
            background: var(--club-gold);
            color: white;
            padding: 0.5rem 1.5rem;
            border-radius: 2rem;
            font-weight: 600;
            font-size: 0.9rem;
            margin-bottom: 1.5rem;
            box-shadow: 0 4px 15px rgba(245, 158, 11, 0.3);
            animation: pulse 2s infinite;
        }
        
        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }
        
        .club-hero h1 {
            font-size: 3.5rem;
            font-weight: 800;
            line-height: 1.1;
            margin-bottom: 1.5rem;
            color: white;
            text-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
        }
        
        .club-hero p {
            font-size: 1.25rem;
            color: rgba(255, 255, 255, 0.9);
            margin-bottom: 2rem;
            max-width: 600px;
            line-height: 1.6;
        }
        
        .club-hero-stats {
            display: flex;
            gap: 3rem;
            margin-top: 3rem;
        }
        
        .club-stat {
            text-align: center;
        }
        
        .club-stat-number {
            font-size: 2.5rem;
            font-weight: 700;
            color: var(--club-gold);
            margin-bottom: 0.5rem;
        }
        
        .club-stat-label {
            color: rgba(255, 255, 255, 0.8);
            font-size: 0.9rem;
        }
        
        /* Seção de Planos */
        .club-plans {
            padding: 100px 0;
            background: white;
        }
        
        .club-section-header {
            text-align: center;
            max-width: 800px;
            margin: 0 auto 4rem;
        }
        
        .club-section-title {
            font-size: 3rem;
            font-weight: 800;
            color: var(--gray-900);
            margin-bottom: 1rem;
        }
        
        .club-section-subtitle {
            font-size: 1.25rem;
            color: var(--gray-600);
            line-height: 1.6;
        }
        
        .club-plans-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
            margin-top: 4rem;
        }
        
        .club-plan-card {
            background: white;
            border-radius: 1rem;
            overflow: hidden;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.08);
            transition: all 0.3s ease;
            position: relative;
        }
        
        .club-plan-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.12);
        }
        
        .club-plan-header {
            padding: 2rem;
            text-align: center;
            position: relative;
        }
        
        .club-plan-badge {
            position: absolute;
            top: 1rem;
            right: 1rem;
            padding: 0.25rem 0.75rem;
            border-radius: 1rem;
            font-size: 0.75rem;
            font-weight: 600;
            text-transform: uppercase;
        }
        
        .club-plan-badge.gold {
            background: var(--club-gold);
            color: white;
        }
        
        .club-plan-badge.silver {
            background: var(--club-silver);
            color: white;
        }
        
        .club-plan-icon {
            width: 80px;
            height: 80px;
            margin: 0 auto 1.5rem;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2rem;
        }
        
        .club-plan-icon.gold {
            background: linear-gradient(135deg, var(--club-gold), var(--secondary-light));
            color: white;
        }
        
        .club-plan-icon.silver {
            background: linear-gradient(135deg, var(--club-silver), var(--gray-400));
            color: white;
        }
        
        .club-plan-name {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--gray-900);
            margin-bottom: 0.5rem;
        }
        
        .club-plan-price {
            font-size: 2.5rem;
            font-weight: 800;
            color: var(--primary);
            margin: 1rem 0;
        }
        
        .club-plan-price small {
            font-size: 1rem;
            color: var(--gray-600);
            font-weight: 400;
        }
        
        .club-plan-period {
            color: var(--gray-600);
            font-size: 0.9rem;
            margin-bottom: 2rem;
        }
        
        .club-plan-features {
            padding: 0 2rem 2rem;
        }
        
        .club-plan-feature {
            display: flex;
            align-items: flex-start;
            margin-bottom: 1rem;
            color: var(--gray-700);
        }
        
        .club-plan-feature i {
            color: var(--primary);
            margin-right: 0.75rem;
            margin-top: 0.25rem;
            flex-shrink: 0;
        }
        
        .club-plan-cta {
            padding: 1rem 2rem;
            text-align: center;
            background: var(--gray-50);
        }
        
        /* Seção de Benefícios */
        .club-benefits {
            padding: 100px 0;
            background: linear-gradient(135deg, var(--gray-50) 0%, #fef3c7 100%);
        }
        
        .club-benefits-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 3rem;
            margin-top: 4rem;
        }
        
        .club-benefit-card {
            text-align: center;
        }
        
        .club-benefit-icon {
            width: 100px;
            height: 100px;
            margin: 0 auto 1.5rem;
            border-radius: 50%;
            background: white;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2.5rem;
            color: var(--primary);
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
        }
        
        .club-benefit-title {
            font-size: 1.25rem;
            font-weight: 700;
            color: var(--gray-900);
            margin-bottom: 1rem;
        }
        
        .club-benefit-description {
            color: var(--gray-600);
            line-height: 1.6;
        }
        
        /* Seção de Depoimentos */
        .club-testimonials {
            padding: 100px 0;
            background: white;
        }
        
        .club-testimonials-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
            margin-top: 4rem;
        }
        
        .club-testimonial-card {
            background: var(--gray-50);
            border-radius: 1rem;
            padding: 2rem;
            position: relative;
        }
        
        .club-testimonial-card::before {
            content: '"';
            position: absolute;
            top: 1rem;
            left: 1rem;
            font-size: 3rem;
            color: var(--primary);
            opacity: 0.2;
            font-family: Georgia, serif;
        }
        
        .club-testimonial-content {
            font-style: italic;
            color: var(--gray-700);
            line-height: 1.6;
            margin-bottom: 1.5rem;
        }
        
        .club-testimonial-author {
            display: flex;
            align-items: center;
        }
        
        .club-testimonial-avatar {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            margin-right: 1rem;
            border: 3px solid var(--primary);
        }
        
        .club-testimonial-info h4 {
            font-weight: 600;
            color: var(--gray-900);
            margin-bottom: 0.25rem;
        }
        
        .club-testimonial-info p {
            font-size: 0.875rem;
            color: var(--gray-600);
        }
        
        .club-testimonial-rating {
            color: var(--club-gold);
            margin-left: auto;
        }
        
        /* Seção de Parceiros */
        .club-partners {
            padding: 100px 0;
            background: var(--primary);
            color: white;
        }
        
        .club-partners-content {
            max-width: 800px;
            margin: 0 auto;
            text-align: center;
        }
        
        .club-partners h2 {
            font-size: 2.5rem;
            font-weight: 700;
            margin-bottom: 1rem;
        }
        
        .club-partners p {
            font-size: 1.125rem;
            opacity: 0.9;
            margin-bottom: 3rem;
            line-height: 1.6;
        }
        
        .club-partners-types {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
        }
        
        .club-partner-type {
            background: rgba(255, 255, 255, 0.1);
            border-radius: 1rem;
            padding: 2rem;
            text-align: center;
            transition: all 0.3s ease;
        }
        
        .club-partner-type:hover {
            background: rgba(255, 255, 255, 0.15);
            transform: translateY(-5px);
        }
        
        .club-partner-icon {
            font-size: 3rem;
            margin-bottom: 1rem;
            color: var(--club-gold);
        }
        
        .club-partner-title {
            font-size: 1.25rem;
            font-weight: 600;
            margin-bottom: 0.5rem;
        }
        
        .club-partner-description {
            font-size: 0.9rem;
            opacity: 0.9;
            line-height: 1.5;
        }
        
        /* Seção FAQ */
        .club-faq {
            padding: 100px 0;
            background: white;
        }
        
        .club-faq-content {
            max-width: 800px;
            margin: 0 auto;
        }
        
        .club-faq-item {
            background: white;
            border: 1px solid var(--gray-200);
            border-radius: 0.75rem;
            margin-bottom: 1rem;
            overflow: hidden;
            transition: all 0.3s ease;
        }
        
        .club-faq-item:hover {
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
        }
        
        .club-faq-question {
            padding: 1.5rem;
            font-weight: 600;
            color: var(--gray-900);
            cursor: pointer;
            display: flex;
            justify-content: space-between;
            align-items: center;
            transition: all 0.3s ease;
        }
        
        .club-faq-question:hover {
            background: var(--gray-50);
        }
        
        .club-faq-question.active {
            background: var(--primary);
            color: white;
        }
        
        .club-faq-icon {
            transition: transform 0.3s ease;
        }
        
        .club-faq-question.active .club-faq-icon {
            transform: rotate(180deg);
        }
        
        .club-faq-answer {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.3s ease;
        }
        
        .club-faq-answer.active {
            max-height: 300px;
        }
        
        .club-faq-answer-content {
            padding: 0 1.5rem 1.5rem;
            color: var(--gray-700);
            line-height: 1.6;
        }
        
        /* CTA Final */
        .club-cta-final {
            padding: 100px 0;
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
            text-align: center;
            color: white;
        }
        
        .club-cta-final h2 {
            font-size: 2.5rem;
            font-weight: 700;
            margin-bottom: 1rem;
        }
        
        .club-cta-final p {
            font-size: 1.25rem;
            opacity: 0.9;
            margin-bottom: 2rem;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
        }
        
        /* Footer */
        .club-footer {
            background: var(--primary-darker);
            color: rgba(255, 255, 255, 0.8);
            padding: 4rem 0 2rem;
        }
        
        .club-footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-bottom: 2rem;
        }
        
        .club-footer-widget h4 {
            color: white;
            font-size: 1.125rem;
            margin-bottom: 1rem;
            position: relative;
            padding-bottom: 0.5rem;
        }
        
        .club-footer-widget h4::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 40px;
            height: 3px;
            background: var(--club-gold);
        }
        
        .club-footer-links {
            list-style: none;
        }
        
        .club-footer-links li {
            margin-bottom: 0.5rem;
        }
        
        .club-footer-links a {
            color: rgba(255, 255, 255, 0.7);
            text-decoration: none;
            transition: all 0.3s ease;
        }
        
        .club-footer-links a:hover {
            color: var(--club-gold);
            padding-left: 5px;
        }
        
        .club-social-links {
            display: flex;
            gap: 1rem;
            margin-top: 1rem;
        }
        
        .club-social-links a {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            color: white;
            transition: all 0.3s ease;
        }
        
        .club-social-links a:hover {
            background: var(--club-gold);
            transform: translateY(-3px);
        }
        
        .club-footer-bottom {
            text-align: center;
            padding-top: 2rem;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            font-size: 0.875rem;
        }
        
        /* Menu Mobile */
        .club-mobile-menu-button {
            display: none;
            background: none;
            border: none;
            cursor: pointer;
            padding: 0.5rem;
            border-radius: 0.375rem;
            transition: all 0.3s ease;
        }
        
        .club-mobile-menu-button:hover {
            background: rgba(255, 255, 255, 0.1);
        }
        
        .club-mobile-menu {
            position: absolute;
            top: 100%;
            left: 0;
            width: 100%;
            background: rgba(13, 148, 136, 0.95);
            backdrop-filter: blur(10px);
            border-radius: 0 0 1rem 1rem;
            overflow: hidden;
            max-height: 0;
            transition: max-height 0.3s ease;
        }
        
        .club-mobile-menu.active {
            max-height: 500px;
        }
        
        .club-mobile-menu-link {
            display: block;
            padding: 1rem 1.5rem;
            color: white;
            text-decoration: none;
            font-weight: 500;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
            transition: all 0.3s ease;
        }
        
        .club-mobile-menu-link:hover {
            background: rgba(255, 255, 255, 0.1);
            padding-left: 2rem;
        }
        
        /* Responsivo */
        @media (max-width: 768px) {
            .club-hero h1 {
                font-size: 2.5rem;
            }
            
            .club-hero p {
                font-size: 1rem;
            }
            
            .club-section-title {
                font-size: 2rem;
            }
            
            .club-plans-grid {
                grid-template-columns: 1fr;
            }
            
            .club-mobile-menu-button {
                display: block;
            }
            
            .club-nav {
                display: none;
            }
        }
    </style>
</head>
<body>
    <!-- Header do Clube -->
    <header class="club-header">
        <div class="container">
            <div class="flex justify-between items-center py-4">
                <a href="/" class="club-logo">
                    <div class="club-logo-icon">
                        <i class="fas fa-users-cog"></i>
                    </div>
                    <div>
                        <div class="club-logo-text">Terapeuta Club</div>
                        <div class="club-subtitle">90°</div>
                    </div>
                </a>
                
                <nav class="club-nav hidden md:flex">
                    <a href="#home" class="club-nav-link active">Home</a>
                    <a href="#planos" class="club-nav-link">Planos</a>
                    <a href="#beneficios" class="club-nav-link">Benefícios</a>
                    <a href="#parceiros" class="club-nav-link">Parceiros</a>
                    <a href="#faq" class="club-nav-link">FAQ</a>
                </nav>
                
                <div class="flex items-center gap-3">
                    <a href="#planos" class="club-cta club-cta-primary hidden md:inline-flex">
                        <i class="fas fa-crown"></i>
                        Associar-se
                    </a>
                    <button class="club-mobile-menu-button md:hidden">
                        <i class="fas fa-bars text-white text-xl"></i>
                    </button>
                </div>
            </div>
            
            <!-- Menu Mobile -->
            <div class="club-mobile-menu md:hidden">
                <a href="#home" class="club-mobile-menu-link">Home</a>
                <a href="#planos" class="club-mobile-menu-link">Planos</a>
                <a href="#beneficios" class="club-mobile-menu-link">Benefícios</a>
                <a href="#parceiros" class="club-mobile-menu-link">Parceiros</a>
                <a href="#faq" class="club-mobile-menu-link">FAQ</a>
                <a href="#planos" class="club-mobile-menu-link">
                    <i class="fas fa-crown mr-2"></i>
                    Associar-se
                </a>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section id="home" class="club-hero">
        <div class="container">
            <div class="club-hero-content">
                <span class="club-badge">
                    <i class="fas fa-star mr-2"></i>
                    Clube Exclusivo de Serviços Colaborativos
                </span>
                <h1>Bem-vindo ao Terapeuta Club 90°</h1>
                <p>
                    Onde terapeutas e parceiros colaborativos se unem para transformar a prática terapêutica. 
                    Implementação de estratégia personalizada, ferramentas prontas e suporte contínuo para o seu sucesso.
                </p>
                <div class="flex flex-col sm:flex-row gap-4">
                    <a href="#planos" class="club-cta club-cta-primary">
                        <i class="fas fa-crown"></i>
                        Quero Me Associar
                    </a>
                    <a href="#parceiros" class="club-cta club-cta-secondary">
                        <i class="fas fa-handshake"></i>
                        Sou Parceiro Colaborativo
                    </a>
                </div>
                
                <div class="club-hero-stats">
                    <div class="club-stat">
                        <div class="club-stat-number">500+</div>
                        <div class="club-stat-label">Associados Ativos</div>
                    </div>
                    <div class="club-stat">
                        <div class="club-stat-number">50+</div>
                        <div class="club-stat-label">Escolas Parceiras</div>
                    </div>
                    <div class="club-stat">
                        <div class="club-stat-number">98%</div>
                        <div class="club-stat-label">Satisfação</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Seção de Planos -->
    <section id="planos" class="club-plans">
        <div class="container">
            <div class="club-section-header">
                <h2 class="club-section-title">Escolha Seu Plano de Associação</h2>
                <p class="club-section-subtitle">
                    Dois planos pensados para atender diferentes necessidades. Todos com acesso completo 
                    ao ecossistema de serviços colaborativos.
                </p>
            </div>
            
            <div class="club-plans-grid">
                <!-- Plano Trimestral -->
                <div class="club-plan-card">
                    <div class="club-plan-header">
                        <span class="club-plan-badge gold">Mais Econômico</span>
                        <div class="club-plan-icon gold">
                            <i class="fas fa-crown"></i>
                        </div>
                        <h3 class="club-plan-name">Plano Trimestral</h3>
                        <div class="club-plan-price">R$ 497<small>/trimestre</small></div>
                        <div class="club-plan-period">Economia de R$ 94 em relação ao mensal</div>
                    </div>
                    
                    <div class="club-plan-features">
                        <div class="club-plan-feature">
                            <i class="fas fa-check-circle"></i>
                            <span>Implementação de estratégia personalizada</span>
                        </div>
                        <div class="club-plan-feature">
                            <i class="fas fa-check-circle"></i>
                            <span>Biblioteca de criativos prontos</span>
                        </div>
                        <div class="club-plan-feature">
                            <i class="fas fa-check-circle"></i>
                            <span>Mentoria quinzenal em grupo</span>
                        </div>
                        <div class="club-plan-feature">
                            <i class="fas fa-check-circle"></i>
                            <span>Lives semanais exclusivas</span>
                        </div>
                        <div class="club-plan-feature">
                            <i class="fas fa-check-circle"></i>
                            <span>Cursos gravados ilimitados</span>
                        </div>
                        <div class="club-plan-feature">
                            <i class="fas fa-check-circle"></i>
                            <span>Comunidade exclusiva</span>
                        </div>
                        <div class="club-plan-feature">
                            <i class="fas fa-check-circle"></i>
                            <span>Suporte prioritário</span>
                        </div>
                    </div>
                    
                    <div class="club-plan-cta">
                        <a href="#checkout-trimestral" class="club-cta club-cta-primary">
                            <i class="fas fa-crown"></i>
                            Associar-se Trimestral
                        </a>
                    </div>
                </div>
                
                <!-- Plano Mensal -->
                <div class="club-plan-card">
                    <div class="club-plan-header">
                        <span class="club-plan-badge silver">Maior Flexibilidade</span>
                        <div class="club-plan-icon silver">
                            <i class="fas fa-star"></i>
                        </div>
                        <h3 class="club-plan-name">Plano Mensal</h3>
                        <div class="club-plan-price">R$ 197<small>/mês</small></div>
                        <div class="club-plan-period">Cancele quando quiser</div>
                    </div>
                    
                    <div class="club-plan-features">
                        <div class="club-plan-feature">
                            <i class="fas fa-check-circle"></i>
                            <span>Implementação de estratégia personalizada</span>
                        </div>
                        <div class="club-plan-feature">
                            <i class="fas fa-check-circle"></i>
                            <span>Biblioteca de criativos prontos</span>
                        </div>
                        <div class="club-plan-feature">
                            <i class="fas fa-check-circle"></i>
                            <span>Mentoria quinzenal em grupo</span>
                        </div>
                        <div class="club-plan-feature">
                            <i class="fas fa-check-circle"></i>
                            <span>Lives semanais exclusivas</span>
                        </div>
                        <div class="club-plan-feature">
                            <i class="fas fa-check-circle"></i>
                            <span>Cursos gravados ilimitados</span>
                        </div>
                        <div class="club-plan-feature">
                            <i class="fas fa-check-circle"></i>
                            <span>Comunidade exclusiva</span>
                        </div>
                        <div class="club-plan-feature">
                            <i class="fas fa-check-circle"></i>
                            <span>Suporte prioritário</span>
                        </div>
                    </div>
                    
                    <div class="club-plan-cta">
                        <a href="#checkout-mensal" class="club-cta club-cta-primary">
                            <i class="fas fa-star"></i>
                            Associar-se Mensal
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Seção de Benefícios -->
    <section id="beneficios" class="club-benefits">
        <div class="container">
            <div class="club-section-header">
                <h2 class="club-section-title">Benefícios Exclusivos do Clube</h2>
                <p class="club-section-subtitle">
                    Mais do que ferramentas, oferecemos um ecossistema completo para o seu crescimento profissional
                </p>
            </div>
            
            <div class="club-benefits-grid">
                <div class="club-benefit-card">
                    <div class="club-benefit-icon">
                        <i class="fas fa-rocket"></i>
                    </div>
                    <h3 class="club-benefit-title">Estratégia Implementada</h3>
                    <p class="club-benefit-description">
                        Não vendemos cursos, implementamos sua estratégia personalizada com acompanhamento 
                        especializado para garantir resultados reais.
                    </p>
                </div>
                
                <div class="club-benefit-card">
                    <div class="club-benefit-icon">
                        <i class="fas fa-palette"></i>
                    </div>
                    <h3 class="club-benefit-title">Criativos Prontos</h3>
                    <p class="club-benefit-description">
                        Acesso a mais de 100 criativos profissionais para redes sociais, posts, stories e 
                        materiais de marketing prontos para usar.
                    </p>
                </div>
                
                <div class="club-benefit-card">
                    <div class="club-benefit-icon">
                        <i class="fas fa-users"></i>
                    </div>
                    <h3 class="club-benefit-title">Mentoria Quinzenal</h3>
                    <p class="club-benefit-description">
                        Sessões de mentoria em grupo a cada 15 dias com especialistas renomados do mercado 
                        terapêutico e digital.
                    </p>
                </div>
                
                <div class="club-benefit-card">
                    <div class="club-benefit-icon">
                        <i class="fas fa-video"></i>
                    </div>
                    <h3 class="club-benefit-title">Lives Exclusivas</h3>
                    <p class="club-benefit-description">
                        Aulas ao vivo semanais com conteúdo atualizado, tendências do mercado e 
                        oportunidades de networking.
                    </p>
                </div>
                
                <div class="club-benefit-card">
                    <div class="club-benefit-icon">
                        <i class="fas fa-graduation-cap"></i>
                    </div>
                    <h3 class="club-benefit-title">Biblioteca de Cursos</h3>
                    <p class="club-benefit-description">
                        Acesso ilimitado a cursos gravados sobre biomagnetismo, marketing digital, 
                        gestão e outras especialidades.
                    </p>
                </div>
                
                <div class="club-benefit-card">
                    <div class="club-benefit-icon">
                        <i class="fas fa-handshake"></i>
                    </div>
                    <h3 class="club-benefit-title">Comunidade Colaborativa</h3>
                    <p class="club-benefit-description">
                        Rede exclusiva de terapeutas e parceiros para troca de experiências, 
                        parcerias e apoio mútuo.
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- Seção de Depoimentos -->
    <section class="club-testimonials">
        <div class="container">
            <div class="club-section-header">
                <h2 class="club-section-title">Histórias de Sucesso</h2>
                <p class="club-section-subtitle">
                    Veja como o Terapeuta Club 90° está transformando carreiras e negócios
                </p>
            </div>
            
            <div class="club-testimonials-grid">
                <div class="club-testimonial-card">
                    <div class="club-testimonial-content">
                        "O clube mudou completamente minha abordagem. Não são apenas ferramentas, 
                        é uma estratégia completa implementada para o meu negócio. Minha agenda 
                        aumentou 300% em 3 meses!"
                    </div>
                    <div class="club-testimonial-author">
                        <img src="https://via.placeholder.com/50" alt="Ana Silva" class="club-testimonial-avatar">
                        <div>
                            <h4>Ana Silva</h4>
                            <p>Terapeuta Associada</p>
                        </div>
                        <div class="club-testimonial-rating">
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                        </div>
                    </div>
                </div>
                
                <div class="club-testimonial-card">
                    <div class="club-testimonial-content">
                        "Como escola parceira, levamos nossos cursos para outro nível. O clube 
                        fornece estrutura e visibilidade que sozinhos não conseguiríamos. 
                        Excelente investimento!"
                    </div>
                    <div class="club-testimonial-author">
                        <img src="https://via.placeholder.com/50" alt="Carlos Santos" class="club-testimonial-avatar">
                        <div>
                            <h4>Carlos Santos</h4>
                            <p>Diretor de Escola Parceira</p>
                        </div>
                        <div class="club-testimonial-rating">
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                        </div>
                    </div>
                </div>
                
                <div class="club-testimonial-card">
                    <div class="club-testimonial-content">
                        "As mentorias quinzenais são ouro puro. Aprendo algo novo toda semana 
                        e ainda troco experiências com outros profissionais. Vale cada centavo investido."
                    </div>
                    <div class="club-testimonial-author">
                        <img src="https://via.placeholder.com/50" alt="Mariana Costa" class="club-testimonial-avatar">
                        <div>
                            <h4>Mariana Costa</h4>
                            <p>Terapeuta Associada</p>
                        </div>
                        <div class="club-testimonial-rating">
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Seção de Parceiros -->
    <section id="parceiros" class="club-partners">
        <div class="container">
            <div class="club-partners-content">
                <h2>Parceiros Colaborativos</h2>
                <p>
                    Professores e escolas que já transformam a vida de milhares de alunos agora 
                    podem potencializar ainda mais seu impacto através do nosso clube
                </p>
                
                <div class="club-partners-types">
                    <div class="club-partner-type">
                        <div class="club-partner-icon">
                            <i class="fas fa-chalkboard-teacher"></i>
                        </div>
                        <h3 class="club-partner-title">Professores</h3>
                        <p class="club-partner-description">
                            Profissionais renomados que compartilham conhecimento e mentoram 
                            a comunidade do clube
                        </p>
                    </div>
                    
                    <div class="club-partner-type">
                        <div class="club-partner-icon">
                            <i class="fas fa-school"></i>
                        </div>
                        <h3 class="club-partner-title">Escolas</h3>
                        <p class="club-partner-description">
                            Instituições de ensino que levam seus alunos a outro nível 
                            com acesso ao ecossistema do clube
                        </p>
                    </div>
                    
                    <div class="club-partner-type">
                        <div class="club-partner-icon">
                            <i class="fas fa-clipboard-list"></i>
                        </div>
                        <h3 class="club-partner-title">Formações</h3>
                        <p class="club-partner-description">
                            Cursos e formações que oferecem conteúdo complementar 
                            aos associados do clube
                        </p>
                    </div>
                </div>
                
                <div class="mt-8">
                    <a href="#contato-parceiros" class="club-cta club-cta-secondary">
                        <i class="fas fa-handshake mr-2"></i>
                        Quero Ser Parceiro Colaborativo
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- Seção FAQ -->
    <section id="faq" class="club-faq">
        <div class="container">
            <div class="club-section-header">
                <h2 class="club-section-title">Perguntas Frequentes</h2>
                <p class="club-section-subtitle">
                    Tire suas dúvidas sobre o Terapeuta Club 90°
                </p>
            </div>
            
            <div class="club-faq-content">
                <div class="club-faq-item">
                    <div class="club-faq-question">
                        Qual a diferença entre o Plano Trimestral e o Mensal?
                        <i class="fas fa-chevron-down club-faq-icon"></i>
                    </div>
                    <div class="club-faq-answer">
                        <div class="club-faq-answer-content">
                            Os dois planos oferecem exatamente os mesmos benefícios e serviços. A única diferença 
                            é o período de pagamento: o plano trimestral oferece economia de R$ 94 em relação 
                            ao pagamento mensal, enquanto o plano mensal oferece maior flexibilidade.
                        </div>
                    </div>
                </div>
                
                <div class="club-faq-item">
                    <div class="club-faq-question">
                        O que é "implementação de estratégia personalizada"?
                        <i class="fas fa-chevron-down club-faq-icon"></i>
                    </div>
                    <div class="club-faq-answer">
                        <div class="club-faq-answer-content">
                            Não vendemos cursos genéricos. Nossa equipe especializada analisa seu perfil, 
                            seu público e seus objetivos para criar e implementar uma estratégia de marketing 
                            e gestão personalizada para o seu negócio.
                        </div>
                    </div>
                </div>
                
                <div class="club-faq-item">
                    <div class="club-faq-question">
                        Como funcionam as mentorias quinzenais?
                        <i class="fas fa-chevron-down club-faq-icon"></i>
                    </div>
                    <div class="club-faq-answer">
                        <div class="club-faq-answer-content">
                            A cada 15 dias realizamos sessões de mentoria em grupo via Zoom, onde abordamos 
                            temas estratégicos, tiramos dúvidas e compartilhamos cases de sucesso. 
                            As gravações ficam disponíveis para acesso posterior.
                        </div>
                    </div>
                </div>
                
                <div class="club-faq-item">
                    <div class="club-faq-question">
                        O que são os "criativos prontos"?
                        <i class="fas fa-chevron-down club-faq-icon"></i>
                    </div>
                    <div class="club-faq-answer">
                        <div class="club-faq-answer-content">
                            São mais de 100 materiais profissionais prontos para usar: posts para redes sociais, 
                            stories, capas para e-books, banners, modelos de apresentação e muito mais. 
                            Tudo editável e com sua identidade visual.
                        </div>
                    </div>
                </div>
                
                <div class="club-faq-item">
                    <div class="club-faq-question">
                        Como as escolas parceiras se beneficiam?
                        <i class="fas fa-chevron-down club-faq-icon"></i>
                    </div>
                    <div class="club-faq-answer">
                        <div class="club-faq-answer-content">
                            Escolas parceiras oferecem aos seus alunos acesso ao clube como benefício 
                            exclusivo, agregando valor aos seus cursos e aumentando a satisfação e 
                            retenção de alunos.
                        </div>
                    </div>
                </div>
                
                <div class="club-faq-item">
                    <div class="club-faq-question">
                        Posso cancelar minha associação a qualquer momento?
                        <i class="fas fa-chevron-down club-faq-icon"></i>
                    </div>
                    <div class="club-faq-answer">
                        <div class="club-faq-answer-content">
                            Sim! No plano mensal você pode cancelar a qualquer momento sem multa. No plano 
                            trimestral, o cancelamento está sujeito às políticas do período contratado, 
                            mas oferecemos flexibilidade para mudanças de plano.
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- CTA Final -->
    <section class="club-cta-final">
        <div class="container">
            <h2>Pronto para Transformar sua Carreira?</h2>
            <p>
                Junte-se ao ecossistema mais completo para terapeutas e parceiros colaborativos. 
                Implementação, estratégia e suporte para o seu sucesso.
            </p>
            <div class="flex flex-col sm:flex-row justify-center gap-4">
                <a href="#checkout-trimestral" class="club-cta club-cta-primary">
                    <i class="fas fa-crown"></i>
                    Associar-se Trimestral
                </a>
                <a href="#checkout-mensal" class="club-cta club-cta-secondary">
                    <i class="fas fa-star"></i>
                    Associar-se Mensal
                </a>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="club-footer">
        <div class="container">
            <div class="club-footer-content">
                <div class="club-footer-widget">
                    <h4>Terapeuta Club 90°</h4>
                    <p class="mb-4">
                        O clube exclusivo onde terapeutas e parceiros colaborativos se unem para 
                        transformar a prática terapêutica.
                    </p>
                    <div class="club-social-links">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-youtube"></i></a>
                        <a href="#"><i class="fab fa-linkedin-in"></i></a>
                    </div>
                </div>
                
                <div class="club-footer-widget">
                    <h4>Para Associados</h4>
                    <ul class="club-footer-links">
                        <li><a href="#">Área do Associado</a></li>
                        <li><a href="#">Calendário de Mentorias</a></li>
                        <li><a href="#">Biblioteca de Recursos</a></li>
                        <li><a href="#">Comunidade</a></li>
                    </ul>
                </div>
                
                <div class="club-footer-widget">
                    <h4>Para Parceiros</h4>
                    <ul class="club-footer-links">
                        <li><a href="#">Seja Parceiro</a></li>
                        <li><a href="#">Benefícios para Escolas</a></li>
                        <li><a href="#">Programa de Afiliados</a></li>
                        <li><a href="#">Materiais de Divulgação</a></li>
                    </ul>
                </div>
                
                <div class="club-footer-widget">
                    <h4>Contato</h4>
                    <address class="not-italic">
                        <p class="mb-2">contato@terapeutaclub90.com.br</p>
                        <p class="mb-2">(XX) XXXXX-XXXX</p>
                        <p>Segunda a Sexta: 9h às 18h</p>
                    </address>
                </div>
            </div>
            
            <div class="club-footer-bottom">
                <p>&copy; 2025 Terapeuta Club 90°. Todos os direitos reservados.</p>
            </div>
        </div>
    </footer>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            // Menu mobile
            const mobileMenuButton = document.querySelector('.club-mobile-menu-button');
            const mobileMenu = document.querySelector('.club-mobile-menu');
            
            if (mobileMenuButton && mobileMenu) {
                mobileMenuButton.addEventListener('click', () => {
                    mobileMenu.classList.toggle('active');
                    
                    // Animar o ícone
                    const icon = mobileMenuButton.querySelector('i');
                    if (mobileMenu.classList.contains('active')) {
                        icon.classList.remove('fa-bars');
                        icon.classList.add('fa-times');
                    } else {
                        icon.classList.remove('fa-times');
                        icon.classList.add('fa-bars');
                    }
                });
                
                // Fechar menu ao clicar em um link
                const mobileLinks = mobileMenu.querySelectorAll('.club-mobile-menu-link');
                mobileLinks.forEach(link => {
                    link.addEventListener('click', () => {
                        mobileMenu.classList.remove('active');
                        const icon = mobileMenuButton.querySelector('i');
                        icon.classList.remove('fa-times');
                        icon.classList.add('fa-bars');
                    });
                });
            }
            
            // FAQ Accordion
            const faqQuestions = document.querySelectorAll('.club-faq-question');
            
            faqQuestions.forEach(question => {
                question.addEventListener('click', () => {
                    const answer = question.nextElementSibling;
                    const isActive = question.classList.contains('active');
                    
                    // Fechar todos os accordions
                    faqQuestions.forEach(q => {
                        q.classList.remove('active');
                        q.nextElementSibling.classList.remove('active');
                    });
                    
                    // Abrir o accordion clicado se não estava ativo
                    if (!isActive) {
                        question.classList.add('active');
                        answer.classList.add('active');
                    }
                });
            });
            
            // Efeito de scroll no header
            window.addEventListener('scroll', () => {
                const header = document.querySelector('.club-header');
                if (window.scrollY > 50) {
                    header.classList.add('scrolled');
                } else {
                    header.classList.remove('scrolled');
                }
            });
            
            // Smooth scrolling para links de âncora
            document.querySelectorAll('a[href^="#"]').forEach(anchor => {
                anchor.addEventListener('click', function (e) {
                    e.preventDefault();
                    const target = document.querySelector(this.getAttribute('href'));
                    if (target) {
                        const headerHeight = document.querySelector('.club-header').offsetHeight;
                        const targetPosition = target.offsetTop - headerHeight - 20;
                        
                        window.scrollTo({
                            top: targetPosition,
                            behavior: 'smooth'
                        });
                    }
                });
            });
            
            // Simular checkout
            document.querySelectorAll('a[href^="#checkout-"]').forEach(link => {
                link.addEventListener('click', (e) => {
                    e.preventDefault();
                    const plan = link.getAttribute('href').split('-')[1];
                    alert(`Redirecionando para o checkout do plano ${plan}...`);
                });
            });
        });
    </script>
</body>
</html>
