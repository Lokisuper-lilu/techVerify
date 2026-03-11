<template>
    <div class="page">
      <h2>PDF 引用定位验证</h2>
      <div class="layout">
        <div class="left">
          <h3>引用列表</h3>
          <div v-for="item in references" :key="item.id" class="ref-item" @click="locateReference(item)">
            <div class="ref-title">{{ item.title }}</div>
            <div class="ref-text">{{ item.quoteText }}</div>
          </div>
        </div>
  
        <div class="right">
          <div ref="pdfContainer" class="pdf-container">
            <VuePDF 
              v-for="page in pages" 
              :key="page" 
              :pdf="pdf" 
              :page="page" 
              text-layer 
            />
          </div>
        </div>
      </div>
    </div>
  </template>
  
  <script setup lang="ts">
  import { ref } from 'vue'
  import { VuePDF, usePDF } from '@tato30/vue-pdf'
  // 【致命修正】必须导入这个样式，否则 textLayer 会乱跳导致黑屏
  import "@tato30/vue-pdf/style.css";
  
  const { pdf, pages } = usePDF('/test.pdf')
  const pdfContainer = ref<HTMLElement | null>(null)
  
  const references = ref([
    { id: 'ref-1', title: '引用 1', quoteText: '乙方' },
    { id: 'ref-12', title: '引用 12', quoteText: '合同编号：21312312' }
  ])
  
  const clearHighlights = () => {
    if (!pdfContainer.value) return
    const marks = pdfContainer.value.querySelectorAll('mark.quote-highlight')
    marks.forEach(el => {
      const p = el.parentNode
      if (p) {
        p.replaceChild(document.createTextNode(el.textContent || ''), el)
        p.normalize()
      }
    })
  }
  
  const locateReference = (item: any) => {
    if (!pdfContainer.value || !item.quoteText) return
    clearHighlights()
  
    // 逐个页面查找，解决跨页定位问题
    const layers = pdfContainer.value.querySelectorAll('.textLayer')
    for (const layer of Array.from(layers)) {
      const walker = document.createTreeWalker(layer, NodeFilter.SHOW_TEXT)
      let pageText = '', pageNodes: {n: Text, s: number, e: number}[] = [], curr, cursor = 0
      
      while ((curr = walker.nextNode())) {
        const t = curr as Text
        pageNodes.push({ n: t, s: cursor, e: cursor + t.length })
        pageText += t.textContent || ''
        cursor += t.length
      }
  
      const mStart = pageText.indexOf(item.quoteText)
      if (mStart !== -1) {
        const mEnd = mStart + item.quoteText.length
        let firstMark: HTMLElement | null = null
        
        pageNodes.forEach(meta => {
          if (meta.e <= mStart || meta.s >= mEnd) return
          let node = meta.n
          let s = Math.max(0, mStart - meta.s), e = Math.min(node.length, mEnd - meta.s)
          if (e < node.length) node.splitText(e)
          if (s > 0) node = node.splitText(s)
          const mark = document.createElement('mark')
          mark.className = 'quote-highlight'
          node.parentNode?.insertBefore(mark, node)
          mark.appendChild(node)
          if (!firstMark) firstMark = mark
        })
  
        if (firstMark) {
          firstMark.scrollIntoView({ behavior: 'smooth', block: 'center' })
          return 
        }
      }
    }
  }
  </script>
  
  <style scoped>
  .pdf-container {
    height: calc(100vh - 120px);
    overflow: auto;
    background: #525659;
    padding: 20px;
  }
  
  /* 仅对文本层做透明处理，不要手动改位置 */
  :deep(.textLayer) {
    color: transparent; /* 隐藏文本层，防止重影 */
  }
  
  :deep(mark.quote-highlight) {
    background: rgba(255, 235, 59, 0.5); /* 亮黄色半透明 */
    border-radius: 2px;
    color: transparent;
    box-shadow: 0 0 4px rgba(255, 235, 59, 0.8);
  }
  
  /* 布局样式 */
  .layout { display: flex; gap: 16px; }
  .left { width: 280px; padding: 16px; background: #fafafa; border: 1px solid #ddd; height: calc(100vh - 120px); overflow: auto; }
  .ref-item { padding: 12px; border: 1px solid #ddd; margin-bottom: 8px; cursor: pointer; background: #fff; }
  .ref-title { font-weight: bold; }
  .ref-text { color: #666; font-size: 13px; }
  .right { flex: 1; }
  </style>