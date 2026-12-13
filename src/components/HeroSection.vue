<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { predictions } from '../assets/predictions'

const heroVideo = '/video/hero.mp4'
const dogPaw = '/dog-paw-click.svg'
// const heroImage = '/images/hero-poster.jpeg'

const videoEl = ref<HTMLVideoElement | null>(null)
const isPlaying = ref(false)
const rangeStart = 0
const rangeEnd = 0.5
const direction = ref(1)
const videoEnded = ref(false)
const copied = ref(false)
const prediction = ref('')
const predictionIndex = ref<number | null>(null)

function pulseVideo() {
  const video = videoEl.value
  if (!video || isPlaying.value) return

  const nextTime = video.currentTime + direction.value * 0.005

  if (nextTime >= rangeEnd) {
    video.currentTime = rangeEnd
    direction.value = -1
  } else if (nextTime <= rangeStart) {
    video.currentTime = rangeStart
    direction.value = 1
  } else {
    video.currentTime = nextTime
  }

  requestAnimationFrame(pulseVideo)
}

function startPulse() {
  const video = videoEl.value
  if (!video) return

    // Открыли ссылку на уже готовое предсказание
  if (predictionIndex.value !== null && videoEnded.value) {
    video.pause()
    video.currentTime = Math.max(0, video.duration - 0.05)
    return
  }

  video.currentTime = rangeStart
  pulseVideo()
}

async function playVideo() {
  videoEnded.value = false
  const video = videoEl.value
  if (!video || isPlaying.value) return

  isPlaying.value = true
  await video.play()
}



function getShareUrl() {
  return window.location.href
}

async function copyLink() {
  const url = getShareUrl()

  try {
    await navigator.clipboard.writeText(url)
  } catch {
    // Запасной способ для браузеров без доступа к Clipboard API
    const input = document.createElement('textarea')
    input.value = url
    input.style.position = 'fixed'
    input.style.opacity = '0'
    document.body.append(input)
    input.select()
    document.execCommand('copy')
    input.remove()
  }

  copied.value = true
  window.setTimeout(() => {
    copied.value = false
  }, 2000)
}

async function playAgain() {
  const video = videoEl.value
  if (!video) return

  const url = new URL(window.location.href)
  url.searchParams.delete('prediction')
  window.history.replaceState({}, '', url)

  predictionIndex.value = null
  videoEnded.value = false
  prediction.value = ''
  direction.value = 1
  video.currentTime = 0

  try {
    await video.play()
    isPlaying.value = true
  } catch (error) {
    console.error('Не удалось запустить видео:', error)
  }
}



// Если открыли ссылку с предсказанием — сразу показываем его
const initialUrl = new URL(window.location.href)
const sharedIndex = initialUrl.searchParams.get('prediction')

if (sharedIndex !== null) {
  const index = Number(sharedIndex)

  if (Number.isInteger(index) && index >= 0 && index < predictions.length) {
    predictionIndex.value = index
    prediction.value = predictions[index]
    videoEnded.value = true
  }
}


function showPrediction() {
  const index = Math.floor(Math.random() * predictions.length)

  predictionIndex.value = index
  prediction.value = predictions[index]
  videoEnded.value = true

  const url = new URL(window.location.href)
  url.searchParams.set('prediction', String(index))
  window.history.replaceState({}, '', url)
}
onMounted(() => {
  window.Telegram?.WebApp?.ready()
  window.Telegram?.WebApp?.expand()
})
</script>

<template>
  <section
    id="home"
    class="relative flex min-h-[100svh] items-center overflow-hidden bg-black"
  >
   <div
    class="absolute left-1/2 top-1/2 w-[150%] max-w-[1280px] -translate-x-1/2 -translate-y-1/2"
  >
    <video
      ref="videoEl"
      class="block aspect-video h-auto w-full object-cover"      
      playsinline
      preload="metadata"
      aria-hidden="true"
      @loadedmetadata="startPulse"
      @ended="showPrediction"
    >
      <source :src="heroVideo" type="video/mp4" />
    </video>

    <div
      class="pointer-events-none absolute inset-0 bg-gradient-to-r from-black/90 via-transparent to-black/90"
    />
    <div
      class="pointer-events-none absolute inset-0 bg-gradient-to-t from-black/90 via-transparent to-black/90"
    />
    <!-- Нажимаемая область по центру -->
    <button v-if="!videoEnded"
      type="button"
      class="absolute inset-0 cursor-pointer"
      aria-label="Запустить видео"
      @click="playVideo"
    />

<div
  v-if="!isPlaying && !videoEnded"
  class="pointer-events-none absolute inset-0 z-10"
  aria-hidden="true"
>

  <!-- Пульсирующий пальчик -->
  <img
  :src="dogPaw"
  alt=""
  class="pointer-events-none absolute left-[59%] top-[50%] z-20 h-16 w-16 -translate-x-1/2 -translate-y-1/2"
  />

</div>



  </div>
  <Transition name="prediction">
    <p v-if="videoEnded" class="absolute left-1/2 top-[calc(50%-12px)] md:top-[calc(50%-4px)] lg:top-[calc(50%-24px)] -translate-x-1/2 max-w-24 md:max-w-45 lg:max-w-60 text-center text-[7px] md:text-xs lg:text-lg uppercase -rotate-9 font-medium text-black">
    {{ prediction }}
  </p>
  </Transition>

<Transition name="share">
  <div
    v-if="videoEnded"
    class="absolute bottom-[calc(env(safe-area-inset-bottom)+1.5rem)] left-1/2 z-20 flex w-[min(440px,calc(100%-2rem))] -translate-x-1/2 flex-col gap-4 rounded-2xl border border-white/15 bg-[#211c18]/85 p-4 text-white shadow-2xl backdrop-blur-xl sm:p-5"
  >
    <div class="text-center">
      <p class="text-sm font-semibold">Поделиться предсказанием</p>
      <p class="mt-1 text-xs text-white/65">
        Отправь его друзьям или разбей ещё одно печенье
      </p>
    </div>

    <div class="grid grid-cols-2 gap-3">
      <button
        type="button"
        class="min-h-11 rounded-xl bg-amber-300 px-3 py-2 text-sm font-semibold text-stone-950 transition hover:bg-amber-200 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-amber-200 focus-visible:ring-offset-2 focus-visible:ring-offset-stone-900"
        :aria-label="copied ? 'Ссылка скопирована' : 'Скопировать ссылку'"
        @click="copyLink"
      >
        {{ copied ? 'Скопировано!' : 'Скопировать' }}
      </button>

      <button
        type="button"
        class="min-h-11 rounded-xl border border-white/20 bg-white/5 px-3 py-2 text-sm font-medium text-white transition hover:bg-white/10 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white/70 focus-visible:ring-offset-2 focus-visible:ring-offset-stone-900"
        @click="playAgain"
      >
        Разбить ещё одну
      </button>
    </div>
  </div>
</Transition>
  </section>
</template>

<style scoped>
.prediction-enter-active {
  transition: opacity 1.2s ease;
}

.prediction-enter-from {
  opacity: 0;
}

</style>