<template>
  <main class="page-shell">
    <header class="topbar">
      <a class="brand" href="#home" aria-label="Serpent Arcade home"><span class="brand-mark">S</span><span>SERPENT<span class="brand-light"> ARCADE</span></span></a>
      <div class="top-actions">
        <div class="top-note"><span class="live-dot"></span> CLASSIC MODE <span class="top-divider">/</span> EST. 1997</div>
        <nav class="game-tabs" aria-label="Choose a game">
          <button type="button" :aria-pressed="showSimpleGame === 'memory'" @click="showSimpleGame = 'memory'">MEMORY</button>
          <button type="button" :aria-pressed="showSimpleGame === 'snake'" @click="showSimpleGame = 'snake'">SNAKE</button>
          <button type="button" :aria-pressed="showSimpleGame === 'tic-tac-toe'" @click="showSimpleGame = 'tic-tac-toe'">TIC-TAC-TOE</button>
        </nav>
      </div>
    </header>

    <MemoryGame v-if="showSimpleGame === 'memory'" />
    <section v-if="showSimpleGame === 'snake'" class="game-layout" aria-label="Snake game">
      <div class="intro">
        <div class="eyebrow"><span class="eyebrow-line"></span> THE ORIGINAL TIME KILLER</div>
        <h1>One more<br><em>round.</em></h1>
        <p class="intro-copy">A little focus. A lot of fruit.<br>Try not to eat your own tail.</p>
        <div class="stats">
          <div class="stat"><span class="stat-label">YOUR SCORE</span><strong>{{ String(score).padStart(2, '0') }}</strong></div>
          <div class="stat-rule"></div>
          <div class="stat"><span class="stat-label">PERSONAL BEST</span><strong class="best-score">{{ String(best).padStart(2, '0') }}<span class="best-star">↗</span></strong></div>
        </div>
        <div class="how-to"><div class="how-icon">↗</div><div><b>HOW TO PLAY</b><span>Use arrow keys or WASD to move.<br>Collect apples. Avoid yourself.</span></div></div>
      </div>

      <div class="game-card">
        <div class="game-head"><div class="game-title"><span class="game-indicator" :class="{ running: status === 'playing' }"></span><span>{{ status === 'playing' ? 'IN THE ZONE' : status === 'over' ? 'GAME OVER' : status === 'paused' ? 'PAUSED' : 'READY WHEN YOU ARE' }}</span></div><div class="level-pill">LEVEL <b>{{ level }}</b></div></div>
        <div class="board-wrap">
          <div class="board" :style="{ '--cols': cols, '--rows': rows }" role="img" :aria-label="`Snake game board. Score ${score}. ${status === 'over' ? 'Game over.' : ''}`">
            <div v-for="(segment, index) in snake" :key="`s${index}`" class="snake-segment" :class="{ head: index === 0, tail: index === snake.length - 1 }" :style="cellStyle(segment)"><span v-if="index === 0" class="snake-eyes"></span></div>
            <div class="apple" :style="cellStyle(food)"><span></span></div>
            <div v-if="status !== 'playing'" class="board-overlay">
              <div class="overlay-card"><div class="overlay-symbol">{{ status === 'over' ? '×' : status === 'paused' ? 'Ⅱ' : '↗' }}</div><h2>{{ status === 'over' ? 'WELL PLAYED.' : status === 'paused' ? 'TAKE A BREATHER.' : 'READY, PLAYER ONE?' }}</h2><p>{{ status === 'over' ? `You collected ${score} ${score === 1 ? 'apple' : 'apples'}. Fancy another go?` : status === 'paused' ? 'Your snake’s holding its place.' : 'The next apple is waiting.' }}</p><button class="overlay-button" @click="status === 'paused' ? resumeGame() : startGame()">{{ status === 'paused' ? 'RESUME GAME' : status === 'over' ? 'PLAY AGAIN' : 'START GAME' }} <span>→</span></button></div>
            </div>
          </div>
          <div class="board-corner corner-tl"></div><div class="board-corner corner-tr"></div><div class="board-corner corner-bl"></div><div class="board-corner corner-br"></div>
        </div>
        <div class="game-controls"><div class="key-hint"><span class="key">↑</span><span class="key">←</span><span class="key">↓</span><span class="key">→</span><span class="hint-label">MOVE</span></div><div class="action-buttons"><button class="icon-button" @click="togglePause" :disabled="status === 'ready' || status === 'over'" :aria-label="status === 'paused' ? 'Resume game' : 'Pause game'">{{ status === 'paused' ? '▶' : 'Ⅱ' }}</button><button class="icon-button" @click="resetGame" aria-label="Restart game">↻</button></div></div>
      </div>
    </section>

    <TicTacToeGame v-if="showSimpleGame === 'tic-tac-toe'" />
    <div v-if="showSimpleGame === 'snake'" class="mobile-pad" aria-label="Touch controls"><button class="pad-up" @click="changeDirection('up')" aria-label="Move up">↑</button><button @click="changeDirection('left')" aria-label="Move left">←</button><button @click="changeDirection('down')" aria-label="Move down">↓</button><button @click="changeDirection('right')" aria-label="Move right">→</button></div>
    <footer class="footer"><span>GOOD THINGS TAKE <i>TIME.</i></span><span>© SERPENT ARCADE <b>·</b> NO WIFI REQUIRED</span></footer>
  </main>
</template>

<script>
import MemoryGame from './components/MemoryGame.vue'
import TicTacToeGame from './components/TicTacToeGame.vue'

const COLS = 24
const ROWS = 18

export default {
  name: 'App',
  components: { MemoryGame, TicTacToeGame },
  data() {
    return {
      showSimpleGame: 'memory',
      cols: COLS,
      rows: ROWS,
      snake: [{ x: 8, y: 9 }, { x: 7, y: 9 }, { x: 6, y: 9 }],
      food: { x: 16, y: 9 },
      direction: { x: 1, y: 0 },
      nextDirection: { x: 1, y: 0 },
      score: 0,
      best: Number(localStorage.getItem('serpent-best') || 0),
      status: 'ready',
      timer: null
    }
  },
  computed: {
    level() { return Math.floor(this.score / 5) + 1 },
    speed() { return Math.max(75, 145 - (this.level - 1) * 12) }
  },
  mounted() { window.addEventListener('keydown', this.onKeydown) },
  beforeUnmount() {
    window.removeEventListener('keydown', this.onKeydown)
    clearInterval(this.timer)
  },
  methods: {
    cellStyle(cell) { return { left: `${(cell.x / this.cols) * 100}%`, top: `${(cell.y / this.rows) * 100}%` } },
    randomFood(snake) {
      let cell
      do { cell = { x: Math.floor(Math.random() * this.cols), y: Math.floor(Math.random() * this.rows) } }
      while (snake.some(part => part.x === cell.x && part.y === cell.y))
      return cell
    },
    startGame() {
      clearInterval(this.timer)
      this.snake = [{ x: 8, y: 9 }, { x: 7, y: 9 }, { x: 6, y: 9 }]
      this.direction = { x: 1, y: 0 }
      this.nextDirection = { x: 1, y: 0 }
      this.score = 0
      this.food = this.randomFood(this.snake)
      this.status = 'playing'
      this.runTimer()
    },
    runTimer() {
      clearInterval(this.timer)
      this.timer = setInterval(this.tick, this.speed)
    },
    changeDirection(name) {
      const directions = { up: { x: 0, y: -1 }, down: { x: 0, y: 1 }, left: { x: -1, y: 0 }, right: { x: 1, y: 0 } }
      const candidate = directions[name]
      if (!candidate || (candidate.x === -this.nextDirection.x && candidate.y === -this.nextDirection.y)) return
      this.nextDirection = candidate
      if (this.status === 'ready') {
        this.startGame()
        this.direction = candidate
        this.nextDirection = candidate
      }
    },
    onKeydown(event) {
      if (this.showSimpleGame !== 'snake') return
      const keys = { ArrowUp: 'up', w: 'up', W: 'up', ArrowDown: 'down', s: 'down', S: 'down', ArrowLeft: 'left', a: 'left', A: 'left', ArrowRight: 'right', d: 'right', D: 'right' }
      if (keys[event.key]) {
        event.preventDefault()
        if (this.status === 'over') return
        this.changeDirection(keys[event.key])
      } else if (event.code === 'Space') {
        event.preventDefault()
        this.togglePause()
      }
    },
    tick() {
      this.direction = this.nextDirection
      const head = { x: this.snake[0].x + this.direction.x, y: this.snake[0].y + this.direction.y }
      const eating = head.x === this.food.x && head.y === this.food.y
      const body = eating ? this.snake : this.snake.slice(0, -1)
      if (head.x < 0 || head.x >= this.cols || head.y < 0 || head.y >= this.rows || body.some(part => part.x === head.x && part.y === head.y)) {
        this.status = 'over'
        clearInterval(this.timer)
        return
      }
      this.snake = [head, ...this.snake.slice(0, eating ? this.snake.length : -1)]
      if (eating) {
        this.score += 1
        if (this.score > this.best) {
          this.best = this.score
          localStorage.setItem('serpent-best', String(this.best))
        }
        this.food = this.randomFood(this.snake)
        this.runTimer()
      }
    },
    togglePause() {
      if (this.status === 'playing') { this.status = 'paused'; clearInterval(this.timer) }
      else if (this.status === 'paused') this.resumeGame()
    },
    resumeGame() { this.status = 'playing'; this.runTimer() },
    resetGame() { clearInterval(this.timer); this.status = 'ready'; this.score = 0; this.snake = [{ x: 8, y: 9 }, { x: 7, y: 9 }, { x: 6, y: 9 }]; this.direction = { x: 1, y: 0 }; this.nextDirection = { x: 1, y: 0 }; this.food = { x: 16, y: 9 } }
  }
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,600;0,700;1,600;1,700&display=swap');
.top-actions{display:flex;align-items:center;gap:18px}.game-tabs{display:flex;gap:4px}.game-tabs button{border:1px solid #414337;background:#25271f;color:#a9aa9d;border-radius:4px;padding:8px 9px;font:8px 'DM Mono',monospace;letter-spacing:.65px;cursor:pointer}.game-tabs button:hover,.game-tabs button[aria-pressed="true"]{border-color:#697847;color:#c9e96d;background:#303426}
:root{font-family:'DM Sans',sans-serif;color:#f3f0e9;background:#171814;font-synthesis:none;text-rendering:optimizeLegibility;-webkit-font-smoothing:antialiased}*{box-sizing:border-box}body{margin:0;min-width:320px;min-height:100vh;background:radial-gradient(ellipse at 77% 44%,#26281e 0,transparent 38%),#171814}.page-shell{width:min(1120px,calc(100% - 64px));min-height:100vh;margin:0 auto;display:flex;flex-direction:column}.topbar{height:80px;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid #303129}.brand{display:flex;align-items:center;gap:11px;color:#f5f1e9;text-decoration:none;font-size:12px;font-weight:700;letter-spacing:1.75px}.brand-mark{display:grid;place-items:center;width:27px;height:27px;border:1px solid #d0ef68;border-radius:50%;color:#d0ef68;font-family:'Playfair Display',serif;font-size:15px;font-style:italic;letter-spacing:0}.brand-light{font-weight:400;color:#9c9d91}.top-note,.eyebrow,.stat-label,.how-to b,.game-title,.level-pill,.hint-label,.footer{font-family:'DM Mono',monospace}.top-note{font-size:9px;letter-spacing:1.15px;color:#a2a296}.live-dot,.game-indicator{display:inline-block;width:6px;height:6px;border-radius:50%;background:#c9ed64;vertical-align:1px;margin-right:9px;box-shadow:0 0 8px #b4dc5660}.top-divider{color:#55564d;padding:0 8px}.game-layout{flex:1;display:grid;grid-template-columns:.82fr 1.18fr;align-items:center;gap:68px;padding:56px 0 49px}.intro{padding-left:23px}.eyebrow{font-size:9px;letter-spacing:1.75px;color:#bacd77;display:flex;align-items:center;gap:11px}.eyebrow-line{height:1px;width:24px;background:#c7e86a}h1{font-family:'Playfair Display',serif;font-size:clamp(63px,8vw,96px);line-height:.98;letter-spacing:-4px;margin:27px 0 17px;font-weight:600}h1 em{color:#c8e76d;font-weight:600}.intro-copy{color:#a5a69a;font-size:14px;line-height:1.8;margin:0}.stats{margin-top:39px;display:flex;align-items:center;gap:26px}.stat{display:flex;flex-direction:column;gap:8px}.stat-label{font-size:8px;letter-spacing:1px;color:#929387}.stat strong{font-family:'Playfair Display',serif;font-size:34px;font-weight:600;letter-spacing:.5px}.stat-rule{height:38px;width:1px;background:#393a32}.best-score{color:#c9e96c}.best-star{font-family:'DM Sans',sans-serif;font-size:14px;margin-left:8px;vertical-align:top}.how-to{display:flex;align-items:flex-start;gap:12px;margin-top:45px;color:#a6a79c}.how-icon{width:25px;height:25px;border:1px solid #45463b;border-radius:50%;display:grid;place-items:center;color:#c5e665;font-size:14px}.how-to div:last-child{display:flex;flex-direction:column;gap:7px}.how-to b{font-size:8px;letter-spacing:1.2px;color:#e0dfd5;font-weight:400}.how-to span{font-size:11px;line-height:1.7;color:#8e9084}.game-card{background:#20211c;border:1px solid #3b3d31;border-radius:8px;padding:20px 21px 14px;box-shadow:0 24px 70px #0003}.game-head,.game-controls{display:flex;align-items:center;justify-content:space-between}.game-head{height:21px;margin-bottom:15px}.game-title{font-size:8px;letter-spacing:1.05px;color:#cccbbf}.game-indicator{background:#686a5e;width:5px;height:5px}.game-indicator.running{background:#c8e86b;box-shadow:0 0 8px #c8e86b}.level-pill{font-size:8px;letter-spacing:.8px;color:#85867a;background:#2a2b24;padding:6px 8px;border-radius:3px}.level-pill b{color:#cce974;font-weight:400;margin-left:4px}.board-wrap{position:relative;padding:7px}.board{position:relative;width:100%;aspect-ratio:4/3;overflow:hidden;border:1px solid #36392c;border-radius:3px;background-color:#191a16;background-image:linear-gradient(#ffffff06 1px,transparent 1px),linear-gradient(90deg,#ffffff06 1px,transparent 1px);background-size:calc(100% / var(--cols)) calc(100% / var(--rows));touch-action:none}.board-corner{position:absolute;width:10px;height:10px;pointer-events:none}.corner-tl{top:2px;left:2px;border-top:1px solid #c4e768;border-left:1px solid #c4e768}.corner-tr{top:2px;right:2px;border-top:1px solid #c4e768;border-right:1px solid #c4e768}.corner-bl{bottom:2px;left:2px;border-bottom:1px solid #c4e768;border-left:1px solid #c4e768}.corner-br{bottom:2px;right:2px;border-bottom:1px solid #c4e768;border-right:1px solid #c4e768}.snake-segment,.apple{position:absolute;width:calc(100% / var(--cols));height:calc(100% / var(--rows));transition:left .07s linear,top .07s linear}.snake-segment{padding:2px}.snake-segment:after{content:'';display:block;width:100%;height:100%;border-radius:3px;background:#91b348}.snake-segment.head:after{background:#c7e76a;border-radius:4px}.snake-segment.tail{opacity:.56}.snake-eyes{position:absolute;z-index:1;width:3px;height:3px;right:2px;top:4px;border-radius:50%;background:#1c2411;box-shadow:0 7px #1c2411}.apple{display:grid;place-items:center}.apple:before{content:'';position:absolute;width:48%;height:48%;border-radius:50%;background:#e47758;box-shadow:0 0 12px #e4775855}.apple span{position:absolute;z-index:1;width:7px;height:3px;border-radius:80%;background:#c5df69;transform:translate(3px,-6px) rotate(-35deg)}.board-overlay{position:absolute;inset:0;display:grid;place-items:center;background:#141510aa;backdrop-filter:blur(2px)}.overlay-card{text-align:center;max-width:280px;padding:18px}.overlay-symbol{width:37px;height:37px;margin:0 auto 13px;display:grid;place-items:center;border:1px solid #555b3a;color:#cee979;border-radius:50%;font-size:17px}.overlay-card h2{font-family:'Playfair Display',serif;font-size:19px;letter-spacing:.4px;margin:0 0 7px}.overlay-card p{font-size:10px;color:#a6a79b;margin:0 0 16px}.overlay-button{font-family:'DM Mono',monospace;font-size:9px;letter-spacing:.8px;color:#1c2012;background:#c9e96d;border:0;border-radius:3px;padding:11px 15px;cursor:pointer;transition:background .2s,transform .2s}.overlay-button:hover{background:#dbf68a;transform:translateY(-1px)}.overlay-button span{font-size:14px;padding-left:7px;vertical-align:-1px}.game-controls{height:39px;padding:8px 7px 0}.key-hint,.action-buttons{display:flex;align-items:center;gap:5px}.key{width:20px;height:19px;display:grid;place-items:center;border:1px solid #414239;border-radius:3px;color:#b8b9ad;font-size:11px}.hint-label{font-size:8px;letter-spacing:.8px;color:#85867b;margin-left:5px}.action-buttons{gap:7px}.icon-button{width:25px;height:23px;display:grid;place-items:center;background:#2a2b24;border:1px solid #414239;border-radius:3px;color:#b8b9ad;font-size:11px;cursor:pointer}.icon-button:hover:not(:disabled){color:#d3ef79;border-color:#697847}.icon-button:disabled{opacity:.4;cursor:default}.footer{height:46px;border-top:1px solid #303129;display:flex;justify-content:space-between;align-items:center;color:#7e8074;font-size:8px;letter-spacing:1px}.footer i{font-style:normal;color:#c9e96d}.footer b{color:#c9e96d;padding:0 4px}.mobile-pad{display:none}
@media(max-width:780px){.page-shell{width:min(570px,calc(100% - 36px))}.topbar{height:auto;min-height:65px;flex-wrap:wrap;gap:10px;padding:10px 0}.top-actions{margin-left:auto}.top-note{display:none}.game-tabs{gap:3px}.game-tabs button{font-size:7px;padding:7px 6px}.game-layout{grid-template-columns:1fr;gap:29px;padding:38px 0 25px}.intro{padding-left:4px}.eyebrow{font-size:8px}h1{font-size:65px;letter-spacing:-2.5px;margin:17px 0 12px}.intro-copy{font-size:12px}.stats{margin-top:20px;gap:18px}.stat strong{font-size:27px}.stat-rule{height:31px}.how-to{display:none}.game-card{padding:15px 14px 10px}.game-head{margin-bottom:10px}.board{aspect-ratio:4/3}.mobile-pad{display:grid;width:126px;height:100px;grid-template:repeat(2,1fr)/repeat(3,1fr);gap:5px;align-self:center;margin:0 auto 24px}.mobile-pad button{background:#25261f;border:1px solid #404236;border-radius:4px;color:#cce875;font-size:17px;cursor:pointer}.mobile-pad .pad-up{grid-column:2}.footer{font-size:7px;letter-spacing:.55px}.footer span:first-child{display:none}.footer{justify-content:center}.overlay-card{padding:12px}.overlay-card h2{font-size:16px}.overlay-card p{font-size:9px;margin-bottom:11px}.overlay-button{padding:9px 12px}}@media(max-width:380px){.brand{font-size:10px}.page-shell{width:calc(100% - 24px)}.game-layout{padding-top:26px}.board{aspect-ratio:1.18}}
</style>
