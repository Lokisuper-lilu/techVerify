<template>
  <div class="page">
    <h2>PDF 预览验证</h2>

    <div class="toolbar">
      <button @click="mode = 'pdf'">预览 PDF</button>
      <button @click="mode = 'docx'">预览 DOCX</button>
    </div>

    <div class="viewer">
      <div v-if="mode === 'pdf'" class="pdf-wrap">
        <PdfVerify />
      </div>

      <div v-else class="docx-wrap">
        <DocVerify />
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { VuePDF, usePDF } from '@tato30/vue-pdf'
import DocVerify from './views/DocVerify.vue'
import PdfVerify from './views/PdfVerify.vue'

const mode = ref<'pdf' | 'docx'>('pdf')

// PDF
const { pdf } = usePDF('/test.pdf')
</script>

<style scoped>
.page {
  padding: 24px;
}

.toolbar {
  margin: 16px 0;
  display: flex;
  gap: 12px;
}

.viewer {
  border: 1px solid #ddd;
  min-height: 700px;
  background: #f8f8f8;
  padding: 16px;
}

.pdf-wrap,
.docx-wrap {
  background: #fff;
  min-height: 650px;
}

.docx-container {
  padding: 24px;
}
</style>