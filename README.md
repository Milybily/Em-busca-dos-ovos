# Em-busca-dos-ovos
Forever e bad estão atrás de Richas e Depper. Será que eles vão conseguir encontrar?

<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Em Busca dos Ovos - Demo</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@400;700&family=Roboto+Condensed:wght@400;700&display=swap');
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }
        
        body {
            font-family: 'Roboto Condensed', sans-serif;
            background: #0a0a0a;
            color: #fff;
            overflow: hidden;
            touch-action: none;
        }
        
        #game-container {
            width: 100vw;
            height: 100vh;
            position: relative;
            background: linear-gradient(135deg, #1a1a2e 0%, #0f0f1e 100%);
        }
        
        /* Tela de Introdução */
        .intro-screen {
            position: absolute;
            width: 100%;
            height: 100%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            background: radial-gradient(circle at center, #2d1b4e 0%, #0a0a0a 100%);
            z-index: 1000;
            transition: opacity 1s;
        }
        
        .game-title {
            font-family: 'Cinzel', serif;
            font-size: 2.5rem;
            text-align: center;
            background: linear-gradient(45deg, #ff6b6b, #ffd93d, #ff6b6b);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            text-shadow: 0 0 30px rgba(255, 107, 107, 0.5);
            margin-bottom: 10px;
            animation: glow 2s ease-in-out infinite alternate;
        }
        
        @keyframes glow {
            from { filter: drop-shadow(0 0 20px rgba(255, 107, 107, 0.8)); }
            to { filter: drop-shadow(0 0 30px rgba(255, 217, 61, 0.8)); }
        }
        
        .subtitle {
            font-size: 1.2rem;
            color: #aaa;
            margin-bottom: 30px;
            text-align: center;
            padding: 0 20px;
        }
        
        .creator {
            position: absolute;
            bottom: 20px;
            font-size: 0.9rem;
            color: #666;
            font-style: italic;
        }
        
        .start-btn {
            padding: 15px 40px;
            font-size: 1.3rem;
            background: linear-gradient(45deg, #ff6b6b, #ee5a24);
            border: none;
            border-radius: 50px;
            color: white;
            font-weight: bold;
            cursor: pointer;
            box-shadow: 0 10px 30px rgba(238, 90, 36, 0.4);
            transition: transform 0.3s, box-shadow 0.3s;
            font-family: 'Cinzel', serif;
        }
        
        .start-btn:active {
            transform: scale(0.95);
        }
        
        /* Tela de Personagens */
        .char-intro {
            position: absolute;
            width: 100%;
            height: 100%;
            display: none;
            flex-direction: column;
            background: linear-gradient(180deg, #1a1a2e 0%, #0f0f1e 100%);
            z-index: 900;
            overflow-y: auto;
        }
        
        .char-card {
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 40px 20px;
            min-height: 50vh;
            opacity: 0;
            animation: fadeInUp 1s forwards;
        }
        
        .char-card:nth-child(2) {
            animation-delay: 0.5s;
        }
        
        @keyframes fadeInUp {
            to {
                opacity: 1;
                transform: translateY(0);
            }
            from {
                opacity: 0;
                transform: translateY(30px);
            }
        }
        
        .char-image {
            width: 200px;
            height: 280px;
            border-radius: 20px;
            object-fit: cover;
            border: 3px solid;
            box-shadow: 0 10px 40px rgba(0,0,0,0.5);
            margin-bottom: 20px;
        }
        
        .forever-img {
            border-color: #ffd93d;
            box-shadow: 0 0 30px rgba(255, 217, 61, 0.3);
        }
        
        .bad-img {
            border-color: #ff4757;
            box-shadow: 0 0 30px rgba(255, 71, 87, 0.3);
        }
        
        .char-name {
            font-family: 'Cinzel', serif;
            font-size: 2rem;
            margin-bottom: 5px;
        }
        
        .char-age {
            font-size: 1.1rem;
            color: #888;
            margin-bottom: 15px;
        }
        
        .char-desc {
            text-align: center;
            color: #ccc;
            line-height: 1.6;
            max-width: 300px;
            font-size: 0.95rem;
        }
        
        .continue-btn {
            margin: 30px auto;
            padding: 12px 30px;
            background: transparent;
            border: 2px solid #fff;
            color: #fff;
            border-radius: 30px;
            cursor: pointer;
            font-size: 1rem;
            transition: all 0.3s;
        }
        
        .continue-btn:active {
            background: #fff;
            color: #000;
        }
        
        /* Cena Principal do Jogo */
        .game-scene {
            position: absolute;
            width: 100%;
            height: 100%;
            display: none;
            flex-direction: column;
            z-index: 800;
        }
        
        .scene-background {
            position: absolute;
            width: 100%;
            height: 60%;
            background-size: cover;
            background-position: center;
            filter: brightness(0.7);
        }
        
        .scene-overlay {
            position: absolute;
            width: 100%;
            height: 60%;
            background: linear-gradient(to bottom, transparent 0%, rgba(10,10,10,0.8) 100%);
        }
        
        .characters-display {
            position: absolute;
            top: 20%;
            width: 100%;
            display: flex;
            justify-content: space-around;
            padding: 0 20px;
            pointer-events: none;
        }
        
        .char-sprite {
            width: 120px;
            height: 170px;
            border-radius: 15px;
            object-fit: cover;
            border: 2px solid rgba(255,255,255,0.3);
            box-shadow: 0 5px 20px rgba(0,0,0,0.5);
            animation: breathe 3s ease-in-out infinite;
        }
        
        @keyframes breathe {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-5px); }
        }
        
        .dialogue-box {
            position: absolute;
            bottom: 0;
            width: 100%;
            height: 45%;
            background: linear-gradient(to top, rgba(0,0,0,0.95) 0%, rgba(20,20,30,0.9) 100%);
            border-top: 2px solid #444;
            padding: 20px;
            display: flex;
            flex-direction: column;
        }
        
        .speaker-name {
            font-family: 'Cinzel', serif;
            font-size: 1.3rem;
            color: #ffd93d;
            margin-bottom: 10px;
            text-transform: uppercase;
            letter-spacing: 2px;
        }
        
        .speaker-name.bad {
            color: #ff4757;
        }
        
        .dialogue-text {
            font-size: 1.1rem;
            line-height: 1.6;
            color: #fff;
            margin-bottom: 20px;
            min-height: 60px;
        }
        
        .choices-container {
            display: flex;
            flex-direction: column;
            gap: 10px;
            margin-top: auto;
        }
        
        .choice-btn {
            padding: 15px 20px;
            background: linear-gradient(90deg, rgba(255,255,255,0.1) 0%, rgba(255,255,255,0.05) 100%);
            border: 1px solid rgba(255,255,255,0.2);
            border-radius: 10px;
            color: #fff;
            cursor: pointer;
            font-size: 0.95rem;
            text-align: left;
            transition: all 0.3s;
            position: relative;
            overflow: hidden;
        }
        
        .choice-btn:before {
            content: '▶';
            margin-right: 10px;
            color: #ffd93d;
        }
        
        .choice-btn:active {
            background: rgba(255,255,255,0.2);
            transform: translateX(5px);
        }
        
        .choice-btn.good:before { color: #2ed573; }
        .choice-btn.bad:before { color: #ff4757; }
        .choice-btn.neutral:before { color: #70a1ff; }
        
        /* Efeitos Especiais */
        .blood-splatter {
            position: absolute;
            width: 100%;
            height: 100%;
            pointer-events: none;
            opacity: 0;
            background: radial-gradient(circle at var(--x, 50%) var(--y, 50%), rgba(255,0,0,0.3) 0%, transparent 70%);
            transition: opacity 0.5s;
            z-index: 999;
        }
        
        .magic-effect {
            position: absolute;
            width: 100%;
            height: 100%;
            pointer-events: none;
            background: radial-gradient(circle at center, rgba(138, 43, 226, 0.2) 0%, transparent 70%);
            opacity: 0;
            animation: pulse 2s infinite;
            z-index: 998;
        }
        
        @keyframes pulse {
            0%, 100% { opacity: 0; }
            50% { opacity: 1; }
        }
        
        /* Tela de Final */
        .ending-screen {
            position: absolute;
            width: 100%;
            height: 100%;
            display: none;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            background: rgba(0,0,0,0.95);
            z-index: 2000;
            padding: 40px;
            text-align: center;
        }
        
        .ending-title {
            font-family: 'Cinzel', serif;
            font-size: 2rem;
            margin-bottom: 20px;
        }
        
        .ending-good { color: #2ed573; text-shadow: 0 0 20px rgba(46, 213, 115, 0.5); }
        .ending-bad { color: #ff4757; text-shadow: 0 0 20px rgba(255, 71, 87, 0.5); }
        .ending-neutral { color: #70a1ff; text-shadow: 0 0 20px rgba(112, 161, 255, 0.5); }
        
        .ending-desc {
            font-size: 1.1rem;
            color: #ccc;
            line-height: 1.6;
            margin-bottom: 30px;
        }
        
        .restart-btn {
            padding: 15px 30px;
            background: linear-gradient(45deg, #667eea 0%, #764ba2 100%);
            border: none;
            border-radius: 30px;
            color: white;
            font-size: 1rem;
            cursor: pointer;
            font-family: 'Cinzel', serif;
        }
        
        /* Barra de Status */
        .status-bar {
            position: absolute;
            top: 10px;
            left: 10px;
            right: 10px;
            display: flex;
            justify-content: space-between;
            z-index: 100;
            padding: 10px;
            background: rgba(0,0,0,0.6);
            border-radius: 10px;
            backdrop-filter: blur(10px);
        }
        
        .status-item {
            display: flex;
            align-items: center;
            gap: 5px;
            font-size: 0.85rem;
        }
        
        .heart { color: #ff4757; }
        .magic { color: #a55eea; }
        .sword { color: #ffd93d; }
        
        /* Animação de transição */
        .fade-transition {
            position: absolute;
            width: 100%;
            height: 100%;
            background: #000;
            opacity: 0;
            pointer-events: none;
            z-index: 1500;
            transition: opacity 0.5s;
        }
        
        .fade-transition.active {
            opacity: 1;
            pointer-events: all;
        }
        
        /* Estilos específicos para mobile */
        @media (max-width: 480px) {
            .game-title { font-size: 2rem; }
            .char-image { width: 160px; height: 220px; }
            .char-sprite { width: 100px; height: 140px; }
            .dialogue-text { font-size: 1rem; }
            .choice-btn { font-size: 0.9rem; padding: 12px 15px; }
        }
    </style>
</head>
<body>

<div id="game-container">
    <!-- Efeitos -->
    <div class="blood-splatter" id="blood"></div>
    <div class="magic-effect" id="magic"></div>
    <div class="fade-transition" id="fade"></div>
    
    <!-- Tela Inicial -->
    <div class="intro-screen" id="intro">
        <h1 class="game-title">EM BUSCA DOS OVOS</h1>
        <p class="subtitle">Forever e Bad estão atrás de Richas e Depper.<br>Será que eles vão conseguir encontrar?</p>
        <button class="start-btn" onclick="startGame()">INICIAR DEMO</button>
        <p class="creator">Criado por Miriam</p>
    </div>
    
    <!-- Introdução dos Personagens -->
    <div class="char-intro" id="charIntro">
        <div class="char-card">
            <img src="/mnt/kimi/upload/1000111360.jpg" alt="Forever" class="char-image forever-img">
            <h2 class="char-name" style="color: #ffd93d;">FOREVER</h2>
            <p class="char-age">22 anos</p>
            <p class="char-desc">
                Alegre, brincalhão e mestre das piadas ruins. 
                Carrega consigo um artefato misterioso: o "Miojo", 
                um tabuleiro Ouija para comunicação com os mortos. 
                Pai dedicado de Richard (Richas).
            </p>
        </div>
        
        <div class="char-card">
            <img src="/mnt/kimi/upload/1000111361.jpg" alt="Bad Boy" class="char-image bad-img">
            <h2 class="char-name" style="color: #ff4757;">BAD BOY</h2>
            <p class="char-age">23 anos</p>
            <p class="char-desc">
                Demoníaco, misterioso e com dupla personalidade. 
                Alterna entre um cara legal e um ser arrogante e perigoso. 
                Pai protetor de Depper. Possui asas negras e poderes sombrios.
            </p>
        </div>
        
        <button class="continue-btn" onclick="startChapter1()">Continuar História →</button>
    </div>
    
    <!-- Cena do Jogo -->
    <div class="game-scene" id="gameScene">
        <div class="scene-background" id="sceneBg"></div>
        <div class="scene-overlay"></div>
        
        <div class="status-bar">
            <div class="status-item">
                <span class="heart">❤️</span>
                <span id="health">100%</span>
            </div>
            <div class="status-item">
                <span class="magic">✨</span>
                <span id="magicLevel">Magia: Normal</span>
            </div>
            <div class="status-item">
                <span class="sword">⚔️</span>
                <span id="chapter">Capítulo 1</span>
            </div>
        </div>
        
        <div class="characters-display" id="charsDisplay">
            <img src="/mnt/kimi/upload/1000111360.jpg" class="char-sprite forever-img" id="foreverSprite" style="display:none;">
            <img src="/mnt/kimi/upload/1000111361.jpg" class="char-sprite bad-img" id="badSprite" style="display:none;">
        </div>
        
        <div class="dialogue-box">
            <div class="speaker-name" id="speaker">Narrador</div>
            <div class="dialogue-text" id="dialogue">Carregando...</div>
            <div class="choices-container" id="choices"></div>
        </div>
    </div>
    
    <!-- Tela de Final -->
    <div class="ending-screen" id="ending">
        <h2 class="ending-title" id="endingTitle">FIM</h2>
        <p class="ending-desc" id="endingText"></p>
        <button class="restart-btn" onclick="location.reload()">Jogar Novamente</button>
    </div>
</div>

<script>
// Estado do jogo
let gameState = {
    chapter: 1,
    health: 100,
    magic: 0,
    choices: [],
    currentScene: 'start'
};

// Cenas do jogo
const scenes = {
    start: {
        bg: 'linear-gradient(to bottom, #1a1a2e 0%, #0f0f1e 100%)',
        chars: ['forever', 'bad'],
        speaker: 'Narrador',
        text: 'A floresta das almas perdidas. O vento sussurra segredos antigos enquanto Forever e Bad seguem o rastro deixado pelos sequestradores de seus filhos...',
        choices: [
            { text: 'Seguir as pegadas na lama', next: 'tracks', type: 'good' },
            { text: 'Usar o Miojo para comunicação', next: 'ouija', type: 'neutral' },
            { text: 'Esperar até amanhecer', next: 'wait', type: 'bad' }
        ]
    },
    
    tracks: {
        bg: 'linear-gradient(to bottom, #2d3436 0%, #000000 100%)',
        chars: ['forever', 'bad'],
        speaker: 'Forever',
        text: 'Olha aqui, Bad! Pegadas frescas... e sangue. Acho que estamos no caminho certo, mas isso me assusta.',
        choices: [
            { text: 'Investigar o sangue', next: 'blood', type: 'neutral' },
            { text: 'Seguir rápido as pegadas', next: 'cave', type: 'good' },
            { text: 'Fazer uma piada para aliviar tensão', next: 'joke', type: 'good' }
        ]
    },
    
    ouija: {
        bg: 'radial-gradient(circle, #2d1b4e 0%, #0a0a0a 100%)',
        chars: ['forever'],
        speaker: 'Bad',
        text: 'Você está louco? Usar o Miojo aqui pode atrair coisas piores! Mas... talvez nos diga onde estão nossos filhos.',
        effect: 'magic',
        choices: [
            { text: 'Invocar espírito guia', next: 'spirit', type: 'neutral' },
            { text: 'Perguntar diretamente por Richas e Depper', next: 'direct', type: 'good' },
            { text: 'Desistir e guardar o Miojo', next: 'giveup', type: 'bad' }
        ]
    },
    
    wait: {
        bg: 'linear-gradient(to bottom, #1e272e 0%, #0a0a0a 100%)',
        chars: ['bad'],
        speaker: 'Bad',
        text: 'Esperar? SEUS FILHOS ESTÃO EM PERIGO! *personalidade demoníaca ativada* Eu não vou ficar aqui parado!',
        effect: 'blood',
        choices: [
            { text: 'Acordar Bad da raiva', next: 'calm', type: 'good' },
            { text: 'Deixar ele ir sozinho', next: 'alone', type: 'bad' },
            { text: 'Seguir ele mesmo assim', next: 'cave', type: 'neutral' }
        ]
    },
    
    cave: {
        bg: 'linear-gradient(to bottom, #2c3e50 0%, #000000 100%)',
        chars: ['forever', 'bad'],
        speaker: 'Forever',
        text: 'Bad... será que a gente entra nessa caverna? Parece bem sinistra. Tipo, mais sinistra que sua cara quando acorda.',
        choices: [
            { text: 'Vamos entrar', next: 'enter_cave', type: 'good' },
            { text: 'Melhor não arriscarmos', next: 'bad_ending_coward', type: 'bad' },
            { text: 'Procurar outro lugar', next: 'alternative', type: 'neutral' }
        ]
    },
    
    enter_cave: {
        bg: 'radial-gradient(circle at center, #3d3d3d 0%, #000000 100%)',
        chars: ['forever', 'bad'],
        speaker: 'Bad',
        text: '*Modo Demoníaco* Perfeito. Eu posso ver no escuro. Siga-me, e fique perto. Seja lá o que for que pegou nossos filhos... vai se arrepender.',
        effect: 'magic',
        choices: [
            { text: 'Ativar tocha mágica', next: 'light', type: 'good' },
            { text: 'Ficar na retaguarda', next: 'rear', type: 'neutral' },
            { text: 'Desafiar o inimigo para luta', next: 'fight', type: 'bad' }
        ]
    },
    
    alternative: {
        bg: 'linear-gradient(to bottom, #27ae60 0%, #1e8449 100%)',
        chars: ['forever'],
        speaker: 'Forever',
        text: 'Espera! Acho que encontrei um caminho alternativo pelas traseiras. Parece menos... mortal.',
        choices: [
            { text: 'Seguir caminho secreto', next: 'secret_path', type: 'good' },
            { t
