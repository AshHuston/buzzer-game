<template>
  <div class="wa-split page">
    <div class="gameboardContainer">
        <gameboard
            v-if="game.round1.categories && !showRound2"
            :categories="game.round1.categories"
            @set-answer="onAnswerChange"
        />
        <gameboard
            v-if="game.round2.categories && showRound2"
            :categories="game.round2.categories"
            @set-answer="onAnswerChange"
        />
    </div>
    <div class="wa-stack wa-gap-m sidebar">
        <div class="wa-cluster">
            <p class="main caption">Game code: {{ gameCode }}</p>
            <wa-qr-code
                :value="buzzerUrl"
                size="100"
                @click="qrCodeZoom = !qrCodeZoom"
            ></wa-qr-code>
        </div>
        <div class="scoreButtonList">
            <p class="caption">Scores:</p>
            <div v-if="isTeamMode">
                <div
                    v-for="(team, index) in teams"
                    :key="index"
                    class="wa-split name"
                >
                    <span>{{ team.name }}: {{ team.score }}</span>
                </div>
            </div>
            <div v-else>
                <div
                    v-for="(player, index) in players.filter(p => p.name !== 'hub' && p.name !== 'panel')"
                    :key="index"
                    class="wa-split name"
                >
                    <span>{{ player.name }}: {{ player.score }}</span>
                </div>
            </div>
        </div>
        <wa-divider></wa-divider>
        <div class="buzzerList">
            <p class="caption">Buzzes:</p>
            <p
                v-for="(player, index) in buzzList.filter(p => p.name !== 'hub' && p.name !== 'panel')"
                :key="index"
                class="name"
            >
                {{ index+1 }}. {{ player.name }}
            </p>
        </div>
        <wa-divider></wa-divider>
    </div>
  </div>
  <div v-if="qrCodeZoom" class="lightbox-overlay" @click="qrCodeZoom = false">
    <wa-qr-code
      :value="buzzerUrl"
      :size="qrZoomSize"
      class="lightbox-image"
    ></wa-qr-code>
  </div>
  <wa-dialog
    label="Rules"
    class='rules-dialog'
    light-dismiss
    :open="showRules"
  >
    <p v-for="line in rules">- {{ line }}</p>
  </wa-dialog>
</template>

<script setup>
import Gameboard from '@/components/GameBoard.vue';
import { io } from 'socket.io-client'
import { onMounted, ref, computed, onBeforeUnmount } from 'vue';
import { useRoute } from 'vue-router'
import game from '@/assets/icsHolidayGame.json'

const rules = [
    "Your table is your team. Decide a team name. Use that name when you join the game. Minimum one buzzer.",
    "If your team buzzes, you will be required to answer if earlier teams do not answer correctly.",
    "If you answer wrong, you will lose points equal to the question value.",
    "\"STEALABLE\" questions can be stolen if you give a more precise answer.",
    "Original answerer will not lose points if they were still right",
    "Stealable questions may have a hint as to what precision I am looking for.",
    "Questions in round 2 are worth double the points that round 1 is.",
]

const route = useRoute()

const gameCodeQuery = computed(() => route.query.code)
const players = ref([])
const buzzList = ref([])
const gameCode = ref(gameCodeQuery.value ? gameCodeQuery.value.toUpperCase() : '')
const isTeamMode = ref(false)
const qrCodeZoom = ref(false)
const showRound2 = ref(false)
const showRules = ref(false)

isTeamMode.value = false;
showRound2.value = false;
showRules.value = false;

const teams = ref([]);

const socket = io();

const host = import.meta.env.VITE_APP_HOST
const buzzerUrl = 'https://' + host + '/' + (gameCode.value == '' ? '' : '?code=' + gameCode.value)

socket.on('buzzOrderUpdated', (order) => {buzzList.value = order})
socket.on('buzzReset', () => {buzzList.value = []})
socket.on("playersUpdated", (playerList) => {players.value = playerList})
socket.on("teamsUpdated", (teamsList) => {teams.value = teamsList})
socket.on("applyScoreboardMode", (setToTeamMode) => {isTeamMode.value = setToTeamMode})
socket.on("applyRound2Mode", (isRound2) => {showRound2.value = isRound2;})
socket.on("displayRules", (displayRules) => {showRules.value = displayRules;})


function onAnswerChange(answer){
  socket.emit('changeActiveAnswer', { answer: answer, gameCode: gameCode.value })
  console.log('page', answer)
}

onMounted(() => {
  gameCode.value = gameCode.value == '' ? randomCode() : gameCode.value.toUpperCase()

  socket.emit('joinGame', {
      gameCode: gameCode.value,
      playerName: 'hub'
  })

  updateSize()
  window.addEventListener('resize', updateSize)
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', updateSize)
})

const qrZoomSize = ref(300)

function updateSize() {
  qrZoomSize.value = Math.floor(Math.min(window.innerWidth, window.innerHeight) * 0.6)
}

function randomCode(length = 4) {
  const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ'
  let result = ''

  for (let i = 0; i < length; i++) {
    result += chars[Math.floor(Math.random() * chars.length)]
  }

  return result
}
</script>

<style scoped>
.page{
  padding: 30px;
  background-color: rgb(91, 91, 91);
  color: #c3c3c3;
  display: flex;
  flex-direction: row;
  align-items: flex-start;
  gap: 1rem;
  flex-wrap: nowrap;
}

.board-container {
    min-width: 0;
    flex: 1;
}

.sidebar {
    width: 17vw; /* adjust as needed */
}

.lightbox-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 9999;
  backdrop-filter: blur(4px);
}

.lightbox-image {
  max-width: 60vw;
  max-height: 60vh;
  width: auto;
  height: auto;
  object-fit: contain;
}

wa-checkbox::part(control) {
    width: 1.75rem;
    height: 1.75rem;
    border: 3px solid #c3c3c3;
    background-color: #929292;
}
wa-checkbox::part(label) {
    color: #c3c3c3;
    font-size: 1.5rem;
}

.caption {
    font-size: 2.5rem;
    font-weight: bold;
}

.main {
    font-size: 3rem;
}

.name {
    font-size: 1.75rem;
}

.rules-dialog {
    --width: 85vw; font-size: 3vh;
}

.rules-dialog::part(title) {
    font-size: 4vh;
    padding-top: 1rem;
}
</style>
