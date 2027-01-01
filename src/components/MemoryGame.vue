<template>
  <section class="memory-game" aria-label="Memory match game">
    <div class="game-copy">
      <p class="eyebrow">A LITTLE BRAIN BREAK</p>
      <h2>Memory<br><em>Match.</em></h2>
      <p class="status" aria-live="polite">{{ status }}</p>
      <div class="stats">
        <div><span>ATTEMPTS</span><strong>{{ moves }}</strong></div>
        <div><span>PAIRS</span><strong>{{ matchedPairs }} / 8</strong></div>
      </div>
      <button class="reset" type="button" @click="newGame">NEW GAME →</button>
    </div>
    <div class="memory-board" role="group" aria-label="Sixteen memory cards">
      <button
        v-for="(card, index) in cards"
        :key="card.id"
        class="memory-card"
        :class="{ revealed: card.revealed, matched: card.matched }"
        type="button"
        :aria-label="card.revealed || card.matched ? `Card ${index + 1}: ${card.symbol}` : `Card ${index + 1}, hidden`"
        :aria-pressed="card.revealed || card.matched"
        :disabled="card.matched"
        @click="revealCard(index)"
      >{{ card.revealed || card.matched ? card.symbol : '?' }}</button>
    </div>
  </section>
</template>

<script>
const SYMBOLS = ['🍋', '🍒', '🍇', '🍉', '🍍', '🥝', '🍎', '🍊']

function createDeck() {
  const deck = [...SYMBOLS, ...SYMBOLS].map((symbol, id) => ({
    id,
    symbol,
    revealed: false,
    matched: false
  }))
  for (let index = deck.length - 1; index > 0; index -= 1) {
    const swapIndex = Math.floor(Math.random() * (index + 1))
    ;[deck[index], deck[swapIndex]] = [deck[swapIndex], deck[index]]
  }
  return deck
}

export default {
  name: 'MemoryGame',
  data() {
    return {
      cards: createDeck(),
      selectedCards: [],
      moves: 0,
      mismatchTimer: null
    }
  },
  computed: {
    matchedPairs() {
      return this.cards.filter(card => card.matched).length / 2
    },
    status() {
      return this.matchedPairs === SYMBOLS.length
        ? `You found every pair in ${this.moves} attempts!`
        : 'Find all eight matching pairs.'
    }
  },
  beforeUnmount() {
    clearTimeout(this.mismatchTimer)
  },
  methods: {
    revealCard(index) {
      const card = this.cards[index]
      if (this.mismatchTimer || card.matched || card.revealed) return

      card.revealed = true
      this.selectedCards.push(index)
      if (this.selectedCards.length !== 2) return

      this.moves += 1
      const [first, second] = this.selectedCards
      if (this.cards[first].symbol === this.cards[second].symbol) {
        this.cards[first].matched = true
        this.cards[second].matched = true
        this.selectedCards = []
        return
      }

      this.mismatchTimer = setTimeout(() => {
        this.cards[first].revealed = false
        this.cards[second].revealed = false
        this.selectedCards = []
        this.mismatchTimer = null
      }, 700)
    },
    newGame() {
      clearTimeout(this.mismatchTimer)
      this.cards = createDeck()
      this.selectedCards = []
      this.moves = 0
      this.mismatchTimer = null
    }
  }
}
</script>

<style scoped>
.memory-game{flex:1;display:grid;grid-template-columns:.8fr 1.2fr;align-items:center;gap:68px;padding:56px 23px 49px}
.game-copy{align-self:center}.eyebrow{font:9px 'DM Mono',monospace;letter-spacing:1.75px;color:#bacd77}.game-copy h2{font:600 clamp(60px,8vw,92px)/.95 'Playfair Display',serif;letter-spacing:-4px;margin:20px 0}.game-copy h2 em{color:#c8e76d}.status{color:#a9aa9d;font-size:14px;min-height:20px}.stats{display:flex;gap:24px;margin:30px 0}.stats div{display:flex;flex-direction:column;gap:8px}.stats span{font:8px 'DM Mono',monospace;letter-spacing:1px;color:#929387}.stats strong{font:600 26px 'Playfair Display',serif;color:#c9e96d}.reset{border:0;border-radius:3px;background:#c9e96d;color:#1c2012;padding:12px 16px;font:9px 'DM Mono',monospace;letter-spacing:.8px;cursor:pointer}.reset:hover{background:#dbf68a}
.memory-board{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:10px;padding:14px;background:#20211c;border:1px solid #3b3d31;border-radius:8px;box-shadow:0 24px 70px #0003}.memory-card{aspect-ratio:1;border:1px solid #414337;border-radius:5px;background:#191a16;color:#c9e96d;font:600 30px 'DM Sans',sans-serif;cursor:pointer;transition:background .15s,transform .15s}.memory-card:hover:not(:disabled){border-color:#697847;background:#25271f;transform:translateY(-2px)}.memory-card.revealed{background:#2b2e22;border-color:#697847}.memory-card.matched{background:#303426;border-color:#697847;cursor:default}
@media(max-width:780px){.memory-game{grid-template-columns:1fr;gap:22px;padding:34px 0}.game-copy{text-align:center}.game-copy h2{font-size:58px}.stats{justify-content:center;margin:18px 0}.memory-board{gap:7px;padding:10px;max-width:440px;width:100%;margin:0 auto}.memory-card{font-size:clamp(22px,7vw,34px)}}
</style>
