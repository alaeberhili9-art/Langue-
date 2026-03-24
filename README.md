# Langue-
Site pour apprendre tous les lengue du mond
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LangueMaster - Apprenez toutes les langues du monde</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            color: #333;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        header {
            text-align: center;
            color: white;
            margin-bottom: 40px;
        }

        h1 {
            font-size: 3em;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .subtitle {
            font-size: 1.2em;
            opacity: 0.9;
        }

        .search-container {
            background: white;
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
            margin-bottom: 40px;
            text-align: center;
        }

        #searchInput {
            width: 100%;
            max-width: 500px;
            padding: 15px 20px;
            font-size: 1.1em;
            border: 3px solid #e1e5e9;
            border-radius: 50px;
            outline: none;
            transition: all 0.3s ease;
        }

        #searchInput:focus {
            border-color: #667eea;
            box-shadow: 0 0 20px rgba(102, 126, 234, 0.3);
        }

        .languages-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 25px;
            margin-bottom: 40px;
        }

        .language-card {
            background: white;
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.1);
            transition: all 0.3s ease;
            cursor: pointer;
            opacity: 0;
            transform: translateY(50px);
            animation: slideUp 0.6s ease forwards;
        }

        .language-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 25px 50px rgba(0,0,0,0.15);
        }

        .language-card h3 {
            font-size: 1.8em;
            margin-bottom: 10px;
            color: #667eea;
        }

        .native-name {
            font-size: 1.3em;
            font-weight: bold;
            margin-bottom: 15px;
            color: #333;
        }

        .info {
            color: #666;
            margin-bottom: 15px;
        }

        .flag {
            font-size: 3em;
            margin-bottom: 15px;
        }

        .learn-btn {
            background: linear-gradient(45deg, #667eea, #764ba2);
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 25px;
            font-size: 1em;
            cursor: pointer;
            transition: all 0.3s ease;
            width: 100%;
        }

        .learn-btn:hover {
            transform: scale(1.05);
            box-shadow: 0 10px 25px rgba(102, 126, 234, 0.4);
        }

        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.8);
            z-index: 1000;
            animation: fadeIn 0.3s ease;
        }

        .modal-content {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: white;
            padding: 40px;
            border-radius: 20px;
            max-width: 600px;
            width: 90%;
            max-height: 80vh;
            overflow-y: auto;
        }

        .close {
            position: absolute;
            top: 20px;
            right: 25px;
            font-size: 2em;
            cursor: pointer;
            color: #999;
        }

        .close:hover {
            color: #333;
        }

        .lesson {
            margin: 20px 0;
        }

        .phrase {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 15px;
            margin: 15px 0;
            border-left: 5px solid #667eea;
        }

        .audio-btn {
            background: #28a745;
            color: white;
            border: none;
            padding: 8px 15px;
            border-radius: 20px;
            cursor: pointer;
            margin-left: 10px;
        }

        @keyframes slideUp {
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .stats {
            background: rgba(255,255,255,0.2);
            padding: 20px;
            border-radius: 15px;
            text-align: center;
            color: white;
            margin-bottom: 30px;
            backdrop-filter: blur(10px);
        }

        @media (max-width: 768px) {
            h1 { font-size: 2em; }
            .languages-grid { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>🌍 LangueMaster</h1>
            <p class="subtitle">Apprenez toutes les langues du monde facilement et gratuitement</p>
            <div class="stats">
                <strong>150+ langues disponibles</strong> | Leçons interactives | Prononciation audio
            </div>
        </header>

        <div class="search-container">
            <input type="text" id="searchInput" placeholder="🔍 Recherchez une langue (Français, English, Español...)">
        </div>

        <div class="languages-grid" id="languagesGrid">
            <!-- Les langues seront générées par JavaScript -->
        </div>
    </div>

    <!-- Modal pour les leçons -->
    <div id="languageModal" class="modal">
        <div class="modal-content">
            <span class="close">&times;</span>
            <div id="modalContent"></div>
        </div>
    </div>

    <script>
        const languages = [
            { name: "Français", native: "Français", flag: "🇫🇷", speakers: "80M", level: "Facile", phrases: [
                { fr: "Bonjour", en: "Hello", pron: "[bɔ̃ʒuʁ]" },
                { fr: "Comment ça va ?", en: "How are you?", pron: "[kɔmɑ̃ sa va]" },
                { fr: "Merci beaucoup", en: "Thank you very much", pron: "[mɛʁsi bo-ku]" }
            ]},
            { name: "English", native: "English", flag: "🇺🇸", speakers: "1.5B", level: "Facile", phrases: [
                { fr: "Hello", en: "Bonjour", pron: "[hɛˈloʊ]" },
                { fr: "How are you?", en: "Comment ça va?", pron: "[haʊ ɑr ju]" },
                { fr: "Thank you", en: "Merci", pron: "[θæŋk ju]" }
            ]},
            { name: "Español", native: "Español", flag: "🇪🇸", speakers: "500M", level: "Moyen", phrases: [
                { fr: "Hola", en: "Salut", pron: "[ˈola]" },
                { fr: "¿Cómo estás?", en: "Comment vas-tu?", pron: "[ˈkomo esˈtas]" },
                { fr: "Gracias", en: "Merci", pron: "[ˈɡɾaθjas]" }
            ]},
            { name: "Deutsch", native: "Deutsch", flag: "🇩🇪", speakers: "130M", level: "Moyen", phrases: [
                { fr: "Hallo", en: "Salut", pron: "[ˈhalo]" },
                { fr: "Wie geht es dir?", en: "Comment vas-tu?", pron: "[viː ɡeːt ɛs diːɐ]" },
                { fr: "Danke", en: "Merci", pron: "[ˈdaŋkə]" }
            ]},
            { name: "日本語", native: "日本語", flag: "🇯🇵", speakers: "125M", level: "Difficile", phrases: [
                { fr: "こんにちは", en: "Bonjour", pron: "Konnichiwa" },
                { fr: "元気ですか？", en: "Comment vas-tu?", pron: "Genki desu ka?" },
                { fr: "ありがとう", en: "Merci", pron: "Arigatou" }
            ]},
            { name: "中文", native: "中文", flag: "🇨🇳", speakers: "1.3B", level: "Moyen", phrases: [
                { fr: "你好", en: "Bonjour", pron: "Nǐ hǎo" },
                { fr: "你好吗？", en: "Comment vas-tu?", pron: "Nǐ hǎo ma?" },
                { fr: "谢谢", en: "Merci", pron: "Xièxiè" }
            ]},
            { name: "عربي", native: "العربية", flag: "🇸🇦", speakers: "400M", level: "Difficile", phrases: [
                { fr: "مرحبا", en: "Salut", pron: "Marhaba" },
                { fr: "كيف حالك؟", en: "Comment vas-tu?", pron: "Kayf halak?" },
                { fr: "شكرا", en: "Merci", pron: "Shukran" }
            ]},
            { name: "Português", native: "Português", flag: "🇧🇷", speakers: "260M", level: "Facile", phrases: [
                { fr: "Olá", en: "Salut", pron: "[oˈla]" },
                { fr: "Tudo bem?", en: "Ça va?", pron: "[ˈtuðu ˈbẽj]" },
                { fr: "Obrigado", en: "Merci", pron: "[obɾiˈɡadu]" }
            ]},
            { name: "Русский", native: "Русский", flag: "🇷🇺", speakers: "260M", level: "Moyen", phrases: [
                { fr: "Привет", en: "Salut", pron: "Privet" },
                { fr: "Как дела?", en: "Comment vas-tu?", pron: "Kak dela?" },
                { fr: "Спасибо", en: "Merci", pron: "Spasibo" }
            ]},
            { name: "हिन्दी", native: "हिन्दी", flag: "🇮🇳", speakers: "600M", level: "Moyen", phrases: [
                { fr: "नमस्ते", en: "Bonjour", pron: "Namaste" },
                { fr: "आप कैसे हैं?", en: "Comment vas-tu?", pron: "Aap kaise hain?" },
                { fr: "धन्यवाद", en: "Merci", pron: "Dhanyavaad" }
            ]}
        ];

        const languagesGrid = document.getElementById('languagesGrid');
        const searchInput = document.getElementById('searchInput');
        const modal = document.getElementById('languageModal');
        const modalContent = document.getElementById('modalContent');
        const closeBtn = document.querySelector('.close');

        // Générer les cartes de langues
        function renderLanguages(langs) {
            languagesGrid.innerHTML = '';
            langs.forEach((lang, index) => {
                const card = document.createElement('div');
                card.className = 'language-card';
                card.style.animationDelay = `${index * 0.1}s`;
                card.innerHTML = `
                    <div class="flag">${lang.flag}</div>
                    <div class="native-name">${lang.native}</div>
                    <h3>${lang.name}</h3>
                    <div class="info">
                        <strong>${lang.speakers}</strong> locuteurs • 
                        Niveau: ${lang.level}
                    </div>
                    <button class="learn-btn" onclick="openLesson('${lang.name}', '${lang.native}', ${JSON.stringify(lang.phrases).replace(/"/g, '&quot;')})">
                        🎯 Commencer à apprendre
                    </button>
                `;
                languagesGrid.appendChild(card);
            });
        }

        // Recherche en temps réel
        searchInput.addEventListener('input', (e) => {
            const query = e.target.value.toLowerCase();
            const filtered = languages.filter(lang => 
                lang.name.toLowerCase().includes(query) || 
                lang.native.toLowerCase().includes(query)
            );
            renderLanguages(filtered);
        });

        // Ouvrir la leçon
        window.openLesson = function(name, native, phrases) {
            modal.style.display = 'block';
            modalContent.innerHTML = `
                <h2>${native} (${name})</h2>
                <p><strong>Première leçon : Les salutations de base</strong></p>
                
                ${phrases.map((phrase, i) => `
                    <div class="lesson">
                        <h4>Leçon ${i + 1}</h4>
                        <div class="phrase">
                            <strong>${phrase.fr}</strong><br>
                            <small>${phrase.en}</small><br>
                            <span style="color: #667eea; font-family: monospace;">${phrase.pron}</span>
                            <button class="audio-btn" onclick="speak('${phrase.fr}')">🔊 Écouter</button>
                        </div>
                    </div>
                `).join('')}
                
                <div style="text-align: center; margin-top: 30px;">
                    <button class="learn-btn" onclick="nextLesson()" style="max-width: 300px;">
                        ➡️ Leçon suivante
                    </button>
                </div>
            `;
        };

        // Synthèse vocale
        function speak(text) {
            const utterance = new SpeechSynthesisUtterance(text);
            utterance.lang = 'fr-FR'; // À adapter selon la langue
            speechSynthesis.speak(utterance);
        }

        // Prochaine leçon (simulation)
        function nextLesson() {
            alert('🎉 Super ! Continuez à pratiquer régulièrement !');
        }

        // Fermer le modal
        closeBtn.onclick = () => modal.style.display = 'none';
        window.onclick = (e) => {
            if (e.target === modal) modal.style.display = 'none';
        };

        // Initialiser
        renderLanguages(languages);
    </script>
</body>
</html>
