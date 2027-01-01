<template>
  <section class="tic-tac-toe" aria-label="Tic-tac-toe game">
    <div class="game-copy">
      <p class="eyebrow">QUICK MATCH</p>
      <h2>Tic.<br><em>Tac. Toe.</em></h2>
      <p class="status">{{ status }}</p>
      <button class="reset" type="button" @click="reset">NEW ROUND →</button>
    </div>
    <div class="board">
      <button
        v-for="(cell, index) in cells"
        :key="index"
        class="cell"
        :class="{ x: cell === 'X', o: cell === 'O' }"
        type="button"
        :aria-label="`Square ${index + 1}${cell ? `: ${cell}` : ''}`"
        @click="play(index)"
      >{{ cell }}</button>
    </div>
  </section>
</template>

<script>
export default {
  name: 'TicTacToeGame',
  data() {
    return {
      cells: Array(9).fill(''),
      turn: 'X',
      finished: false
    }
  },
  computed: {
    status() {
      const winner = this.winner
      if (winner) return `${winner} wins!`
      if (this.cells.every(Boolean)) return 'It is a draw!'
      return `${this.turn}'s turn`
    },
    winner() {
      const lines = [[0, 1, 2], [3, 4, 5], [6, 7, 8], [0, 3, 6], [1, 4, 7], [2, 5, 8], [0, 4, 8], [2, 4, 6]]
      for (const [a, b, c] of lines) {
        if (this.cells[a] && this.cells[a] === this.cells[b] && this.cells[a] === this.cells[c]) return this.cells[a]
      }
      return null
    }
  },
  methods: {
    play(index) {
      if (this.cells[index] || this.winner || this.cells.every(Boolean)) return
      this.cells[index] = this.turn
      if (!this.winner) this.turn = this.turn === 'X' ? 'O' : 'X'
    },
    reset() {
      this.cells = Array(9).fill('')
      this.turn = 'X'
      this.finished = false
    }
  }
}
</script>

<style scoped>
.tic-tac-toe{flex:1;display:grid;grid-template-columns:.8fr 1.2fr;align-items:center;gap:68px;padding:56px 23px 49px}
.game-copy{align-self:center}.eyebrow{font:9px 'DM Mono',monospace;letter-spacing:1.75px;color:#bacd77}.game-copy h2{font:600 clamp(60px,8vw,92px)/.95 'Playfair Display',serif;letter-spacing:-4px;margin:20px 0}.game-copy h2 em{color:#c8e76d}.status{color:#a9aa9d;font-size:14px;margin:0 0 24px}.reset{border:0;border-radius:3px;background:#c9e96d;color:#1c2012;padding:12px 16px;font:9px 'DM Mono',monospace;letter-spacing:.8px;cursor:pointer}.reset:hover{background:#dbf68a}
.board{width:min(520px,100%);aspect-ratio:1;display:grid;grid-template-columns:repeat(3,1fr);gap:10px;padding:12px;background:#20211c;border:1px solid #3b3d31;border-radius:8px;box-shadow:0 24px 70px #0003}.cell{border:1px solid #414337;border-radius:5px;background:#191a16;color:#f3f0e9;font:700 clamp(48px,8vw,88px) 'DM Sans',sans-serif;cursor:pointer}.cell:empty:hover{background:#202119}.cell.x{color:#c8e76d}.cell.o{color:#e47758}
@media(max-width:780px){.tic-tac-toe{grid-template-columns:1fr;gap:24px;padding:34px 0}.game-copy h2{font-size:58px}.board{margin:0 auto}.game-copy{text-align:center}}
</style>
