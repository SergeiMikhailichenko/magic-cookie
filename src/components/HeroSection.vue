<script setup lang="ts">
import { ref, onMounted, watch } from 'vue'
import { predictions } from '../assets/predictions'

const heroVideo = '/video/hero.mp4'
const cursorClick = '/cursor-finger-click.svg'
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
const shareImageFile = ref<File | null>(null)
const isPreparingShareImage = ref(false)
const shareImageMessage = ref('')

async function prepareShareImage() {
  if (!prediction.value) return

  isPreparingShareImage.value = true
  shareImageMessage.value = ''

  try {
    const image = new Image()
    image.src = '/images/prediction.png'
    await image.decode()

    const canvas = document.createElement('canvas')
    canvas.width = image.naturalWidth
    canvas.height = image.naturalHeight

    const context = canvas.getContext('2d')
    if (!context) throw new Error('Canvas недоступен')

    context.drawImage(image, 0, 0)

    // 1200x630

    const maxTextWidth = 320
    const maxTextHeight = 120
    let fontSize = 18
    let lines: string[] = []

    const wrapText = (size: number) => {
      context.font = `500 ${size}px system-ui, sans-serif`
      const result: string[] = []
      let line = ''

      for (const word of prediction.value.toLocaleUpperCase('ru-RU').split(/\s+/)) {
        const candidate = line ? `${line} ${word}` : word
        if (line && context.measureText(candidate).width > maxTextWidth) {
          result.push(line)
          line = word
        } else {
          line = candidate
        }
      }
      if (line) result.push(line)
      return result
    }

    lines = wrapText(fontSize)
    while (lines.length * fontSize * 1.12 > maxTextHeight) {
      fontSize -= 2 
      lines = wrapText(fontSize)
    }

    context.save()
    context.translate(canvas.width / 2, canvas.height * 0.52)
    context.rotate((-9 * Math.PI) / 180)
    context.font = `500 ${fontSize}px system-ui, sans-serif`
    context.fillStyle = 'black'
    context.textAlign = 'center'
    context.textBaseline = 'middle'
    

    const lineHeight = fontSize * 1.12
    lines.forEach((line, index) => {
      const y = (index - (lines.length - 1) / 2) * lineHeight
      context.fillText(line, 0, y, maxTextWidth)
    })
    context.restore()

    const blob = await new Promise<Blob | null>((resolve) => {
      canvas.toBlob(resolve, 'image/png')
    })
    if (!blob) throw new Error('Не удалось создать изображение')

    shareImageFile.value = new File([blob], 'my-prediction.png', {
      type: 'image/png',
    })
  } catch (error) {
    console.error('Не удалось подготовить картинку предсказания:', error)
    shareImageMessage.value = 'Не получилось подготовить картинку. Нажми, чтобы попробовать ещё раз.'
  } finally {
    isPreparingShareImage.value = false
  }
}

watch(
  () => [videoEnded.value, prediction.value] as const,
  async ([ended, text]) => {
    shareImageFile.value = null
    shareImageMessage.value = ''
    if (ended && text) await prepareShareImage()
  },
  { immediate: true },
)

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

// async function copyLink() {
//   const url = getShareUrl()

//   try {
//     await navigator.clipboard.writeText(url)
//   } catch {
//     // Запасной способ для браузеров без доступа к Clipboard API
//     const input = document.createElement('textarea')
//     input.value = url
//     input.style.position = 'fixed'
//     input.style.opacity = '0'
//     document.body.append(input)
//     input.select()
//     document.execCommand('copy')
//     input.remove()
//   }

//   copied.value = true
//   window.setTimeout(() => {
//     copied.value = false
//   }, 2000)
// }

async function sharePredictionImage() {
  const file = shareImageFile.value
  if (!file) {
    await prepareShareImage()
    return
  }

  const shareData: ShareData = {
    files: [file],
    title: 'Моё предсказание',
    text: `Моё предсказание: ${prediction.value}`,
    url: getShareUrl(),
  }

  if (navigator.share && navigator.canShare?.({ files: [file] })) {
    try {
      await navigator.share(shareData)
      shareImageMessage.value = ''
    } catch (error) {
      if (error instanceof DOMException && error.name === 'AbortError') return
      console.error('Не удалось поделиться картинкой:', error)
      shareImageMessage.value = 'Не удалось открыть меню отправки. Попробуй скачать картинку.'
    }
    return
  }

  const imageUrl = URL.createObjectURL(file)
  const link = document.createElement('a')
  link.href = imageUrl
  link.download = file.name
  link.click()
  window.setTimeout(() => URL.revokeObjectURL(imageUrl), 1000)
  shareImageMessage.value = 'Картинка скачана — теперь её можно отправить в чат.'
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

  // const url = new URL(window.location.href)
  // url.searchParams.set('prediction', String(index))
  // window.history.replaceState({}, '', url)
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
  :src="cursorClick"
  alt=""
  class="pointer-events-none absolute left-[59%] top-[50%] z-20 h-8 w-8 -translate-x-1/2 -translate-y-1/2 opacity-60"
  />

</div>



<Transition name="prediction">
  <p v-if="videoEnded" class="absolute left-1/2 top-[44.5%] flex -translate-x-1/2 w-1/4 h-1/6 overflow-hidden items-center justify-center text-center text-[clamp(8px,1.5vw,18px)] uppercase -rotate-9 font-medium text-black">
  {{ prediction }}
</p>
</Transition>
  </div>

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
      <!-- <button
        type="button"
        class="min-h-11 rounded-xl bg-amber-300 px-3 py-2 text-sm font-semibold text-stone-950 transition hover:bg-amber-200 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-amber-200 focus-visible:ring-offset-2 focus-visible:ring-offset-stone-900"
        :aria-label="copied ? 'Ссылка скопирована' : 'Скопировать ссылку'"
        @click="copyLink"
      >
        {{ copied ? 'Скопировано!' : 'Скопировать' }}
      </button> -->
      <button
        type="button"
        class="min-h-11 rounded-xl bg-amber-300 px-3 py-2 text-sm font-semibold text-stone-950 transition hover:bg-amber-200 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-amber-200 focus-visible:ring-offset-2 focus-visible:ring-offset-stone-900"
        :aria-label="copied ? 'Ссылка скопирована' : 'Скопировать ссылку'"
        @click="sharePredictionImage"
      >
        {{ isPreparingShareImage ? 'Готовим картинку…' : shareImageFile ? 'Поделиться картинкой' : 'Подготовить картинку' }}
      </button>


      <button
        type="button"
        class="min-h-11 rounded-xl border border-white/20 bg-white/5 px-3 py-2 text-sm font-medium text-white transition hover:bg-white/10 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white/70 focus-visible:ring-offset-2 focus-visible:ring-offset-stone-900"
        @click="playAgain"
      >
        Разбить ещё одну
      </button>

      <!-- <button
        type="button"
        class="col-span-2 min-h-11 rounded-xl border border-amber-200/40 bg-amber-100/10 px-3 py-2 text-sm font-medium text-amber-100 transition hover:bg-amber-100/20 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-amber-200 focus-visible:ring-offset-2 focus-visible:ring-offset-stone-900 disabled:cursor-wait disabled:opacity-60"
        :disabled="isPreparingShareImage"
        @click="sharePredictionImage"
      >
        {{ isPreparingShareImage ? 'Готовим картинку…' : shareImageFile ? 'Поделиться картинкой' : 'Подготовить картинку' }}
      </button> -->
    </div>

    <p v-if="shareImageMessage" class="text-center text-xs text-white/70" aria-live="polite">
      {{ shareImageMessage }}
    </p>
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
