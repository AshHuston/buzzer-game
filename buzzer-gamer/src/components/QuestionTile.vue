<!-- eslint-disable vue/no-deprecated-slot-attribute -->
<template>
  <div class="question-tile" :class="{questionless : question==''}" @click="modalWasOpened = true; openDialog()">
    <p v-if="!modalWasOpened" class="pointsText">{{ value }}</p>
  </div>
  <wa-dialog
    :label="'For '+value+' points...'"
    ref="dialogRef"
    light-dismiss
    class="question-dialog"
    @open="modalWasOpened = true"
    @wa-hide="setCurrentAnswer(' ')"
    style="--width: 55vw;"
  >
    <wa-button slot="footer" @click="showAnswer=true">Show Answer</wa-button>
    <img v-if="imageSrc" :src="imageSrc" class="card-image" />
    <h1>
      <span v-for="(char, index) in question" :key="index">
        <span v-if="char === '♦' || char === '♥'" class="red-text">{{ char }}</span>
        <template v-else>{{ char }}</template>
      </span>
    </h1>
    <wa-divider />
    <h1 v-if="showAnswer">{{ answer }}</h1>
    <h1 v-else class="blank">_</h1>
  </wa-dialog>
</template>

<script setup>
import { ref, computed } from 'vue'

const dialogRef = ref()

function openDialog() {
  dialogRef.value.open = true;
  setCurrentAnswer(props.answer);
}

const emit = defineEmits('setAnswer');

function setCurrentAnswer(answer) {
    emit('setAnswer', answer)
    console.log('tile', answer)
}

const props = defineProps({
  question: {
    type: String,
    required: true
  },
  image: {
    type: String,
    required: false,
    default: ''
  },
  answer: {
    type: String,
    required: true
  },
  value: {
    type: Number,
    required: true
  },
})

const modalWasOpened = ref(props.opened)
const showAnswer = ref(false)

const images = import.meta.glob('@/assets/images/*', {
  eager: true,
  import: 'default'
})

const imageSrc = computed(() => {
  if (!props.image) return null

  return images[`/src/assets/images/${props.image}`]
})
</script>

<style scoped>
.question-tile {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width: 13vw;
  aspect-ratio: 1.7;
  background-color: #4a90e2;
  color: white;
  border: 2px solid #333;
  border-radius: 8px;
  cursor: pointer;
}

.questionless {
  background-color: tomato;
}

.question-dialog {
  position: fixed;
  inset: 0;
  z-index: 1000;
}

wa-divider {
  margin: 1.5rem 0;
}

.blank {
  color: transparent;
}

.pointsText {
  font-size: 4rem;
}

.red-text {
  color: tomato;
}
</style>
