<template>
  <section class="rps-game" aria-label="Rock Paper Scissors">
    <div class="game-copy">
      <p class="eyebrow">QUICK MATCH</p>
      <h2>Rock.<br><em>Paper. Scissors.</em></h2>
      <p class="status" aria-live="polite">{{ status }}</p>
      <div class="score">
        <span>You <b>{{ wins }}</b></span>
        <span>Draws <b>{{ draws }}</b></span>
        <span>CPU <b>{{ losses }}</b></span>
      </div>
    </div>
    <div class="match-card">
      <p class="prompt">CHOOSE YOUR MOVE</p>
      <div class="choices">
        <button v-for="choice in choices" :key="choice" type="button" @click="play(choice)">{{ choice }}</button>
      </div>
      <div v-if="playerChoice" class="round-result">
        <p>You chose <strong>{{ playerChoice }}</strong></p>
        <p>Computer chose <strong>{{ computerChoice }}</strong></p>
        <button class="reset" type="button" @click="resetRound">PLAY AGAIN →</button>
      </div>
      <p v-else class="hint">Rock beats scissors. Paper beats rock. Scissors beats paper.</p>
    </div>
  </section>
</template>

<script>
const CHOICES = ['Rock', 'Paper', 'Scissors']

export default {
  name: 'RockPaperScissors',
  data() {
    return {
      choices: CHOICES,
      playerChoice: '',
      computerChoice: '',
      wins: 0,
      draws: 0,
      losses: 0
    }
  },
  computed: {
    status() {
      if (!this.playerChoice) return 'Can you beat the computer?'
      if (this.playerChoice === this.computerChoice) return 'It is a draw!'
      const playerWins = (this.playerChoice === 'Rock' && this.computerChoice === 'Scissors') ||
        (this.playerChoice === 'Paper' && this.computerChoice === 'Rock') ||
        (this.playerChoice === 'Scissors' && this.computerChoice === 'Paper')
      return playerWins ? 'You win this round!' : 'Computer wins this round!'
    }
  },
  methods: {
    play(choice) {
      if (this.playerChoice) return
      this.playerChoice = choice
      this.computerChoice = CHOICES[Math.floor(Math.random() * CHOICES.length)]
      if (choice === this.computerChoice) this.draws += 1
      else if (this.status.startsWith('You win')) this.wins += 1
      else this.losses += 1
    },
    resetRound() {
      this.playerChoice = ''
      this.computerChoice = ''
    }
  }
}
</script>

<style scoped>
.rps-game{flex:1;display:grid;grid-template-columns:.8fr 1.2fr;align-items:center;gap:68px;padding:56px 23px 49px}
.game-copy{align-self:center}.eyebrow{font:9px 'DM Mono',monospace;letter-spacing:1.75px;color:#bacd77}.game-copy h2{font:600 clamp(54px,7vw,78px)/.98 'Playfair Display',serif;letter-spacing:-3px;margin:20px 0}.game-copy h2 em{color:#c8e76d}.status{color:#a9aa9d;font-size:14px;min-height:20px}.score{display:flex;gap:19px;margin-top:30px;color:#929387;font:9px 'DM Mono',monospace;text-transform:uppercase}.score b{display:block;margin-top:8px;color:#c9e96d;font:600 25px 'Playfair Display',serif}
.match-card{padding:25px;background:#20211c;border:1px solid #3b3d31;border-radius:8px;box-shadow:0 24px 70px #0003}.prompt{font:9px 'DM Mono',monospace;letter-spacing:1.2px;color:#c9e96d}.choices{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin:25px 0}.choices button{min-height:74px;border:1px solid #414337;border-radius:5px;background:#191a16;color:#f3f0e9;font:600 14px 'DM Sans',sans-serif;cursor:pointer}.choices button:hover{border-color:#697847;color:#c9e96d;background:#24261d}.hint{color:#a9aa9d;font-size:12px;line-height:1.7}.round-result{margin-top:20px;color:#a9aa9d;font-size:13px}.round-result p{margin:8px 0}.round-result strong{color:#f3f0e9;text-transform:capitalize}.reset{margin-top:15px;border:0;border-radius:3px;background:#c9e96d;color:#1c2012;padding:12px 16px;font:9px 'DM Mono',monospace;letter-spacing:.8px;cursor:pointer}.reset:hover{background:#dbf68a}
@media(max-width:780px){.rps-game{grid-template-columns:1fr;gap:22px;padding:34px 0}.game-copy{text-align:center}.game-copy h2{font-size:50px}.score{justify-content:center;margin-top:20px}.match-card{padding:20px}.choices{gap:7px}.choices button{min-height:65px;font-size:12px}}
</style>
