# neon-Citadel
A simple but fun tower dense style game 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Neon Citadel: Tower Defense</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&family=JetBrains+Mono:wght@400;700&display=swap');
        
        :root {
            --neon-blue: #00f2ff;
            --neon-purple: #bc13fe;
            --neon-red: #ff0055;
            --neon-gold: #facc15;
            --bg-deep: #020617;
        }

        body { 
            background-color: var(--bg-deep); 
            color: #94a3b8; 
            font-family: 'JetBrains Mono', monospace; 
            overflow: hidden; 
            margin: 0; 
            height: 100vh; 
        }

        h1, h2, h3, .font-orbitron { font-family: 'Orbitron', sans-serif; letter-spacing: 1px; }

        canvas { 
            background: radial-gradient(circle at center, #0f172a 0%, #020617 100%);
            border: 1px solid #1e293b; 
            cursor: crosshair; 
            box-shadow: 0 0 40px rgba(0,0,0,0.8);
        }

        .ui-panel { 
            background: rgba(2, 6, 23, 0.98); 
            backdrop-filter: blur(20px); 
            border-left: 1px solid #334155; 
        }

        .tower-card {
            background: linear-gradient(145deg, #0f172a, #020617);
            border: 1px solid #1e293b;
            transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .tower-card:hover:not(.locked) {
            border-color: var(--neon-blue);
            transform: scale(1.02);
            box-shadow: 0 0 15px rgba(0, 242, 255, 0.1);
        }

        .tower-card.selected { 
            border-color: var(--neon-blue); 
            background: rgba(0, 242, 255, 0.1);
            box-shadow: 0 0 20px rgba(0, 242, 255, 0.2);
        }

        .tab-btn {
            border-bottom: 2px solid transparent;
            transition: all 0.2s;
            opacity: 0.5;
        }
        .tab-btn.active {
            border-color: var(--neon-blue);
            color: var(--neon-blue);
            opacity: 1;
        }

        @keyframes scanline { 0% { top: -10%; } 100% { top: 110%; } }
        .scanline {
            position: absolute; width: 100%; height: 10px;
            background: linear-gradient(to bottom, transparent, rgba(0, 242, 255, 0.05), transparent);
            animation: scanline 8s linear infinite;
            pointer-events: none;
        }

        .custom-scrollbar::-webkit-scrollbar { width: 4px; }
        .custom-scrollbar::-webkit-scrollbar-thumb { background: #334155; }
        
        .glow-text {
            text-shadow: 0 0 10px rgba(0, 242, 255, 0.5);
        }
    </style>
</head>
<body class="flex h-screen" oncontextmenu="return false;">

    <div class="flex-grow flex flex-col items-center justify-center p-4 relative overflow-hidden bg-slate-950">
        <div class="scanline"></div>
        <div id="game-container" class="relative">
            <canvas id="gameCanvas"></canvas>
            
            <div class="absolute top-6 left-6 pointer-events-none select-none">
                <div class="text-3xl font-orbitron text-white flex items-baseline gap-3 glow-text">
                    WAVE <span id="wave-num" class="text-blue-400">0</span>
                </div>
                <div class="text-[10px] text-slate-500 font-bold uppercase tracking-widest mt-1">Sector <span id="sector-num">1</span> // Strategic Layer</div>
            </div>

            <div class="absolute top-6 right-6 text-right pointer-events-none select-none">
                <div class="text-2xl font-orbitron text-white">INTEGRITY: <span id="base-hp">100</span>%</div>
                <div id="speed-indicator" class="text-[10px] text-blue-400 font-bold uppercase mt-1">Simulation: 1.0x</div>
            </div>

            <div id="cancel-ui" class="hidden absolute bottom-6 left-1/2 -translate-x-1/2 pointer-events-none">
                <div class="bg-slate-900/90 backdrop-blur px-6 py-2 rounded-full border border-blue-500/50 text-[10px] font-orbitron text-blue-400 uppercase tracking-widest animate-bounce">
                    Right-Click: Cancel / Sell Tower
                </div>
            </div>

            <div id="msg-box" class="absolute inset-0 bg-slate-950/95 backdrop-blur-xl hidden flex flex-col items-center justify-center z-50">
                <div class="max-w-md w-full p-10 border border-blue-500/20 bg-slate-900 rounded-2xl text-center shadow-2xl">
                    <h2 id="msg-title" class="text-2xl font-orbitron mb-4 text-blue-400 uppercase tracking-tighter">DATA LINK ESTABLISHED</h2>
                    <div id="msg-body" class="mb-10 text-slate-400 text-sm leading-relaxed font-mono"></div>
                    <button onclick="closeMsgBox()" class="w-full py-4 bg-blue-600/10 border border-blue-500/50 text-blue-400 font-orbitron hover:bg-blue-600 hover:text-white transition-all uppercase text-xs rounded-lg">Acknowledge</button>
                </div>
            </div>
        </div>

        <div class="mt-6 flex gap-8 items-center bg-slate-900/50 p-3 px-6 rounded-xl border border-slate-800">
            <div class="flex flex-col">
                <span class="text-[8px] text-slate-500 uppercase font-bold">Time dilation</span>
                <button onclick="toggleSpeed()" class="text-xs font-orbitron text-blue-400 hover:text-white transition-colors">TOGGLE 1x/2x</button>
            </div>
            <div class="h-8 w-[1px] bg-slate-800"></div>
            <div class="flex flex-col">
                <span class="text-[8px] text-slate-500 uppercase font-bold">Interaction</span>
                <div class="text-[9px] text-slate-400 font-mono">L-Click: Build/Target | R-Click: Sell/Cancel</div>
            </div>
        </div>
    </div>

    <div class="ui-panel w-80 flex flex-col h-full border-l border-slate-800 shadow-2xl">
        <div class="p-6 space-y-6">
            <div class="flex justify-between items-center">
                <span class="text-[10px] text-blue-500 font-orbitron font-bold">CORE TERMINAL</span>
                <div class="flex gap-2">
                    <span class="text-[10px] bg-blue-500/10 text-blue-400 px-2 py-0.5 rounded border border-blue-500/20 font-bold">LVL <span id="stat-lvl">1</span></span>
                </div>
            </div>

            <div class="grid grid-cols-2 gap-4">
                <div class="bg-slate-900/80 p-3 rounded-lg border border-slate-800">
                    <span class="text-[8px] text-slate-500 uppercase block font-bold mb-1">Credits</span>
                    <span class="text-xl font-orbitron text-yellow-400 leading-none">$<span id="stat-gold">300</span></span>
                </div>
                <div class="bg-slate-900/80 p-3 rounded-lg border border-slate-800">
                    <span class="text-[8px] text-slate-500 uppercase block font-bold mb-1">Ether</span>
                    <span class="text-xl font-orbitron text-purple-400 leading-none">◈<span id="stat-ether">0</span></span>
                </div>
            </div>

            <div class="space-y-1">
                <div class="flex justify-between text-[8px] font-bold uppercase">
                    <span class="text-slate-500">Processing Power</span>
                    <span class="text-blue-400"><span id="stat-exp-val">0</span> / <span id="stat-exp-max">100</span></span>
                </div>
                <div class="w-full bg-slate-800 h-1.5 rounded-full overflow-hidden">
                    <div id="exp-bar" class="h-full bg-blue-500 shadow-[0_0_10px_rgba(59,130,246,0.5)] transition-all duration-500" style="width: 0%"></div>
                </div>
            </div>
        </div>

        <div class="flex border-b border-slate-800 px-6">
            <button onclick="switchTab('shop')" id="tab-shop" class="tab-btn active px-4 py-3 text-[10px] font-bold uppercase tracking-widest">Arsenal</button>
            <button onclick="switchTab('research')" id="tab-research" class="tab-btn px-4 py-3 text-[10px] font-bold uppercase tracking-widest">Research</button>
        </div>

        <div id="side-content" class="flex-grow overflow-y-auto custom-scrollbar">
            <div id="view-shop" class="p-6 space-y-4">
                <div id="tower-list" class="space-y-3"></div>
            </div>
            <div id="view-research" class="p-6 space-y-4 hidden">
                <div id="research-list" class="space-y-3"></div>
            </div>
            <div id="view-upgrade" class="p-6 hidden animate-in slide-in-from-right duration-300">
                <button onclick="cancelSelection()" class="text-[9px] text-slate-500 mb-6 flex items-center gap-2 hover:text-white uppercase font-bold transition-colors">
                    <svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path d="M15 19l-7-7 7-7" stroke-linecap="round" stroke-linejoin="round" stroke-width="2"/></svg>
                    Return to Terminal
                </button>
                <div id="upgrade-content"></div>
            </div>
        </div>

        <div class="p-6 border-t border-slate-800 bg-slate-900/40">
            <button id="start-btn" onclick="startWave()" class="group relative w-full py-5 bg-emerald-600/10 border border-emerald-500/50 text-emerald-500 hover:bg-emerald-500 hover:text-white font-orbitron text-xs transition-all tracking-[0.2em] uppercase rounded-lg overflow-hidden">
                <span class="relative z-10">Initialize Wave</span>
                <div class="absolute inset-0 bg-emerald-500 translate-y-full group-hover:translate-y-0 transition-transform duration-300"></div>
            </button>
        </div>
    </div>

    <script>
        const TILE_SIZE = 50;
        const GRID_WIDTH = 12;
        const GRID_HEIGHT = 10;
        const CANVAS_WIDTH = TILE_SIZE * GRID_WIDTH;
        const CANVAS_HEIGHT = TILE_SIZE * GRID_HEIGHT;
        const COLORS = { blue: '#00f2ff', purple: '#bc13fe', red: '#ff0055', yellow: '#facc15', green: '#10b981', orange: '#f97316' };

        const TOWER_TYPES = {
            basic: { id: 'basic', name: 'Pulsar', color: COLORS.blue, cost: 85, damage: 16, range: 160, fireRate: 700, critChance: 0.05, lvlReq: 1, desc: 'Standard plasma discharge unit.', ability: { name: 'Overdrive', desc: 'Double fire rate for 5s.', cd: 15000 } },
            mine: { id: 'mine', name: 'Extractor', color: COLORS.purple, cost: 185, yield: 8, fireRate: 7000, lvlReq: 2, desc: 'Harvests Ether from grid nodes.', ability: { name: 'Purify', desc: 'Instant +20 Ether.', cd: 25000 } },
            inferno: { id: 'inferno', name: 'Inferno', color: COLORS.orange, cost: 435, damage: 4, range: 130, fireRate: 100, lvlReq: 4, isBeam: true, desc: 'Melts armor with thermal rays.', ability: { name: 'Supernova', desc: 'Massive blast around tower.', cd: 20000 } },
            nova: { id: 'nova', name: 'Singularity', color: '#8b5cf6', cost: 735, damage: 60, range: 180, fireRate: 2500, lvlReq: 7, isPull: true, desc: 'Gravity well that slows enemies.', ability: { name: 'Event Horizon', desc: 'Freeze all enemies in range.', cd: 30000 } },
            sniper: { id: 'sniper', name: 'Railgun', color: COLORS.red, cost: 1185, damage: 400, range: 500, fireRate: 4000, critChance: 0.15, lvlReq: 10, desc: 'High-velocity magnetic shells.', ability: { name: 'Apex Predator', desc: 'Instant kill target (non-boss).', cd: 40000 } }
        };

        const RESEARCH_TECH = [
            { id: 'bounty', name: 'Combat Bounty', desc: 'Earn +3 Credits per kill.', cost: 250, ether: 10, bonus: 3, count: 0 },
            { id: 'shield', name: 'Hardened Shell', desc: '+25 Citadel Integrity.', cost: 350, ether: 15, bonus: 25, count: 0 },
            { id: 'mastery', name: 'Weapon Systems', desc: '+8% Global Damage.', cost: 500, ether: 20, bonus: 0.08, count: 0 }
        ];

        const ENEMY_TYPES = {
            drone: { hp: 45, speed: 0.065, gold: 6, exp: 15, ether: 0, color: COLORS.red, size: 8 },
            tank: { hp: 220, speed: 0.035, gold: 20, exp: 35, ether: 4, color: '#64748b', size: 14 },
            specter: { hp: 120, speed: 0.09, gold: 15, exp: 25, ether: 2, color: '#94a3b8', size: 10, cloak: true },
            dragon: { hp: 2000, speed: 0.045, gold: 250, exp: 500, ether: 50, color: COLORS.yellow, size: 28, boss: true }
        };

        let state = {
            gold: 350, ether: 0, exp: 0, level: 1, nextExp: 100, hp: 100, maxHp: 100, sector: 1,
            wave: 0, inWave: false, towers: [], enemies: [], projectiles: [], floatingTexts: [],
            grid: Array(GRID_HEIGHT).fill().map(() => Array(GRID_WIDTH).fill(0)),
            path: [], selectedType: null, activeTower: null, forcedTarget: null,
            mouseX: 0, mouseY: 0, lastFrame: 0, timeScale: 1, particles: [], spawningDone: false,
            bgParticles: []
        };

        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        canvas.width = CANVAS_WIDTH;
        canvas.height = CANVAS_HEIGHT;

        function init() {
            generateMap();
            for(let i=0; i<30; i++) state.bgParticles.push({x:Math.random()*CANVAS_WIDTH, y:Math.random()*CANVAS_HEIGHT, s:Math.random()*2, v:Math.random()*0.05});
            renderShop();
            renderResearch();
            requestAnimationFrame(gameLoop);
            canvas.addEventListener('mousemove', e => {
                const rect = canvas.getBoundingClientRect();
                state.mouseX = (e.clientX - rect.left) * (canvas.width / rect.width);
                state.mouseY = (e.clientY - rect.top) * (canvas.height / rect.height);
            });
            canvas.addEventListener('mousedown', handleCanvasClick);
            canvas.addEventListener('contextmenu', e => { e.preventDefault(); handleRightClick(); });
            updateUI();
        }

        function generateMap() {
            state.grid = Array(GRID_HEIGHT).fill().map(() => Array(GRID_WIDTH).fill(0));
            if (state.sector % 2 === 1) { state.path = [{x:0, y:5}, {x:4, y:5}, {x:4, y:2}, {x:8, y:2}, {x:8, y:7}, {x:12, y:7}]; } 
            else { state.path = [{x:0, y:2}, {x:3, y:2}, {x:3, y:8}, {x:9, y:8}, {x:9, y:4}, {x:12, y:4}]; }
            state.path.forEach((p, i) => {
                if (i < state.path.length - 1) {
                    let cX = p.x, cY = p.y, n = state.path[i+1];
                    while (cX !== n.x || cY !== n.y) { state.grid[cY][cX] = 1; if (cX < n.x) cX++; else if (cX > n.x) cX--; else if (cY < n.y) cY++; else if (cY > n.y) cY--; }
                    state.grid[n.y][n.x] = 1;
                }
            });
        }

        function handleRightClick() {
            if (state.selectedType) { cancelSelection(); return; }
            const gx = Math.floor(state.mouseX / TILE_SIZE), gy = Math.floor(state.mouseY / TILE_SIZE);
            if (state.grid[gy]?.[gx] === 2) {
                const towerIdx = state.towers.findIndex(t => t.gx === gx && t.gy === gy);
                if (towerIdx !== -1) {
                    const t = state.towers[towerIdx];
                    state.gold += Math.floor(t.type.cost * 0.7);
                    state.grid[gy][gx] = 0;
                    state.towers.splice(towerIdx, 1);
                    spawnExplosion(t.x, t.y, '#fff');
                    addFloatingText(t.x, t.y, `+$${Math.floor(t.type.cost * 0.7)}`, COLORS.green);
                    cancelSelection();
                }
            } else { cancelSelection(); }
        }

        function cancelSelection() {
            state.selectedType = null; state.activeTower = null;
            document.getElementById('cancel-ui').classList.add('hidden');
            renderShop(); switchTab('shop');
        }

        function toggleSpeed() { state.timeScale = state.timeScale === 1 ? 2 : 1; document.getElementById('speed-indicator').innerText = `Simulation: ${state.timeScale.toFixed(1)}x`; }

        function switchTab(t) {
            document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
            document.getElementById('view-shop').classList.add('hidden');
            document.getElementById('view-research').classList.add('hidden');
            document.getElementById('view-upgrade').classList.add('hidden');
            if (t === 'shop') { document.getElementById('view-shop').classList.remove('hidden'); document.getElementById('tab-shop').classList.add('active'); }
            if (t === 'research') { document.getElementById('view-research').classList.remove('hidden'); document.getElementById('tab-research').classList.add('active'); }
            if (t === 'upgrade') { document.getElementById('view-upgrade').classList.remove('hidden'); }
        }

        function gameLoop(t) {
            const dt = (t - state.lastFrame) * state.timeScale;
            state.lastFrame = t;
            if (dt < 200) { update(dt); draw(); }
            requestAnimationFrame(gameLoop);
        }

        function update(dt) {
            state.bgParticles.forEach(p => { p.y += p.v * dt; if(p.y > CANVAS_HEIGHT) p.y = -5; });
            if (state.inWave) {
                for (let i = state.enemies.length - 1; i >= 0; i--) {
                    const e = state.enemies[i]; e.update(dt);
                    if (e.reached) { state.hp -= e.boss ? 50 : 10; state.enemies.splice(i, 1); if (state.forcedTarget === e) state.forcedTarget = null; checkGameOver(); } 
                    else if (e.hp <= 0) { state.gold += e.gold + (RESEARCH_TECH[0].bonus * RESEARCH_TECH[0].count); state.ether += e.ether; addExp(e.exp); state.enemies.splice(i, 1); if (state.forcedTarget === e) state.forcedTarget = null; spawnExplosion(e.x, e.y, e.color); }
                }
                if (state.enemies.length === 0 && state.spawningDone) endWave();
            }
            state.towers.forEach(t => t.update(dt, state.enemies));
            for (let i = state.projectiles.length - 1; i >= 0; i--) { const p = state.projectiles[i]; p.update(dt); if (p.hit || p.off) state.projectiles.splice(i, 1); }
            for (let i = state.floatingTexts.length - 1; i >= 0; i--) { const ft = state.floatingTexts[i]; ft.y -= 0.05 * dt; ft.life -= dt; if (ft.life <= 0) state.floatingTexts.splice(i, 1); }
            for (let i = state.particles.length - 1; i >= 0; i--) { state.particles[i].update(dt); if (state.particles[i].life <= 0) state.particles.splice(i, 1); }
            updateUI();
        }

        class Enemy {
            constructor(wave, typeKey) {
                const base = ENEMY_TYPES[typeKey]; this.type = typeKey; this.max = base.hp * (1 + wave * 0.15); this.hp = this.max; this.speed = base.speed; this.pIdx = 0;
                this.x = state.path[0].x * TILE_SIZE + 25; this.y = state.path[0].y * TILE_SIZE + 25; this.gold = base.gold; this.ether = base.ether; this.exp = base.exp;
                this.size = base.size; this.color = base.color; this.boss = base.boss || false; this.cloak = base.cloak || false; this.flash = 0; this.slowTimer = 0; this.frozenTimer = 0;
            }
            update(dt) {
                if (this.flash > 0) this.flash -= dt; if (this.slowTimer > 0) this.slowTimer -= dt; if (this.frozenTimer > 0) { this.frozenTimer -= dt; return; }
                const tar = state.path[this.pIdx+1]; if (!tar) { this.reached = true; return; }
                const tx = tar.x * TILE_SIZE + 25, ty = tar.y * TILE_SIZE + 25; const dx = tx - this.x, dy = ty - this.y, d = Math.sqrt(dx*dx + dy*dy);
                let curSpeed = this.speed; if (this.slowTimer > 0) curSpeed *= 0.5; const m = curSpeed * dt;
                if (d < m) { this.x = tx; this.y = ty; this.pIdx++; } else { this.x += (dx/d)*m; this.y += (dy/d)*m; }
            }
            draw() {
                ctx.save(); ctx.translate(this.x, this.y);
                if (state.forcedTarget === this) { ctx.strokeStyle = '#fff'; ctx.lineWidth = 1; ctx.setLineDash([4, 4]); ctx.strokeRect(-this.size-6, -this.size-6, this.size*2+12, this.size*2+12); ctx.setLineDash([]); }
                ctx.globalAlpha = this.cloak ? 0.4 : 1.0; ctx.fillStyle = this.flash > 0 ? '#fff' : this.color;
                if (this.frozenTimer > 0) { ctx.fillStyle = COLORS.blue; ctx.shadowBlur = 10; ctx.shadowColor = COLORS.blue; }
                ctx.beginPath(); if (this.boss) { ctx.moveTo(0, -this.size); ctx.lineTo(this.size, 0); ctx.lineTo(0, this.size); ctx.lineTo(-this.size, 0); ctx.fill(); } else { ctx.arc(0, 0, this.size, 0, Math.PI*2); ctx.fill(); }
                ctx.globalAlpha = 1.0; ctx.fillStyle = '#1e293b'; ctx.fillRect(-12, -this.size-12, 24, 3); ctx.fillStyle = this.frozenTimer > 0 ? COLORS.blue : COLORS.green; ctx.fillRect(-12, -this.size-12, 24*(this.hp/this.max), 3); ctx.restore();
            }
        }

        class Tower {
            constructor(gx, gy, type) { this.gx = gx; this.gy = gy; this.x = gx * TILE_SIZE + 25; this.y = gy * TILE_SIZE + 25; this.type = JSON.parse(JSON.stringify(type)); this.cd = 0; this.rot = 0; this.lvls = { dmg: 1, range: 1, speed: 1, crit: 1, yield: 1 }; this.rank = 1; this.abilityCD = 0; this.activeEffectTimer = 0; }
            update(dt, enemies) {
                if (this.cd > 0) this.cd -= dt; if (this.abilityCD > 0) this.abilityCD -= dt; if (this.activeEffectTimer > 0) this.activeEffectTimer -= dt;
                if (this.type.id === 'mine') { if (this.cd <= 0) { state.ether += this.type.yield; this.cd = this.type.fireRate; addFloatingText(this.x, this.y - 20, `+${this.type.yield} E`, COLORS.purple); } return; }
                let tar = null; const dsq = (e) => (e.x-this.x)**2 + (e.y-this.y)**2; const rngSq = this.type.range**2;
                if (state.forcedTarget && dsq(state.forcedTarget) <= rngSq) tar = state.forcedTarget; else tar = enemies.find(e => dsq(e) <= rngSq);
                if (tar) {
                    this.rot = Math.atan2(tar.y-this.y, tar.x-this.x); const mastery = RESEARCH_TECH[2].bonus * RESEARCH_TECH[2].count; let actualDmg = this.type.damage * (1 + mastery);
                    let fireRateMod = (this.type.id === 'basic' && this.activeEffectTimer > 0) ? 2.0 : 1.0;
                    if (this.type.isPull) { enemies.forEach(e => { if (dsq(e) <= rngSq) { e.hp -= actualDmg * (dt/1000); e.slowTimer = 200; const ang = Math.atan2(this.y-e.y, this.x-e.x); e.x += Math.cos(ang) * 0.4; e.y += Math.sin(ang) * 0.4; } }); } 
                    else if (this.type.isBeam) { tar.hp -= actualDmg * (dt/100); tar.flash = 50; } 
                    else if (this.cd <= 0) { state.projectiles.push(new Projectile(this.x, this.y, tar, this.type, actualDmg)); this.cd = this.type.fireRate / fireRateMod; }
                }
            }
            useAbility() {
                if (this.abilityCD > 0) return; this.abilityCD = this.type.ability.cd;
                if (this.type.id === 'basic') { this.activeEffectTimer = 5000; addFloatingText(this.x, this.y - 20, "OVERDRIVE", COLORS.blue, true); } 
                else if (this.type.id === 'mine') { state.ether += 20; addFloatingText(this.x, this.y - 20, "+20 ETHER", COLORS.purple, true); } 
                else if (this.type.id === 'inferno') { state.enemies.forEach(e => { const d = Math.sqrt((e.x-this.x)**2 + (e.y-this.y)**2); if (d < 150) { e.hp -= 300; spawnExplosion(e.x, e.y, COLORS.orange); } }); addFloatingText(this.x, this.y - 20, "SUPERNOVA", COLORS.orange, true); } 
                else if (this.type.id === 'nova') { state.enemies.forEach(e => { const d = Math.sqrt((e.x-this.x)**2 + (e.y-this.y)**2); if (d <= this.type.range) e.frozenTimer = 3000; }); addFloatingText(this.x, this.y - 20, "STASIS", COLORS.purple, true); } 
                else if (this.type.id === 'sniper') { const tar = state.enemies.find(e => !e.boss && Math.sqrt((e.x-this.x)**2 + (e.y-this.y)**2) <= this.type.range); if (tar) { tar.hp = 0; addFloatingText(tar.x, tar.y, "EXECUTED", COLORS.red, true); } }
                renderUpgrade();
            }
            draw() {
                ctx.save(); ctx.translate(this.x, this.y); const isSelected = state.activeTower === this;
                ctx.fillStyle = '#0f172a'; ctx.strokeStyle = isSelected ? COLORS.blue : '#1e293b'; ctx.lineWidth = isSelected ? 3 : 1;
                ctx.beginPath(); ctx.roundRect(-22, -22, 44, 44, 6); ctx.fill(); ctx.stroke();
                if (this.activeEffectTimer > 0) { ctx.strokeStyle = COLORS.blue; ctx.lineWidth = 2; ctx.strokeRect(-25, -25, 50, 50); }
                ctx.rotate(this.rot); ctx.fillStyle = '#475569';
                if (this.type.id === 'basic') { ctx.fillRect(-5, -7, 30, 14); ctx.fillStyle = this.type.color; ctx.fillRect(15, -7, 10, 14); } 
                else if (this.type.id === 'mine') { ctx.rotate(-this.rot); ctx.fillStyle = this.type.color; ctx.beginPath(); ctx.moveTo(0, -18); ctx.lineTo(14, 14); ctx.lineTo(-14, 14); ctx.fill(); } 
                else if (this.type.id === 'inferno') { ctx.fillRect(0, -10, 24, 20); ctx.fillStyle = COLORS.orange; ctx.fillRect(18, -12, 12, 24); } 
                else if (this.type.id === 'nova') { ctx.fillStyle = this.type.color; ctx.beginPath(); ctx.arc(0, 0, 14, 0, Math.PI*2); ctx.fill(); ctx.strokeStyle = '#fff'; ctx.lineWidth = 1; ctx.stroke(); } 
                else if (this.type.id === 'sniper') { ctx.fillRect(-15, -6, 55, 12); ctx.fillStyle = this.type.color; ctx.fillRect(30, -8, 15, 16); }
                ctx.restore();
            }
        }

        class Projectile {
            constructor(x, y, t, tw, dmg) { this.x = x; this.y = y; this.tar = t; this.tw = tw; this.dmg = dmg; this.speed = tw.id === 'sniper' ? 1.8 : 0.9; this.hit = false; }
            update(dt) {
                const dx = this.tar.x-this.x, dy = this.tar.y-this.y, d = Math.sqrt(dx*dx+dy*dy);
                if (d < 15) { this.hit = true; let isCrit = Math.random() < this.tw.critChance; let finalDmg = isCrit ? this.dmg * 2 : this.dmg; this.tar.hp -= finalDmg; this.tar.flash = 100; addFloatingText(this.tar.x, this.tar.y, Math.floor(finalDmg).toString(), isCrit ? COLORS.yellow : '#fff', isCrit); } 
                else { const m = this.speed * dt; this.x += (dx/d)*m; this.y += (dy/d)*m; }
            }
            draw() { ctx.fillStyle = this.tw.color; ctx.shadowBlur = 5; ctx.shadowColor = this.tw.color; ctx.beginPath(); ctx.arc(this.x, this.y, 4, 0, Math.PI*2); ctx.fill(); ctx.shadowBlur = 0; }
        }

        class Particle { constructor(x, y, color) { this.x = x; this.y = y; this.color = color; this.vx = (Math.random() - 0.5) * 5; this.vy = (Math.random() - 0.5) * 5; this.life = 800; } update(dt) { this.x += this.vx; this.y += this.vy; this.life -= dt; } draw() { ctx.globalAlpha = this.life/800; ctx.fillStyle = this.color; ctx.fillRect(this.x, this.y, 3, 3); ctx.globalAlpha = 1; } }
        function spawnExplosion(x, y, color) { for (let i = 0; i < 10; i++) state.particles.push(new Particle(x, y, color)); }

        function renderShop() {
            const list = document.getElementById('tower-list'); list.innerHTML = '';
            Object.values(TOWER_TYPES).forEach(t => {
                const locked = state.level < t.lvlReq; const isSelected = state.selectedType?.id === t.id;
                const card = document.createElement('div'); card.className = `tower-card p-4 rounded-xl cursor-pointer ${locked ? 'opacity-30 pointer-events-none' : ''} ${isSelected ? 'selected' : ''}`;
                card.innerHTML = `<div class="flex justify-between items-center mb-1"><span class="text-[10px] font-orbitron text-white uppercase font-bold">${t.name}</span><span class="text-[9px] text-yellow-500 font-orbitron font-bold">$${t.cost}</span></div><p class="text-[8px] text-slate-500 mb-3">${t.desc}</p><div class="flex gap-2">${t.damage ? `<span class="stat-badge bg-slate-800 text-slate-400 px-1.5 py-0.5 rounded text-[7px] uppercase">Dmg ${t.damage}</span>` : ''}<span class="stat-badge bg-slate-800 text-slate-400 px-1.5 py-0.5 rounded text-[7px] uppercase">Rng ${t.range}</span></div>${locked ? `<div class="mt-2 text-[7px] text-red-400 font-bold">LOCKED: LVL ${t.lvlReq}</div>` : ''}`;
                card.onclick = (e) => { e.stopPropagation(); if (isSelected) cancelSelection(); else { state.selectedType = t; state.activeTower = null; document.getElementById('cancel-ui').classList.remove('hidden'); renderShop(); } };
                list.appendChild(card);
            });
        }

        function renderResearch() {
            const list = document.getElementById('research-list'); list.innerHTML = '';
            RESEARCH_TECH.forEach(r => {
                const card = document.createElement('div'); card.className = "p-4 rounded-xl bg-slate-900 border border-slate-800 hover:border-blue-500/50 transition-all";
                card.innerHTML = `<div class="flex justify-between items-center mb-2"><span class="text-[9px] font-orbitron text-white uppercase font-bold">${r.name}</span><span class="text-[8px] text-blue-400">Rank ${r.count}</span></div><p class="text-[8px] text-slate-500 mb-4">${r.desc}</p><button onclick="buyResearch('${r.id}')" class="w-full py-2 bg-blue-600/10 border border-blue-500/30 text-blue-400 text-[8px] font-orbitron hover:bg-blue-600 hover:text-white transition-all uppercase rounded-lg">Upgrade ($${r.cost} | ◈${r.ether})</button>`;
                list.appendChild(card);
            });
        }

        window.buyResearch = (id) => {
            const r = RESEARCH_TECH.find(tech => tech.id === id);
            if (state.gold >= r.cost && state.ether >= r.ether) { state.gold -= r.cost; state.ether -= r.ether; r.count++; if (id === 'shield') { state.maxHp += r.bonus; state.hp += r.bonus; } r.cost = Math.floor(r.cost * 1.5); r.ether = Math.floor(r.ether * 1.6); renderResearch(); updateUI(); }
        };

        function renderUpgrade() {
            switchTab('upgrade'); const t = state.activeTower; const container = document.getElementById('upgrade-content');
            const onCD = t.abilityCD > 0;
            container.innerHTML = `
                <div class="mb-6 p-4 bg-slate-900 rounded-xl border border-slate-800">
                    <div class="flex justify-between items-start mb-2"><h3 class="text-lg font-orbitron text-white leading-tight">${t.type.name.toUpperCase()}</h3><span class="text-[8px] bg-blue-500 text-white px-1.5 py-0.5 rounded font-bold">RANK ${t.rank}</span></div>
                    <div class="grid grid-cols-2 gap-3 mt-4">
                        <div class="bg-black/40 p-2 rounded-lg border border-slate-800 text-[8px] text-slate-500 font-bold">DAMAGE<br><span class="text-white text-[10px]">${Math.floor(t.type.damage)}</span></div>
                        <div class="bg-black/40 p-2 rounded-lg border border-slate-800 text-[8px] text-slate-500 font-bold">RANGE<br><span class="text-white text-[10px]">${Math.floor(t.type.range)}</span></div>
                        <div class="bg-black/40 p-2 rounded-lg border border-slate-800 text-[8px] text-slate-500 font-bold">SPEED<br><span class="text-white text-[10px]">${(1000/t.type.fireRate).toFixed(1)}/s</span></div>
                        <div class="bg-black/40 p-2 rounded-lg border border-slate-800 text-[8px] text-slate-500 font-bold">CRIT<br><span class="text-white text-[10px]">${(t.type.critChance*100).toFixed(1)}%</span></div>
                    </div>
                </div>
                <div class="mb-6"><span class="text-[9px] text-slate-500 uppercase font-bold block mb-3">Module Upgrades</span><div id="upgrade-options" class="space-y-3"></div></div>
                <div><span class="text-[9px] text-slate-500 uppercase font-bold block mb-3">Active Ability</span>
                <div class="p-4 bg-slate-900 border border-slate-800 rounded-xl">
                    <div class="flex justify-between items-center mb-1"><span class="text-[10px] font-orbitron text-white uppercase">${t.type.ability.name}</span><span class="text-[8px] text-slate-500 font-bold uppercase">${onCD ? Math.ceil(t.abilityCD/1000)+'s' : 'READY'}</span></div>
                    <p class="text-[8px] text-slate-500 mb-3">${t.type.ability.desc}</p>
                    <button onclick="triggerTowerAbility()" ${onCD ? 'disabled' : ''} class="w-full py-2 rounded-lg border ${onCD ? 'border-slate-800 text-slate-600' : 'border-blue-500 text-blue-400 hover:bg-blue-500 hover:text-white'} text-[8px] font-orbitron transition-all uppercase">ACTIVATE</button>
                </div></div>
            `;
            const options = document.getElementById('upgrade-options');
            [{k:'damage', n:'Lethality', v:t.lvls.dmg}, {k:'range', n:'Optics', v:t.lvls.range}, {k:'fireRate', n:'Cooling', v:t.lvls.speed}].forEach(u => {
                const cg = 100 * u.v; const ce = 5 * u.v; const btn = document.createElement('div'); btn.className = "bg-slate-900 border border-slate-800 p-3 rounded-xl";
                btn.innerHTML = `<div class="flex justify-between items-center text-[9px] mb-2 font-bold uppercase"><span class="text-slate-300">${u.n} v${u.v}</span><span class="text-yellow-500">$${cg} | ◈${ce}</span></div><button onclick="upgradeTower('${u.k}', ${cg}, ${ce})" class="w-full py-2 bg-emerald-600/10 border border-emerald-500/30 text-emerald-400 text-[8px] font-orbitron hover:bg-emerald-600 hover:text-white transition-all rounded-lg uppercase">UPGRADE</button>`;
                options.appendChild(btn);
            });
        }

        window.triggerTowerAbility = () => { if (state.activeTower) state.activeTower.useAbility(); };
        window.upgradeTower = (k, cg, ce) => { if (state.gold >= cg && state.ether >= ce) { state.gold -= cg; state.ether -= ce; const t = state.activeTower; if (k === 'damage') t.type.damage *= 1.35; else if (k === 'range') t.type.range *= 1.15; else if (k === 'fireRate') t.type.fireRate *= 0.82; t.lvls[k === 'fireRate' ? 'speed' : (k === 'damage' ? 'dmg' : 'range')]++; t.rank++; renderUpgrade(); updateUI(); } };

        function handleCanvasClick() {
            const gx = Math.floor(state.mouseX / TILE_SIZE), gy = Math.floor(state.mouseY / TILE_SIZE); const hitEnemy = state.enemies.find(en => Math.sqrt((en.x-state.mouseX)**2 + (en.y-state.mouseY)**2) < en.size + 15);
            if (hitEnemy) { state.forcedTarget = hitEnemy; return; }
            if (state.grid[gy]?.[gx] === 2) { state.activeTower = state.towers.find(t => t.gx === gx && t.gy === gy); state.selectedType = null; renderUpgrade(); return; }
            if (state.selectedType && state.grid[gy]?.[gx] === 0) { if (state.gold >= state.selectedType.cost) { state.gold -= state.selectedType.cost; state.towers.push(new Tower(gx, gy, state.selectedType)); state.grid[gy][gx] = 2; updateUI(); } return; }
            if (state.selectedType || state.activeTower) cancelSelection();
        }

        function startWave() {
            if (state.inWave) return; state.wave++; state.inWave = true; state.spawningDone = false; let count = 5 + Math.floor(state.wave * 1.6); let spawned = 0;
            const iv = setInterval(() => {
                let type = 'drone'; if (state.wave % 10 === 0 && spawned === 0) type = 'dragon'; else if (state.wave > 4 && Math.random() < 0.25) type = 'tank'; else if (state.wave > 8 && Math.random() < 0.15) type = 'specter'; state.enemies.push(new Enemy(state.wave, type));
                if (++spawned >= count) { clearInterval(iv); state.spawningDone = true; }
            }, 1000 / state.timeScale);
            document.getElementById('start-btn').disabled = true;
        }

        function endWave() {
            state.inWave = false; const bonus = 50 + (state.wave * 12); state.gold += bonus; addExp(40); document.getElementById('start-btn').disabled = false;
            if (state.wave % 10 === 0) { state.sector++; showMsgBox("Sector Shift Detected", `Structural integrity failing. Retracting to Sector ${state.sector}.<br><br><strong>Refund protocols:</strong> 75% tower salvage granted.`); state.towers.forEach(t => state.gold += Math.floor(t.type.cost * 0.75)); state.towers = []; generateMap(); } 
            else { showMsgBox("Wave Neutralized", `Wave ${state.wave} hostiles purged.<br>Logistic bonus: <span class="text-yellow-400">+$${bonus} Credits</span>.`); }
        }

        function addExp(a) { state.exp += a; if (state.exp >= state.nextExp) { state.level++; state.exp -= state.nextExp; state.nextExp = Math.floor(state.nextExp*1.45); renderShop(); } }

        function updateUI() {
            document.getElementById('stat-gold').innerText = state.gold; document.getElementById('stat-ether').innerText = state.ether; document.getElementById('exp-bar').style.width = `${(state.exp/state.nextExp)*100}%`; document.getElementById('stat-exp-val').innerText = state.exp; document.getElementById('stat-exp-max').innerText = state.nextExp; document.getElementById('stat-lvl').innerText = state.level;
            document.getElementById('base-hp').innerText = Math.max(0, Math.floor((state.hp/state.maxHp)*100)); document.getElementById('wave-num').innerText = state.wave; document.getElementById('sector-num').innerText = state.sector;
        }

        function addFloatingText(x, y, text, color, isCrit = false) { state.floatingTexts.push({ x, y, text, color, life: 1000, maxLife: 1000, isCrit }); }

        function draw() {
            ctx.clearRect(0, 0, CANVAS_WIDTH, CANVAS_HEIGHT);
            state.bgParticles.forEach(p => { ctx.fillStyle = 'rgba(255,255,255,0.1)'; ctx.fillRect(p.x, p.y, p.s, p.s); });
            ctx.strokeStyle = 'rgba(0, 242, 255, 0.04)'; ctx.lineWidth = 1;
            for(let i=0; i<=GRID_WIDTH; i++) { ctx.beginPath(); ctx.moveTo(i*TILE_SIZE, 0); ctx.lineTo(i*TILE_SIZE, CANVAS_HEIGHT); ctx.stroke(); }
            for(let j=0; j<=GRID_HEIGHT; j++) { ctx.beginPath(); ctx.moveTo(0, j*TILE_SIZE); ctx.lineTo(CANVAS_WIDTH, j*TILE_SIZE); ctx.stroke(); }
            ctx.strokeStyle = '#020617'; ctx.lineWidth = TILE_SIZE + 4; ctx.lineCap = 'round'; ctx.lineJoin = 'round'; ctx.beginPath(); state.path.forEach((p,i) => { const px = p.x*TILE_SIZE+25, py = p.y*TILE_SIZE+25; if(i===0) ctx.moveTo(px,py); else ctx.lineTo(px,py); }); ctx.stroke();
            state.towers.forEach(t => t.draw()); state.enemies.forEach(e => e.draw()); state.projectiles.forEach(p => p.draw()); state.particles.forEach(p => p.draw());
            state.floatingTexts.forEach(ft => { ctx.font = ft.isCrit ? 'bold 12px Orbitron' : '10px JetBrains Mono'; ctx.fillStyle = ft.color; ctx.globalAlpha = Math.max(0, ft.life / ft.maxLife); ctx.fillText(ft.text, ft.x - 10, ft.y); if(ft.isCrit) { ctx.shadowBlur = 10; ctx.shadowColor = ft.color; ctx.strokeText(ft.text, ft.x - 10, ft.y); ctx.shadowBlur = 0; } }); ctx.globalAlpha = 1;
            if (state.selectedType || state.activeTower) {
                let rx = state.activeTower ? state.activeTower.x : Math.floor(state.mouseX/TILE_SIZE)*TILE_SIZE+25; let ry = state.activeTower ? state.activeTower.y : Math.floor(state.mouseY/TILE_SIZE)*TILE_SIZE+25; let rv = state.activeTower ? state.activeTower.type.range : state.selectedType.range;
                ctx.beginPath(); ctx.setLineDash([8, 8]); ctx.strokeStyle = 'rgba(0, 242, 255, 0.3)'; ctx.arc(rx, ry, rv, 0, Math.PI*2); ctx.stroke(); ctx.setLineDash([]);
                if (state.selectedType) { ctx.fillStyle = 'rgba(0, 242, 255, 0.08)'; ctx.fillRect(Math.floor(state.mouseX/TILE_SIZE)*TILE_SIZE, Math.floor(state.mouseY/TILE_SIZE)*TILE_SIZE, TILE_SIZE, TILE_SIZE); }
            }
        }

        function showMsgBox(t,b) { document.getElementById('msg-title').innerText = t; document.getElementById('msg-body').innerHTML = b; document.getElementById('msg-box').classList.remove('hidden'); }
        function closeMsgBox() { document.getElementById('msg-box').classList.add('hidden'); if(state.hp <= 0) location.reload(); }
        function checkGameOver() { if(state.hp <= 0) showMsgBox("Terminal Failure", "The Citadel core has been compromised."); }
        window.onload = init;
    </script>
</body>
</html>
