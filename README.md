<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CyberXpert - Serviços de Hackers Profissionais & Discretos</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800;900&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/lucide@latest/dist/umd/lucide.js"></script>
    <style>
        /* ===== RESET & VARIABLES ===== */
        :root {
            --bg-dark: #0a0a0a;
            --bg-darker: #050505;
            --bg-card: #111111;
            --neon-purple: #a855f7;
            --neon-purple-light: #c084fc;
            --neon-green: #22c55e;
            --neon-green-light: #4ade80;
            --text-light: #f8fafc;
            --text-gray: #94a3b8;
            --border-color: #1e293b;
            --shadow-neon-purple: 0 0 15px rgba(168, 85, 247, 0.4);
            --shadow-neon-green: 0 0 15px rgba(34, 197, 94, 0.4);
            --gradient-purple: linear-gradient(135deg, #a855f7 0%, #7c3aed 100%);
            --gradient-green: linear-gradient(135deg, #22c55e 0%, #16a34a 100%);
            --transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--bg-dark);
            color: var(--text-light);
            line-height: 1.6;
            overflow-x: hidden;
        }

        h1, h2, h3, h4, h5, h6 {
            font-family: 'Poppins', sans-serif;
            font-weight: 800;
        }

        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        section {
            padding: 80px 0;
        }

        /* ===== HEADER ===== */
        header {
            position: sticky;
            top: 0;
            z-index: 1000;
            background-color: rgba(10, 10, 10, 0.95);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid rgba(168, 85, 247, 0.2);
            padding: 15px 0;
        }

        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 12px;
            text-decoration: none;
        }

        .logo-icon {
            width: 40px;
            height: 40px;
            background: var(--gradient-purple);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 24px;
        }

        .logo-text {
            font-family: 'Poppins', sans-serif;
            font-size: 28px;
            font-weight: 900;
            background: var(--gradient-purple);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            letter-spacing: -0.5px;
        }

        .header-badges {
            display: flex;
            align-items: center;
            gap: 20px;
        }

        .online-badge {
            display: flex;
            align-items: center;
            gap: 8px;
            background: rgba(34, 197, 94, 0.1);
            border: 1px solid rgba(34, 197, 94, 0.3);
            padding: 8px 16px;
            border-radius: 50px;
            font-weight: 600;
            font-size: 14px;
            color: var(--neon-green);
        }

        .online-dot {
            width: 8px;
            height: 8px;
            background: var(--neon-green);
            border-radius: 50%;
            animation: pulse 2s infinite;
        }

        .rating-badge {
            display: flex;
            align-items: center;
            gap: 6px;
            color: var(--text-light);
            font-weight: 600;
            font-size: 14px;
        }

        .stars {
            color: #fbbf24;
        }

        .track-order-btn {
            background: var(--gradient-purple);
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 8px;
            font-weight: 600;
            font-size: 14px;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 8px;
            transition: var(--transition);
        }

        .track-order-btn:hover {
            transform: translateY(-2px);
            box-shadow: var(--shadow-neon-purple);
        }

        .menu-toggle {
            display: none;
            background: none;
            border: none;
            color: var(--text-light);
            font-size: 28px;
            cursor: pointer;
        }

        /* ===== HERO SECTION ===== */
        .hero {
            padding: 120px 0 80px;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(168, 85, 247, 0.1) 0%, transparent 70%);
            z-index: -1;
        }

        .hero-content {
            text-align: center;
            max-width: 900px;
            margin: 0 auto;
        }

        .hero-title {
            font-size: 3.5rem;
            line-height: 1.1;
            margin-bottom: 20px;
            background: linear-gradient(90deg, var(--neon-purple), var(--neon-purple-light));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .hero-subtitle {
            font-size: 1.25rem;
            color: var(--text-gray);
            max-width: 700px;
            margin: 0 auto 40px;
        }

        .hero-buttons {
            display: flex;
            gap: 20px;
            justify-content: center;
            flex-wrap: wrap;
        }

        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            padding: 16px 32px;
            font-size: 1rem;
            font-weight: 600;
            border-radius: 10px;
            text-decoration: none;
            transition: var(--transition);
            border: none;
            cursor: pointer;
        }

        .btn-primary {
            background: var(--gradient-purple);
            color: white;
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: var(--shadow-neon-purple);
        }

        .btn-secondary {
            background: rgba(255, 255, 255, 0.1);
            color: var(--text-light);
            border: 1px solid rgba(255, 255, 255, 0.2);
        }

        .btn-secondary:hover {
            background: rgba(255, 255, 255, 0.15);
            transform: translateY(-3px);
        }

        /* ===== BENEFITS SECTION ===== */
        .benefits {
            background-color: var(--bg-darker);
        }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 60px;
            color: var(--text-light);
        }

        .section-title span {
            background: var(--gradient-purple);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .benefits-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 30px;
        }

        .benefit-card {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 12px;
            padding: 30px;
            text-align: center;
            transition: var(--transition);
        }

        .benefit-card:hover {
            transform: translateY(-10px);
            border-color: var(--neon-purple);
            box-shadow: var(--shadow-neon-purple);
        }

        .benefit-icon {
            width: 60px;
            height: 60px;
            margin: 0 auto 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 12px;
        }

        .benefit-icon.purple {
            background: rgba(168, 85, 247, 0.1);
            color: var(--neon-purple);
        }

        .benefit-icon.green {
            background: rgba(34, 197, 94, 0.1);
            color: var(--neon-green);
        }

        .benefit-icon svg {
            width: 32px;
            height: 32px;
        }

        .benefit-title {
            font-size: 1.5rem;
            margin-bottom: 15px;
            color: var(--text-light);
        }

        .benefit-description {
            color: var(--text-gray);
        }

        /* ===== SERVICES SECTION ===== */
        .services {
            padding: 100px 0;
        }

        .services-grid {
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        .service-card {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 12px;
            padding: 25px;
            transition: var(--transition);
            display: flex;
            align-items: flex-start;
            gap: 25px;
        }

        .service-card:hover {
            transform: translateY(-5px);
            border-color: var(--neon-purple);
            box-shadow: var(--shadow-neon-purple);
        }

        .service-icon {
            width: 60px;
            height: 60px;
            background: rgba(168, 85, 247, 0.1);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }

        .service-icon svg {
            width: 32px;
            height: 32px;
            color: var(--neon-purple);
        }

        .service-content {
            flex: 1;
        }

        .service-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            margin-bottom: 15px;
        }

        .service-title {
            font-size: 1.5rem;
            color: var(--neon-purple);
            margin-bottom: 5px;
        }

        .service-price {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--neon-green);
            white-space: nowrap;
            margin-left: 20px;
        }

        .service-description {
            color: var(--text-gray);
            margin-bottom: 20px;
            line-height: 1.7;
        }

        .service-buttons {
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
        }

        .service-btn {
            padding: 10px 20px;
            border-radius: 8px;
            font-weight: 600;
            font-size: 0.875rem;
            text-decoration: none;
            transition: var(--transition);
            display: inline-flex;
            align-items: center;
            gap: 8px;
            border: none;
            cursor: pointer;
        }

        .btn-details {
            background: rgba(168, 85, 247, 0.1);
            color: var(--neon-purple);
            border: 1px solid rgba(168, 85, 247, 0.3);
        }

        .btn-details:hover {
            background: rgba(168, 85, 247, 0.2);
            transform: translateY(-2px);
        }

        /* BOTÃO PAGAMENTO WHATSAPP - Estilo especial para o primeiro serviço */
        .btn-payment {
            background: var(--gradient-green);
            color: white;
            font-weight: 700;
        }

        .btn-payment:hover {
            transform: translateY(-2px);
            box-shadow: var(--shadow-neon-green);
        }

        .service-badge {
            display: inline-block;
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 0.75rem;
            font-weight: 700;
            text-transform: uppercase;
            margin-bottom: 10px;
        }

        .badge-popular {
            background: rgba(34, 197, 94, 0.1);
            color: var(--neon-green);
            border: 1px solid rgba(34, 197, 94, 0.3);
        }

        /* ===== FOOTER CTA ===== */
        .footer-cta {
            background: var(--bg-darker);
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .footer-cta::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle at 70% 20%, rgba(168, 85, 247, 0.1) 0%, transparent 70%);
            z-index: 0;
        }

        .cta-content {
            position: relative;
            z-index: 1;
        }

        .cta-title {
            font-size: 2.5rem;
            margin-bottom: 30px;
            color: var(--text-light);
        }

        .cta-title span {
            background: var(--gradient-purple);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .cta-button {
            background: var(--gradient-purple);
            color: white;
            padding: 18px 45px;
            font-size: 1.125rem;
            font-weight: 700;
            border-radius: 12px;
            display: inline-flex;
            align-items: center;
            gap: 12px;
            text-decoration: none;
            transition: var(--transition);
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: var(--shadow-neon-purple);
        }

        .footer-bottom {
            padding: 30px 0;
            border-top: 1px solid var(--border-color);
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
        }

        .copyright {
            color: var(--text-gray);
            font-size: 0.875rem;
        }

        .footer-selectors {
            display: flex;
            gap: 15px;
        }

        .selector {
            display: flex;
            align-items: center;
            gap: 8px;
            padding: 8px 16px;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 8px;
            color: var(--text-gray);
            font-size: 0.875rem;
            border: 1px solid var(--border-color);
        }

        /* ===== WHATSAPP FLOAT ===== */
        .whatsapp-float {
            position: fixed;
            bottom: 30px;
            right: 30px;
            width: 70px;
            height: 70px;
            background: linear-gradient(135deg, #25D366, #128C7E);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 36px;
            text-decoration: none;
            box-shadow: 0 4px 20px rgba(37, 211, 102, 0.4);
            z-index: 1000;
            transition: var(--transition);
        }

        .whatsapp-float:hover {
            transform: scale(1.1);
            box-shadow: 0 6px 25px rgba(37, 211, 102, 0.6);
        }

        /* ===== ANIMATIONS ===== */
        @keyframes pulse {
            0% { opacity: 1; }
            50% { opacity: 0.5; }
            100% { opacity: 1; }
        }

        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }

        /* ===== RESPONSIVE ===== */
        @media (max-width: 1024px) {
            .hero-title {
                font-size: 2.8rem;
            }
            
            .benefits-grid {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (max-width: 768px) {
            .menu-toggle {
                display: block;
            }

            .header-badges {
                display: none;
                position: absolute;
                top: 100%;
                right: 20px;
                background: var(--bg-card);
                border: 1px solid var(--border-color);
                border-radius: 12px;
                padding: 20px;
                flex-direction: column;
                gap: 15px;
                min-width: 250px;
                box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
            }

            .header-badges.active {
                display: flex;
            }

            .hero-title {
                font-size: 2.2rem;
            }

            .hero-subtitle {
                font-size: 1.1rem;
            }

            .benefits-grid {
                grid-template-columns: 1fr;
            }

            .service-card {
                flex-direction: column;
                gap: 20px;
            }

            .service-header {
                flex-direction: column;
                align-items: flex-start;
                gap: 10px;
            }

            .service-price {
                margin-left: 0;
            }

            .service-buttons {
                flex-direction: column;
            }

            .service-btn {
                width: 100%;
                justify-content: center;
            }

            .footer-bottom {
                flex-direction: column;
                gap: 20px;
                text-align: center;
            }
        }

        @media (max-width: 480px) {
            .hero-title {
                font-size: 1.8rem;
            }

            .hero-buttons {
                flex-direction: column;
                align-items: center;
            }

            .btn {
                width: 100%;
                max-width: 300px;
            }

            .section-title, .cta-title {
                font-size: 2rem;
            }

            .whatsapp-float {
                width: 60px;
                height: 60px;
                font-size: 30px;
                bottom: 20px;
                right: 20px;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container">
            <div class="header-content">
                <a href="#" class="logo">
                    <div class="logo-icon">
                        <i data-lucide="user-cog"></i>
                    </div>
                    <div class="logo-text">CyberXpert</div>
                </a>

                <div class="header-badges" id="headerBadges">
                    <div class="online-badge">
                        <div class="online-dot"></div>
                        <span>Online 24/7</span>
                    </div>
                    <div class="rating-badge">
                        <div class="stars">
                            <i data-lucide="star" class="filled"></i>
                            <i data-lucide="star" class="filled"></i>
                            <i data-lucide="star" class="filled"></i>
                            <i data-lucide="star" class="filled"></i>
                            <i data-lucide="star" class="filled"></i>
                        </div>
                        <span>4.8/5</span>
                    </div>
                    <button class="track-order-btn">
                        <i data-lucide="search"></i>
                        <span>Acompanhar Pedido</span>
                    </button>
                </div>

                <button class="menu-toggle" id="menuToggle">
                    <i data-lucide="menu"></i>
                </button>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="container">
            <div class="hero-content">
                <h1 class="hero-title">Serviços de Hackers Profissionais & Discretos</h1>
                <p class="hero-subtitle">Soluções digitais especializadas para suas necessidades mais complexas. Equipe de especialistas em segurança cibernética 24/7</p>
                <div class="hero-buttons">
                    <a href="#services" class="btn btn-primary">
                        <i data-lucide="shield-check"></i>
                        <span>Nossos Serviços</span>
                    </a>
                    <a href="#contact" class="btn btn-secondary">
                        <i data-lucide="message-circle"></i>
                        <span>Fale Conosco</span>
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- Benefits Section -->
    <section class="benefits">
        <div class="container">
            <h2 class="section-title">Por que escolher a <span>CyberXpert</span>?</h2>
            <div class="benefits-grid">
                <div class="benefit-card">
                    <div class="benefit-icon purple">
                        <i data-lucide="lock"></i>
                    </div>
                    <h3 class="benefit-title">100% Seguro</h3>
                    <p class="benefit-description">Discrição total e privacidade garantida. Seus dados e nossa comunicação permanecem completamente confidenciais.</p>
                </div>
                <div class="benefit-card">
                    <div class="benefit-icon green">
                        <i data-lucide="clock"></i>
                    </div>
                    <h3 class="benefit-title">Rápido e Eficiente</h3>
                    <p class="benefit-description">Resultados em 24-48 horas para a maioria dos serviços. Garantia de satisfação ou seu dinheiro de volta.</p>
                </div>
                <div class="benefit-card">
                    <div class="benefit-icon purple">
                        <i data-lucide="user-check"></i>
                    </div>
                    <h3 class="benefit-title">Profissionais Certificados</h3>
                    <p class="benefit-description">Nossa equipe é composta por hackers éticos com certificações internacionais em segurança cibernética.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section class="services" id="services">
        <div class="container">
            <h2 class="section-title">Nossos <span>Serviços</span></h2>
            <div class="services-grid">
                <!-- Serviço 1: Hackear WhatsApp -->
                <div class="service-card">
                    <div class="service-icon">
                        <i data-lucide="message-circle"></i>
                    </div>
                    <div class="service-content">
                        <div class="service-header">
                            <div>
                                <span class="service-badge badge-popular">Popular</span>
                                <h3 class="service-title">Hackear WhatsApp</h3>
                            </div>
                            <div class="service-price">R$ 500,00</div>
                        </div>
                        <p class="service-description">Acesso completo a qualquer conta do WhatsApp. Leia mensagens, visualize mídias e muito mais, tudo de forma remota e discreta. Suporte 24/7 durante todo o processo.</p>
                        <div class="service-buttons">
                            <button class="service-btn btn-details">
                                <i data-lucide="plus-circle"></i>
                                <span>+ Detalhes</span>
                            </button>
                            <!-- BOTÃO PAGAMENTO WHATSAPP -->
                            <a href="https://mpago.la/1UvJg8w" target="_blank" class="service-btn btn-payment">
                                <i data-lucide="dollar-sign"></i>
                                <span>Pagar R$ 500 Agora via Pix</span>
                            </a>
                        </div>
                    </div>
                </div>

                <!-- Demais serviços -->
                <div class="service-card">
                    <div class="service-icon">
                        <i data-lucide="smartphone"></i>
                    </div>
                    <div class="service-content">
                        <div class="service-header">
                            <h3 class="service-title">Hackear Celular</h3>
                            <div class="service-price">R$ 700+</div>
                        </div>
                        <p class="service-description">Acesso remoto completo a qualquer smartphone Android ou iOS. Monitoramento em tempo real.</p>
                        <div class="service-buttons">
                            <button class="service-btn btn-details">
                                <i data-lucide="plus-circle"></i>
                                <span>+ Detalhes</span>
                            </button>
                        </div>
                    </div>
                </div>

                <div class="service-card">
                    <div class="service-icon">
                        <i data-lucide="camera"></i>
                    </div>
                    <div class="service-content">
                        <div class="service-header">
                            <h3 class="service-title">Hackear Instagram</h3>
                            <div class="service-price">R$ 500+</div>
                        </div>
                        <p class="service-description">Recuperação de conta hackeada ou acesso a qualquer perfil do Instagram. Mensagens diretas e stories.</p>
                        <div class="service-buttons">
                            <button class="service-btn btn-details">
                                <i data-lucide="plus-circle"></i>
                                <span>+ Detalhes</span>
                            </button>
                        </div>
                    </div>
                </div>

                <div class="service-card">
                    <div class="service-icon">
                        <i data-lucide="thumbs-up"></i>
                    </div>
                    <div class="service-content">
                        <div class="service-header">
                            <h3 class="service-title">Hackear Facebook</h3>
                            <div class="service-price">R$ 500+</div>
                        </div>
                        <p class="service-description">Acesso completo a qualquer conta do Facebook, incluindo Messenger e informações privadas.</p>
                        <div class="service-buttons">
                            <button class="service-btn btn-details">
                                <i data-lucide="plus-circle"></i>
                                <span>+ Detalhes</span>
                            </button>
                        </div>
                    </div>
                </div>

                <div class="service-card">
                    <div class="service-icon">
                        <i data-lucide="music"></i>
                    </div>
                    <div class="service-content">
                        <div class="service-header">
                            <h3 class="service-title">Hackear TikTok</h3>
                            <div class="service-price">R$ 400+</div>
                        </div>
                        <p class="service-description">Acesso a qualquer conta do TikTok, vídeos privados, informações do perfil e mensagens.</p>
                        <div class="service-buttons">
                            <button class="service-btn btn-details">
                                <i data-lucide="plus-circle"></i>
                                <span>+ Detalhes</span>
                            </button>
                        </div>
                    </div>
                </div>

                <div class="service-card">
                    <div class="service-icon">
                        <i data-lucide="graduation-cap"></i>
                    </div>
                    <div class="service-content">
                        <div class="service-header">
                            <h3 class="service-title">Hackear Faculdade</h3>
                            <div class="service-price">Sob consulta</div>
                        </div>
                        <p class="service-description">Alteração de notas, frequência e acesso a sistemas acadêmicos. Resultados garantidos.</p>
                        <div class="service-buttons">
                            <button class="service-btn btn-details">
                                <i data-lucide="plus-circle"></i>
                                <span>+ Detalhes</span>
                            </button>
                        </div>
                    </div>
                </div>

                <div class="service-card">
                    <div class="service-icon">
                        <i data-lucide="map-pin"></i>
                    </div>
                    <div class="service-content">
                        <div class="service-header">
                            <h3 class="service-title">Rastrear Pessoa</h3>
                            <div class="service-price">R$ 200+</div>
                        </div>
                        <p class="service-description">Localização em tempo real de qualquer pessoa através do celular. Histórico de rotas disponível.</p>
                        <div class="service-buttons">
                            <button class="service-btn btn-details">
                                <i data-lucide="plus-circle"></i>
                                <span>+ Detalhes</span>
                            </button>
                        </div>
                    </div>
                </div>

                <div class="service-card">
                    <div class="service-icon">
                        <i data-lucide="wallet"></i>
                    </div>
                    <div class="service-content">
                        <div class="service-header">
                            <h3 class="service-title">Recuperação de Fundos</h3>
                            <div class="service-price">10% do valor</div>
                        </div>
                        <p class="service-description">Recuperação de valores perdidos em golpes, criptomoedas ou bloqueios bancários. Taxa somente se conseguir.</p>
                        <div class="service-buttons">
                            <button class="service-btn btn-details">
                                <i data-lucide="plus-circle"></i>
                                <span>+ Detalhes</span>
                            </button>
                        </div>
                    </div>
                </div>

                <div class="service-card">
                    <div class="service-icon">
                        <i data-lucide="user-x"></i>
                    </div>
                    <div class="service-content">
                        <div class="service-header">
                            <h3 class="service-title">Descobrir um Fake</h3>
                            <div class="service-price">R$ 200+</div>
                        </div>
                        <p class="service-description">Identificação de perfis falsos e descoberta da identidade real por trás deles. Relatório completo.</p>
                        <div class="service-buttons">
                            <button class="service-btn btn-details">
                                <i data-lucide="plus-circle"></i>
                                <span>+ Detalhes</span>
                            </button>
                        </div>
                    </div>
                </div>

                <div class="service-card">
                    <div class="service-icon">
                        <i data-lucide="trash-2"></i>
                    </div>
                    <div class="service-content">
                        <div class="service-header">
                            <h3 class="service-title">Remoção de Conteúdo</h3>
                            <div class="service-price">R$ 200+</div>
                        </div>
                        <p class="service-description">Remoção de conteúdo online indesejado, imagens, vídeos ou informações pessoais da internet.</p>
                        <div class="service-buttons">
                            <button class="service-btn btn-details">
                                <i data-lucide="plus-circle"></i>
                                <span>+ Detalhes</span>
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Serviços restantes (simplificados) -->
                <div class="service-card">
                    <div class="service-icon"><i data-lucide="settings"></i></div>
                    <div class="service-content">
                        <div class="service-header">
                            <h3 class="service-title">Serviço Sob Medida</h3>
                            <div class="service-price">Sob consulta</div>
                        </div>
                        <p class="service-description">Soluções personalizadas para necessidades específicas não listadas aqui.</p>
                        <div class="service-buttons">
                            <button class="service-btn btn-details">+ Detalhes</button>
                        </div>
                    </div>
                </div>

                <div class="service-card">
                    <div class="service-icon"><i data-lucide="search"></i></div>
                    <div class="service-content">
                        <div class="service-header">
                            <h3 class="service-title">Investigação Digital</h3>
                            <div class="service-price">R$ 200+</div>
                        </div>
                        <p class="service-description">Investigação completa de atividades online, histórico e conexões.</p>
                        <div class="service-buttons">
                            <button class="service-btn btn-details">+ Detalhes</button>
                        </div>
                    </div>
                </div>

                <div class="service-card">
                    <div class="service-icon"><i data-lucide="wifi"></i></div>
                    <div class="service-content">
                        <div class="service-header">
                            <h3 class="service-title">Hackear WiFi</h3>
                            <div class="service-price">R$ 90+</div>
                        </div>
                        <p class="service-description">Acesso a redes WiFi protegidas e quebra de senhas de segurança.</p>
                        <div class="service-buttons">
                            <button class="service-btn btn-details">+ Detalhes</button>
                        </div>
                    </div>
                </div>

                <div class="service-card">
                    <div class="service-icon"><i data-lucide="globe"></i></div>
                    <div class="service-content">
                        <div class="service-header">
                            <h3 class="service-title">Hackear Websites</h3>
                            <div class="service-price">R$ 600+</div>
                        </div>
                        <p class="service-description">Testes de penetração, recuperação de acesso ou modificação de sites.</p>
                        <div class="service-buttons">
                            <button class="service-btn btn-details">+ Detalhes</button>
                        </div>
                    </div>
                </div>

                <div class="service-card">
                    <div class="service-icon"><i data-lucide="mail"></i></div>
                    <div class="service-content">
                        <div class="service-header">
                            <h3 class="service-title">Hackear E-mail</h3>
                            <div class="service-price">R$ 450+</div>
                        </div>
                        <p class="service-description">Acesso a qualquer conta de e-mail (Gmail, Outlook, Yahoo, etc.).</p>
                        <div class="service-buttons">
                            <button class="service-btn btn-details">+ Detalhes</button>
                        </div>
                    </div>
                </div>

                <div class="service-card">
                    <div class="service-icon"><i data-lucide="graduation-cap"></i></div>
                    <div class="service-content">
                        <div class="service-header">
                            <h3 class="service-title">Torne-se um Hacker</h3>
                            <div class="service-price">R$ 100+</div>
                        </div>
                        <p class="service-description">Curso completo para iniciantes se tornarem hackers éticos profissionais.</p>
                        <div class="service-buttons">
                            <button class="service-btn btn-details">+ Detalhes</button>
                        </div>
                    </div>
                </div>

                <div class="service-card">
                    <div class="service-icon"><i data-lucide="code"></i></div>
                    <div class="service-content">
                        <div class="service-header">
                            <h3 class="service-title">Criação / Desenvolvimento</h3>
                            <div class="service-price">Sob consulta</div>
                        </div>
                        <p class="service-description">Desenvolvimento de software, aplicativos ou sistemas sob medida.</p>
                        <div class="service-buttons">
                            <button class="service-btn btn-details">+ Detalhes</button>
                        </div>
                    </div>
                </div>

                <div class="service-card">
                    <div class="service-icon"><i data-lucide="gamepad-2"></i></div>
                    <div class="service-content">
                        <div class="service-header">
                            <h3 class="service-title">Hackear Jogos</h3>
                            <div class="service-price">R$ 75–100+</div>
                        </div>
                        <p class="service-description">Modificação de jogos online (Free Fire, COD, etc.) com vantagens ilimitadas.</p>
                        <div class="service-buttons">
                            <button class="service-btn btn-details">+ Detalhes</button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer CTA -->
    <section class="footer-cta" id="contact">
        <div class="container">
            <div class="cta-content">
                <h2 class="cta-title">Pronto para <span>Resolver Seu Problema</span>?</h2>
                <a href="#" class="cta-button">
                    <i data-lucide="message-circle"></i>
                    <span>Fale Conosco Agora</span>
                </a>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-bottom">
                <div class="copyright">
                    © 2025 CyberXpert. Todos os direitos reservados.
                </div>
                <div class="footer-selectors">
                    <div class="selector">
                        <i data-lucide="globe"></i>
                        <span>Português BR</span>
                    </div>
                    <div class="selector">
                        <i data-lucide="dollar-sign"></i>
                        <span>BRL R$</span>
                    </div>
                </div>
            </div>
        </div>
    </footer>

    <!-- WhatsApp Float -->
    <a href="https://wa.me/5511999999999?text=Olá!%20Gostaria%20de%20contratar%20um%20serviço%20da%20CyberXpert" target="_blank" class="whatsapp-float">
        <i data-lucide="message-circle"></i>
    </a>

    <script>
        // Inicializar ícones Lucide
        lucide.createIcons();

        // Menu toggle para mobile
        const menuToggle = document.getElementById('menuToggle');
        const headerBadges = document.getElementById('headerBadges');

        menuToggle.addEventListener('click', () => {
            headerBadges.classList.toggle('active');
            
            // Mudar ícone do menu
            const icon = menuToggle.querySelector('i');
            if (headerBadges.classList.contains('active')) {
                icon.setAttribute('data-lucide', 'x');
            } else {
                icon.setAttribute('data-lucide', 'menu');
            }
            lucide.createIcons();
        });

        // Fechar menu ao clicar fora
        document.addEventListener('click', (e) => {
            if (!headerBadges.contains(e.target) && !menuToggle.contains(e.target)) {
                headerBadges.classList.remove('active');
                const icon = menuToggle.querySelector('i');
                icon.setAttribute('data-lucide', 'menu');
                lucide.createIcons();
            }
        });

        // Smooth scroll para âncoras
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                if (targetId === '#') return;
                
                const targetElement = document.querySelector(targetId);
                if (targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                    
                    // Fechar menu mobile se aberto
                    if (headerBadges.classList.contains('active')) {
                        headerBadges.classList.remove('active');
                        const icon = menuToggle.querySelector('i');
                        icon.setAttribute('data-lucide', 'menu');
                        lucide.createIcons();
                    }
                }
            });
        });

        // Efeito de hover nos cards
        const serviceCards = document.querySelectorAll('.service-card');
        serviceCards.forEach(card => {
            card.addEventListener('mouseenter', () => {
                card.style.transform = 'translateY(-8px)';
            });
            
            card.addEventListener('mouseleave', () => {
                card.style.transform = 'translateY(0)';
            });
        });

        // Efeito de digitação no título hero
        const heroTitle = document.querySelector('.hero-title');
        const originalText = heroTitle.textContent;
        const typingSpeed = 50;
        
        // Remover texto original
        heroTitle.textContent = '';
        
        let i = 0;
        function typeWriter() {
            if (i < originalText.length) {
                heroTitle.textContent += originalText.charAt(i);
                i++;
                setTimeout(typeWriter, typingSpeed);
            }
        }
        
        // Iniciar efeito após carregamento
        window.addEventListener('load', () => {
            setTimeout(typeWriter, 500);
        });

        // Animação de pulsação para o badge online
        const onlineDot = document.querySelector('.online-dot');
        setInterval(() => {
            onlineDot.style.animation = 'none';
            setTimeout(() => {
                onlineDot.style.animation = 'pulse 2s infinite';
            }, 10);
        }, 4000);

        // Modal para detalhes dos serviços (simplificado)
        const detailButtons = document.querySelectorAll('.btn-details');
        detailButtons.forEach(button => {
            button.addEventListener('click', function() {
                const serviceCard = this.closest('.service-card');
                const serviceTitle = serviceCard.querySelector('.service-title').textContent;
                const servicePrice = serviceCard.querySelector('.service-price').textContent;
                
                alert(`Detalhes do serviço:\n\n${serviceTitle}\n\nPreço: ${servicePrice}\n\nPara mais informações ou contratação, entre em contato via WhatsApp clicando no ícone verde no canto inferior direito.`);
            });
        });

        // Ajustar menu em resize da janela
        window.addEventListener('resize', () => {
            if (window.innerWidth > 768) {
                headerBadges.classList.remove('active');
                headerBadges.style.display = 'flex';
            } else {
                if (!headerBadges.classList.contains('active')) {
                    headerBadges.style.display = 'none';
                }
            }
        });
    </script>
</body>
</html>
