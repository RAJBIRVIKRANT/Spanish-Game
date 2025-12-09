<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#c60b1e">
    <meta name="description" content="Spanish Listening Game - Learn Spanish by listening and selecting correct translations">
    <title>Spanish Listening Game</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link rel="manifest" href="manifest.json">
    <link rel="apple-touch-icon" href="icon-192.png">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif;
            -webkit-tap-highlight-color: transparent;
        }
        
        body {
            background: linear-gradient(135deg, #ffcc00 0%, #ffcc00 25%, #c60b1e 25%, #c60b1e 50%, #ffcc00 50%, #ffcc00 75%, #c60b1e 75%, #c60b1e 100%);
            background-size: 200% 200%;
            animation: flagWave 15s ease infinite;
            min-height: 100vh;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 15px;
            overflow: hidden;
            touch-action: manipulation;
        }
        
        @keyframes flagWave {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }
        
        .container {
            width: 100%;
            max-width: 500px;
            height: 90vh;
            max-height: 800px;
            background-color: rgba(255, 255, 255, 0.95);
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.25);
            overflow: hidden;
            border: 6px solid #c60b1e;
            position: relative;
            display: flex;
            flex-direction: column;
        }
        
        .header {
            background: linear-gradient(to right, #c60b1e, #ffcc00, #c60b1e);
            color: white;
            text-align: center;
            padding: 20px 15px;
            position: relative;
            flex-shrink: 0;
        }
        
        .header h1 {
            font-size: clamp(1.8rem, 5vw, 2.5rem);
            margin-bottom: 8px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
            letter-spacing: 0.5px;
        }
        
        .header h2 {
            font-size: clamp(1rem, 3vw, 1.2rem);
            font-weight: 300;
            opacity: 0.9;
        }
        
        .game-section {
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            flex: 1;
            overflow-y: auto;
            -webkit-overflow-scrolling: touch;
        }
        
        .screen {
            width: 100%;
            text-align: center;
            display: none;
            flex-direction: column;
            align-items: center;
            height: 100%;
        }
        
        .active-screen {
            display: flex;
            animation: fadeIn 0.5s ease;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .question-counter {
            background-color: #ffcc00;
            color: #c60b1e;
            width: 100px;
            height: 100px;
            border-radius: 50%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            margin: 0 auto 20px;
            border: 4px solid #c60b1e;
            font-weight: bold;
            box-shadow: 0 5px 15px rgba(198, 11, 30, 0.3);
            flex-shrink: 0;
        }
        
        .question-counter .current {
            font-size: 2.5rem;
            line-height: 1;
        }
        
        .question-counter .total {
            font-size: 1rem;
            opacity: 0.8;
        }
        
        .audio-player {
            background-color: #f8f8f8;
            border-radius: 15px;
            padding: 15px;
            margin: 15px 0;
            border: 3px solid #ffcc00;
            width: 100%;
            max-width: 400px;
        }
        
        .audio-controls {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 15px;
            margin-top: 10px;
        }
        
        .play-btn {
            background-color: #c60b1e;
            color: white;
            border: none;
            border-radius: 50%;
            width: 60px;
            height: 60px;
            font-size: 1.5rem;
            cursor: pointer;
            transition: all 0.3s;
            box-shadow: 0 5px 15px rgba(198, 11, 30, 0.4);
            touch-action: manipulation;
        }
        
        .play-btn:hover, .play-btn:active {
            background-color: #ff3333;
            transform: scale(1.05);
        }
        
        .play-btn i {
            margin-left: 5px;
        }
        
        .options-container {
            display: grid;
            grid-template-columns: 1fr;
            gap: 12px;
            width: 100%;
            max-width: 400px;
            margin: 20px 0;
            flex: 1;
            overflow-y: auto;
            padding: 5px;
        }
        
        .option-btn {
            background-color: #f0f0f0;
            border: 3px solid #ffcc00;
            border-radius: 12px;
            padding: 16px 10px;
            font-size: 1.2rem;
            cursor: pointer;
            transition: all 0.3s;
            font-weight: 600;
            color: #333;
            touch-action: manipulation;
            min-height: 60px;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
        }
        
        .option-btn:hover, .option-btn:active {
            background-color: #ffcc00;
            transform: translateY(-3px);
        }
        
        .option-btn.selected {
            background-color: #c60b1e;
            color: white;
            border-color: #c60b1e;
        }
        
        .option-btn.correct {
            background-color: #2ecc71;
            color: white;
            border-color: #27ae60;
            animation: pulse 0.5s;
        }
        
        .option-btn.wrong {
            background-color: #e74c3c;
            color: white;
            border-color: #c0392b;
        }
        
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
        
        .action-btn {
            background: linear-gradient(to right, #c60b1e, #ff3333);
            color: white;
            border: none;
            border-radius: 50px;
            padding: 14px 30px;
            font-size: 1.2rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
            margin-top: 15px;
            letter-spacing: 1px;
            box-shadow: 0 5px 15px rgba(198, 11, 30, 0.4);
            touch-action: manipulation;
            width: 100%;
            max-width: 300px;
        }
        
        .action-btn:hover, .action-btn:active {
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(198, 11, 30, 0.6);
        }
        
        .action-btn:disabled {
            background: #cccccc;
            cursor: not-allowed;
            transform: none;
            box-shadow: none;
        }
        
        .result-screen {
            text-align: center;
            justify-content: center;
        }
        
        .score-display {
            font-size: 4rem;
            color: #c60b1e;
            font-weight: bold;
            margin: 15px 0;
            text-shadow: 3px 3px 0 #ffcc00;
        }
        
        .score-text {
            font-size: 1.5rem;
            margin-bottom: 30px;
            color: #333;
        }
        
        .final-options {
            display: flex;
            flex-direction: column;
            gap: 15px;
            margin-top: 20px;
            width: 100%;
            max-width: 300px;
        }
        
        .final-btn {
            padding: 14px 25px;
            font-size: 1.2rem;
            border-radius: 50px;
            border: none;
            cursor: pointer;
            font-weight: bold;
            transition: all 0.3s;
            touch-action: manipulation;
        }
        
        .replay-btn {
            background: linear-gradient(to right, #ffcc00, #ffdb4d);
            color: #c60b1e;
        }
        
        .exit-btn {
            background: linear-gradient(to right, #c60b1e, #ff3333);
            color: white;
        }
        
        .final-btn:hover, .final-btn:active {
            transform: translateY(-5px);
            box-shadow: 0 8px 15px rgba(0, 0, 0, 0.2);
        }
        
        .instructions {
            background-color: rgba(255, 204, 0, 0.2);
            border-radius: 10px;
            padding: 15px;
            margin: 15px 0;
            border-left: 5px solid #c60b1e;
            text-align: left;
        }
        
        .instructions h3 {
            color: #c60b1e;
            margin-bottom: 8px;
            font-size: 1.3rem;
        }
        
        .instructions p {
            color: #333;
            line-height: 1.5;
            font-size: 0.95rem;
            margin-bottom: 5px;
        }
        
        .audio-status {
            min-height: 24px;
            font-weight: bold;
            color: #c60b1e;
            font-size: 0.9rem;
        }
        
        /* PWA Install Prompt */
        .install-prompt {
            position: fixed;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            background: rgba(255, 255, 255, 0.95);
            padding: 15px;
            border-radius: 15px;
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.3);
            z-index: 1000;
            display: none;
            width: 90%;
            max-width: 400px;
            border: 3px solid #ffcc00;
        }
        
        .install-prompt.show {
            display: block;
            animation: slideUp 0.5s ease;
        }
        
        @keyframes slideUp {
            from { transform: translateX(-50%) translateY(100%); }
            to { transform: translateX(-50%) translateY(0); }
        }
        
        .install-content {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .install-icon {
            font-size: 2rem;
            color: #c60b1e;
        }
        
        .install-text {
            flex: 1;
            text-align: left;
        }
        
        .install-text h4 {
            color: #c60b1e;
            margin-bottom: 5px;
        }
        
        .install-buttons {
            display: flex;
            gap: 10px;
            margin-top: 10px;
        }
        
        .install-btn {
            padding: 8px 15px;
            border-radius: 20px;
            border: none;
            font-weight: bold;
            cursor: pointer;
            flex: 1;
        }
        
        .install-now {
            background: #c60b1e;
            color: white;
        }
        
        .install-later {
            background: #f0f0f0;
            color: #333;
        }
        
        /* Loading Spinner */
        .loader {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(255, 255, 255, 0.9);
            z-index: 9999;
            justify-content: center;
            align-items: center;
            flex-direction: column;
        }
        
        .loader.show {
            display: flex;
        }
        
        .spinner {
            width: 60px;
            height: 60px;
            border: 5px solid #f3f3f3;
            border-top: 5px solid #c60b1e;
            border-radius: 50%;
            animation: spin 1s linear infinite;
            margin-bottom: 20px;
        }
        
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        
        /* Responsive adjustments */
        @media (min-width: 768px) {
            .options-container {
                grid-template-columns: repeat(2, 1fr);
            }
            
            .container {
                max-width: 700px;
                height: 85vh;
            }
            
            .question-counter {
                width: 120px;
                height: 120px;
            }
            
            .question-counter .current {
                font-size: 3rem;
            }
        }
        
        @media (max-height: 700px) {
            .game-section {
                padding: 15px;
            }
            
            .question-counter {
                width: 90px;
                height: 90px;
                margin-bottom: 15px;
            }
            
            .question-counter .current {
                font-size: 2rem;
            }
            
            .option-btn {
                padding: 12px 8px;
                font-size: 1.1rem;
                min-height: 55px;
            }
        }
    </style>
</head>
<body>
    <!-- Loading Screen -->
    <div class="loader" id="loader">
        <div class="spinner"></div>
        <p style="color: #c60b1e; font-weight: bold;">Loading Spanish Game...</p>
    </div>
    
    <div class="container">
        <div class="header">
            <h1>¡Español Listening Game!</h1>
            <h2>Test Your Spanish Skills</h2>
        </div>
        
        <div class="game-section">
            <!-- Start Screen -->
            <div id="start-screen" class="screen active-screen">
                <div class="question-counter">
                    <span class="current">5</span>
                    <span class="total">Questions</span>
                </div>
                
                <h2 style="color: #c60b1e; margin-bottom: 15px; font-size: 1.8rem;">Welcome to the Spanish Listening Challenge!</h2>
                
                <div class="instructions">
                    <h3><i class="fas fa-info-circle"></i> How to Play</h3>
                    <p>1. Listen to the Spanish word or phrase played</p>
                    <p>2. Select the correct English translation from 4 options</p>
                    <p>3. You can replay the audio as many times as needed</p>
                    <p>4. Complete all 5 questions to see your score</p>
                    <p>5. Good luck and have fun learning Spanish!</p>
                </div>
                
                <button id="start-btn" class="action-btn">
                    <i class="fas fa-play-circle"></i> LET'S START!
                </button>
                
                <div style="margin-top: 20px; font-size: 0.9rem; color: #666;">
                    <p><i class="fas fa-mobile-alt"></i> Works on all devices</p>
                    <p><i class="fas fa-volume-up"></i> Requires audio permission</p>
                </div>
            </div>
            
            <!-- Game Screen -->
            <div id="game-screen" class="screen">
                <div class="question-counter">
                    <span id="current-question" class="current">1</span>
                    <span class="total">/ 5</span>
                </div>
                
                <h2 id="question-text" style="color: #c60b1e; margin-bottom: 10px; font-size: 1.5rem;">Listen to the Spanish audio:</h2>
                
                <div class="audio-player">
                    <h3 id="spanish-word" style="color: #333; margin-bottom: 10px; font-size: 1.4rem;">Loading...</h3>
                    <div class="audio-controls">
                        <button id="play-audio-btn" class="play-btn">
                            <i class="fas fa-volume-up"></i>
                        </button>
                        <span id="audio-status" class="audio-status">Click to play audio</span>
                    </div>
                </div>
                
                <div id="options-container" class="options-container">
                    <!-- Options will be generated by JavaScript -->
                </div>
                
                <button id="next-btn" class="action-btn" disabled>
                    Next Question <i class="fas fa-arrow-right"></i>
                </button>
            </div>
            
            <!-- Result Screen -->
            <div id="result-screen" class="screen">
                <h2 style="color: #c60b1e; margin-bottom: 15px; font-size: 1.8rem;">Game Completed!</h2>
                
                <div class="score-display" id="final-score">0/5</div>
                <div class="score-text" id="score-message">You scored 0 out of 5!</div>
                
                <div class="instructions">
                    <h3><i class="fas fa-medal"></i> Your Performance</h3>
                    <p id="performance-text">You're just getting started! Keep practicing to improve your Spanish listening skills.</p>
                </div>
                
                <div class="final-options">
                    <button id="replay-btn" class="final-btn replay-btn">
                        <i class="fas fa-redo"></i> Play Again
                    </button>
                    <button id="exit-btn" class="final-btn exit-btn">
                        <i class="fas fa-sign-out-alt"></i> Exit to Menu
                    </button>
                </div>
                
                <div style="margin-top: 20px;">
                    <button id="share-btn" class="action-btn" style="background: linear-gradient(to right, #4CAF50, #45a049); margin-top: 10px;">
                        <i class="fas fa-share-alt"></i> Share Game
                    </button>
                </div>
            </div>
        </div>
    </div>
    
    <!-- PWA Install Prompt -->
    <div class="install-prompt" id="install-prompt">
        <div class="install-content">
            <div class="install-icon">
                <i class="fas fa-download"></i>
            </div>
            <div class="install-text">
                <h4>Install Spanish Game</h4>
                <p>Add to home screen for quick access and offline play!</p>
                <div class="install-buttons">
                    <button id="install-now" class="install-btn install-now">Install Now</button>
                    <button id="install-later" class="install-btn install-later">Later</button>
                </div>
            </div>
        </div>
    </div>
    
    <!-- Service Worker Registration and Main Script -->
    <script>
        // Register Service Worker for PWA
        if ('serviceWorker' in navigator) {
            window.addEventListener('load', () => {
                navigator.serviceWorker.register('sw.js').then(() => {
                    console.log('Service Worker registered');
                }).catch(err => {
                    console.log('Service Worker registration failed:', err);
                });
            });
        }
        
        // Game questions with REAL AUDIO using Web Speech API
        const questions = [
            {
                spanish: "Hola",
                correct: "hello",
                wrong: ["goodbye", "thank you", "please"]
            },
            {
                spanish: "Buenos días",
                correct: "good morning",
                wrong: ["good night", "good afternoon", "goodbye"]
            },
            {
                spanish: "¿Cómo estás?",
                correct: "how are you",
                wrong: ["what is your name", "where are you from", "how old are you"]
            },
            {
                spanish: "Buenas noches",
                correct: "good night",
                wrong: ["good morning", "good afternoon", "good evening"]
            },
            {
                spanish: "Adiós",
                correct: "bye",
                wrong: ["hello", "please", "thank you"]
            }
        ];

        // Extra words for random options
        const extraWords = [
            "yes", "no", "sorry", "please", "thank you",
            "water", "food", "house", "car", "friend",
            "family", "school", "work", "time", "day"
        ];

        // Game state
        let currentQuestionIndex = 0;
        let score = 0;
        let selectedOption = null;
        let isSpeaking = false;
        let deferredPrompt = null;

        // DOM elements
        const loader = document.getElementById('loader');
        const startScreen = document.getElementById('start-screen');
        const gameScreen = document.getElementById('game-screen');
        const resultScreen = document.getElementById('result-screen');
        const startBtn = document.getElementById('start-btn');
        const nextBtn = document.getElementById('next-btn');
        const playAudioBtn = document.getElementById('play-audio-btn');
        const audioStatus = document.getElementById('audio-status');
        const spanishWord = document.getElementById('spanish-word');
        const currentQuestionEl = document.getElementById('current-question');
        const optionsContainer = document.getElementById('options-container');
        const finalScore = document.getElementById('final-score');
        const scoreMessage = document.getElementById('score-message');
        const performanceText = document.getElementById('performance-text');
        const replayBtn = document.getElementById('replay-btn');
        const exitBtn = document.getElementById('exit-btn');
        const shareBtn = document.getElementById('share-btn');
        const installPrompt = document.getElementById('install-prompt');
        const installNowBtn = document.getElementById('install-now');
        const installLaterBtn = document.getElementById('install-later');

        // Initialize game
        async function initGame() {
            // Hide loader after 1.5 seconds
            setTimeout(() => {
                loader.classList.remove('show');
            }, 1500);
            
            // Set up event listeners
            startBtn.addEventListener('click', startGame);
            nextBtn.addEventListener('click', goToNextQuestion);
            playAudioBtn.addEventListener('click', playAudio);
            replayBtn.addEventListener('click', restartGame);
            exitBtn.addEventListener('click', goToStart);
            shareBtn.addEventListener('click', shareGame);
            installNowBtn.addEventListener('click', installApp);
            installLaterBtn.addEventListener('click', () => {
                installPrompt.classList.remove('show');
            });
            
            // PWA Install Prompt
            window.addEventListener('beforeinstallprompt', (e) => {
                e.preventDefault();
                deferredPrompt = e;
                setTimeout(() => {
                    if (!isAppInstalled()) {
                        installPrompt.classList.add('show');
                    }
                }, 5000);
            });
            
            // Check if app is already installed
            window.addEventListener('appinstalled', () => {
                console.log('App installed successfully');
                installPrompt.classList.remove('show');
            });
            
            // Show start screen initially
            showScreen(startScreen);
            
            // Request audio permission on iOS
            if (isIOS()) {
                setTimeout(() => {
                    const silentAudio = new Audio();
                    silentAudio.src = 'data:audio/mp3;base64,SUQzBAAAAAAAI1RTU0UAAAAPAAADTGF2ZjU4Ljc2LjEwMAAAAAAAAAAAAAAA//tQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAWGluZwAAAA8AAAAHAAABVQBMQU1F//MwxAAAAANIAAAAU09GRgIAAwABAAAAAQAAARX/7EMQAAAAAAAAAAAACQAAAAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICA='; // 1-second silent audio
                    silentAudio.play().then(() => {
                        silentAudio.pause();
                        silentAudio.currentTime = 0;
                    }).catch(e => {
                        console.log('Audio permission request on iOS');
                    });
                }, 1000);
            }
        }

        // Check if iOS
        function isIOS() {
            return /iPad|iPhone|iPod/.test(navigator.userAgent) && !window.MSStream;
        }

        // Check if app is already installed
        function isAppInstalled() {
            return window.matchMedia('(display-mode: standalone)').matches || 
                   window.navigator.standalone === true;
        }

        // Show specific screen
        function showScreen(screen) {
            // Hide all screens
            startScreen.classList.remove('active-screen');
            gameScreen.classList.remove('active-screen');
            resultScreen.classList.remove('active-screen');
            
            // Show the requested screen
            screen.classList.add('active-screen');
        }

        // Start the game
        function startGame() {
            // Reset game state
            currentQuestionIndex = 0;
            score = 0;
            selectedOption = null;
            
            // Show game screen
            showScreen(gameScreen);
            
            // Load first question
            loadQuestion(currentQuestionIndex);
        }

        // Load a question
        function loadQuestion(index) {
            const question = questions[index];
            
            // Update question counter
            currentQuestionEl.textContent = index + 1;
            
            // Update Spanish word display
            spanishWord.textContent = question.spanish;
            
            // Reset audio status
            audioStatus.textContent = "Tap to play audio";
            playAudioBtn.innerHTML = '<i class="fas fa-volume-up"></i>';
            playAudioBtn.disabled = false;
            
            // Reset next button
            nextBtn.disabled = true;
            nextBtn.textContent = index === questions.length - 1 ? "See Results" : "Next Question";
            
            // Clear previous options
            optionsContainer.innerHTML = '';
            
            // Create options array
            let allOptions = [...question.wrong];
            
            // Add extra random words if needed
            while (allOptions.length < 3) {
                const randomWord = extraWords[Math.floor(Math.random() * extraWords.length)];
                if (!allOptions.includes(randomWord) && randomWord !== question.correct) {
                    allOptions.push(randomWord);
                }
            }
            
            // Take 3 random wrong answers
            const selectedWrong = shuffleArray(allOptions).slice(0, 3);
            
            // Combine with correct answer
            const options = [...selectedWrong, question.correct];
            
            // Shuffle all options
            const shuffledOptions = shuffleArray(options);
            
            // Create option buttons
            shuffledOptions.forEach(option => {
                const button = document.createElement('button');
                button.className = 'option-btn';
                button.textContent = option;
                button.addEventListener('click', () => selectAnswer(option, question.correct, button));
                optionsContainer.appendChild(button);
            });
            
            // Auto-play audio after a short delay
            setTimeout(() => {
                playAudio();
            }, 500);
        }

        // Shuffle array function
        function shuffleArray(array) {
            const newArray = [...array];
            for (let i = newArray.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [newArray[i], newArray[j]] = [newArray[j], newArray[i]];
            }
            return newArray;
        }

        // Play audio using Web Speech API
        function playAudio() {
            if (isSpeaking) {
                // Stop speaking if already speaking
                window.speechSynthesis.cancel();
                isSpeaking = false;
                audioStatus.textContent = "Audio stopped";
                playAudioBtn.innerHTML = '<i class="fas fa-volume-up"></i>';
                return;
            }
            
            const question = questions[currentQuestionIndex];
            
            // Update UI for playing state
            playAudioBtn.innerHTML = '<i class="fas fa-spinner fa-spin"></i>';
            audioStatus.textContent = "Playing audio...";
            playAudioBtn.disabled = false;
            isSpeaking = true;
            
            // Use Web Speech API to speak the Spanish text
            if (window.speechSynthesis) {
                const utterance = new SpeechSynthesisUtterance(question.spanish);
                utterance.lang = 'es-ES'; // Spanish language
                utterance.rate = 0.8; // Slightly slower for clarity
                utterance.pitch = 1.0;
                utterance.volume = 1.0;
                
                utterance.onstart = function() {
                    audioStatus.textContent = `Speaking: ${question.spanish}`;
                };
                
                utterance.onend = function() {
                    playAudioBtn.innerHTML = '<i class="fas fa-volume-up"></i>';
                    audioStatus.textContent = "Tap to replay audio";
                    isSpeaking = false;
                };
                
                utterance.onerror = function(event) {
                    console.error("Speech synthesis error:", event);
                    playAudioBtn.innerHTML = '<i class="fas fa-volume-up"></i>';
                    audioStatus.textContent = "Audio error - Tap to try again";
                    isSpeaking = false;
                    
                    // Fallback: If speech synthesis fails, show a message
                    if (event.error === 'not-allowed') {
                        audioStatus.textContent = "Allow audio permission in settings";
                    }
                };
                
                // Speak the text
                window.speechSynthesis.speak(utterance);
            } else {
                // Fallback if speech synthesis is not supported
                audioStatus.textContent = "Audio not supported - See text above";
                setTimeout(() => {
                    playAudioBtn.innerHTML = '<i class="fas fa-volume-up"></i>';
                    audioStatus.textContent = "Audio simulation complete";
                    isSpeaking = false;
                }, 1500);
            }
        }

        // Select an answer
        function selectAnswer(selected, correct, button) {
            if (selectedOption !== null) return; // Already selected
            
            selectedOption = selected;
            
            // Stop any ongoing speech
            if (window.speechSynthesis && isSpeaking) {
                window.speechSynthesis.cancel();
                isSpeaking = false;
            }
            
            // Mark all buttons
            document.querySelectorAll('.option-btn').forEach(btn => {
                btn.disabled = true;
                
                if (btn.textContent === correct) {
                    btn.classList.add('correct');
                }
                
                if (btn === button && selected !== correct) {
                    btn.classList.add('wrong');
                }
            });
            
            // Mark selected button
            button.classList.add('selected');
            
            // Update score if correct
            if (selected === correct) {
                score++;
            }
            
            // Enable next button
            nextBtn.disabled = false;
        }

        // Go to next question
        function goToNextQuestion() {
            // Stop any ongoing speech
            if (window.speechSynthesis && isSpeaking) {
                window.speechSynthesis.cancel();
                isSpeaking = false;
            }
            
            currentQuestionIndex++;
            
            if (currentQuestionIndex < questions.length) {
                loadQuestion(currentQuestionIndex);
                selectedOption = null;
            } else {
                showResults();
            }
        }

        // Show results
        function showResults() {
            // Update score display
            finalScore.textContent = `${score}/${questions.length}`;
            scoreMessage.textContent = `You scored ${score} out of ${questions.length}!`;
            
            // Set performance message
            let message = "";
            if (score === 5) {
                message = "¡Excelente! Perfect score! You're a Spanish listening pro!";
            } else if (score >= 4) {
                message = "¡Muy bien! Great job! You have a good ear for Spanish.";
            } else if (score >= 3) {
                message = "¡Buen trabajo! Good effort! Keep practicing to improve.";
            } else {
                message = "¡Sigue practicando! Don't give up! Practice makes perfect.";
            }
            
            performanceText.textContent = message;
            
            // Show result screen
            showScreen(resultScreen);
        }

        // Restart game
        function restartGame() {
            startGame();
        }

        // Go to start screen
        function goToStart() {
            // Stop any ongoing speech
            if (window.speechSynthesis && isSpeaking) {
                window.speechSynthesis.cancel();
                isSpeaking = false;
            }
            
            showScreen(startScreen);
        }

        // Share game
        function shareGame() {
            if (navigator.share) {
                navigator.share({
                    title: 'Spanish Listening Game',
                    text: `I scored ${score}/5 on the Spanish Listening Game! Try it yourself!`,
                    url: window.location.href
                }).then(() => {
                    console.log('Game shared successfully');
                }).catch(err => {
                    console.log('Error sharing game:', err);
                    copyShareLink();
                });
            } else {
                copyShareLink();
            }
        }

        // Copy share link
        function copyShareLink() {
            const shareUrl = window.location.href;
            navigator.clipboard.writeText(shareUrl).then(() => {
                alert('Game link copied to clipboard! Share it with your friends.');
            }).catch(err => {
                alert(`Share this link: ${shareUrl}`);
            });
        }

        // Install app
        function installApp() {
            if (deferredPrompt) {
                deferredPrompt.prompt();
                deferredPrompt.userChoice.then((choiceResult) => {
                    if (choiceResult.outcome === 'accepted') {
                        console.log('User accepted the install prompt');
                    } else {
                        console.log('User dismissed the install prompt');
                    }
                    deferredPrompt = null;
                    installPrompt.classList.remove('show');
                });
            }
        }

        // Start the game when page loads
        window.addEventListener('DOMContentLoaded', initGame);
        
        // Prevent zoom on mobile
        document.addEventListener('touchstart', function(e) {
            if (e.touches.length > 1) {
                e.preventDefault();
            }
        }, { passive: false });
        
        let lastTouchEnd = 0;
        document.addEventListener('touchend', function(e) {
            const now = Date.now();
            if (now - lastTouchEnd <= 300) {
                e.preventDefault();
            }
            lastTouchEnd = now;
        }, false);
    </script>
</body>
</html>
