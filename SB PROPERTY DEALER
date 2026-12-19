<!DOCTYPE html>
<html lang="en" data-theme="light">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SB Shri Bala Ji Property Dealer | Urban Estate Batala | Buy • Sell • Invest • Grow</title>
    <!-- Font Awesome 6 -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        :root {
            --royal-blue: #0a2540;
            --deep-blue: #061526;
            --vibrant-blue: #124076;
            --gold: #d4af37;
            --bright-gold: #ffd700;
            --light-bg: #f4f7fb;
            --card-bg: #ffffff;
            --white: #ffffff;
            --text-dark: #1e2b37;
            --text-muted: #526475;
            --border-color: #e2e8f0;
            --shadow: 0 10px 25px rgba(0,0,0,0.08);
        }

        [data-theme="dark"] {
            --royal-blue: #1e3a5f;
            --deep-blue: #0b1929;
            --vibrant-blue: #2c5f8a;
            --gold: #e5c158;
            --bright-gold: #ffd700;
            --light-bg: #0f172a;
            --card-bg: #1e293b;
            --white: #1e293b;
            --text-dark: #f1f5f9;
            --text-muted: #94a3b8;
            --border-color: #334155;
            --shadow: 0 10px 25px rgba(0,0,0,0.4);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Roboto, system-ui, sans-serif;
            scroll-behavior: smooth;
        }

        body {
            background-color: var(--light-bg);
            color: var(--text-dark);
            line-height: 1.6;
            overflow-x: hidden;
            transition: background 0.3s, color 0.3s;
            position: relative;
            min-height: 100vh;
        }

        /* Logo Watermark Background */
        body::before {
            content: "";
            position: fixed;
            inset: 0;
            background-image: url('logo.png');
            background-repeat: no-repeat;
            background-position: center center;
            background-size: 560px auto;
            opacity: 0.07;
            z-index: -2;
            pointer-events: none;
        }

        body::after {
            content: "";
            position: fixed;
            inset: 0;
            background: radial-gradient(circle at center, rgba(10, 37, 64, 0.05) 0%, rgba(6, 21, 38, 0.14) 100%);
            z-index: -1;
            pointer-events: none;
        }

        [data-theme="dark"] body::before {
            opacity: 0.13;
            background-size: 620px auto;
        }

        .container {
            max-width: 1250px;
            margin: 0 auto;
            padding: 0 20px;
            position: relative;
            z-index: 1;
        }

        /* Top Info Bar */
        .top-bar {
            background: var(--deep-blue);
            color: #cbd5e1;
            font-size: 0.88rem;
            padding: 8px 0;
            border-bottom: 1px solid rgba(212, 175, 55, 0.3);
        }

        .top-bar .container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 10px;
        }

        .top-bar a {
            color: var(--bright-gold);
            text-decoration: none;
            font-weight: 600;
        }

        .top-wa-btn {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            background: #25D366;
            color: #fff !important;
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 0.82rem;
            font-weight: 700;
            text-decoration: none;
            border: 1px solid #ffd700;
            transition: 0.2s;
        }

        .top-wa-btn:hover {
            transform: scale(1.04);
            box-shadow: 0 0 12px rgba(37, 211, 102, 0.6);
        }

        /* Navbar */
        .navbar {
            background: linear-gradient(135deg, rgba(6, 21, 38, 0.96) 0%, rgba(10, 37, 64, 0.96) 100%);
            color: white;
            padding: 10px 0;
            box-shadow: 0 6px 20px rgba(0,0,0,0.25);
            position: sticky;
            top: 0;
            z-index: 1000;
            border-bottom: 2px solid var(--gold);
            backdrop-filter: blur(8px);
        }

        .navbar .container {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
        }

        .brand {
            display: flex;
            align-items: center;
            gap: 12px;
            cursor: pointer;
        }

        .logo-box {
            width: 72px;
            height: 72px;
            border-radius: 14px;
            background: radial-gradient(circle, #1e3c64, #061526);
            border: 2px solid var(--bright-gold);
            box-shadow: 0 0 15px rgba(255, 215, 0, 0.5);
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
            padding: 2px;
        }

        .logo-box img {
            width: 100%;
            height: 100%;
            object-fit: contain;
            border-radius: 10px;
        }

        .logo-fallback {
            font-size: 1.5rem;
            font-weight: 900;
            color: var(--bright-gold);
        }

        .brand-text h1 {
            font-size: 1.3rem;
            font-weight: 800;
            background: linear-gradient(90deg, #ffffff, #ffd700, #ffffff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .brand-text p {
            font-size: 0.76rem;
            color: var(--bright-gold);
            font-weight: 600;
            letter-spacing: 1px;
            text-transform: uppercase;
        }

        .nav-links {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 16px;
        }

        .nav-links a {
            color: white;
            text-decoration: none;
            font-weight: 600;
            font-size: 0.92rem;
            transition: 0.25s;
            padding: 5px 0;
            border-bottom: 2px solid transparent;
        }

        .nav-links a:hover {
            color: var(--bright-gold);
            border-bottom-color: var(--bright-gold);
        }

        .nav-actions {
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .icon-btn {
            background: rgba(255, 215, 0, 0.15);
            border: 1px solid var(--gold);
            color: var(--bright-gold);
            padding: 7px 12px;
            border-radius: 20px;
            font-size: 0.8rem;
            cursor: pointer;
            transition: 0.2s;
            display: inline-flex;
            align-items: center;
            gap: 6px;
            text-decoration: none;
        }

        .icon-btn:hover {
            background: var(--bright-gold);
            color: var(--deep-blue);
        }

        /* Hero with Logo Background */
        .hero {
            background:
                linear-gradient(rgba(6, 21, 38, 0.82), rgba(10, 37, 64, 0.90)),
                url('logo.png') center center / 380px no-repeat,
                url('https://images.unsplash.com/photo-1560518883-ce09059eeffa?q=80&w=2073&auto=format&fit=crop') center/cover no-repeat;
            color: white;
            padding: 65px 0 80px;
            text-align: center;
            border-bottom: 4px solid var(--gold);
        }

        .hero-logo-big {
            width: 170px;
            height: 170px;
            border-radius: 22px;
            margin: 0 auto 18px;
            border: 4px solid var(--bright-gold);
            box-shadow: 0 0 35px rgba(255, 215, 0, 0.6);
            overflow: hidden;
            background: var(--deep-blue);
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 4px;
        }

        .hero-logo-big img {
            width: 100%;
            height: 100%;
            object-fit: contain;
        }

        .hero h2 {
            font-size: 2.6rem;
            font-weight: 800;
            margin-bottom: 10px;
            text-shadow: 0 4px 12px rgba(0,0,0,0.5);
        }

        .hero h2 span {
            color: var(--bright-gold);
        }

        .hero-tagline {
            display: inline-block;
            background: rgba(212, 175, 55, 0.2);
            border: 1px solid var(--gold);
            color: var(--bright-gold);
            padding: 5px 20px;
            border-radius: 30px;
            font-weight: 700;
            letter-spacing: 2px;
            margin-bottom: 16px;
            text-transform: uppercase;
            font-size: 0.88rem;
        }

        .hero p {
            font-size: 1.15rem;
            max-width: 780px;
            margin: 0 auto 28px;
            color: #e2e8f0;
        }

        .btn-group {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 14px;
        }

        .btn {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            padding: 12px 25px;
            border-radius: 50px;
            font-weight: 700;
            text-decoration: none;
            font-size: 0.98rem;
            cursor: pointer;
            transition: 0.25s;
            border: 2px solid transparent;
        }

        .btn-gold {
            background: linear-gradient(135deg, #ffd700, #d4af37);
            color: var(--deep-blue);
            box-shadow: 0 8px 20px rgba(212, 175, 55, 0.4);
        }

        .btn-gold:hover { transform: translateY(-3px); }

        .btn-outline {
            background: rgba(6, 21, 38, 0.55);
            color: white;
            border-color: white;
        }

        .btn-outline:hover { background: white; color: var(--deep-blue); }

        .btn-wa {
            background: #25D366;
            color: white;
            border-color: #25D366;
        }

        .btn-wa:hover { background: #1ebe5a; transform: translateY(-3px); }

        /* Stats Counter */
        .stats-bar {
            background: var(--card-bg);
            border-radius: 20px;
            padding: 28px 20px;
            margin-top: -35px;
            position: relative;
            z-index: 10;
            box-shadow: var(--shadow);
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 20px;
            text-align: center;
            border: 2px solid var(--gold);
        }

        .stat-box i { font-size: 2rem; color: var(--gold); margin-bottom: 6px; }
        .stat-box h3 { font-size: 1.8rem; font-weight: 800; color: var(--royal-blue); }
        .stat-box p { color: var(--text-muted); font-size: 0.9rem; font-weight: 600; }

        /* Section Headings */
        .section-heading { text-align: center; margin: 55px 0 25px; }

        .section-heading h2 {
            font-size: 2.1rem;
            font-weight: 800;
            color: var(--royal-blue);
            display: inline-block;
            padding-bottom: 8px;
            border-bottom: 4px solid var(--gold);
        }

        .section-heading p {
            color: var(--text-muted);
            max-width: 720px;
            margin: 12px auto 0;
        }

        /* Filter Bar */
        .filter-bar {
            background: var(--card-bg);
            padding: 20px;
            border-radius: 18px;
            box-shadow: var(--shadow);
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 12px;
            margin: 20px 0 30px;
            border: 1px solid var(--border-color);
        }

        .filter-bar input, .filter-bar select {
            padding: 11px 14px;
            border: 1px solid var(--border-color);
            border-radius: 10px;
            font-size: 0.95rem;
            outline: none;
            background: var(--light-bg);
            color: var(--text-dark);
        }

        .filter-bar input:focus, .filter-bar select:focus { border-color: var(--gold); }

        /* Upload Section */
        .upload-section {
            background: var(--card-bg);
            border-radius: 24px;
            padding: 32px;
            box-shadow: var(--shadow);
            border: 2px solid rgba(212, 175, 55, 0.35);
        }

        .upload-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 22px;
        }

        .upload-card {
            background: var(--light-bg);
            border: 2px dashed var(--border-color);
            border-radius: 16px;
            padding: 20px;
            text-align: center;
            transition: 0.25s;
        }

        .upload-card:hover { border-color: var(--gold); }

        .upload-card i.upload-icon {
            font-size: 2.4rem;
            color: var(--royal-blue);
            margin-bottom: 10px;
        }

        .file-input-label {
            display: inline-block;
            background: var(--royal-blue);
            color: var(--bright-gold);
            padding: 9px 16px;
            border-radius: 10px;
            font-weight: 600;
            cursor: pointer;
            font-size: 0.9rem;
            border: 1px solid var(--gold);
        }

        .upload-card input[type="file"] { display: none; }

        .location-form {
            margin-top: 25px;
            background: linear-gradient(135deg, var(--light-bg), var(--card-bg));
            padding: 22px;
            border-radius: 16px;
            border-left: 6px solid var(--gold);
        }

        .form-row {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 12px;
            margin-bottom: 12px;
        }

        .form-control {
            width: 100%;
            padding: 11px 14px;
            border: 1px solid var(--border-color);
            border-radius: 10px;
            font-size: 0.95rem;
            background: var(--card-bg);
            color: var(--text-dark);
        }

        textarea.form-control { min-height: 80px; }

        .submit-property-btn {
            background: linear-gradient(135deg, var(--royal-blue), var(--vibrant-blue));
            color: var(--bright-gold);
            border: 2px solid var(--gold);
            padding: 11px 25px;
            border-radius: 12px;
            font-weight: 700;
            cursor: pointer;
        }

        /* Gallery Cards */
        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
            gap: 24px;
        }

        .property-card {
            background: var(--card-bg);
            border-radius: 18px;
            overflow: hidden;
            box-shadow: var(--shadow);
            border: 1px solid var(--border-color);
            display: flex;
            flex-direction: column;
            position: relative;
            transition: 0.3s;
        }

        .property-card:hover {
            transform: translateY(-6px);
            border-color: var(--gold);
        }

        .media-box {
            position: relative;
            height: 200px;
            background: #0a2540;
            overflow: hidden;
            cursor: pointer;
        }

        .media-box img, .media-box video {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .badge-type {
            position: absolute;
            top: 10px;
            left: 10px;
            background: var(--bright-gold);
            color: var(--deep-blue);
            padding: 3px 10px;
            border-radius: 20px;
            font-size: 0.72rem;
            font-weight: 800;
            text-transform: uppercase;
        }

        .fav-btn {
            position: absolute;
            top: 10px;
            right: 10px;
            background: rgba(255,255,255,0.9);
            color: #e11d48;
            border: none;
            width: 34px;
            height: 34px;
            border-radius: 50%;
            cursor: pointer;
            font-size: 1rem;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 4px 10px rgba(0,0,0,0.2);
        }

        .fav-btn.active { background: #e11d48; color: white; }

        .property-info {
            padding: 16px;
            flex: 1;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .property-info h3 {
            color: var(--royal-blue);
            font-size: 1.18rem;
            margin-bottom: 5px;
        }

        .location-tag {
            color: #b45309;
            font-weight: 600;
            font-size: 0.88rem;
            margin-bottom: 8px;
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .property-desc {
            color: var(--text-muted);
            font-size: 0.92rem;
            margin-bottom: 12px;
        }

        .property-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-top: 1px solid var(--border-color);
            padding-top: 10px;
            gap: 8px;
        }

        .price-tag {
            font-weight: 800;
            color: var(--royal-blue);
            font-size: 1rem;
        }

        .whatsapp-btn {
            background: #25D366;
            color: #fff !important;
            padding: 7px 13px;
            border-radius: 8px;
            text-decoration: none;
            font-weight: 800;
            font-size: 0.82rem;
            display: inline-flex;
            align-items: center;
            gap: 6px;
            border: 1px solid #128C7E;
            transition: 0.2s;
            cursor: pointer;
        }

        .whatsapp-btn:hover {
            background: #128C7E;
            transform: scale(1.04);
            box-shadow: 0 4px 10px rgba(37, 211, 102, 0.45);
        }

        /* Services & Detail */
        .services-grid, .detail-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
            gap: 22px;
        }

        .service-card, .detail-item {
            background: var(--card-bg);
            border-radius: 16px;
            padding: 24px 18px;
            text-align: center;
            box-shadow: var(--shadow);
            border-bottom: 4px solid var(--gold);
        }

        .service-card i, .detail-item i {
            font-size: 2.2rem;
            color: var(--royal-blue);
            margin-bottom: 12px;
        }

        /* Tools Grid */
        .tools-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 25px;
            margin: 30px 0;
        }

        .tool-card {
            background: var(--card-bg);
            border-radius: 20px;
            padding: 25px;
            box-shadow: var(--shadow);
            border-top: 4px solid var(--gold);
        }

        .tool-card h3 {
            color: var(--royal-blue);
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .emi-result {
            background: var(--royal-blue);
            color: var(--bright-gold);
            padding: 15px;
            border-radius: 12px;
            text-align: center;
            margin-top: 15px;
            font-size: 1.3rem;
            font-weight: 800;
        }

        .reviews-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 20px;
        }

        .review-card {
            background: var(--card-bg);
            padding: 22px;
            border-radius: 16px;
            box-shadow: var(--shadow);
            border-left: 4px solid var(--gold);
        }

        .stars { color: #f59e0b; margin-bottom: 8px; }

        .faq-item {
            background: var(--card-bg);
            border-radius: 12px;
            margin-bottom: 12px;
            border: 1px solid var(--border-color);
            overflow: hidden;
        }

        .faq-question {
            width: 100%;
            text-align: left;
            padding: 16px 20px;
            background: none;
            border: none;
            font-weight: 700;
            color: var(--royal-blue);
            cursor: pointer;
            display: flex;
            justify-content: space-between;
            font-size: 1rem;
        }

        .faq-answer { padding: 0 20px 16px; color: var(--text-muted); display: none; }
        .faq-item.open .faq-answer { display: block; }

        /* Contact */
        .contact-section {
            background:
                linear-gradient(135deg, rgba(6, 21, 38, 0.95), rgba(10, 37, 64, 0.95)),
                url('logo.png') right 25px center / 170px no-repeat;
            color: white;
            border-radius: 26px;
            padding: 40px 30px;
            margin: 50px 0 30px;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
            border: 2px solid var(--gold);
        }

        .contact-info h3 { font-size: 1.8rem; color: var(--bright-gold); margin-bottom: 15px; }
        .contact-info p { margin-bottom: 12px; display: flex; align-items: center; gap: 12px; }
        .contact-info i { color: var(--bright-gold); width: 22px; }
        .contact-info a { color: white; text-decoration: none; }

        .social-links { display: flex; gap: 12px; margin-top: 18px; flex-wrap: wrap; }

        .social-links a {
            width: 42px;
            height: 42px;
            border-radius: 50%;
            background: rgba(255,255,255,0.12);
            color: var(--bright-gold);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.2rem;
            text-decoration: none;
        }

        .social-links a:hover { background: var(--bright-gold); color: var(--deep-blue); }

        /* Floating Buttons */
        .floating-group {
            position: fixed;
            bottom: 20px;
            right: 20px;
            display: flex;
            flex-direction: column;
            gap: 12px;
            z-index: 2000;
        }

        .float-btn {
            width: 58px;
            height: 58px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.6rem;
            cursor: pointer;
            box-shadow: 0 8px 20px rgba(0,0,0,0.35);
            border: 2px solid var(--royal-blue);
            transition: 0.25s;
            text-decoration: none;
        }

        .float-btn:hover { transform: scale(1.08); }
        .chat-btn { background: linear-gradient(135deg, #ffd700, #d4af37); color: var(--deep-blue); }
        .wa-float { background: #25D366; color: white; }

        /* Chat Box */
        .chat-box {
            position: fixed;
            bottom: 95px;
            right: 20px;
            width: 340px;
            max-width: calc(100vw - 30px);
            height: 460px;
            background: var(--card-bg);
            border-radius: 20px;
            box-shadow: 0 20px 50px rgba(0,0,0,0.35);
            display: none;
            flex-direction: column;
            overflow: hidden;
            z-index: 2000;
            border: 2px solid var(--gold);
        }

        .chat-box.active { display: flex; }

        .chat-header {
            background: linear-gradient(135deg, var(--deep-blue), var(--royal-blue));
            color: white;
            padding: 14px 16px;
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .chat-messages {
            flex: 1;
            padding: 14px;
            overflow-y: auto;
            background: var(--light-bg);
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .msg {
            max-width: 82%;
            padding: 9px 12px;
            border-radius: 12px;
            font-size: 0.9rem;
        }

        .msg.bot { background: var(--card-bg); color: var(--text-dark); align-self: flex-start; }
        .msg.user { background: var(--royal-blue); color: white; align-self: flex-end; }

        .chat-input-area {
            display: flex;
            padding: 10px;
            gap: 8px;
            background: var(--card-bg);
        }

        .chat-input-area input {
            flex: 1;
            padding: 9px 12px;
            border: 1px solid var(--border-color);
            border-radius: 20px;
            background: var(--light-bg);
            color: var(--text-dark);
        }

        .chat-input-area button {
            background: var(--royal-blue);
            color: var(--bright-gold);
            border: none;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            cursor: pointer;
        }

        /* Lightbox */
        .lightbox {
            position: fixed;
            inset: 0;
            background: rgba(0,0,0,0.9);
            display: none;
            align-items: center;
            justify-content: center;
            z-index: 3000;
            padding: 20px;
        }

        .lightbox.active { display: flex; }

        .lightbox img {
            max-width: 95%;
            max-height: 90vh;
            border-radius: 12px;
            border: 3px solid var(--bright-gold);
        }

        .lightbox-close {
            position: absolute;
            top: 20px;
            right: 30px;
            color: white;
            font-size: 2rem;
            cursor: pointer;
        }

        .footer-bottom {
            text-align: center;
            padding: 20px 0;
            color: var(--text-muted);
            font-size: 0.9rem;
        }

        /* Firebase Loading Badge */
        .fb-status {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            font-size: 0.78rem;
            padding: 4px 10px;
            border-radius: 20px;
            background: rgba(37, 211, 102, 0.15);
            color: #16a34a;
            font-weight: 700;
            border: 1px solid rgba(37, 211, 102, 0.4);
        }

        @media (max-width: 768px) {
            .hero h2 { font-size: 1.9rem; }
            .nav-links { gap: 10px; }
            body::before { background-size: 330px auto; }
        }
    </style>
</head>
<body>

    <!-- Top Bar WITH Direct WhatsApp Button -->
    <div class="top-bar">
        <div class="container">
            <div><i class="fas fa-map-marker-alt" style="color:#ffd700;"></i> <strong>URBAN ESTATE BATALA</strong></div>
            <div style="display:flex; align-items:center; flex-wrap:wrap; gap:10px;">
                <span>
                    <i class="fas fa-phone-alt" style="color:#ffd700;"></i>
                    <a href="tel:+918837826190">+91 88378 26190</a> |
                    <i class="fas fa-envelope" style="color:#ffd700;"></i>
                    <a href="mailto:SBpropertydealer@gmail.com">SBpropertydealer@gmail.com</a>
                </span>
                <a href="https://wa.me/918837826190?text=Namaste%20SB%20Shri%20Bala%20Ji%20Property%20Dealer%2C%20mujhe%20property%20ki%20jankari%20chahiye"
                   target="_blank" rel="noopener" class="top-wa-btn">
                    <i class="fab fa-whatsapp"></i> WhatsApp 8837826190
                </a>
            </div>
        </div>
    </div>

    <!-- Navbar -->
    <nav class="navbar">
        <div class="container">
            <div class="brand" onclick="document.getElementById('logoInput').click()" title="Click to change Logo">
                <div class="logo-box">
                    <img src="logo.png" alt="SB Shri Bala Ji Logo" id="headerLogoImg"
                         onerror="this.style.display='none'; document.getElementById('logoFallback').style.display='block';">
                    <span id="logoFallback" class="logo-fallback" style="display:none;">SB</span>
                </div>
                <div class="brand-text">
                    <h1>SHRI BALA JI</h1>
                    <p>Property Dealer • Batala</p>
                </div>
                <input type="file" accept="image/*" id="logoInput" style="display:none;">
            </div>

            <div class="nav-links">
                <a href="#home">Home</a>
                <a href="#upload-hub">Post Property</a>
                <a href="#gallery">Listings</a>
                <a href="#tools">EMI & Visit</a>
                <a href="#services">Services</a>
                <a href="#contact">Contact</a>
            </div>

            <div class="nav-actions">
                <span class="fb-status" id="fbStatus"><i class="fas fa-cloud"></i> Firebase Live</span>
                <a href="https://wa.me/918837826190?text=Namaste%2C%20mujhe%20property%20ki%20jankari%20chahiye"
                   target="_blank" rel="noopener" class="icon-btn" style="background:#25D366; color:#fff; border-color:#ffd700;">
                    <i class="fab fa-whatsapp"></i> Enquire
                </a>
                <button class="icon-btn" id="themeToggle" title="Dark/Light Mode">
                    <i class="fas fa-moon"></i>
                </button>
                <button class="icon-btn" id="shareBtn" title="Share Website">
                    <i class="fas fa-share-alt"></i>
                </button>
                <label class="icon-btn" title="Change Logo">
                    <i class="fas fa-upload"></i>
                    <input type="file" accept="image/*" id="logoInput2" style="display:none;">
                </label>
            </div>
        </div>
    </nav>

    <!-- Hero with Attached Logo -->
    <section id="home" class="hero">
        <div class="container">
            <div class="hero-logo-big">
                <img src="logo.png" alt="SB Shri Bala Ji Logo" id="heroLogoImg"
                     onerror="this.style.display='none'; this.parentElement.innerHTML='<span style=\'font-size:3rem;font-weight:900;color:#ffd700;\'>SB</span>';">
            </div>
            <div class="hero-tagline">Buy • Sell • Invest • Grow</div>
            <h2>SB <span>Shri Bala Ji</span> Property Dealer</h2>
            <p>Urban Estate Batala में आपका भरोसेमंद रियल एस्टेट पार्टनर। Plots, Flats, Kothi, Commercial Shops और Agricultural Land की पूरी जानकारी एक ही जगह।</p>
            <div class="btn-group">
                <a href="#upload-hub" class="btn btn-gold"><i class="fas fa-cloud-upload-alt"></i> Post Property</a>
                <a href="#gallery" class="btn btn-outline"><i class="fas fa-search"></i> Search Properties</a>
                <a href="https://wa.me/918837826190?text=Namaste%20SB%20Shri%20Bala%20Ji%20Property%20Dealer%2C%20mujhe%20property%20ki%20jankari%20chahiye"
                   target="_blank" rel="noopener" class="btn btn-wa">
                    <i class="fab fa-whatsapp"></i> Direct WhatsApp 8837826190
                </a>
            </div>
        </div>
    </section>

    <!-- Stats Counter -->
    <div class="container">
        <div class="stats-bar">
            <div class="stat-box"><i class="fas fa-building"></i><h3 class="counter" data-target="250">0</h3><p>Properties Listed</p></div>
            <div class="stat-box"><i class="fas fa-smile"></i><h3 class="counter" data-target="850">0</h3><p>Happy Clients</p></div>
            <div class="stat-box"><i class="fas fa-award"></i><h3 class="counter" data-target="12">0</h3><p>Years Experience</p></div>
            <div class="stat-box"><i class="fas fa-handshake"></i><h3 class="counter" data-target="420">0</h3><p>Deals Closed</p></div>
        </div>
    </div>

    <!-- Upload / Add Property -->
    <div class="container" id="upload-hub">
        <div class="section-heading">
            <h2>Upload Image, Video, Location & Description</h2>
            <p>अपनी प्रॉपर्टी की फोटो, वीडियो, लोकेशन और डिस्क्रिप्शन अपलोड करें—Firebase Cloud में सेव होगी और तुरंत लाइव गैलरी में दिखेगी!</p>
        </div>

        <div class="upload-section">
            <div class="upload-grid">
                <div class="upload-card">
                    <i class="fas fa-image upload-icon"></i>
                    <h3>Upload Property Image</h3>
                    <p>JPG/PNG फोटो अपलोड करें (Firebase Storage में सेव)</p>
                    <label class="file-input-label">
                        <i class="fas fa-camera"></i> Select Image(s)
                        <input type="file" id="imageUploadInput" accept="image/*" multiple>
                    </label>
                </div>

                <div class="upload-card">
                    <i class="fas fa-video upload-icon"></i>
                    <h3>Upload Property Video</h3>
                    <p>MP4/WebM वीडियो अपलोड करें</p>
                    <label class="file-input-label">
                        <i class="fas fa-film"></i> Select Video
                        <input type="file" id="videoUploadInput" accept="video/*">
                    </label>
                </div>

                <div class="upload-card">
                    <i class="fas fa-map-marked-alt upload-icon"></i>
                    <h3>Location & Description</h3>
                    <p>नीचे फॉर्म में प्रॉपर्टी डिटेल्स भरें (Firestore में सेव)</p>
                    <a href="#propertyForm" class="file-input-label" style="text-decoration:none;">
                        <i class="fas fa-edit"></i> Fill Details
                    </a>
                </div>
            </div>

            <form class="location-form" id="propertyForm">
                <h4 style="color:var(--royal-blue); margin-bottom:12px;"><i class="fas fa-map-pin"></i> Add Property Location & Description (Firebase Cloud)</h4>
                <div class="form-row">
                    <input type="text" id="propTitle" class="form-control" placeholder="Property Title (e.g. 200 Sq.Yd Corner Plot)" required>
                    <input type="text" id="propLocation" class="form-control" placeholder="Location" value="Urban Estate Batala" required>
                    <input type="text" id="propPrice" class="form-control" placeholder="Price (e.g. ₹ 18,50,000)">
                </div>
                <div class="form-row">
                    <select id="propType" class="form-control">
                        <option value="Residential Plot">Residential Plot</option>
                        <option value="Flat / Apartment">Flat / Apartment</option>
                        <option value="Commercial Shop">Commercial Shop</option>
                        <option value="Independent House / Kothi">Independent House / Kothi</option>
                        <option value="Agricultural Land">Agricultural Land</option>
                    </select>
                    <select id="propBadge" class="form-control">
                        <option value="">Normal Listing</option>
                        <option value="Featured ⭐">Featured ⭐</option>
                        <option value="Urgent Sale 🔥">Urgent Sale 🔥</option>
                    </select>
                    <input type="text" id="propMapLink" class="form-control" placeholder="Google Maps Link (Optional)">
                </div>
                <div style="margin-bottom:12px;">
                    <textarea id="propDesc" class="form-control" placeholder="Full Description: साइज, रोड, फेसिंग, रजिस्ट्री, लोन..." required></textarea>
                </div>
                <button type="submit" class="submit-property-btn"><i class="fas fa-cloud-upload-alt"></i> Publish to Firebase Live Gallery</button>
            </form>
        </div>
    </div>

    <!-- Gallery -->
    <div class="container" id="gallery">
        <div class="section-heading">
            <h2>Live Property Gallery (Firebase Synced)</h2>
            <p>सर्च करें, फ़िल्टर करें और Enquire दबाकर सीधे WhatsApp (8837826190) पर बात करें।</p>
        </div>

        <div class="filter-bar">
            <input type="text" id="searchInput" placeholder="🔍 Search by title, location, description...">
            <select id="filterType">
                <option value="">All Property Types</option>
                <option value="Residential Plot">Residential Plot</option>
                <option value="Flat / Apartment">Flat / Apartment</option>
                <option value="Commercial Shop">Commercial Shop</option>
                <option value="Independent House / Kothi">House / Kothi</option>
                <option value="Agricultural Land">Agricultural Land</option>
                <option value="Uploaded Photo">Uploaded Photo</option>
                <option value="Property Video">Property Video</option>
            </select>
            <select id="filterFav">
                <option value="all">All Properties</option>
                <option value="fav">❤️ Favorites Only</option>
            </select>
        </div>

        <div class="gallery-grid" id="propertyGalleryGrid">
            <!-- Demo 1 -->
            <div class="property-card" data-type="Residential Plot" data-title="150 Sq.Yd Prime Corner Plot" data-location="Urban Estate, Batala" data-desc="Clear title, 30 ft wide road, East facing, Registry & Bank Loan available.">
                <div class="media-box">
                    <span class="badge-type">Featured ⭐</span>
                    <button class="fav-btn" title="Save to Favorites"><i class="fas fa-heart"></i></button>
                    <img src="https://images.unsplash.com/photo-1500382017468-9049fed747ef?q=80&w=1000&auto=format&fit=crop" alt="Plot">
                </div>
                <div class="property-info">
                    <div>
                        <h3>150 Sq.Yd Prime Corner Plot</h3>
                        <div class="location-tag"><i class="fas fa-map-marker-alt"></i> Urban Estate, Batala</div>
                        <p class="property-desc">Clear title, 30 ft wide road, East facing, Registry & Bank Loan available immediately.</p>
                    </div>
                    <div class="property-footer">
                        <span class="price-tag">₹ 22,50,000</span>
                        <a href="https://wa.me/918837826190?text=Namaste%2C%20mujhe%20Urban%20Estate%20Batala%20me%20150%20Sq.Yd%20Plot%20ki%20jankari%20chahiye"
                           target="_blank" rel="noopener" class="whatsapp-btn">
                            <i class="fab fa-whatsapp"></i> Enquire
                        </a>
                    </div>
                </div>
            </div>

            <!-- Demo 2 -->
            <div class="property-card" data-type="Commercial Shop" data-title="Main Road Commercial Showroom" data-location="Near Urban Estate, Batala" data-desc="Ground floor showroom, high footfall location, perfect for showroom/bank/office.">
                <div class="media-box">
                    <span class="badge-type">Commercial Shop</span>
                    <button class="fav-btn" title="Save to Favorites"><i class="fas fa-heart"></i></button>
                    <img src="https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?q=80&w=1000&auto=format&fit=crop" alt="Shop">
                </div>
                <div class="property-info">
                    <div>
                        <h3>Main Road Commercial Showroom</h3>
                        <div class="location-tag"><i class="fas fa-map-marker-alt"></i> Near Urban Estate, Batala</div>
                        <p class="property-desc">Ground floor showroom, high footfall location, perfect for showroom/bank/office.</p>
                    </div>
                    <div class="property-footer">
                        <span class="price-tag">₹ 45,00,000</span>
                        <a href="https://wa.me/918837826190?text=Namaste%2C%20mujhe%20Batala%20Commercial%20Showroom%20ki%20jankari%20chahiye"
                           target="_blank" rel="noopener" class="whatsapp-btn">
                            <i class="fab fa-whatsapp"></i> Enquire
                        </a>
                    </div>
                </div>
            </div>

            <!-- Demo 3 -->
            <div class="property-card" data-type="Independent House / Kothi" data-title="3BHK Modern Kothi / Villa" data-location="Urban Estate Batala" data-desc="Semi-furnished modular kitchen, car parking, 24x7 water & security.">
                <div class="media-box">
                    <span class="badge-type">Urgent Sale 🔥</span>
                    <button class="fav-btn" title="Save to Favorites"><i class="fas fa-heart"></i></button>
                    <img src="https://images.unsplash.com/photo-1600596542815-ffad4c1539a9?q=80&w=1000&auto=format&fit=crop" alt="House">
                </div>
                <div class="property-info">
                    <div>
                        <h3>3BHK Modern Kothi / Villa</h3>
                        <div class="location-tag"><i class="fas fa-map-marker-alt"></i> Urban Estate Batala</div>
                        <p class="property-desc">Semi-furnished modular kitchen, car parking, 24x7 water & security, Vaastu compliant.</p>
                    </div>
                    <div class="property-footer">
                        <span class="price-tag">₹ 68,00,000</span>
                        <a href="https://wa.me/918837826190?text=Namaste%2C%20mujhe%20Urban%20Estate%20Batala%20me%203BHK%20Kothi%20ki%20jankari%20chahiye"
                           target="_blank" rel="noopener" class="whatsapp-btn">
                            <i class="fab fa-whatsapp"></i> Enquire
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- EMI & Site Visit -->
    <div class="container" id="tools">
        <div class="section-heading">
            <h2>EMI Calculator & Site Visit Booking</h2>
            <p>लोन की EMI निकालें और WhatsApp पर सीधे विज़िट बुक करें।</p>
        </div>

        <div class="tools-grid">
            <div class="tool-card">
                <h3><i class="fas fa-calculator"></i> Property Loan EMI Calculator</h3>
                <div class="form-row">
                    <input type="number" id="loanAmount" class="form-control" placeholder="Loan Amount (₹)" value="1500000">
                    <input type="number" id="interestRate" class="form-control" placeholder="Interest Rate (%)" value="8.5" step="0.1">
                    <input type="number" id="loanTenure" class="form-control" placeholder="Tenure (Years)" value="15">
                </div>
                <button class="submit-property-btn" style="width:100%;" onclick="calculateEMI()">
                    <i class="fas fa-chart-line"></i> Calculate EMI
                </button>
                <div class="emi-result" id="emiResult">Monthly EMI: ₹ 0</div>
            </div>

            <div class="tool-card">
                <h3><i class="fas fa-calendar-check"></i> Book a Site Visit</h3>
                <form id="visitForm">
                    <div class="form-row">
                        <input type="text" id="visitName" class="form-control" placeholder="Your Name" required>
                        <input type="tel" id="visitPhone" class="form-control" placeholder="Phone Number" required>
                    </div>
                    <div class="form-row">
                        <input type="date" id="visitDate" class="form-control" required>
                        <input type="time" id="visitTime" class="form-control" required>
                    </div>
                    <input type="text" id="visitProp" class="form-control" placeholder="Property / Location Interested In" style="margin-bottom:12px;">
                    <button type="submit" class="submit-property-btn" style="width:100%;">
                        <i class="fab fa-whatsapp"></i> Book Visit on WhatsApp (8837826190)
                    </button>
                </form>
            </div>
        </div>
    </div>

    <!-- Services -->
    <div class="container" id="services">
        <div class="section-heading">
            <h2>Our Services</h2>
            <p>Urban Estate Batala में हर प्रकार की प्रॉपर्टी सेवाएं।</p>
        </div>
        <div class="services-grid">
            <div class="service-card"><i class="fas fa-hand-holding-usd"></i><h3>Buy Property</h3><p>Plots, flats, kothi, shops at genuine prices.</p></div>
            <div class="service-card"><i class="fas fa-tag"></i><h3>Sell Property</h3><p>Best market value with verified buyers.</p></div>
            <div class="service-card"><i class="fas fa-file-signature"></i><h3>Rent & Lease</h3><p>Reliable tenants or dream home rent.</p></div>
            <div class="service-card"><i class="fas fa-balance-scale"></i><h3>Legal & Registry</h3><p>Sale deed, mutation, registry support.</p></div>
            <div class="service-card"><i class="fas fa-chart-line"></i><h3>Investment Advice</h3><p>High-return land investment planning.</p></div>
            <div class="service-card"><i class="fas fa-camera-retro"></i><h3>Photo & Video Listing</h3><p>Professional property shoots.</p></div>
        </div>
    </div>

    <!-- Full Detail -->
    <div class="container" id="details">
        <div class="section-heading">
            <h2>Full Detail – Property Dealer में क्या-क्या होना चाहिए?</h2>
        </div>
        <div class="detail-grid">
            <div class="detail-item"><i class="fas fa-id-card"></i><h4>1. Clear Title & Documentation</h4><p>Sale deed, mutation, tax receipts की जांच।</p></div>
            <div class="detail-item"><i class="fas fa-map"></i><h4>2. Location & Map Approval</h4><p>Approved layout, रोड चौड़ाई, zoning clearance।</p></div>
            <div class="detail-item"><i class="fas fa-file-contract"></i><h4>3. Agreement & Registration</h4><p>Sale agreement, stamp duty, sub-registrar support।</p></div>
            <div class="detail-item"><i class="fas fa-water"></i><h4>4. Utilities & Amenities</h4><p>पानी, बिजली, सड़क, ड्रेनेज और स्कूल/अस्पताल।</p></div>
            <div class="detail-item"><i class="fas fa-gavel"></i><h4>5. Legal Verification</h4><p>Title search, litigation check, advocate opinion।</p></div>
            <div class="detail-item"><i class="fas fa-university"></i><h4>6. Bank Loan Assistance</h4><p>Home/plot loan, EMI calculation, documentation।</p></div>
            <div class="detail-item"><i class="fas fa-photo-video"></i><h4>7. Image & Video Upload</h4><p>HD photos, video walkthrough, map location।</p></div>
            <div class="detail-item"><i class="fas fa-comments"></i><h4>8. Live Chat & WhatsApp</h4><p>Chat Box और Direct WhatsApp Enquiry (8837826190)।</p></div>
        </div>
    </div>

    <!-- Testimonials -->
    <div class="container" id="reviews">
        <div class="section-heading">
            <h2>Customer Reviews</h2>
            <p>हमारे संतुष्ट ग्राहकों के अनुभव।</p>
        </div>
        <div class="reviews-grid">
            <div class="review-card">
                <div class="stars">★★★★★</div>
                <p>"Urban Estate Batala में प्लॉट खरीदा—पूरी रजिस्ट्री और लोन में SB Shri Bala Ji team ने बहुत मदद की। 100% भरोसेमंद!"</p>
                <strong style="color:var(--royal-blue);">— Rajesh Kumar, Batala</strong>
            </div>
            <div class="review-card">
                <div class="stars">★★★★★</div>
                <p>"अपनी दुकान बेची, बहुत अच्छी कीमत मिली और समय पर डील पूरी हुई। धन्यवाद!"</p>
                <strong style="color:var(--royal-blue);">— Simran Kaur, Urban Estate</strong>
            </div>
            <div class="review-card">
                <div class="stars">★★★★★</div>
                <p>"3BHK कोठी खरीदी, सारे डॉक्यूमेंट्स क्लियर थे। वीडियो और फोटो अपलोड सुविधा से घर बैठे देखा।"</p>
                <strong style="color:var(--royal-blue);">— Harpreet Singh, Batala</strong>
            </div>
        </div>
    </div>

    <!-- FAQ -->
    <div class="container" id="faq">
        <div class="section-heading">
            <h2>Frequently Asked Questions (FAQ)</h2>
        </div>
        <div style="max-width:850px; margin:0 auto;">
            <div class="faq-item">
                <button class="faq-question">क्या सभी प्रॉपर्टी के दस्तावेज़ क्लियर होते हैं? <i class="fas fa-chevron-down"></i></button>
                <div class="faq-answer">जी हाँ, हम हर प्रॉपर्टी की टाइटल सर्च, म्यूटेशन और रजिस्ट्री पूरी तरह वेरिफाई करते हैं।</div>
            </div>
            <div class="faq-item">
                <button class="faq-question">क्या आप होम लोन/प्लॉट लोन में मदद करते हैं? <i class="fas fa-chevron-down"></i></button>
                <div class="faq-answer">हाँ, हम बैंक लोन डॉक्यूमेंटेशन और EMI प्लानिंग में पूरी सहायता करते हैं।</div>
            </div>
            <div class="faq-item">
                <button class="faq-question">मैं अपनी प्रॉपर्टी कैसे अपलोड कर सकता हूँ? <i class="fas fa-chevron-down"></i></button>
                <div class="faq-answer">ऊपर "Post Property" सेक्शन में फोटो, वीडियो और लोकेशन डिटेल्स भरकर सीधे Firebase Live Gallery में पब्लिश करें।</div>
            </div>
            <div class="faq-item">
                <button class="faq-question">आपका ऑफिस Urban Estate Batala में कहाँ है? <i class="fas fa-chevron-down"></i></button>
                <div class="faq-answer">हमारा कार्यालय Urban Estate Batala में स्थित है। कॉल/WhatsApp करें: 8837826190.</div>
            </div>
        </div>
    </div>

    <!-- Contact -->
    <div class="container" id="contact">
        <div class="contact-section">
            <div class="contact-info">
                <h3><i class="fas fa-headset"></i> Contact SB Shri Bala Ji</h3>
                <p><i class="fas fa-phone-alt"></i> <a href="tel:+918837826190"><strong>+91 88378 26190</strong></a></p>
                <p><i class="fas fa-envelope"></i> <a href="mailto:SBpropertydealer@gmail.com">SBpropertydealer@gmail.com</a></p>
                <p><i class="fas fa-map-marker-alt"></i> <strong>URBAN ESTATE BATALA</strong> (Punjab)</p>
                <p>
                    <a href="https://wa.me/918837826190?text=Namaste%2C%20mujhe%20property%20ki%20jankari%20chahiye"
                       target="_blank" rel="noopener" class="whatsapp-btn">
                        <i class="fab fa-whatsapp"></i> Open Direct WhatsApp 8837826190
                    </a>
                </p>
                <div class="social-links">
                    <a href="https://www.facebook.com/SBpropertydealer" target="_blank"><i class="fab fa-facebook-f"></i></a>
                    <a href="https://wa.me/918837826190" target="_blank"><i class="fab fa-whatsapp"></i></a>
                    <a href="https://www.instagram.com/SBpropertydealer" target="_blank"><i class="fab fa-instagram"></i></a>
                    <a href="https://www.youtube.com/@SBpropertydealer" target="_blank"><i class="fab fa-youtube"></i></a>
                </div>
            </div>
            <div>
                <h3 style="color:var(--bright-gold); margin-bottom:12px;"><i class="fas fa-clock"></i> Office Timing</h3>
                <p style="margin-bottom:8px;"><i class="fas fa-calendar-day" style="color:#ffd700;"></i> Mon – Sat: 10:00 AM – 7:00 PM</p>
                <p style="margin-bottom:8px;"><i class="fas fa-calendar-times" style="color:#ffd700;"></i> Sunday: By Appointment</p>
                <p><i class="fas fa-bolt" style="color:#ffd700;"></i> 24/7 WhatsApp Support</p>
                <div style="margin-top:18px;">
                    <a href="https://www.google.com/maps/search/?api=1&query=Urban+Estate+Batala" target="_blank" class="btn btn-gold" style="padding:9px 18px; font-size:0.9rem;">
                        <i class="fas fa-map-marked-alt"></i> Open Map
                    </a>
                </div>
            </div>
        </div>
    </div>

    <div class="container">
        <div class="footer-bottom">
            <p>© 2025 <strong>SB Shri Bala Ji Property Dealer</strong> | Urban Estate Batala | 8837826190 | SBpropertydealer@gmail.com | Powered by Firebase</p>
        </div>
    </div>

    <!-- Floating Buttons -->
    <div class="floating-group">
        <a href="https://wa.me/918837826190?text=Namaste%2C%20mujhe%20property%20ki%20jankari%20chahiye"
           target="_blank" rel="noopener" class="float-btn wa-float" title="WhatsApp 8837826190">
            <i class="fab fa-whatsapp"></i>
        </a>
        <div class="float-btn chat-btn" id="chatToggleBtn" title="Live Chat">
            <i class="fas fa-comments"></i>
        </div>
    </div>

    <!-- Chat Box -->
    <div class="chat-box" id="chatBox">
        <div class="chat-header">
            <h4 style="color:#ffd700;"><i class="fas fa-headset"></i> SB Shri Bala Ji Support</h4>
            <button id="chatCloseBtn" style="background:none;border:none;color:white;font-size:1.2rem;cursor:pointer;"><i class="fas fa-times"></i></button>
        </div>
        <div class="chat-messages" id="chatMessages">
            <div class="msg bot">🙏 नमस्ते! <strong>SB Shri Bala Ji Property Dealer (Urban Estate Batala)</strong> में स्वागत है। बताइए आपको क्या चाहिए?</div>
        </div>
        <div style="padding:8px; display:flex; gap:6px; flex-wrap:wrap; border-top:1px solid var(--border-color);">
            <button class="icon-btn" style="font-size:0.72rem; padding:4px 8px;" onclick="sendQuickReply('Plot in Urban Estate Batala')">प्लॉट</button>
            <button class="icon-btn" style="font-size:0.72rem; padding:4px 8px;" onclick="sendQuickReply('Kothi / Flat in Batala')">कोठी/फ्लैट</button>
            <button class="icon-btn" style="font-size:0.72rem; padding:4px 8px;" onclick="sendQuickReply('Commercial Shop')">दुकान</button>
        </div>
        <div class="chat-input-area">
            <input type="text" id="chatInput" placeholder="मैसेज लिखें...">
            <button id="chatSendBtn"><i class="fas fa-paper-plane"></i></button>
        </div>
    </div>

    <!-- Lightbox -->
    <div class="lightbox" id="lightbox">
        <span class="lightbox-close" id="lightboxClose">&times;</span>
        <img src="" id="lightboxImg" alt="Preview">
    </div>

    <!-- ===================== FIREBASE MODULAR SDK ===================== -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
        import { getAnalytics, logEvent } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-analytics.js";
        import { getFirestore, collection, addDoc, getDocs, serverTimestamp, query, orderBy } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";
        import { getStorage, ref, uploadBytes, getDownloadURL } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-storage.js";

        // Your web app's Firebase configuration
        const firebaseConfig = {
            apiKey: "AIzaSyDok5Un3lrjcbVZlAnrN7e1xq8_YremYvo",
            authDomain: "sbpropertydealer.firebaseapp.com",
            projectId: "sbpropertydealer",
            storageBucket: "sbpropertydealer.firebasestorage.app",
            messagingSenderId: "849088716507",
            appId: "1:849088716507:web:d0f22ca67447a30583f6fe",
            measurementId: "G-TQMCB71EHW"
        };

        // Initialize Firebase
        const app = initializeApp(firebaseConfig);
        const analytics = getAnalytics(app);
        const db = getFirestore(app);
        const storage = getStorage(app);

        // Expose to window for classic script usage
        window.FB = { app, analytics, db, storage, collection, addDoc, getDocs, serverTimestamp, query, orderBy, ref, uploadBytes, getDownloadURL, logEvent };

        // Dispatch ready event
        window.dispatchEvent(new Event('firebase-ready'));
    </script>

    <!-- ===================== MAIN WEBSITE SCRIPT ===================== -->
    <script>
        const PHONE = "918837826190";
        const WA_LINK = `https://wa.me/${PHONE}?text=${encodeURIComponent('Namaste SB Shri Bala Ji Property Dealer, mujhe property ki jankari chahiye')}`;

        // 1. LOGO CHANGE (both inputs) + Background Apply
        function handleLogoChange(e) {
            const file = e.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(ev) {
                const dataUrl = ev.target.result;
                const headerImg = document.getElementById('headerLogoImg');
                headerImg.src = dataUrl;
                headerImg.style.display = 'block';
                document.getElementById('logoFallback').style.display = 'none';

                const heroLogo = document.getElementById('heroLogoImg');
                if (heroLogo) heroLogo.src = dataUrl;

                // Apply to full website background dynamically
                let styleTag = document.getElementById('dynamicLogoBg');
                if (!styleTag) {
                    styleTag = document.createElement('style');
                    styleTag.id = 'dynamicLogoBg';
                    document.head.appendChild(styleTag);
                }
                styleTag.innerHTML = `
                    body::before { background-image: url('${dataUrl}') !important; }
                    .hero { background-image: linear-gradient(rgba(6,21,38,0.82), rgba(10,37,64,0.90)), url('${dataUrl}'), url('https://images.unsplash.com/photo-1560518883-ce09059eeffa?q=80&w=2073&auto=format&fit=crop') !important; background-size: auto, 380px, cover !important; background-position: center, center, center !important; background-repeat: no-repeat !important; }
                    .contact-section { background-image: linear-gradient(135deg, rgba(6,21,38,0.95), rgba(10,37,64,0.95)), url('${dataUrl}') !important; background-repeat: no-repeat !important; background-position: right 25px center !important; background-size: auto, 170px !important; }
                `;
            };
            reader.readAsDataURL(file);
        }
        document.getElementById('logoInput').addEventListener('change', handleLogoChange);
        document.getElementById('logoInput2').addEventListener('change', handleLogoChange);

        // 2. THEME TOGGLE
        const themeToggle = document.getElementById('themeToggle');
        themeToggle.addEventListener('click', () => {
            const html = document.documentElement;
            const current = html.getAttribute('data-theme');
            const next = current === 'dark' ? 'light' : 'dark';
            html.setAttribute('data-theme', next);
            themeToggle.innerHTML = next === 'dark' ? '<i class="fas fa-sun"></i>' : '<i class="fas fa-moon"></i>';
        });

        // 3. SHARE BUTTON
        document.getElementById('shareBtn').addEventListener('click', async () => {
            if (navigator.share) {
                try {
                    await navigator.share({
                        title: 'SB Shri Bala Ji Property Dealer',
                        text: 'Urban Estate Batala में भरोसेमंद प्रॉपर्टी डीलर',
                        url: window.location.href
                    });
                } catch (err) {}
            } else {
                navigator.clipboard.writeText(window.location.href);
                alert('Website link copied!');
            }
        });

        // 4. STATS COUNTER
        document.querySelectorAll('.counter').forEach(counter => {
            const target = +counter.getAttribute('data-target');
            let count = 0;
            const update = () => {
                count += Math.ceil(target / 60);
                if (count > target) count = target;
                counter.textContent = count + '+';
                if (count < target) setTimeout(update, 30);
            };
            update();
        });

        // 5. GALLERY & FAVORITES
        const galleryGrid = document.getElementById('propertyGalleryGrid');
        let favorites = JSON.parse(localStorage.getItem('sb_favs') || '[]');

        function attachCardEvents(card) {
            const favBtn = card.querySelector('.fav-btn');
            if (favBtn) {
                favBtn.addEventListener('click', (e) => {
                    e.stopPropagation();
                    favBtn.classList.toggle('active');
                    const title = card.querySelector('h3')?.textContent || 'Property';
                    if (favBtn.classList.contains('active')) {
                        favorites.push(title);
                    } else {
                        favorites = favorites.filter(t => t !== title);
                    }
                    localStorage.setItem('sb_favs', JSON.stringify(favorites));
                });
            }
            const img = card.querySelector('.media-box img');
            if (img) {
                img.addEventListener('click', () => {
                    document.getElementById('lightboxImg').src = img.src;
                    document.getElementById('lightbox').classList.add('active');
                });
            }
        }

        document.querySelectorAll('.property-card').forEach(attachCardEvents);

        document.getElementById('lightboxClose').addEventListener('click', () => {
            document.getElementById('lightbox').classList.remove('active');
        });
        document.getElementById('lightbox').addEventListener('click', (e) => {
            if (e.target.id === 'lightbox') document.getElementById('lightbox').classList.remove('active');
        });

        // 6. FIREBASE UPLOAD HELPER
        async function uploadFileToFirebase(file) {
            if (!window.FB) throw new Error('Firebase not initialized yet');
            const { storage, ref, uploadBytes, getDownloadURL } = window.FB;
            const storageRef = ref(storage, 'properties/' + Date.now() + '_' + file.name);
            await uploadBytes(storageRef, file);
            return await getDownloadURL(storageRef);
        }

        async function savePropertyToFirestore(data) {
            if (!window.FB) return;
            try {
                const { db, collection, addDoc, serverTimestamp } = window.FB;
                await addDoc(collection(db, 'properties'), {
                    ...data,
                    createdAt: serverTimestamp()
                });
                if (window.FB.analytics) {
                    window.FB.logEvent(window.FB.analytics, 'property_published', { type: data.type });
                }
            } catch (err) {
                console.warn('Firestore save error (check rules):', err);
            }
        }

        // 7. IMAGE UPLOAD -> FIREBASE STORAGE + FIRESTORE + GALLERY
        document.getElementById('imageUploadInput').addEventListener('change', async function(e) {
            const files = e.target.files;
            if (!files.length) return;
            Array.from(files).forEach(async (file, idx) => {
                let downloadURL = '';
                try {
                    downloadURL = await uploadFileToFirebase(file);
                } catch (err) {
                    downloadURL = await new Promise(res => {
                        const r = new FileReader();
                        r.onload = ev => res(ev.target.result);
                        r.readAsDataURL(file);
                    });
                }

                const card = document.createElement('div');
                card.className = 'property-card';
                card.setAttribute('data-type', 'Uploaded Photo');
                card.setAttribute('data-title', 'Uploaded Property Photo #' + (idx + 1));
                card.setAttribute('data-location', 'Urban Estate Batala');
                card.setAttribute('data-desc', 'User uploaded photo');
                card.innerHTML = `
                    <div class="media-box">
                        <span class="badge-type">Uploaded Photo</span>
                        <button class="fav-btn"><i class="fas fa-heart"></i></button>
                        <img src="${downloadURL}" alt="Uploaded">
                    </div>
                    <div class="property-info">
                        <div>
                            <h3>Uploaded Property Photo #${idx + 1}</h3>
                            <div class="location-tag"><i class="fas fa-map-marker-alt"></i> Urban Estate Batala</div>
                            <p class="property-desc">Firebase Cloud पर अपलोड फोटो (${file.name})।</p>
                        </div>
                        <div class="property-footer">
                            <span class="price-tag">Call for Price</span>
                            <a href="https://wa.me/${PHONE}?text=${encodeURIComponent('Namaste, mujhe uploaded property photo ki jankari chahiye')}"
                               target="_blank" rel="noopener" class="whatsapp-btn">
                                <i class="fab fa-whatsapp"></i> Enquire
                            </a>
                        </div>
                    </div>
                `;
                attachCardEvents(card);
                galleryGrid.prepend(card);

                savePropertyToFirestore({
                    title: 'Uploaded Property Photo #' + (idx + 1),
                    location: 'Urban Estate Batala',
                    price: 'Call for Price',
                    type: 'Uploaded Photo',
                    badge: 'Uploaded Photo',
                    desc: 'Firebase Cloud uploaded photo',
                    mediaUrl: downloadURL,
                    isVideo: false
                });
            });
            document.getElementById('gallery').scrollIntoView({ behavior: 'smooth' });
        });

        // 8. VIDEO UPLOAD -> FIREBASE STORAGE + FIRESTORE
        document.getElementById('videoUploadInput').addEventListener('change', async function(e) {
            const file = e.target.files[0];
            if (!file) return;
            let videoURL = URL.createObjectURL(file);
            try {
                videoURL = await uploadFileToFirebase(file);
            } catch (err) {}

            const card = document.createElement('div');
            card.className = 'property-card';
            card.setAttribute('data-type', 'Property Video');
            card.setAttribute('data-title', 'Uploaded Property Video');
            card.setAttribute('data-location', 'Urban Estate Batala');
            card.setAttribute('data-desc', 'User uploaded video');
            card.innerHTML = `
                <div class="media-box">
                    <span class="badge-type">Property Video</span>
                    <video src="${videoURL}" controls autoplay muted loop></video>
                </div>
                <div class="property-info">
                    <div>
                        <h3>Uploaded Property Video</h3>
                        <div class="location-tag"><i class="fas fa-map-marker-alt"></i> Urban Estate Batala</div>
                        <p class="property-desc">यूजर द्वारा अपलोड किया गया वीडियो (${file.name})।</p>
                    </div>
                    <div class="property-footer">
                        <span class="price-tag">Video Tour</span>
                        <a href="https://wa.me/${PHONE}?text=${encodeURIComponent('Namaste, mujhe property video ki jankari chahiye')}"
                           target="_blank" rel="noopener" class="whatsapp-btn">
                            <i class="fab fa-whatsapp"></i> Enquire
                        </a>
                    </div>
                </div>
            `;
            attachCardEvents(card);
            galleryGrid.prepend(card);

            savePropertyToFirestore({
                title: 'Uploaded Property Video',
                location: 'Urban Estate Batala',
                price: 'Video Tour',
                type: 'Property Video',
                badge: 'Property Video',
                desc: 'Firebase Cloud uploaded video',
                mediaUrl: videoURL,
                isVideo: true
            });

            document.getElementById('gallery').scrollIntoView({ behavior: 'smooth' });
        });

        // 9. FORM SUBMIT -> FIRESTORE + GALLERY
        document.getElementById('propertyForm').addEventListener('submit', async function(e) {
            e.preventDefault();
            const title = document.getElementById('propTitle').value;
            const location = document.getElementById('propLocation').value;
            const price = document.getElementById('propPrice').value || 'Best Price';
            const type = document.getElementById('propType').value;
            const badge = document.getElementById('propBadge').value || type;
            const mapLink = document.getElementById('propMapLink').value;
            const desc = document.getElementById('propDesc').value;

            const card = document.createElement('div');
            card.className = 'property-card';
            card.setAttribute('data-type', type);
            card.setAttribute('data-title', title);
            card.setAttribute('data-location', location);
            card.setAttribute('data-desc', desc);
            card.innerHTML = `
                <div class="media-box">
                    <span class="badge-type">${badge}</span>
                    <button class="fav-btn"><i class="fas fa-heart"></i></button>
                    <img src="https://images.unsplash.com/photo-1560518883-ce09059eeffa?q=80&w=1000&auto=format&fit=crop" alt="${title}">
                </div>
                <div class="property-info">
                    <div>
                        <h3>${title}</h3>
                        <div class="location-tag"><i class="fas fa-map-marker-alt"></i> ${location}</div>
                        <p class="property-desc">${desc}</p>
                        ${mapLink ? `<a href="${mapLink}" target="_blank" style="color:var(--royal-blue);font-weight:700;font-size:0.82rem;"><i class="fas fa-map"></i> Open Map</a>` : ''}
                    </div>
                    <div class="property-footer">
                        <span class="price-tag">${price}</span>
                        <a href="https://wa.me/${PHONE}?text=${encodeURIComponent('Namaste, mujhe ' + title + ' (' + location + ') ki jankari chahiye')}"
                           target="_blank" rel="noopener" class="whatsapp-btn">
                            <i class="fab fa-whatsapp"></i> Enquire
                        </a>
                    </div>
                </div>
            `;
            attachCardEvents(card);
            galleryGrid.prepend(card);

            await savePropertyToFirestore({
                title,
                location,
                price,
                type,
                badge,
                mapLink,
                desc,
                mediaUrl: "https://images.unsplash.com/photo-1560518883-ce09059eeffa?q=80&w=1000&auto=format&fit=crop",
                isVideo: false
            });

            this.reset();
            document.getElementById('propLocation').value = 'Urban Estate Batala';
            document.getElementById('gallery').scrollIntoView({ behavior: 'smooth' });
        });

        // 10. LOAD EXISTING PROPERTIES FROM FIRESTORE ON PAGE LOAD
        window.addEventListener('firebase-ready', async () => {
            try {
                const { db, collection, getDocs, query, orderBy } = window.FB;
                const q = query(collection(db, 'properties'), orderBy('createdAt', 'desc'));
                const snap = await getDocs(q);
                snap.forEach(docSnap => {
                    const d = docSnap.data();
                    const card = document.createElement('div');
                    card.className = 'property-card';
                    card.setAttribute('data-type', d.type || 'Residential Plot');
                    card.setAttribute('data-title', d.title || 'Property');
                    card.setAttribute('data-location', d.location || 'Urban Estate Batala');
                    card.setAttribute('data-desc', d.desc || '');
                    card.innerHTML = `
                        <div class="media-box">
                            <span class="badge-type">${d.badge || d.type || 'Property'}</span>
                            <button class="fav-btn"><i class="fas fa-heart"></i></button>
                            ${d.isVideo
                                ? `<video src="${d.mediaUrl}" controls muted loop></video>`
                                : `<img src="${d.mediaUrl}" alt="${d.title}">`}
                        </div>
                        <div class="property-info">
                            <div>
                                <h3>${d.title || 'Property'}</h3>
                                <div class="location-tag"><i class="fas fa-map-marker-alt"></i> ${d.location || 'Urban Estate Batala'}</div>
                                <p class="property-desc">${d.desc || ''}</p>
                                ${d.mapLink ? `<a href="${d.mapLink}" target="_blank" style="color:var(--royal-blue);font-weight:700;font-size:0.82rem;"><i class="fas fa-map"></i> Open Map</a>` : ''}
                            </div>
                            <div class="property-footer">
                                <span class="price-tag">${d.price || 'Call for Price'}</span>
                                <a href="https://wa.me/${PHONE}?text=${encodeURIComponent('Namaste, mujhe ' + (d.title || '') + ' ki jankari chahiye')}"
                                   target="_blank" rel="noopener" class="whatsapp-btn">
                                    <i class="fab fa-whatsapp"></i> Enquire
                                </a>
                            </div>
                        </div>
                    `;
                    attachCardEvents(card);
                    galleryGrid.prepend(card);
                });
            } catch (err) {
                console.warn('Firestore load error (rules/public read):', err);
            }
        });

        // 11. SEARCH & FILTER
        const searchInput = document.getElementById('searchInput');
        const filterType = document.getElementById('filterType');
        const filterFav = document.getElementById('filterFav');

        function filterGallery() {
            const q = searchInput.value.toLowerCase();
            const type = filterType.value;
            const favOnly = filterFav.value === 'fav';

            document.querySelectorAll('#propertyGalleryGrid .property-card').forEach(card => {
                const title = (card.getAttribute('data-title') || '').toLowerCase();
                const loc = (card.getAttribute('data-location') || '').toLowerCase();
                const desc = (card.getAttribute('data-desc') || '').toLowerCase();
                const cType = card.getAttribute('data-type') || '';
                const isFav = card.querySelector('.fav-btn')?.classList.contains('active');

                const matchSearch = title.includes(q) || loc.includes(q) || desc.includes(q);
                const matchType = !type || cType === type;
                const matchFav = !favOnly || isFav;

                card.style.display = (matchSearch && matchType && matchFav) ? 'flex' : 'none';
            });
        }

        searchInput.addEventListener('input', filterGallery);
        filterType.addEventListener('change', filterGallery);
        filterFav.addEventListener('change', filterGallery);

        // 12. EMI CALCULATOR
        function calculateEMI() {
            const P = parseFloat(document.getElementById('loanAmount').value) || 0;
            const R = (parseFloat(document.getElementById('interestRate').value) || 0) / 12 / 100;
            const N = (parseFloat(document.getElementById('loanTenure').value) || 0) * 12;
            let emi = 0;
            if (P > 0 && N > 0) {
                emi = R === 0 ? P / N : (P * R * Math.pow(1 + R, N)) / (Math.pow(1 + R, N) - 1);
            }
            document.getElementById('emiResult').textContent = 'Monthly EMI: ₹ ' + Math.round(emi).toLocaleString('en-IN');
        }
        calculateEMI();

        // 13. SITE VISIT -> DIRECT WHATSAPP NEW TAB
        document.getElementById('visitForm').addEventListener('submit', function(e) {
            e.preventDefault();
            const name = document.getElementById('visitName').value;
            const phone = document.getElementById('visitPhone').value;
            const date = document.getElementById('visitDate').value;
            const time = document.getElementById('visitTime').value;
            const prop = document.getElementById('visitProp').value || 'Property Visit';

            const msg = `Namaste! Main ${name} (Phone: ${phone})%0AProperty: ${prop}%0ASite Visit Date: ${date}%0ATime: ${time}%0AKripya visit confirm karein.`;
            window.open(`https://wa.me/${PHONE}?text=${msg}`, '_blank', 'noopener');
        });

        // 14. FAQ
        document.querySelectorAll('.faq-question').forEach(btn => {
            btn.addEventListener('click', () => btn.parentElement.classList.toggle('open'));
        });

        // 15. CHAT BOX
        const chatBox = document.getElementById('chatBox');
        document.getElementById('chatToggleBtn').addEventListener('click', () => chatBox.classList.toggle('active'));
        document.getElementById('chatCloseBtn').addEventListener('click', () => chatBox.classList.remove('active'));

        const chatMessages = document.getElementById('chatMessages');
        const chatInput = document.getElementById('chatInput');

        function appendMsg(text, sender) {
            const div = document.createElement('div');
            div.className = 'msg ' + sender;
            div.innerHTML = text;
            chatMessages.appendChild(div);
            chatMessages.scrollTop = chatMessages.scrollHeight;
        }

        function botReply(text) {
            const t = text.toLowerCase();
            if (t.includes('plot') || t.includes('प्लॉट')) return '📍 Urban Estate Batala में 100–500 Sq.Yd प्लॉट उपलब्ध हैं। <a href="https://wa.me/918837826190" target="_blank" style="color:#25D366;font-weight:800;">WhatsApp 8837826190</a>';
            if (t.includes('kothi') || t.includes('flat') || t.includes('फ्लैट') || t.includes('कोठी')) return '🏠 2BHK/3BHK कोठी और फ्लैट उपलब्ध हैं। <a href="https://wa.me/918837826190" target="_blank" style="color:#25D366;font-weight:800;">WhatsApp करें</a>';
            if (t.includes('shop') || t.includes('दुकान')) return '🏪 कमर्शियल शॉप/शोरूम उपलब्ध हैं। <a href="https://wa.me/918837826190" target="_blank" style="color:#25D366;font-weight:800;">WhatsApp 8837826190</a>';
            return 'धन्यवाद! सीधे WhatsApp पर बात करें: <a href="https://wa.me/918837826190" target="_blank" style="color:#25D366;font-weight:800;">Open WhatsApp 8837826190</a>';
        }

        function sendChat() {
            const txt = chatInput.value.trim();
            if (!txt) return;
            appendMsg(txt, 'user');
            chatInput.value = '';
            setTimeout(() => appendMsg(botReply(txt), 'bot'), 400);
        }

        document.getElementById('chatSendBtn').addEventListener('click', sendChat);
        chatInput.addEventListener('keypress', e => { if (e.key === 'Enter') sendChat(); });

        function sendQuickReply(txt) {
            appendMsg(txt, 'user');
            setTimeout(() => appendMsg(botReply(txt), 'bot'), 400);
        }
    </script>
</body>
</html>
