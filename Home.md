<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Gentleman's Blade | Premium Barbering</title>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700;900&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --deep-black: #0a0a0a;
            --charcoal: #1a1a1a;
            --warm-gray: #2d2d2d;
            --copper: #b87333;
            --gold: #d4af37;
            --cream: #f5f5dc;
            --white: #ffffff;
            --error: #ff4444;
            --success: #00c851;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--deep-black);
            color: var(--cream);
            overflow-x: hidden;
        }

        /* Noise texture overlay */
        body::before {
            content: '';
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            opacity: 0.03;
            z-index: -1;
            background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)'/%3E%3C/svg%3E");
            pointer-events: none;
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 1.5rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            background: linear-gradient(to bottom, rgba(10,10,10,0.9), transparent);
            backdrop-filter: blur(10px);
        }

        .logo {
            font-family: 'Playfair Display', serif;
            font-size: 1.8rem;
            font-weight: 900;
            color: var(--gold);
            letter-spacing: 2px;
            text-transform: uppercase;
        }

        .nav-links {
            display: flex;
            gap: 2.5rem;
            list-style: none;
        }

        .nav-links a {
            color: var(--cream);
            text-decoration: none;
            font-size: 0.9rem;
            letter-spacing: 1px;
            text-transform: uppercase;
            transition: color 0.3s ease;
            position: relative;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 1px;
            background: var(--copper);
            transition: width 0.3s ease;
        }

        .nav-links a:hover {
            color: var(--copper);
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            overflow: hidden;
        }

        .hero-bg {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, rgba(10,10,10,0.8), rgba(26,26,26,0.6)), 
                        url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 600"><rect fill="%230a0a0a" width="1200" height="600"/><path fill="%231a1a1a" d="M0 300Q300 150 600 300T1200 300V600H0Z"/></svg>');
            background-size: cover;
            background-position: center;
            filter: brightness(0.6);
        }

        .hero-content {
            text-align: center;
            z-index: 2;
            padding: 0 2rem;
            max-width: 900px;
        }

        .hero h1 {
            font-family: 'Playfair Display', serif;
            font-size: clamp(3rem, 8vw, 6rem);
            font-weight: 900;
            line-height: 1.1;
            margin-bottom: 1.5rem;
            color: var(--white);
            text-transform: uppercase;
            letter-spacing: 4px;
            animation: fadeInUp 1s ease;
        }

        .hero p {
            font-size: 1.2rem;
            color: var(--cream);
            opacity: 0.9;
            margin-bottom: 2.5rem;
            font-weight: 300;
            letter-spacing: 1px;
            animation: fadeInUp 1s ease 0.2s both;
        }

        .cta-button {
            display: inline-block;
            padding: 1.2rem 3rem;
            background: transparent;
            border: 2px solid var(--copper);
            color: var(--copper);
            text-decoration: none;
            font-size: 0.9rem;
            letter-spacing: 2px;
            text-transform: uppercase;
            transition: all 0.4s ease;
            cursor: pointer;
            position: relative;
            overflow: hidden;
            animation: fadeInUp 1s ease 0.4s both;
        }

        .cta-button::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: var(--copper);
            transition: left 0.4s ease;
            z-index: -1;
        }

        .cta-button:hover {
            color: var(--deep-black);
            transform: translateY(-2px);
            box-shadow: 0 10px 30px rgba(184, 115, 51, 0.3);
        }

        .cta-button:hover::before {
            left: 0;
        }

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

        /* Services Section */
        .services {
            padding: 8rem 5%;
            background: var(--charcoal);
        }

        .section-title {
            font-family: 'Playfair Display', serif;
            font-size: 3rem;
            text-align: center;
            margin-bottom: 4rem;
            color: var(--gold);
            text-transform: uppercase;
            letter-spacing: 3px;
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .service-card {
            background: var(--warm-gray);
            padding: 3rem 2rem;
            border: 1px solid rgba(184, 115, 51, 0.2);
            transition: all 0.4s ease;
            position: relative;
            overflow: hidden;
        }

        .service-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 3px;
            background: linear-gradient(90deg, transparent, var(--copper), transparent);
            transform: translateX(-100%);
            transition: transform 0.6s ease;
        }

        .service-card:hover {
            transform: translateY(-5px);
            border-color: var(--copper);
            box-shadow: 0 20px 40px rgba(0,0,0,0.4);
        }

        .service-card:hover::before {
            transform: translateX(100%);
        }

        .service-icon {
            font-size: 2.5rem;
            margin-bottom: 1.5rem;
            color: var(--copper);
        }

        .service-card h3 {
            font-family: 'Playfair Display', serif;
            font-size: 1.5rem;
            margin-bottom: 1rem;
            color: var(--white);
        }

        .service-card p {
            color: rgba(245, 245, 220, 0.7);
            line-height: 1.6;
            margin-bottom: 1.5rem;
        }

        .price {
            font-size: 1.25rem;
            color: var(--gold);
            font-weight: 600;
        }

        /* Chatbot Widget */
        .chatbot-container {
            position: fixed;
            bottom: 30px;
            right: 30px;
            z-index: 9999;
            font-family: 'Inter', sans-serif;
        }

        .chatbot-toggle {
            width: 70px;
            height: 70px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--copper), var(--gold));
            border: none;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 10px 30px rgba(184, 115, 51, 0.4);
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .chatbot-toggle:hover {
            transform: scale(1.1) rotate(5deg);
            box-shadow: 0 15px 40px rgba(184, 115, 51, 0.6);
        }

        .chatbot-toggle svg {
            width: 35px;
            height: 35px;
            fill: white;
            z-index: 2;
        }

        .chatbot-toggle.pulse::after {
            content: '';
            position: absolute;
            width: 100%;
            height: 100%;
            border-radius: 50%;
            background: var(--copper);
            animation: pulse 2s infinite;
            z-index: 1;
        }

        @keyframes pulse {
            0% { transform: scale(1); opacity: 0.5; }
            100% { transform: scale(1.5); opacity: 0; }
        }

        .chatbot-window {
            position: absolute;
            bottom: 90px;
            right: 0;
            width: 380px;
            height: 600px;
            background: var(--charcoal);
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.5);
            display: flex;
            flex-direction: column;
            overflow: hidden;
            border: 1px solid rgba(184, 115, 51, 0.3);
            opacity: 0;
            transform: translateY(20px) scale(0.95);
            pointer-events: none;
            transition: all 0.3s ease;
        }

        .chatbot-window.active {
            opacity: 1;
            transform: translateY(0) scale(1);
            pointer-events: all;
        }

        .chatbot-header {
            background: linear-gradient(135deg, var(--deep-black), var(--warm-gray));
            padding: 1.5rem;
            border-bottom: 1px solid rgba(184, 115, 51, 0.3);
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .bot-avatar {
            width: 45px;
            height: 45px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--copper), var(--gold));
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            animation: pulse-glow 3s infinite;
        }

        @keyframes pulse-glow {
            0%, 100% { box-shadow: 0 0 5px rgba(184, 115, 51, 0.5); }
            50% { box-shadow: 0 0 20px rgba(184, 115, 51, 0.8); }
        }

        .bot-info h4 {
            color: var(--white);
            font-size: 1.1rem;
            margin-bottom: 0.2rem;
        }

        .bot-status {
            color: var(--success);
            font-size: 0.8rem;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .status-dot {
            width: 8px;
            height: 8px;
            background: var(--success);
            border-radius: 50%;
            animation: blink 2s infinite;
        }

        @keyframes blink {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.5; }
        }

        .close-btn {
            margin-left: auto;
            background: none;
            border: none;
            color: var(--cream);
            cursor: pointer;
            font-size: 1.5rem;
            opacity: 0.7;
            transition: opacity 0.3s;
        }

        .close-btn:hover {
            opacity: 1;
            color: var(--copper);
        }

        .chatbot-messages {
            flex: 1;
            overflow-y: auto;
            padding: 1.5rem;
            display: flex;
            flex-direction: column;
            gap: 1rem;
            background: var(--deep-black);
        }

        .message {
            max-width: 85%;
            padding: 1rem 1.2rem;
            border-radius: 18px;
            font-size: 0.95rem;
            line-height: 1.5;
            animation: messageSlide 0.3s ease;
            position: relative;
        }

        @keyframes messageSlide {
            from {
                opacity: 0;
                transform: translateY(10px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .message.bot {
            align-self: flex-start;
            background: var(--warm-gray);
            color: var(--cream);
            border-bottom-left-radius: 4px;
            border: 1px solid rgba(184, 115, 51, 0.2);
        }

        .message.user {
            align-self: flex-end;
            background: linear-gradient(135deg, var(--copper), var(--gold));
            color: var(--deep-black);
            border-bottom-right-radius: 4px;
            font-weight: 500;
        }

        .message-time {
            font-size: 0.7rem;
            opacity: 0.6;
            margin-top: 0.3rem;
            text-align: right;
        }

        .quick-replies {
            display: flex;
            flex-wrap: wrap;
            gap: 0.5rem;
            margin-top: 0.5rem;
        }

        .quick-reply {
            background: transparent;
            border: 1px solid var(--copper);
            color: var(--copper);
            padding: 0.5rem 1rem;
            border-radius: 20px;
            cursor: pointer;
            font-size: 0.85rem;
            transition: all 0.3s ease;
        }

        .quick-reply:hover {
            background: var(--copper);
            color: var(--deep-black);
        }

        .chatbot-input-area {
            padding: 1.5rem;
            background: var(--charcoal);
            border-top: 1px solid rgba(184, 115, 51, 0.2);
            display: flex;
            gap: 1rem;
            align-items: center;
        }

        .chat-input {
            flex: 1;
            background: var(--deep-black);
            border: 1px solid rgba(184, 115, 51, 0.3);
            color: var(--cream);
            padding: 0.8rem 1.2rem;
            border-radius: 25px;
            outline: none;
            font-size: 0.95rem;
            transition: all 0.3s;
        }

        .chat-input:focus {
            border-color: var(--copper);
            box-shadow: 0 0 10px rgba(184, 115, 51, 0.2);
        }

        .send-btn {
            width: 45px;
            height: 45px;
            border-radius: 50%;
            background: var(--copper);
            border: none;
            color: white;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s;
        }

        .send-btn:hover {
            background: var(--gold);
            transform: scale(1.1);
        }

        .send-btn:disabled {
            opacity: 0.5;
            cursor: not-allowed;
            transform: scale(1);
        }

        /* Appointment Form within Chat */
        .appointment-form {
            background: rgba(184, 115, 51, 0.1);
            border: 1px solid rgba(184, 115, 51, 0.3);
            border-radius: 12px;
            padding: 1.2rem;
            margin-top: 0.5rem;
        }

        .form-group {
            margin-bottom: 1rem;
        }

        .form-group label {
            display: block;
            font-size: 0.85rem;
            color: var(--copper);
            margin-bottom: 0.5rem;
            font-weight: 600;
        }

        .form-group input,
        .form-group select {
            width: 100%;
            background: var(--deep-black);
            border: 1px solid rgba(184, 115, 51, 0.3);
            color: var(--cream);
            padding: 0.7rem;
            border-radius: 8px;
            font-size: 0.9rem;
            outline: none;
            transition: border-color 0.3s;
        }

        .form-group input:focus,
        .form-group select:focus {
            border-color: var(--copper);
        }

        .service-options {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 0.5rem;
            margin-top: 0.5rem;
        }

        .service-option {
            padding: 0.7rem;
            background: var(--deep-black);
            border: 1px solid rgba(184, 115, 51, 0.3);
            border-radius: 8px;
            text-align: center;
            cursor: pointer;
            font-size: 0.85rem;
            transition: all 0.3s;
        }

        .service-option:hover,
        .service-option.selected {
            background: rgba(184, 115, 51, 0.2);
            border-color: var(--copper);
            color: var(--gold);
        }

        .time-slots {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 0.5rem;
            margin-top: 0.5rem;
        }

        .time-slot {
            padding: 0.6rem;
            background: var(--deep-black);
            border: 1px solid rgba(184, 115, 51, 0.3);
            border-radius: 6px;
            text-align: center;
            cursor: pointer;
            font-size: 0.8rem;
            transition: all 0.3s;
        }

        .time-slot:hover,
        .time-slot.selected {
            background: var(--copper);
            color: var(--deep-black);
            border-color: var(--copper);
        }

        .time-slot.booked {
            opacity: 0.3;
            cursor: not-allowed;
            text-decoration: line-through;
        }

        .confirm-btn {
            width: 100%;
            padding: 0.8rem;
            background: linear-gradient(135deg, var(--copper), var(--gold));
            border: none;
            border-radius: 8px;
            color: var(--deep-black);
            font-weight: 600;
            cursor: pointer;
            margin-top: 1rem;
            transition: transform 0.3s;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .confirm-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(184, 115, 51, 0.4);
        }

        .confirm-btn:disabled {
            opacity: 0.5;
            cursor: not-allowed;
            transform: none;
        }

        .typing-indicator {
            display: flex;
            gap: 0.3rem;
            padding: 1rem 1.2rem;
            background: var(--warm-gray);
            border-radius: 18px;
            border-bottom-left-radius: 4px;
            align-self: flex-start;
            width: fit-content;
        }

        .typing-indicator span {
            width: 8px;
            height: 8px;
            background: var(--copper);
            border-radius: 50%;
            animation: typing 1.4s infinite;
        }

        .typing-indicator span:nth-child(2) { animation-delay: 0.2s; }
        .typing-indicator span:nth-child(3) { animation-delay: 0.4s; }

        @keyframes typing {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }

        .success-checkmark {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            background: var(--success);
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 1rem auto;
            animation: scaleIn 0.5s ease;
        }

        @keyframes scaleIn {
            from { transform: scale(0); }
            to { transform: scale(1); }
        }

        /* Responsive */
        @media (max-width: 480px) {
            .chatbot-window {
                width: calc(100vw - 40px);
                height: 70vh;
                right: -10px;
            }
            
            .hero h1 {
                font-size: 2.5rem;
            }
            
            .nav-links {
                display: none;
            }
        }

        /* Scrollbar Styling */
        ::-webkit-scrollbar {
            width: 8px;
        }

        ::-webkit-scrollbar-track {
            background: var(--deep-black);
        }

        ::-webkit-scrollbar-thumb {
            background: var(--copper);
            border-radius: 4px;
        }

        ::-webkit-scrollbar-thumb:hover {
            background: var(--gold);
        }
    </style>
</head>
<body>

    <!-- Navigation -->
    <nav>
        <div class="logo">The Gentleman's Blade</div>
        <ul class="nav-links">
            <li><a href="#home">Home</a></li>
            <li><a href="#services">Services</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="hero-bg"></div>
        <div class="hero-content">
            <h1>Precision Grooming<br>for the Modern Man</h1>
            <p>Experience the art of traditional barbering with modern sophistication. Where craftsmanship meets technology.</p>
            <button class="cta-button" onclick="document.getElementById('services').scrollIntoView({behavior: 'smooth'})">
                Explore Services
            </button>
        </div>
    </section>

    <!-- Services Section -->
    <section class="services" id="services">
        <h2 class="section-title">Our Services</h2>
        <div class="services-grid">
            <div class="service-card">
                <div class="service-icon">✂️</div>
                <h3>The Classic Cut</h3>
                <p>Traditional scissor cut with precision edging, hot towel treatment, and styling consultation.</p>
                <div class="price">$45</div>
            </div>
            <div class="service-card">
                <div class="service-icon">🧔</div>
                <h3>Royal Shave</h3>
                <p> Straight razor shave with hot towels, essential oils, and moisturizing aftercare treatment.</p>
                <div class="price">$35</div>
            </div>
            <div class="service-card">
                <div class="service-icon">👔</div>
                <h3>The Gentleman's Package</h3>
                <p>Haircut, beard sculpting, facial treatment, and complimentary beverage. The ultimate experience.</p>
                <div class="price">$75</div>
            </div>
        </div>
    </section>

    <!-- AI Chatbot Widget -->
    <div class="chatbot-container">
        <button class="chatbot-toggle pulse" onclick="toggleChat()" id="chatToggle">
            <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                <path d="M12 2C6.48 2 2 6.48 2 12c0 1.82.49 3.53 1.33 5L2 22l5-1.33A9.96 9.96 0 0012 22c5.52 0 10-4.48 10-10S17.52 2 12 2zm0 18c-1.85 0-3.55-.63-4.9-1.69l-.35-.26-2.98.79.8-2.91-.26-.35A7.96 7.96 0 014 12c0-4.41 3.59-8 8-8s8 3.59 8 8-3.59 8-8 8z"/>
                <path d="M13 7h-2v5l4.28 2.54.72-1.21-3-1.75z"/>
            </svg>
        </button>

        <div class="chatbot-window" id="chatWindow">
            <div class="chatbot-header">
                <div class="bot-avatar">🎩</div>
                <div class="bot-info">
                    <h4>Alfred</h4>
                    <div class="bot-status">
                        <span class="status-dot"></span>
                        <span>Online</span>
                    </div>
                </div>
                <button class="close-btn" onclick="toggleChat()">×</button>
            </div>

            <div class="chatbot-messages" id="messagesContainer">
                <!-- Messages will be injected here -->
            </div>

            <div class="chatbot-input-area">
                <input type="text" class="chat-input" id="userInput" placeholder="Type your message..." onkeypress="handleKeyPress(event)">
                <button class="send-btn" onclick="sendMessage()" id="sendBtn">
                    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                        <line x1="22" y1="2" x2="11" y2="13"></line>
                        <polygon points="22 2 15 22 11 13 2 9 22 2"></polygon>
                    </svg>
                </button>
            </div>
        </div>
    </div>

    <script>
        // Chatbot State Management
        let chatOpen = false;
        let currentStep = 'greeting';
        let appointmentData = {
            service: '',
            date: '',
            time: '',
            name: '',
            phone: '',
            email: ''
        };

        // Simulated booked slots
        const bookedSlots = JSON.parse(localStorage.getItem('bookedAppointments') || '[]');

        const services = [
            { id: 'classic', name: 'The Classic Cut', price: 45, duration: '45 min' },
            { id: 'shave', name: 'Royal Shave', price: 35, duration: '30 min' },
            { id: 'package', name: 'Gentleman\'s Package', price: 75, duration: '90 min' }
        ];

        const timeSlots = [
            '9:00 AM', '10:00 AM', '11:00 AM', 
            '1:00 PM', '2:00 PM', '3:00 PM', 
            '4:00 PM', '5:00 PM'
        ];

        // Initialize chat
        window.onload = function() {
            setTimeout(() => {
                if (!chatOpen) showNotification();
            }, 3000);
        };

        function toggleChat() {
            chatOpen = !chatOpen;
            const window = document.getElementById('chatWindow');
            const toggle = document.getElementById('chatToggle');
            
            if (chatOpen) {
                window.classList.add('active');
                toggle.classList.remove('pulse');
                if (document.getElementById('messagesContainer').children.length === 0) {
                    startConversation();
                }
            } else {
                window.classList.remove('active');
            }
        }

        function showNotification() {
            // Visual notification that chat is available
            const toggle = document.getElementById('chatToggle');
            toggle.style.animation = 'none';
            setTimeout(() => {
                toggle.style.animation = '';
            }, 10);
        }

        function startConversation() {
            addBotMessage("Good day! I'm Alfred, your personal concierge at The Gentleman's Blade. 🤵");
            setTimeout(() => {
                addBotMessage("I can help you schedule an appointment with our master barbers. Would you like to book a service today?", [
                    "Book Appointment",
                    "View Services",
                    "Ask a Question"
                ]);
            }, 1000);
            currentStep = 'initial';
        }

        function addBotMessage(text, quickReplies = []) {
            const container = document.getElementById('messagesContainer');
            
            const messageDiv = document.createElement('div');
            messageDiv.className = 'message bot';
            messageDiv.innerHTML = `
                ${text}
                <div class="message-time">${getCurrentTime()}</div>
            `;
            
            if (quickReplies.length > 0) {
                const repliesDiv = document.createElement('div');
                repliesDiv.className = 'quick-replies';
                quickReplies.forEach(reply => {
                    const btn = document.createElement('button');
                    btn.className = 'quick-reply';
                    btn.textContent = reply;
                    btn.onclick = () => handleQuickReply(reply);
                    repliesDiv.appendChild(btn);
                });
                messageDiv.appendChild(repliesDiv);
            }
            
            container.appendChild(messageDiv);
            scrollToBottom();
        }

        function addUserMessage(text) {
            const container = document.getElementById('messagesContainer');
            const messageDiv = document.createElement('div');
            messageDiv.className = 'message user';
            messageDiv.innerHTML = `
                ${text}
                <div class="message-time">${getCurrentTime()}</div>
            `;
            container.appendChild(messageDiv);
            scrollToBottom();
        }

        function showTypingIndicator() {
            const container = document.getElementById('messagesContainer');
            const typing = document.createElement('div');
            typing.className = 'typing-indicator';
            typing.id = 'typingIndicator';
            typing.innerHTML = '<span></span><span></span><span></span>';
            container.appendChild(typing);
            scrollToBottom();
            return typing;
        }

        function removeTypingIndicator() {
            const typing = document.getElementById('typingIndicator');
            if (typing) typing.remove();
        }

        function handleQuickReply(reply) {
            addUserMessage(reply);
            processUserInput(reply);
        }

        function sendMessage() {
            const input = document.getElementById('userInput');
            const text = input.value.trim();
            if (!text) return;
            
            addUserMessage(text);
            input.value = '';
            processUserInput(text);
        }

        function handleKeyPress(event) {
            if (event.key === 'Enter') sendMessage();
        }

        function processUserInput(text) {
            showTypingIndicator();
            
            setTimeout(() => {
                removeTypingIndicator();
                
                const lower = text.toLowerCase();
                
                if (currentStep === 'initial' || currentStep === 'greeting') {
                    if (lower.includes('book') || lower.includes('appointment')) {
                        currentStep = 'select_service';
                        showServiceSelection();
                    } else if (lower.includes('service')) {
                        showServicesList();
                    } else {
                        addBotMessage("I can help you book an appointment or answer questions about our services. What would you like to do?", [
                            "Book Appointment",
                            "View Services"
                        ]);
                    }
                } else if (currentStep === 'select_service') {
                    handleServiceSelection(text);
                } else if (currentStep === 'select_date') {
                    handleDateSelection(text);
                } else if (currentStep === 'select_time') {
                    handleTimeSelection(text);
                } else if (currentStep === 'collect_details') {
                    handleDetailsCollection(text);
                }
            }, 1000);
        }

        function showServiceSelection() {
            let html = 'Please select a service:<br><br>';
            services.forEach((service, idx) => {
                html += `• <strong>${service.name}</strong> - $${service.price} (${service.duration})<br>`;
            });
            
            addBotMessage(html, services.map(s => s.name));
        }

        function handleServiceSelection(text) {
            const service = services.find(s => 
                text.toLowerCase().includes(s.name.toLowerCase()) || 
                text.toLowerCase().includes(s.id.toLowerCase())
            );
            
            if (service) {
                appointmentData.service = service;
                currentStep = 'select_date';
                addBotMessage(`Excellent choice! The ${service.name} is $${service.price} and takes approximately ${service.duration}.<br><br>What date would you prefer? (Please use format: MM/DD/YYYY)`);
            } else {
                addBotMessage("I didn't recognize that service. Please choose from:", services.map(s => s.name));
            }
        }

        function showServicesList() {
            let html = '<strong>Our Premium Services:</strong><br><br>';
            services.forEach(service => {
                html += `<strong>${service.name}</strong><br>${service.duration} | $${service.price}<br><br>`;
            });
            addBotMessage(html, ["Book Classic Cut", "Book Royal Shave", "Book Package"]);
        }

        function handleDateSelection(text) {
            // Simple date validation
            const dateRegex = /^(0[1-9]|1[0-2])\/(0[1-9]|[12][0-9]|3[01])\/202[4-9]$/;
            
            if (dateRegex.test(text)) {
                const selectedDate = new Date(text);
                const today = new Date();
                
                if (selectedDate < today) {
                    addBotMessage("Please select a future date. What date would you prefer? (MM/DD/YYYY)");
                    return;
                }
                
                appointmentData.date = text;
                currentStep = 'select_time';
                showTimeSlots(text);
            } else {
                addBotMessage("Please enter a valid date in the format MM/DD/YYYY (e.g., 02/15/2025)");
            }
        }

        function showTimeSlots(date) {
            const container = document.getElementById('messagesContainer');
            
            const messageDiv = document.createElement('div');
            messageDiv.className = 'message bot';
            
            // Check which slots are booked
            const availableSlots = timeSlots.map(time => {
                const isBooked = bookedSlots.some(b => b.date === date && b.time === time);
                return { time, isBooked };
            });
            
            let html = `Available times for ${date}:<br><div class="time-slots">`;
            availableSlots.forEach(slot => {
                const className = slot.isBooked ? 'time-slot booked' : 'time-slot';
                html += `<div class="${className}" onclick="${slot.isBooked ? '' : `selectTime('${slot.time}')`}">${slot.time}</div>`;
            });
            html += '</div>';
            
            messageDiv.innerHTML = html;
            container.appendChild(messageDiv);
            scrollToBottom();
        }

        function selectTime(time) {
            addUserMessage(time);
            handleTimeSelection(time);
        }

        function handleTimeSelection(time) {
            if (timeSlots.includes(time)) {
                appointmentData.time = time;
                currentStep = 'collect_details';
                
                // Create form for user details
                const container = document.getElementById('messagesContainer');
                const formDiv = document.createElement('div');
                formDiv.className = 'message bot';
                formDiv.innerHTML = `
                    Perfect! ${time} is available.<br><br>
                    Please provide your details:
                    <div class="appointment-form">
                        <div class="form-group">
                            <label>Full Name</label>
                            <input type="text" id="formName" placeholder="John Doe">
                        </div>
                        <div class="form-group">
                            <label>Phone Number</label>
                            <input type="tel" id="formPhone" placeholder="(555) 123-4567">
                        </div>
                        <div class="form-group">
                            <label>Email</label>
                            <input type="email" id="formEmail" placeholder="john@example.com">
                        </div>
                        <button class="confirm-btn" onclick="submitDetails()">Confirm Booking</button>
                    </div>
                `;
                container.appendChild(formDiv);
                scrollToBottom();
            } else {
                addBotMessage("Please select a valid time slot from the options shown.");
            }
        }

        function submitDetails() {
            const name = document.getElementById('formName').value.trim();
            const phone = document.getElementById('formPhone').value.trim();
            const email = document.getElementById('formEmail').value.trim();
            
            if (!name || !phone || !email) {
                alert("Please fill in all fields");
                return;
            }
            
            // Email validation
            const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
            if (!emailRegex.test(email)) {
                alert("Please enter a valid email address");
                return;
            }
            
            appointmentData.name = name;
            appointmentData.phone = phone;
            appointmentData.email = email;
            
            // Save appointment
            bookedSlots.push({
                date: appointmentData.date,
                time: appointmentData.time,
                service: appointmentData.service.name
            });
            localStorage.setItem('bookedAppointments', JSON.stringify(bookedSlots));
            
            // Show confirmation
            showConfirmation();
        }

        function showConfirmation() {
            const container = document.getElementById('messagesContainer');
            const confirmDiv = document.createElement('div');
            confirmDiv.className = 'message bot';
            confirmDiv.innerHTML = `
                <div class="success-checkmark">✓</div>
                <div style="text-align: center; margin-bottom: 1rem;">
                    <strong>Appointment Confirmed!</strong>
                </div>
                <strong>Service:</strong> ${appointmentData.service.name}<br>
                <strong>Date:</strong> ${appointmentData.date}<br>
                <strong>Time:</strong> ${appointmentData.time}<br>
                <strong>Name:</strong> ${appointmentData.name}<br>
                <strong>Phone:</strong> ${appointmentData.phone}<br>
                <br>
                A confirmation text has been sent to ${appointmentData.phone}.<br>
                We look forward to seeing you, ${appointmentData.name.split(' ')[0]}!
            `;
            container.appendChild(confirmDiv);
            scrollToBottom();
            
            // Reset for next booking
            currentStep = 'greeting';
            appointmentData = {};
            
            setTimeout(() => {
                addBotMessage("Is there anything else I can help you with today?", [
                    "Book Another",
                    "View Services",
                    "No, Thank You"
                ]);
            }, 2000);
        }

        function getCurrentTime() {
            const now = new Date();
            return now.toLocaleTimeString('en-US', { hour: '2-digit', minute: '2-digit' });
        }

        function scrollToBottom() {
            const container = document.getElementById('messagesContainer');
            container.scrollTop = container.scrollHeight;
        }

        // Handle service option clicks in form
        document.addEventListener('click', function(e) {
            if (e.target.classList.contains('service-option')) {
                document.querySelectorAll('.service-option').forEach(el => el.classList.remove('selected'));
                e.target.classList.add('selected');
            }
            if (e.target.classList.contains('time-slot') && !e.target.classList.contains('booked')) {
                document.querySelectorAll('.time-slot').forEach(el => el.classList.remove('selected'));
                e.target.classList.add('selected');
            }
        });
    </script>
</body>
</html>