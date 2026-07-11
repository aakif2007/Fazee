/**
 * FAZEE SCIENCE QUEST - ENGINE & CONTROLLER
 * Fully operational core game loop, audio DSP synth, particle engines, and state machines.
 */

// ==========================================
// 1. GLOBAL STATE & CONFIGURATION
// ==========================================
const GameState = {
    // Persistent profile variables
    highScore: 0,
    totalXp: 0,
    coins: 0,
    unlockedBadges: [],
    
    // Active session variables
    currentDifficulty: 'easy', // easy, medium, hard, expert
    currentScreen: 'home-screen',
    activeWing: null,          // 'physics' or 'chemistry'
    currentPuzzleIndex: 0,
    totalPuzzlesInWing: 6,
    score: 0,
    combo: 1,
    energy: 3,
    timeLeft: 0,
    timerInterval: null,
    accuracyTracker: { correct: 0, total: 0 },
    isDailyChallenge: false,
    
    // Inventory
    keys: {
        physics: false,
        chemistry: false
    },
    
    // Active puzzle data structure
    activePuzzle: null
};

// Puzzle templates bank by discipline and difficulty tier
const PuzzleBank = {
    physics: {
        easy: [
            { id: 'p_e1', type: 'mcq', title: 'Kinematics Baseline', prompt: 'A laboratory transport rover travels at a constant velocity of 12 m/s for 5 seconds. Calculate its total linear displacement.', choices: ['30 m', '60 m', '2.4 m', '17 m'], answer: '60 m' },
            { id: 'p_e2', type: 'input', title: 'SI Standards', prompt: 'What is the base SI unit of thermodynamic temperature? (Type full lowercase name, e.g., meter)', answer: 'kelvin' },
            { id: 'p_e3', type: 'mcq', title: 'Newtonian Forces', prompt: 'An unshielded 5 kg equipment crate sits on a friction-less surface. A net force of 20 N is applied. Find its acceleration.', choices: ['100 m/s²', '4 m/s²', '0.25 m/s²', '15 m/s²'], answer: '4 m/s²' }
        ],
        medium: [
            { id: 'p_m1', type: 'mcq', title: 'Gravitational Potential', prompt: 'A 2 kg experimental battery cell is hoisted 10 meters high inside a conduit shaft. Taking g = 9.8 m/s², what is its potential energy?', choices: ['196 J', '20 J', '98 J', '4.9 J'], answer: '196 J' },
            { id: 'p_m2', type: 'input', title: 'Ohmic Resistances', prompt: 'A terminal display circuit passes a 0.5 Ampere current when hooked up to a 12 Volt supply rail. What is its resistance in Ohms?', answer: '24' }
        ],
        hard: [
            { id: 'p_h1', type: 'mcq', title: 'Wave Velocity Vector', prompt: 'An emitter sensor produces radiation waves with a frequency of 500 Hz and a physical wavelength of 0.6 meters. Calculate the propagation speed.', choices: ['833.3 m/s', '300 m/s', '1200 m/s', '0.0012 m/s'], answer: '300 m/s' }
        ],
        expert: [
            { id: 'p_x1', type: 'mcq', title: 'Relativistic Threshold', prompt: 'Determine the kinetic energy of an electron accelerating through an electromagnetic field grid to a high-speed vector where its mass doubles.', choices: ['0.511 MeV', '1.022 MeV', '0.255 MeV', 'Zero'], answer: '0.511 MeV' }
        ]
    },
    chemistry: {
        easy: [
            { id: 'p_c1', type: 'mcq', title: 'Periodic Classifications', prompt: 'Which elemental gas Group does the inert element Argon (Ar) belong to on the periodic arrangement map?', choices: ['Alkali Metals', 'Halogens', 'Noble Gases', 'Lanthanides'], answer: 'Noble Gases' },
            { id: 'p_c2', type: 'input', title: 'Chemical Nomenclature', prompt: 'Provide the short chemical formula symbol for sodium chloride salt.', answer: 'nacl' },
            { id: 'p_c3', type: 'mcq', title: 'pH Scale Analysis', prompt: 'A solution compound drawn from an cooling vat registers a pH value of 3. How is this fluid classed?', choices: ['Highly Alkaline', 'Neutral Catalyst', 'Acidic Compound', 'Amphoteric Fluid'], answer: 'Acidic Compound' }
        ],
        medium: [
            { id: 'p_cm1', type: 'mcq', title: 'Stoichiometry Balance', prompt: 'Balance this system node equation: N₂ + 3H₂ → X NH₃. What coefficient integer must replace X?', choices: ['1', '2', '3', '4'], answer: '2' },
            { id: 'p_cm2', type: 'input', title: 'Molar Densities', prompt: 'Calculate the total molecular weight mass of water (H₂O) given atomic masses: H=1, O=16.', answer: '18' }
        ],
        hard: [
            { id: 'p_ch1', type: 'mcq', title: 'Exothermic Dynamics', prompt: 'A compound mixture shows a sharp temperature rise during processing while its total enthalpy drops (ΔH is negative). What reaction type is this?', choices: ['Endothermic', 'Exothermic', 'Isothermal', 'Sublimation'], answer: 'Exothermic' }
        ],
        expert: [
            { id: 'p_cx1', type: 'mcq', title: 'Gas Law Volumetrics', prompt: 'An ideal containment chamber holds 2 moles of gas at 300K within a 0.041 m³ space. Find pressure (R = 0.0821 L·atm/mol·K).', choices: ['1.2 atm', '120 atm', '12 atm', '1.2 Pa'], answer: '1.2 atm' }
        ]
    }
};

const AllBadges = [
    { id: 'b_first', title: 'INFILTRATOR', desc: 'Bypassed your first security node.', icon: '⚡' },
    { id: 'b_phys', title: 'QUANTUM ARCHITECT', desc: 'Secured the complete Physics Wing key.', icon: '⚛️' },
    { id: 'b_chem', title: 'ALCHEMIST PRIME', desc: 'Secured the complete Chemistry Wing key.', icon: '🧪' },
    { id: 'b_perfect', title: 'FLAWLESS CODE', desc: 'Cleared an escape route without a single damage mark.', icon: '🏆' }
];

// Default leaderboard mock entries if data doesn't exist
const DefaultLeaderboard = [
    { name: 'Dr. Vance', diff: 'EXPERT', xp: '12400', score: '94500' },
    { name: 'A. Einstein', diff: 'HARD', xp: '8900', score: '62000' },
    { name: 'M. Curie', diff: 'HARD', xp: '8250', score: '59800' },
    { name: 'Fazee_AI', diff: 'EXPERT', xp: '5000', score: '45000' },
    { name: 'Lab_Assistant_4', diff: 'EASY', xp: '1200', score: '8500' }
];

// ==========================================
// 2. AUDIO SYNTH ENGINE (WEB AUDIO API DSP)
// ==========================================
const AudioEngine = {
    ctx: null,
    enabled: true,

    init() {
        if (this.ctx) return;
        try {
            const AudioContext = window.AudioContext || window.webkitAudioContext;
            this.ctx = new AudioContext();
            document.getElementById('audio-click-consent').classList.add('hidden');
        } catch(e) {
            console.warn("Web Audio API structural initialization failed.", e);
        }
    },

    playTone(freq, type, duration, gainStart = 0.1) {
        if (!this.enabled || !this.ctx) return;
        // Resume context safety mechanism if suspended by modern browsers
        if (this.ctx.state === 'suspended') {
            this.ctx.resume();
        }

        const osc = this.ctx.createOscillator();
        const gainNode = this.ctx.createGain();

        osc.type = type;
        osc.frequency.setValueAtTime(freq, this.ctx.currentTime);
        
        gainNode.gain.setValueAtTime(gainStart, this.ctx.currentTime);
        gainNode.gain.exponentialRampToValueAtTime(0.00001, this.ctx.currentTime + duration);

        osc.connect(gainNode);
        gainNode.connect(this.ctx.destination);

        osc.start();
        osc.stop(this.ctx.currentTime + duration);
    },

    playUiClick() { this.playTone(600, 'sine', 0.08, 0.15); },
    playSuccess() {
        const now = this.ctx ? this.ctx.currentTime : 0;
        this.playTone(523.25, 'triangle', 0.15, 0.2); // C5
        setTimeout(() => this.playTone(659.25, 'triangle', 0.15, 0.2), 100); // E5
        setTimeout(() => this.playTone(783.99, 'triangle', 0.3, 0.2), 200); // G5
    },
    playFailure() {
        this.playTone(180, 'sawtooth', 0.4, 0.25);
        setTimeout(() => this.playTone(130, 'sawtooth', 0.3, 0.25), 150);
    },
    playDoorMove() { this.playTone(80, 'triangle', 0.6, 0.4); },
    playVictory() {
        if (!this.enabled || !this.ctx) return;
        const base = 440; // A4
        const pattern = [0, 4, 7, 12, 16, 12, 16, 24];
        pattern.forEach((note, index) => {
            setTimeout(() => {
                const f = base * Math.pow(2, note / 12);
                this.playTone(f, 'sine', 0.4, 0.2);
            }, index * 120);
        });
    }
};

// ==========================================
// 3. CANVAS BACKGROUND PARTICLES ENGINE
// ==========================================
const ParticleBackground = {
    canvas: null,
    ctx: null,
    particles: [],
    maxParticles: 45,
    animationId: null,

    init() {
        this.canvas = document.getElementById('bg-canvas');
        if (!this.canvas) return;
        this.ctx = this.canvas.getContext('2d');
        this.resize();
        window.addEventListener('resize', () => this.resize());

        this.particles = [];
        for (let i = 0; i < this.maxParticles; i++) {
            this.particles.push(this.createParticle());
        }
        this.animate();
    },

    resize() {
        if (!this.canvas) return;
        this.canvas.width = window.innerWidth;
        this.canvas.height = window.innerHeight;
    },

    createParticle() {
        return {
            x: Math.random() * this.canvas.width,
            y: Math.random() * this.canvas.height,
            radius: Math.random() * 2 + 1,
            vx: (Math.random() - 0.5) * 0.6,
            vy: (Math.random() - 0.5) * 0.6,
            alpha: Math.random() * 0.5 + 0.2
        };
    },

    animate() {
        this.ctx.clearRect(0, 0, this.canvas.width, this.canvas.height);
        
        // Render network grid layout nodes
        const isLight = document.body.classList.contains('light-theme');
        this.ctx.strokeStyle = isLight ? 'rgba(0, 180, 216, 0.05)' : 'rgba(0, 243, 255, 0.04)';
        this.ctx.fillStyle = isLight ? 'rgba(0, 119, 182, 0.3)' : 'rgba(0, 243, 255, 0.4)';

        for (let i = 0; i < this.particles.length; i++) {
            let p = this.particles[i];
            p.x += p.vx;
            p.y += p.vy;

            // Boundary edge loops
            if (p.x < 0) p.x = this.canvas.width;
            if (p.x > this.canvas.width) p.x = 0;
            if (p.y < 0) p.y = this.canvas.height;
            if (p.y > this.canvas.height) p.y = 0;

            this.ctx.beginPath();
            this.ctx.arc(p.x, p.y, p.radius, 0, Math.PI * 2);
            this.ctx.globalAlpha = p.alpha;
            this.ctx.fill();

            // Link proximity nodes drawing lines
            for (let j = i + 1; j < this.particles.length; j++) {
                let p2 = this.particles[j];
                let dist = Math.hypot(p.x - p2.x, p.y - p2.y);
                if (dist < 110) {
                    this.ctx.beginPath();
                    this.ctx.moveTo(p.x, p.y);
                    this.ctx.lineTo(p2.x, p2.y);
                    this.ctx.globalAlpha = (110 - dist) / 110 * 0.15;
                    this.ctx.stroke();
                }
            }
        }
        this.ctx.globalAlpha = 1.0;
        this.animationId = requestAnimationFrame(() => this.animate());
    }
};

// ==========================================
// 4. STORAGE & SAVES DATABASE
// ==========================================
const StorageController = {
    saveProfile() {
        const payload = {
            highScore: GameState.highScore,
            totalXp: GameState.totalXp,
            coins: GameState.coins,
            unlockedBadges: GameState.unlockedBadges,
            leaderboard: JSON.parse(localStorage.getItem('fsq_leaderboard')) || DefaultLeaderboard
        };
        localStorage.setItem('fsq_user_profile', JSON.stringify(payload));
    },

    loadProfile() {
        const raw = localStorage.getItem('fsq_user_profile');
        if (raw) {
            try {
                const parse = JSON.parse(raw);
                GameState.highScore = parse.highScore || 0;
                GameState.totalXp = parse.totalXp || 0;
                GameState.coins = parse.coins || 0;
                GameState.unlockedBadges = parse.unlockedBadges || [];
            } catch(e) {
                console.error("Error reading saved engine variables profile", e);
            }
        }
        
        if (!localStorage.getItem('fsq_leaderboard')) {
            localStorage.setItem('fsq_leaderboard', JSON.stringify(DefaultLeaderboard));
        }
    },

    wipeData() {
        localStorage.removeItem('fsq_user_profile');
        localStorage.removeItem('fsq_leaderboard');
        GameState.highScore = 0;
        GameState.totalXp = 0;
        GameState.coins = 0;
        GameState.unlockedBadges = [];
        this.saveProfile();
        window.location.reload();
    }
};

// ==========================================
// 5. CORE SYSTEM ENGINE CONTROLLER
// ==========================================
const AppEngine = {
    init() {
        StorageController.loadProfile();
        ParticleBackground.init();
        this.bindUserInterfaceEvents();
        this.updateHomeStatsDisplay();
        this.verifyAudioCheckboxState();
    },

    switchScreen(targetScreenId) {
        AudioEngine.playUiClick();
        document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
        const activeScreen = document.getElementById(targetScreenId);
        if (activeScreen) {
            activeScreen.classList.add('active');
            GameState.currentScreen = targetScreenId;
        }

        if (targetScreenId === 'lobby-screen') {
            this.evaluateLobbyDoorsState();
        }
    },

    bindUserInterfaceEvents() {
        // App Engine Context Listeners
        document.addEventListener('click', () => {
            if (!AudioEngine.ctx) {
                AudioEngine.init();
            }
        }, { once: false });

        // Home Screen Element Maps
        document.getElementById('btn-play').addEventListener('click', () => this.startInfiltrationSession());
        document.getElementById('btn-difficulty').addEventListener('click', () => this.openModal('modal-difficulty'));
        document.getElementById('btn-leaderboard').addEventListener('click', () => {
            this.renderLeaderboardTable();
            this.openModal('modal-leaderboard');
        });
        document.getElementById('btn-achievements').addEventListener('click', () => {
            this.renderBadgesGrid();
            this.openModal('modal-achievements');
        });
        document.getElementById('btn-settings').addEventListener('click', () => this.openModal('modal-settings'));
        document.getElementById('btn-about').addEventListener('click', () => this.openModal('modal-about'));
        document.getElementById('btn-daily').addEventListener('click', () => {
            this.generateDailyChallengeNode();
            this.openModal('modal-daily');
        });

        // Modal close components
        document.querySelectorAll('.modal-close, .modal-overlay').forEach(el => {
            el.addEventListener('click', (e) => {
                if (e.target === el || el.classList.contains('modal-close')) {
                    this.closeActiveModals();
                }
            });
        });

        // Difficulty selectors mapping
        document.querySelectorAll('.diff-option-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.diff-option-btn').forEach(b => b.classList.remove('active'));
                btn.classList.add('active');
            });
        });

        document.getElementById('btn-save-diff').addEventListener('click', () => {
            const selected = document.querySelector('.diff-option-btn.active');
            if (selected) {
                GameState.currentDifficulty = selected.getAttribute('data-diff');
                document.getElementById('current-diff-label').innerText = GameState.currentDifficulty.toUpperCase();
            }
            this.closeActiveModals();
        });

        // Settings change handlers
        document.getElementById('setting-theme-toggle').addEventListener('change', (e) => {
            if (e.target.checked) {
                document.body.className = 'light-theme';
            } else {
                document.body.className = 'dark-theme';
            }
        });

        document.getElementById('setting-audio-toggle').addEventListener('change', (e) => {
            AudioEngine.enabled = e.target.checked;
        });

        document.getElementById('btn-reset-data').addEventListener('click', () => {
            if (confirm("CRITICAL INTERFACES: Wipe all data backups permanently?")) {
                StorageController.wipeData();
            }
        });

        // Lobby interface bindings
        document.getElementById('door-physics').addEventListener('click', () => this.enterResearchWing('physics'));
        document.getElementById('door-chemistry').addEventListener('click', () => this.enterResearchWing('chemistry'));
        document.getElementById('door-escape').addEventListener('click', () => this.triggerEscapeVerification());
        document.getElementById('btn-leave-room').addEventListener('click', () => this.switchScreen('lobby-screen'));

        // Workspace elements bindings
        document.getElementById('btn-submit-puzzle').addEventListener('click', () => this.evaluatePuzzleSubmission());
        document.getElementById('btn-victory-home').addEventListener('click', () => this.switchScreen('home-screen'));
        document.getElementById('btn-play-daily').addEventListener('click', () => {
            this.closeActiveModals();
            this.startDailyChallengeSession();
        });
    },

    updateHomeStatsDisplay() {
        document.getElementById('home-highscore').innerText = String(GameState.highScore).padStart(6, '0');
        document.getElementById('home-xp').innerText = GameState.totalXp + " XP";
        document.getElementById('home-coins').innerText = GameState.coins;
        document.getElementById('current-diff-label').innerText = GameState.currentDifficulty.toUpperCase();
    },

    verifyAudioCheckboxState() {
        const toggle = document.getElementById('setting-audio-toggle');
        if (toggle) toggle.checked = AudioEngine.enabled;
    },

    openModal(modalId) {
        AudioEngine.playUiClick();
        const container = document.getElementById('modal-container');
        container.classList.add('active');
        // Hide sibling modal cards
        container.querySelectorAll('.modal-card').forEach(card => card.style.display = 'none');
        const activeCard = document.getElementById(modalId);
        if (activeCard) activeCard.style.display = 'block';
    },

    closeActiveModals() {
        document.getElementById('modal-container').classList.remove('active');
    },

    // ==========================================
    // 6. QUEST INFILTRATION SYSTEM SESSION
// ==========================================
    startInfiltrationSession() {
        GameState.score = 0;
        GameState.combo = 1;
        GameState.energy = GameState.currentDifficulty === 'easy' ? 999 : (GameState.currentDifficulty === 'expert' ? 1 : 3);
        GameState.keys.physics = false;
        GameState.keys.chemistry = false;
        GameState.isDailyChallenge = false;
        
        // Reset wing state data counters
        this.physicsNodesCleared = 0;
        this.chemistryNodesCleared = 0;
        
        this.updateHudMetrics();
        this.switchScreen('lobby-screen');
        this.pushTerminalTicker("Infiltration successful. Secure keys from Physics and Chemistry wings.");
    },

    evaluateLobbyDoorsState() {
        const pDoor = document.getElementById('door-physics');
        const cDoor = document.getElementById('door-chemistry');
        const eDoor = document.getElementById('door-escape');

        // Update indicators visually based on completed criteria items
        if (this.physicsNodesCleared >= GameState.totalPuzzlesInWing) {
            GameState.keys.physics = true;
            pDoor.querySelector('.scanner-text').innerText = "CLEARED 100%";
            pDoor.classList.add('cleared-wing');
        } else {
            const pct = Math.floor((this.physicsNodesCleared / GameState.totalPuzzlesInWing) * 100);
            pDoor.querySelector('.scanner-text').innerText = `OVERRIDE: ${pct}%`;
            pDoor.classList.remove('cleared-wing');
        }

        if (this.chemistryNodesCleared >= GameState.totalPuzzlesInWing) {
            GameState.keys.chemistry = true;
            cDoor.querySelector('.scanner-text').innerText = "CLEARED 100%";
            cDoor.classList.add('cleared-wing');
        } else {
            const pct = Math.floor((this.chemistryNodesCleared / GameState.totalPuzzlesInWing) * 100);
            cDoor.querySelector('.scanner-text').innerText = `OVERRIDE: ${pct}%`;
            cDoor.classList.remove('cleared-wing');
        }

        // Inventory update HUD visually sync elements
        const pinv = document.getElementById('inventory-phys-key');
        const cinv = document.getElementById('inventory-chem-key');
        
        if (GameState.keys.physics) pinv.classList.add('active'); else pinv.classList.remove('active');
        if (GameState.keys.chemistry) cinv.classList.add('active'); else cinv.classList.remove('active');

        if (GameState.keys.physics && GameState.keys.chemistry) {
            eDoor.classList.add('unlocked-ready');
            eDoor.querySelector('.scanner-text').innerText = "ACCESS GRANTED";
        } else {
            eDoor.classList.remove('unlocked-ready');
            eDoor.querySelector('.scanner-text').innerText = "LOCKED CORES";
        }
    },

    pushTerminalTicker(message) {
        const el = document.getElementById('ai-ticker-text');
        if (el) el.innerText = message;
    },

    updateHudMetrics() {
        document.getElementById('hud-score-val').innerText = String(GameState.score).padStart(4, '0');
        document.getElementById('puzzle-hud-score').innerText = String(GameState.score).padStart(4, '0');
        document.getElementById('hud-combo-val').innerText = 'x' + GameState.combo;
        document.getElementById('puzzle-hud-combo').innerText = 'x' + GameState.combo;
        
        // Energy node calculations
        const hContainer = document.getElementById('hud-hearts');
        hContainer.innerHTML = '';
        if (GameState.currentDifficulty === 'easy') {
            hContainer.innerHTML = '<span class="heart active">∞ SAFE</span>';
        } else {
            for (let i = 0; i < 3; i++) {
                const heart = document.createElement('span');
                heart.className = i < GameState.energy ? "heart active" : "heart";
                heart.innerHTML = "&hearts;";
                hContainer.appendChild(heart);
            }
        }
    },

    enterResearchWing(wingName) {
        if (wingName === 'physics' && GameState.keys.physics) {
            this.pushTerminalTicker("Physics Grid key already verified.");
            return;
        }
        if (wingName === 'chemistry' && GameState.keys.chemistry) {
            this.pushTerminalTicker("Chemistry Grid key already verified.");
            return;
        }

        AudioEngine.playDoorMove();
        GameState.activeWing = wingName;
        GameState.currentPuzzleIndex = 0;
        GameState.accuracyTracker = { correct: 0, total: 0 };

        document.getElementById('puzzle-room-title').innerText = wingName.toUpperCase() + " SECTOR INTERFACE";
        this.switchScreen('puzzle-screen');
        this.buildConsoleNodesList();
        this.loadNextPuzzleSequence();
        this.startSessionTimerCountdown();
    },

    // ==========================================
    // 7. TIMER INTERACTION MACHINE CONTROL
    // ==========================================
    startSessionTimerCountdown() {
        clearInterval(GameState.timerInterval);
        let baseTime = 50; 
        if (GameState.currentDifficulty === 'medium') baseTime = 40;
        if (GameState.currentDifficulty === 'hard') baseTime = 30;
        if (GameState.currentDifficulty === 'expert') baseTime = 20;
        if (GameState.isDailyChallenge) baseTime = 45;

        GameState.timeLeft = baseTime;
        this.renderTimeStrings();

        GameState.timerInterval = setInterval(() => {
            GameState.timeLeft--;
            this.renderTimeStrings();

            if (GameState.timeLeft <= 0) {
                clearInterval(GameState.timerInterval);
                this.handlePuzzleFailureSequence(true); // timeout mode triggered
            }
        }, 1000);
    },

    renderTimeStrings() {
        const mins = String(Math.floor(GameState.timeLeft / 60)).padStart(2, '0');
        const secs = String(GameState.timeLeft % 60).padStart(2, '0');
        const formatted = `${mins}:${secs}`;
        
        document.getElementById('hud-timer-val').innerText = formatted;
        document.getElementById('puzzle-hud-timer').innerText = formatted;
    },

    // ==========================================
    // 8. PUZZLE FACTORY GENERATOR PIPELINE
    // ==========================================
    buildConsoleNodesList() {
        const container = document.getElementById('puzzle-progress-list');
        container.innerHTML = '';
        for (let i = 0; i < GameState.totalPuzzlesInWing; i++) {
            const node = document.createElement('div');
            node.className = `node-item ${i === 0 ? 'active' : 'locked'}`;
            node.id = `node-step-${i}`;
            node.innerHTML = `
                <div class="node-dot"></div>
                <span class="node-title">NODE BLOCK ${i + 1}</span>
            `;
            container.appendChild(node);
        }
    },

    loadNextPuzzleSequence() {
        this.updateHudMetrics();
        // UI steps styling updates
        for (let i = 0; i < GameState.totalPuzzlesInWing; i++) {
            const el = document.getElementById(`node-step-${i}`);
            if (el) {
                if (i < GameState.currentPuzzleIndex) {
                    el.className = "node-item completed";
                } else if (i === GameState.currentPuzzleIndex) {
                    el.className = "node-item active";
                } else {
                    el.className = "node-item locked";
                }
            }
        }

        document.getElementById('puzzle-index-indicator').innerText = `NODE ${GameState.currentPuzzleIndex + 1}/${GameState.totalPuzzlesInWing}`;
        const diffTag = document.getElementById('puzzle-difficulty-indicator');
        diffTag.innerText = GameState.currentDifficulty.toUpperCase();
        diffTag.className = `diff-tag ${GameState.currentDifficulty}`;

        // Select puzzle algorithmically from puzzle bank datasets
        const pool = PuzzleBank[GameState.activeWing][GameState.currentDifficulty] || PuzzleBank[GameState.activeWing]['easy'];
        // Pick pseudo-random or index-looped item element
        const puzzleTemplate = pool[GameState.currentPuzzleIndex % pool.length];
        
        // Deep copy puzzle template object array node values
        GameState.activePuzzle = { ...puzzleTemplate };

        document.getElementById('puzzle-title').innerText = GameState.activePuzzle.title;
        document.getElementById('puzzle-prompt-text').innerText = GameState.activePuzzle.prompt;

        // Render interactive area fields
        const workspace = document.getElementById('puzzle-interactive-area');
        workspace.innerHTML = '';

        if (GameState.activePuzzle.type === 'mcq') {
            const grid = document.createElement('div');
            grid.className = "mcq-grid-options";
            GameState.activePuzzle.choices.forEach(choice => {
                const optBtn = document.createElement('button');
                optBtn.className = "mcq-option-card";
                optBtn.innerText = choice;
                optBtn.addEventListener('click', () => {
                    grid.querySelectorAll('.mcq-option-card').forEach(b => b.classList.remove('selected'));
                    optBtn.classList.add('selected');
                });
                grid.appendChild(optBtn);
            });
            workspace.appendChild(grid);
        } else if (GameState.activePuzzle.type === 'input') {
            const inputField = document.createElement('input');
            inputField.type = "text";
            inputField.id = "puzzle-text-reply";
            inputField.placeholder = "Enter decrypted numeric value or formula keyword...";
            inputField.className = "puzzle-input-field";
            workspace.appendChild(inputField);
        }
        
        this.startSessionTimerCountdown();
    },

    logSystemTerminal(text, statusType = 'info') {
        const logs = document.getElementById('console-logs-div');
        const p = document.createElement('p');
        p.className = `system-log-line text-${statusType === 'error' ? 'danger' : 'cyan'}`;
        p.innerText = `[${new Date().toLocaleTimeString()}]: ${text}`;
        logs.appendChild(p);
        logs.scrollTop = logs.scrollHeight;
    },

    evaluatePuzzleSubmission() {
        let playerAnswer = "";
        
        if (GameState.activePuzzle.type === 'mcq') {
            const sel = document.querySelector('.mcq-option-card.selected');
            if (sel) playerAnswer = sel.innerText;
        } else if (GameState.activePuzzle.type === 'input') {
            const inputEl = document.getElementById('puzzle-text-reply');
            if (inputEl) playerAnswer = inputEl.value.trim().toLowerCase();
        }

        if (!playerAnswer) {
            this.logSystemTerminal("CRITICAL: Empty input array register matrix.", "error");
            return;
        }

        GameState.accuracyTracker.total++;
        const target = GameState.activePuzzle.answer.toLowerCase();
        
        if (playerAnswer.toLowerCase() === target) {
            this.handlePuzzleSuccessSequence();
        } else {
            this.handlePuzzleFailureSequence(false); // damaged mode
        }
    },

    handlePuzzleSuccessSequence() {
        AudioEngine.playSuccess();
        GameState.accuracyTracker.correct++;
        
        // Points dynamic modifier math formulas
        let multiplier = 1;
        if (GameState.currentDifficulty === 'medium') multiplier = 1.5;
        if (GameState.currentDifficulty === 'hard') multiplier = 2;
        if (GameState.currentDifficulty === 'expert') multiplier = 3;
        if (GameState.isDailyChallenge) multiplier = 5; // Triple baseline bonus configurations

        const pointsEarned = Math.floor(100 * GameState.combo * multiplier);
        GameState.score += pointsEarned;
        
        this.logSystemTerminal(`Bypass Node ${GameState.currentPuzzleIndex + 1} SUCCESS! Vector point metrics: +${pointsEarned}`, "success");
        this.triggerComboPopupAnimation(`+${pointsEarned} PTS`);

        GameState.combo++;
        GameState.currentPuzzleIndex++;

        // Unlock first badge logic
        if (!GameState.unlockedBadges.includes('b_first')) {
            this.awardBadgeIdentity('b_first');
        }

        if (GameState.currentPuzzleIndex >= GameState.totalPuzzlesInWing) {
            this.completeActiveWingSequence();
        } else {
            this.loadNextPuzzleSequence();
        }
    },

    handlePuzzleFailureSequence(isTimeout = false) {
        AudioEngine.playFailure();
        GameState.combo = 1; // Drop combination sequence metric integers
        
        const errorDesc = isTimeout ? "TIMED OUT" : "DECRYPTION ERROR";
        this.logSystemTerminal(`NODE INTERRUPT: ${errorDesc}. Anti-aliasing system tracking anomalies.`, "error");
        this.triggerComboPopupAnimation("COMBO RESET", true);

        if (GameState.currentDifficulty !== 'easy') {
            GameState.energy--;
        }

        this.updateHudMetrics();

        if (GameState.energy <= 0) {
            clearInterval(GameState.timerInterval);
            alert("FACILITY SECURITY COUNTER-MEASURES ACTIVATED. SYSTEM SHUTDOWN.");
            this.switchScreen('home-screen');
        } else {
            // Re-load or skip mechanism fallback
            this.loadNextPuzzleSequence();
        }
    },

    triggerComboPopupAnimation(txt, isDanger = false) {
        const pop = document.getElementById('combo-feedback');
        pop.innerText = txt;
        pop.className = isDanger ? "combo-anim-popup danger-popup active" : "combo-anim-popup active";
        setTimeout(() => pop.classList.remove('active'), 1100);
    },

    completeActiveWingSequence() {
        clearInterval(GameState.timerInterval);
        
        if (GameState.isDailyChallenge) {
            AudioEngine.playVictory();
            GameState.coins += 500;
            GameState.totalXp += 1500;
            StorageController.saveProfile();
            alert("DAILY PROTOCOL OVERRIDE COMPLETE. +500 Coins, +1500 XP granted!");
            this.switchScreen('home-screen');
            this.updateHomeStatsDisplay();
            return;
        }

        if (GameState.activeWing === 'physics') {
            this.physicsNodesCleared = GameState.totalPuzzlesInWing;
            this.awardBadgeIdentity('b_phys');
        } else {
            this.chemistryNodesCleared = GameState.totalPuzzlesInWing;
            this.awardBadgeIdentity('b_chem');
        }

        alert(`WING BYPASS PROTOCOL COMPLETE. You extracted the ${GameState.activeWing.toUpperCase()} node access token key.`);
        this.switchScreen('lobby-screen');
    },

    triggerEscapeVerification() {
        if (this.physicsNodesCleared >= GameState.totalPuzzlesInWing && this.chemistryNodesCleared >= GameState.totalPuzzlesInWing) {
            this.processVictoryEngineScreen();
        } else {
            this.pushTerminalTicker("DENIED: Both localized node access key modules are mandatory for manual override.");
            AudioEngine.playFailure();
        }
    },

    // ==========================================
    // 9. VICTORY & SUMMARY SCREENS RENDERER
    // ==========================================
    processVictoryEngineScreen() {
        clearInterval(GameState.timerInterval);
        AudioEngine.playVictory();

        // High accuracy flawless verification logic
        if (GameState.energy === (GameState.currentDifficulty === 'expert' ? 1 : 3) && GameState.currentDifficulty !== 'easy') {
            this.awardBadgeIdentity('b_perfect');
        }

        // Calculations final yields balances
        const xpEarned = Math.floor(GameState.score * 0.15);
        const coinsEarned = Math.floor(GameState.score * 0.25);

        GameState.totalXp += xpEarned;
        GameState.coins += coinsEarned;

        if (GameState.score > GameState.highScore) {
            GameState.highScore = GameState.score;
        }

        // Commit outputs into local persistent storage models
        this.writeScoreToLeaderboard(GameState.score, xpEarned);
        StorageController.saveProfile();

        // Update Document DOM text fields
        document.getElementById('v-score').innerText = GameState.score;
        document.getElementById('v-time').innerText = "SUCCESS ROUTE";
        document.getElementById('v-combo').innerText = "x" + GameState.combo;
        
        const pct = GameState.accuracyTracker.total > 0 ? Math.floor((GameState.accuracyTracker.correct / GameState.accuracyTracker.total) * 100) : 100;
        document.getElementById('v-accuracy').innerText = pct + "%";
        document.getElementById('v-xp').innerText = `+${xpEarned} XP`;
        document.getElementById('v-coins').innerText = `+${coinsEarned}`;

        // Dynamic ranking evaluation string formulas
        let rankStr = "JUNIOR LAB TECHNICIAN";
        if (GameState.score > 1200) rankStr = "FIELD RESEARCH SCIENTIST";
        if (GameState.score > 3000) rankStr = "CHIEF QUANTUM AUDITOR";
        document.getElementById('v-rank').innerText = rankStr;

        this.renderVictoryBadgesTray();
        this.switchScreen('victory-screen');
        this.renderVictoryMiniLeaderboard();
        this.updateHomeStatsDisplay();
    },

    awardBadgeIdentity(id) {
        if (!GameState.unlockedBadges.includes(id)) {
            GameState.unlockedBadges.push(id);
            StorageController.saveProfile();
        }
    },

    renderVictoryBadgesTray() {
        const container = document.getElementById('victory-badges-container');
        container.innerHTML = '';
        if (GameState.unlockedBadges.length === 0) {
            container.innerHTML = '<p class="setting-hint">No operational research marks unlocked yet.</p>';
            return;
        }

        AllBadges.forEach(badge => {
            if (GameState.unlockedBadges.includes(badge.id)) {
                const div = document.createElement('div');
                div.className = "badge-icon-card tooltip";
                div.innerHTML = `
                    <div class="badge-avatar">${badge.icon}</div>
                    <div class="badge-meta"><strong>${badge.title}</strong></div>
                `;
                container.appendChild(div);
            }
        });
    },

    renderBadgesGrid() {
        const list = document.getElementById('badges-grid-list');
        list.innerHTML = '';

        AllBadges.forEach(badge => {
            const has = GameState.unlockedBadges.includes(badge.id);
            const card = document.createElement('div');
            card.className = has ? "badge-row-item unlocked" : "badge-row-item locked";
            card.innerHTML = `
                <div class="b-avatar">${badge.icon}</div>
                <div class="b-details">
                    <div class="b-name">${badge.title}</div>
                    <div class="b-desc">${badge.desc}</div>
                </div>
                <div class="b-status-tag">${has ? 'UNLOCKED' : 'ENCRYPTED'}</div>
            `;
            list.appendChild(card);
        });
    },

    writeScoreToLeaderboard(finalScore, xpEarned) {
        let board = JSON.parse(localStorage.getItem('fsq_leaderboard')) || DefaultLeaderboard;
        const entry = {
            name: "Scientist_You",
            diff: GameState.currentDifficulty.toUpperCase(),
            xp: String(xpEarned),
            score: String(finalScore)
        };
        board.push(entry);
        // Sort numerical configurations downwards
        board.sort((a, b) => parseInt(b.score) - parseInt(a.score));
        // Cut trailing data array lists arrays
        if (board.length > 8) board = board.slice(0, 8);
        localStorage.setItem('fsq_leaderboard', JSON.stringify(board));
    },

    renderLeaderboardTable() {
        const tbody = document.getElementById('leaderboard-tbody');
        tbody.innerHTML = '';
        const board = JSON.parse(localStorage.getItem('fsq_leaderboard')) || DefaultLeaderboard;

        board.forEach((row, i) => {
            const tr = document.createElement('tr');
            tr.innerHTML = `
                <td><strong>#${i + 1}</strong></td>
                <td class="text-cyan">${row.name}</td>
                <td><span class="diff-tag ${row.diff.toLowerCase()}">${row.diff}</span></td>
                <td>${row.xp}</td>
                <td class="text-gold"><strong>${row.score}</strong></td>
            `;
            tbody.appendChild(tr);
        });
    },

    renderVictoryMiniLeaderboard() {
        const tbody = document.getElementById('victory-leaderboard-tbody');
        tbody.innerHTML = '';
        const board = JSON.parse(localStorage.getItem('fsq_leaderboard')) || DefaultLeaderboard;

        board.slice(0, 3).forEach((row, i) => {
            const tr = document.createElement('tr');
            tr.innerHTML = `
                <td>#${i + 1}</td>
                <td>${row.name}</td>
                <td class="text-gold">${row.score}</td>
            `;
            tbody.appendChild(tr);
        });
    },

    // ==========================================
    // 10. DAILY SYSTEM PARSER ACTIONS
    // ==========================================
    generateDailyChallengeNode() {
        const box = document.getElementById('daily-puzzle-box');
        box.innerHTML = `
            <div class="daily-preview-node">
                <span class="text-gold">CRITICAL NODE SYNC: STOICHIOMETRIC COMBUSTION</span>
                <p style="font-size: 13px; margin-top: 8px; color: var(--text-muted);">
                    Bypass this unique standalone system instance to secure custom data rewards. Single lifetime run configuration.
                </p>
            </div>
        `;
    },

    startDailyChallengeSession() {
        GameState.score = 0;
        GameState.combo = 1;
        GameState.energy = 1; // Strict survival configuration rules
        GameState.isDailyChallenge = true;
        GameState.activeWing = Math.random() > 0.5 ? 'physics' : 'chemistry';
        GameState.currentPuzzleIndex = 0;
        GameState.totalPuzzlesInWing = 1; // Single structural puzzle node challenge
        GameState.accuracyTracker = { correct: 0, total: 0 };

        document.getElementById('puzzle-room-title').innerText = "DAILY EMERGENCY MATRIX NODE";
        this.switchScreen('puzzle-screen');
        this.buildConsoleNodesList();
        
        // Manual loading dynamic puzzle injected directly override
        document.getElementById('puzzle-index-indicator').innerText = `CRITICAL DAILY NODE`;
        const diffTag = document.getElementById('puzzle-difficulty-indicator');
        diffTag.innerText = "EXPERT";
        diffTag.className = "diff-tag expert";

        GameState.activePuzzle = {
            id: 'daily_node_2026',
            type: 'mcq',
            title: 'Anharmonic Core Resonance',
            prompt: 'Under high atmospheric compression fields, an organic gas compound shifts its structural equilibrium. Identify the catalyst element required to force balance mechanics without triggering explosion vectors.',
            choices: ['Platinum Mesh Matrix', 'Liquid Xenon Isotope', 'Powdered Carbon Catalyst', 'Argon Plasma Stream'],
            answer: 'Platinum Mesh Matrix'
        };

        document.getElementById('puzzle-title').innerText = GameState.activePuzzle.title;
        document.getElementById('puzzle-prompt-text').innerText = GameState.activePuzzle.prompt;

        const workspace = document.getElementById('puzzle-interactive-area');
        workspace.innerHTML = '';
        const grid = document.createElement('div');
        grid.className = "mcq-grid-options";
        
        GameState.activePuzzle.choices.forEach(choice => {
            const optBtn = document.createElement('button');
            optBtn.className = "mcq-option-card";
            optBtn.innerText = choice;
            optBtn.addEventListener('click', () => {
                grid.querySelectorAll('.mcq-option-card').forEach(b => b.classList.remove('selected'));
                optBtn.classList.add('selected');
            });
            grid.appendChild(optBtn);
        });
        workspace.appendChild(grid);
        this.startSessionTimerCountdown();
    }
};

// Fire initial engines layout on context initialization parsing
document.addEventListener('DOMContentLoaded', () => {
    AppEngine.init();
});
