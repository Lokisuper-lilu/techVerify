<template>
  <div class="page">
    <h2>DOCX 引用定位验证</h2>

    <div class="layout">
      <div class="left">
        <h3>引用列表</h3>

        <div
          v-for="item in references"
          :key="item.id"
          class="ref-item"
          @click="locateReference(item)"
        >
          <div class="ref-title">{{ item.title }}</div>
          <div class="ref-text">{{ item.quoteText }}</div>
        </div>
      </div>

      <div class="right">
        <div ref="docxContainer" class="docx-container"></div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, nextTick, onMounted } from 'vue'
import { renderAsync } from 'docx-preview'

interface ReferenceItem {
  id: string
  title: string
  quoteText: string
}

const docxContainer = ref<HTMLElement | null>(null)

const references = ref<ReferenceItem[]>([
  {
    id: 'ref-1',
    title: '引用 1',
    quoteText: '合同编号'
  },
  {
    id: 'ref-2',
    title: '引用 2',
    quoteText: '甲方212'
  },
  {
    id: 'ref-3',
    title: '引用 3',
    quoteText: '乙方'
  }
])

const loadDocx = async () => {
  if (!docxContainer.value) return

  const res = await fetch('/test.docx')
  const blob = await res.blob()

  docxContainer.value.innerHTML = ''

  await renderAsync(blob, docxContainer.value, undefined, {
    className: 'docx',
    inWrapper: true,
    breakPages: true
  })
}

const findAndHighlightText = (keyword: string) => {
  if (!docxContainer.value || !keyword) return false

  clearHighlights()

  const walker = document.createTreeWalker(
    docxContainer.value,
    NodeFilter.SHOW_TEXT
  )

  const textNodes: Text[] = []
  let currentNode: Node | null

  while ((currentNode = walker.nextNode())) {
    if (
      currentNode.nodeType === Node.TEXT_NODE &&
      currentNode.textContent &&
      currentNode.textContent.includes(keyword)
    ) {
      textNodes.push(currentNode as Text)
    }
  }

  if (textNodes.length === 0) {
    return false
  }

  const textNode = textNodes[0]
  const text = textNode.textContent || ''
  const startIndex = text.indexOf(keyword)

  if (startIndex === -1) return false

  const before = text.slice(0, startIndex)
  const match = text.slice(startIndex, startIndex + keyword.length)
  const after = text.slice(startIndex + keyword.length)

  const fragment = document.createDocumentFragment()

  if (before) fragment.appendChild(document.createTextNode(before))

  const span = document.createElement('span')
  span.className = 'quote-highlight'
  span.textContent = match
  fragment.appendChild(span)

  if (after) fragment.appendChild(document.createTextNode(after))

  const parent = textNode.parentNode
  if (!parent) return false

  parent.replaceChild(fragment, textNode)

  span.scrollIntoView({
    behavior: 'smooth',
    block: 'center'
  })

  return true
}


const clearHighlights = () => {
  if (!docxContainer.value) return

  const marks = docxContainer.value.querySelectorAll('mark.quote-highlight')
  marks.forEach((mark) => {
    const parent = mark.parentNode
    if (!parent) return
    parent.replaceChild(document.createTextNode(mark.textContent || ''), mark)
    parent.normalize()
  })
}
const locateReference = (item: ReferenceItem) => {
  const ok = findAndHighlightTextCrossNode(item.quoteText)
  if (!ok) {
    console.warn(`正文中未找到引用内容: ${item.quoteText}`)
  }
}

onMounted(async () => {
  await nextTick()
  await loadDocx()
})
interface TextNodeMeta {
  node: Text
  start: number
  end: number
}

const normalizeText = (text: string) => {
  return text.replace(/\s+/g, ' ').trim()
}

const collectTextNodes = (root: HTMLElement) => {
  const walker = document.createTreeWalker(root, NodeFilter.SHOW_TEXT)
  const nodes: TextNodeMeta[] = []
  let current: Node | null
  let cursor = 0

  while ((current = walker.nextNode())) {
    const textNode = current as Text
    const raw = textNode.textContent || ''
    if (!raw.trim()) continue

    const text = raw
    const start = cursor
    const end = cursor + text.length

    nodes.push({
      node: textNode,
      start,
      end
    })

    cursor = end
  }

  return nodes
}

const highlightByRange = (range: Range) => {
  const mark = document.createElement('mark')
  mark.className = 'quote-highlight'
  range.surroundContents(mark)
  mark.scrollIntoView({
    behavior: 'smooth',
    block: 'center'
  })
}

const findAndHighlightTextCrossNode = (keyword: string) => {
  if (!docxContainer.value || !keyword) return false

  clearHighlights()

  const metas = collectTextNodes(docxContainer.value)
  if (!metas.length) return false

  const fullText = metas.map(item => item.node.textContent || '').join('')
  const normalizedKeyword = normalizeText(keyword)

  const matchIndex = fullText.indexOf(normalizedKeyword)
  if (matchIndex === -1) {
    return false
  }

  const matchStart = matchIndex
  const matchEnd = matchIndex + normalizedKeyword.length

  let startMeta: TextNodeMeta | null = null
  let endMeta: TextNodeMeta | null = null

  for (const meta of metas) {
    if (!startMeta && matchStart >= meta.start && matchStart < meta.end) {
      startMeta = meta
    }
    if (!endMeta && matchEnd > meta.start && matchEnd <= meta.end) {
      endMeta = meta
    }
  }

  if (!startMeta || !endMeta) return false

  const range = document.createRange()
  range.setStart(startMeta.node, matchStart - startMeta.start)
  range.setEnd(endMeta.node, matchEnd - endMeta.start)

  try {
    highlightByRange(range)
    return true
  } catch (e) {
    console.error('Range 高亮失败:', e)
    return false
  }
}
</script>

<style scoped>
.page {
  padding: 24px;
}

.layout {
  display: flex;
  gap: 16px;
}

.left {
  width: 280px;
  flex-shrink: 0;
  border: 1px solid #ddd;
  padding: 16px;
  background: #fafafa;
  height: calc(100vh - 200px);
  overflow: auto;
}

.ref-item {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 12px;
  margin-bottom: 12px;
  background: #fff;
  cursor: pointer;
}

.ref-item:hover {
  background: #f6f6f6;
}

.ref-title {
  font-weight: 700;
  margin-bottom: 8px;
}

.ref-text {
  font-size: 13px;
  color: #666;
  word-break: break-all;
}

.right {
  flex: 1;
}

.docx-container {
  height: 585px;
  padding: 16px;
  background: #f5f5f5;
  overflow: auto;
  border: 1px solid #ddd;
}

:deep(.quote-highlight) {
  background: #fff3a3;
  border-radius: 4px;
  padding: 2px 4px;
}
:deep(mark.quote-highlight) {
  background: #fff3a3;
  border-radius: 4px;
  padding: 2px 4px;
}
</style>