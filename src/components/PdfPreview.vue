<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'

const props = defineProps({
  src: { type: String, required: true },
})

const preview = ref(null)
const status = ref('loading')
const errorMessage = ref('')
let loadingTask
let renderTasks = []
let disposed = false

async function renderDocument() {
  try {
    const [{ getDocument, GlobalWorkerOptions }, { default: workerSource }] = await Promise.all([
      import('pdfjs-dist'),
      import('pdfjs-dist/build/pdf.worker.min.mjs?url'),
    ])
    if (disposed) return

    GlobalWorkerOptions.workerSrc = workerSource
    loadingTask = getDocument(props.src)
    const pdf = await loadingTask.promise
    if (disposed) return

    const width = Math.max(1, preview.value.clientWidth - 24)
    const outputScale = Math.min(window.devicePixelRatio || 1, 2)

    for (let pageNumber = 1; pageNumber <= pdf.numPages; pageNumber += 1) {
      const page = await pdf.getPage(pageNumber)
      if (disposed) return

      const originalViewport = page.getViewport({ scale: 1 })
      const scale = Math.min(1.5, width / originalViewport.width)
      const viewport = page.getViewport({ scale })
      const canvas = document.createElement('canvas')
      const context = canvas.getContext('2d', { alpha: false })
      if (!context) throw new Error('Canvas rendering is unavailable in this browser.')

      canvas.width = Math.ceil(viewport.width * outputScale)
      canvas.height = Math.ceil(viewport.height * outputScale)
      canvas.setAttribute('role', 'img')
      canvas.setAttribute('aria-label', `Certificate page ${pageNumber} of ${pdf.numPages}`)
      canvas.style.width = `${viewport.width}px`
      canvas.style.maxWidth = '100%'
      canvas.style.height = 'auto'
      preview.value.appendChild(canvas)

      const renderTask = page.render({
        canvasContext: context,
        viewport,
        transform: outputScale === 1 ? null : [outputScale, 0, 0, outputScale, 0, 0],
      })
      renderTasks.push(renderTask)
      await renderTask.promise
    }

    if (!disposed) status.value = 'ready'
  } catch (error) {
    if (disposed) return
    status.value = 'error'
    errorMessage.value = error instanceof Error ? error.message : String(error)
  }
}

onMounted(renderDocument)

onBeforeUnmount(() => {
  disposed = true
  renderTasks.forEach((task) => task.cancel())
  if (loadingTask) {
    loadingTask.destroy().catch((error) => {
      console.error('Unable to release the certificate preview document.', error)
    })
  }
})
</script>

<template>
  <div class="pdf-preview">
    <p v-if="status === 'loading'" class="preview-message" role="status">Loading certificate preview…</p>
    <p v-else-if="status === 'error'" class="preview-message preview-error" role="alert">
      This certificate preview could not be displayed: {{ errorMessage }}
    </p>
    <div ref="preview" class="preview-pages"></div>
  </div>
</template>

<style scoped>
.pdf-preview { min-height: 180px; }
.preview-message {
  margin: 0;
  padding: 28px 16px;
  color: var(--text-secondary);
  text-align: center;
  font-size: 13px;
}
.preview-error { color: #e6aaa1; }
.preview-pages {
  display: grid;
  justify-items: center;
  gap: 14px;
}
.preview-pages :deep(canvas) {
  display: block;
  background: #fff;
  box-shadow: 0 2px 12px rgba(0,0,0,.25);
}
</style>
