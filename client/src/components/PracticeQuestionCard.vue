<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import MathMarkdown from '@/components/MathMarkdown.vue'
import PracticeIcon from '@/components/PracticeIcon.vue'
import PracticeNoteEditor from '@/components/PracticeNoteEditor.vue'
import { Bookmark, BookText, Calculator, ChevronsDownUp, CircleCheck, CircleX, Ellipsis, ExternalLink, Eye, Flag, NotebookText, RotateCcw, Star, Tag, Trash2 } from '@lucide/vue'
import { practiceImageUrl } from '@/math/practiceImage'
import { favoriteReasonLabels, getMistakeReason, manualErrorReasons, masteryLabels, MISSED_POINT_FAVORITE, MISSED_POINT_MASTERY, REMOVED_RETENTION_MS, type FavoriteReason, type ManualMastery, type PracticeQuestion, type QuestionImage, type QuestionProgress } from '@/math/practice'

const props = defineProps<{ question: PracticeQuestion; index: number; progress?: QuestionProgress; noteDrafts: ReadonlyMap<string, string>; storageFailed: boolean; showNote?: boolean; alwaysShowContent?: boolean; removed?: boolean; manageable?: boolean; mistakeBook?: boolean; examLayout?: boolean; autoHidePending?: boolean; breakpoint?: boolean; collapseRequest: number }>()
const emit = defineEmits<{ mark: [id: string, mastery: ManualMastery]; favorite: [id: string, reason?: FavoriteReason]; attempt: [id: string, correct: boolean | undefined]; note: [id: string, note: string]; noteBlur: []; remove: [id: string]; removeMistake: [id: string]; restore: [id: string]; collapseAll: [trigger: HTMLButtonElement]; preview: [image: QuestionImage, trigger: HTMLElement]; toggleBreakpoint: [id: string] }>()
function previewImage(picture: QuestionImage, event: MouseEvent) {
  emit('preview', { ...picture, src: practiceImageUrl(picture.src) }, event.currentTarget as HTMLElement)
}
const answerOpen = ref(false)
const explanationOpen = ref(false)
const answerVisible = computed(() => props.alwaysShowContent || answerOpen.value)
const explanationVisible = computed(() => props.alwaysShowContent || explanationOpen.value)
const knowledgeMenu = ref<HTMLDetailsElement>()
const managementMenu = ref<HTMLDetailsElement>()
function closeMenu(event: FocusEvent) {
  const menu = event.currentTarget as HTMLDetailsElement
  if (!menu.contains(event.relatedTarget as Node | null)) menu.open = false
}
function manageQuestion() {
  if (managementMenu.value) managementMenu.value.open = false
  if (props.removed) emit('restore', props.question.id)
  else emit('remove', props.question.id)
}
const answerPanel = ref<HTMLElement>()
let answerObserver: IntersectionObserver | undefined
let collapseTimer: number | undefined
let collapseDeadline = 0
let answerInViewport = true

function cancelAutoCollapse() {
  if (collapseTimer !== undefined) window.clearTimeout(collapseTimer)
  collapseTimer = undefined
  collapseDeadline = 0
}
function closeAnswer() {
  answerOpen.value = false
  explanationOpen.value = false
  cancelAutoCollapse()
}
function updateAutoCollapse() {
  if (props.alwaysShowContent) return
  // 后台标签页可能延迟执行定时器，恢复时也检查实际离开时长。
  if ((answerOpen.value || explanationOpen.value) && collapseDeadline && Date.now() >= collapseDeadline) {
    closeAnswer()
    return
  }
  if ((!answerOpen.value && !explanationOpen.value) || (answerInViewport && !document.hidden)) {
    cancelAutoCollapse()
  } else if (collapseTimer === undefined) {
    collapseDeadline = Date.now() + 60_000
    collapseTimer = window.setTimeout(closeAnswer, 60_000)
  }
}
watch([answerPanel, () => props.alwaysShowContent], ([panel, alwaysShowContent]) => {
  answerObserver?.disconnect()
  cancelAutoCollapse()
  answerInViewport = true
  if (!panel || alwaysShowContent) return
  answerObserver = new IntersectionObserver(entries => {
    answerInViewport = entries.some(entry => entry.isIntersecting)
    updateAutoCollapse()
  })
  answerObserver.observe(panel)
  updateAutoCollapse()
}, { flush: 'post' })
onMounted(() => document.addEventListener('visibilitychange', updateAutoCollapse))
onBeforeUnmount(() => {
  answerObserver?.disconnect()
  cancelAutoCollapse()
  document.removeEventListener('visibilitychange', updateAutoCollapse)
})
const noteOpen = ref(props.showNote ?? false)
function toggleNote() {
  noteOpen.value = !noteOpen.value
  if (props.alwaysShowContent && noteOpen.value) {
    nextTick(() => document.getElementById('note-input-' + props.question.id)?.focus())
  }
}
watch(() => props.collapseRequest, () => {
  if (props.alwaysShowContent) return
  closeAnswer()
  noteOpen.value = false
  if (knowledgeMenu.value) knowledgeMenu.value.open = false
  if (managementMenu.value) managementMenu.value.open = false
})
const note = computed(() => props.noteDrafts.get(props.question.id) ?? props.progress?.note ?? '')
const notePresent = computed(() => Boolean(note.value.trim()))
watch([() => props.alwaysShowContent, notePresent], ([alwaysShowContent, present]) => {
  if (alwaysShowContent && present) noteOpen.value = true
}, { immediate: true })
const reasons = computed(() => props.progress?.favoriteReasons ?? [])
const selectedOption = ref('')
const removalDeadlineLabel = computed(() => props.removed && props.progress?.removedAt ? new Date(props.progress.removedAt + REMOVED_RETENTION_MS).toLocaleString('zh-CN', { month: 'numeric', day: 'numeric', hour: '2-digit', minute: '2-digit', hour12: false }) : '')
const showResult = computed(() => Boolean(selectedOption.value) || (props.question.answerAvailable !== false && (answerVisible.value || explanationVisible.value)))
const knowledgeItems = computed(() => props.question.questionTypes?.length ? props.question.questionTypes.map(item => ({ title: item.title, detail: item.references.join('、') })) : [{ title: props.question.topic, detail: '' }])
const lastUpdated = computed(() => props.progress?.updatedAt ? new Date(props.progress.updatedAt).toLocaleDateString('zh-CN', { month: '2-digit', day: '2-digit' }).replaceAll('/', '-') : '')
const statuses = computed<readonly ManualMastery[]>(() => props.mistakeBook || props.examLayout ? manualErrorReasons : [...manualErrorReasons, 'mastered'])
const displayedMastery = computed(() => props.mistakeBook ? getMistakeReason(props.progress) : props.progress?.mastery)
</script>

<template>
  <article :id="question.id" class="question-card" :class="{ 'exam-question': examLayout }" tabindex="-1" :aria-labelledby="`title-${question.id}`">
    <header class="question-meta">
      <span class="question-index">{{ question.number }}</span>
      <div class="question-source" :title="examLayout ? question.source : undefined"><a v-if="question.sourceUrl" :href="question.sourceUrl" target="_blank" rel="noopener">{{ question.source }}<ExternalLink /></a><span v-else>{{ question.source }}</span><span v-if="question.exerciseIndex" class="exam-number">{{ question.paperId ? '原题' : '真题' }} {{ question.examNumber }} · 练习 {{ question.exerciseIndex }}</span></div>
      <span v-if="displayedMastery" class="mastery-record" :class="{ 'error-record': displayedMastery !== 'mastered' }" :title="`最近更新 ${lastUpdated}`">{{ displayedMastery === 'mastered' ? '已掌握' : masteryLabels[displayedMastery] }}<span v-if="lastUpdated"> · {{ lastUpdated }}</span></span>
      <details ref="knowledgeMenu" class="question-knowledge" @focusout="closeMenu" @keydown.esc="knowledgeMenu && (knowledgeMenu.open = false)"><summary><Tag /><span>相关知识点</span><small>{{ knowledgeItems.length }}</small></summary><div class="knowledge-panel"><strong>{{ question.topic }}</strong><p v-if="question.bookId" class="knowledge-level">{{ question.level }} · {{ question.type === 'choice' ? '选择题' : question.type === 'fill' ? '填空题' : '解答题' }}</p><div v-for="item in knowledgeItems" :key="item.title"><span>{{ item.title }}</span><small v-if="item.detail">{{ item.detail }}</small></div></div></details>
      <div v-if="manageable" class="question-meta-actions">
        <button class="breakpoint-toggle" :class="{ 'is-breakpoint': breakpoint }" type="button" :aria-label="breakpoint ? '取消断点' : '设为断点'" :title="examLayout ? breakpoint ? '取消断点' : '设为断点' : undefined" @click="emit('toggleBreakpoint', question.id)">
          <Bookmark aria-hidden="true" /><span>{{ breakpoint ? '取消断点' : '设为断点' }}</span>
        </button>
        <details v-if="!mistakeBook" ref="managementMenu" class="question-management" @focusout="closeMenu" @keydown.esc="managementMenu && (managementMenu.open = false)"><summary aria-label="更多题目操作" title="更多操作"><Ellipsis /></summary><div class="management-panel"><button class="question-manage" :class="{ restore: removed }" @click="manageQuestion"><RotateCcw v-if="removed" /><Trash2 v-else />{{ removed ? '恢复题目' : '移除题目' }}</button></div></details>
      </div>
    </header>
    <h3 :id="`title-${question.id}`" class="visually-hidden">{{ question.year }} 年 {{ question.source }} {{ question.number }}题</h3>
    <p v-if="removalDeadlineLabel" class="removal-deadline">将于 {{ removalDeadlineLabel }} 自动清理</p>
    <div v-if="question.questionImages?.length" class="source-images question-source-images"><button v-for="picture in question.questionImages" :key="picture.src" type="button" class="image-preview-trigger" :aria-label="`${picture.alt}，放大预览`" @click="previewImage(picture, $event)"><img :src="practiceImageUrl(picture.src)" :alt="picture.alt" :width="picture.width" :height="picture.height" loading="lazy" decoding="async" /></button><p class="mobile-image-hint">点题图可放大</p></div>
    <MathMarkdown v-else class="question-stem" :source="question.stem" compact />
    <div v-if="question.figures?.length" class="question-figures"><figure v-for="figure in question.figures" :key="figure.src"><button type="button" class="image-preview-trigger" :aria-label="`${figure.alt}，放大预览`" @click="previewImage(figure, $event)"><img :src="practiceImageUrl(figure.src)" :alt="figure.alt" :width="figure.width" :height="figure.height" loading="lazy" decoding="async" /></button><figcaption v-if="figure.caption">{{ figure.caption }}</figcaption></figure></div>
    <fieldset v-if="question.options?.length" class="options">
      <legend class="visually-hidden">第 {{ index }} 题，选择你的答案</legend>
      <label v-for="option in question.options" :key="option.key" class="option" :class="{ selected: selectedOption === option.key, correct: showResult && question.correctOption === option.key, wrong: showResult && selectedOption === option.key && question.correctOption !== option.key }">
        <input v-model="selectedOption" type="radio" :name="question.id" :value="option.key" :aria-label="`选项 ${option.key}`" @change="emit('attempt', question.id, question.correctOption ? selectedOption === question.correctOption : undefined)" />
        <span class="option-key">{{ option.key }}.</span><MathMarkdown :source="option.text" inline compact /><PracticeIcon v-if="showResult && question.correctOption === option.key" name="check" class="option-result" /><PracticeIcon v-else-if="selectedOption === option.key && question.correctOption !== option.key" name="unknown" class="option-result incorrect" />
      </label>
    </fieldset>
    <p v-if="selectedOption && question.correctOption" class="choice-feedback" :class="selectedOption === question.correctOption ? 'correct' : 'incorrect'" role="status" aria-live="polite"><PracticeIcon :name="selectedOption === question.correctOption ? 'check' : 'unknown'" />{{ selectedOption === question.correctOption ? `回答正确，答案是 ${question.correctOption}` : `回答错误，你选了 ${selectedOption}，正确答案是 ${question.correctOption}` }}</p>
    <div class="question-actions">
      <div v-if="!alwaysShowContent || !noteOpen" class="reading-controls">
        <button class="note-toggle" :class="{ 'has-note': notePresent }" :aria-label="notePresent ? '查看错因笔记（已有笔记）' : '记录错因笔记'" :aria-expanded="noteOpen" :aria-controls="`note-${question.id}`" @click="toggleNote"><NotebookText /><span>笔记</span></button>
        <template v-if="!alwaysShowContent && question.answerAvailable !== false">
          <button class="answer-toggle" :class="{ active: answerOpen }" :aria-label="answerOpen ? '收起答案' : '查看答案'" :aria-expanded="answerOpen" :aria-controls="`answer-${question.id}`" @click="answerOpen = !answerOpen"><Eye />答案</button>
          <button class="explanation-toggle" :class="{ active: explanationOpen }" :aria-label="explanationOpen ? '收起解析' : '查看解析'" :aria-expanded="explanationOpen" :aria-controls="`answer-${question.id}`" @click="explanationOpen = !explanationOpen"><BookText />解析</button>
        </template>
        <button v-if="!examLayout" type="button" class="collapse-all" title="收起当前列表所有题目的展开内容" @click="emit('collapseAll', $event.currentTarget as HTMLButtonElement)"><ChevronsDownUp aria-hidden="true" />一键收起</button>
      </div>
      <button v-if="examLayout && manageable && !question.challenge" class="quick-favorite" type="button" aria-label="收藏好题" :aria-pressed="Boolean(progress?.favorite)" :title="progress?.favorite ? '取消收藏' : '加入好题收藏'" @click="emit('favorite', question.id)"><Star aria-hidden="true" />{{ progress?.favorite ? '已收藏' : '收藏好题' }}</button>
      <button v-if="examLayout && !mistakeBook" class="mastery-main" type="button" :class="{ marked: displayedMastery === 'mastered' }" :aria-pressed="displayedMastery === 'mastered'" @click="emit('mark', question.id, 'mastered')"><CircleCheck aria-hidden="true" />掌握</button>
      <div class="question-classifications">
        <div class="mastery-controls" role="group" :aria-label="`第 ${index} 题${examLayout ? '错因' : '做题状态'}`">
          <span v-if="examLayout" class="favorite-caption"><Flag aria-hidden="true" />错因</span>
          <button v-for="status in statuses" :key="status" type="button" :class="[status, { marked: displayedMastery === status }]" :aria-pressed="displayedMastery === status" :title="status === MISSED_POINT_MASTERY ? '同时标为错题并收藏' : undefined" @click="emit('mark', question.id, status)"><CircleCheck v-if="status === 'mastered'" aria-hidden="true" /><Calculator v-else-if="status === 'calculation-error'" aria-hidden="true" /><CircleX v-else aria-hidden="true" />{{ masteryLabels[status] }}</button>
          <button v-if="mistakeBook && manageable" type="button" class="remove-mistake" title="移出错题库并将原题标为掌握" @click="emit('removeMistake', question.id)"><Trash2 aria-hidden="true" />删除错题</button>
        </div>
        <div v-if="manageable" class="favorite-controls" role="group" aria-label="收藏原因（可多选）">
          <span class="favorite-caption"><Tag v-if="examLayout" aria-hidden="true" /><Star v-else aria-hidden="true" />{{ examLayout ? '收藏标签' : '收藏' }}</span>
          <button v-for="(label, reason) in favoriteReasonLabels" :key="reason" class="favorite-reason" type="button" :aria-pressed="reasons.includes(reason)" :title="reason === MISSED_POINT_FAVORITE && !reasons.includes(reason) ? '同时标为错题并收藏' : undefined" @click="emit('favorite', question.id, reason)">{{ label }}</button>
          <button v-if="!examLayout && progress?.favorite" class="clear-favorite" type="button" aria-label="取消收藏" @click="emit('favorite', question.id)">{{ reasons.length ? '取消收藏' : '已收藏 · 取消' }}</button>
        </div>
      </div>
    </div>
    <section v-if="question.answerAvailable !== false && (answerVisible || explanationVisible)" ref="answerPanel" :id="`answer-${question.id}`" class="answer-panel" aria-label="答案与解析">
      <template v-if="question.answerImages?.length"><h4>原书答案与解析</h4><div class="source-images"><button v-for="picture in question.answerImages" :key="picture.src" type="button" class="image-preview-trigger" :aria-label="`${picture.alt}，放大预览`" @click="previewImage(picture, $event)"><img :src="practiceImageUrl(picture.src)" :alt="picture.alt" :width="picture.width" :height="picture.height" loading="lazy" decoding="async" /></button></div></template>
      <template v-else><template v-if="answerVisible"><h4>答案</h4><MathMarkdown :source="question.answer" compact /></template><template v-if="explanationVisible"><h4>解析</h4><MathMarkdown :source="question.explanation" compact /></template></template>
      <div v-if="explanationVisible && question.explanationImages?.length" class="source-images"><button v-for="picture in question.explanationImages" :key="picture.src" type="button" class="image-preview-trigger" :aria-label="`${picture.alt}，放大预览`" @click="previewImage(picture, $event)"><img :src="practiceImageUrl(picture.src)" :alt="picture.alt" :width="picture.width" :height="picture.height" loading="lazy" decoding="async" /></button></div>
    </section>
    <p v-if="autoHidePending" class="auto-hide-hint" role="status">已掌握，稍后自动隐藏；改标错因可取消。</p>
    <PracticeNoteEditor v-if="noteOpen" :id="`note-${question.id}`" :input-id="`note-input-${question.id}`" :label="`${question.source}的错因笔记`" :model-value="note" :storage-failed="storageFailed" @update:model-value="emit('note', question.id, $event)" @blur="emit('noteBlur')" />
  </article>
</template>

<style scoped>
.question-card { --ink: #1b2230; --ink-soft: #56616f; --line: #e3e6ec; scroll-margin-top: 22px; min-width: 0; border: 1px solid #dfe3e9; border-radius: 16px; padding: 20px 24px; background: #fff; color: var(--ink); box-shadow: none; }
.question-card:focus-visible { outline: 3px solid var(--accent); outline-offset: 3px; }
svg { width: 16px; height: 16px; flex-shrink: 0; stroke-width: 1.8; }
button, summary { cursor: pointer; transition: background .15s, border-color .15s, color .15s; }
.question-meta { display: flex; align-items: center; flex-wrap: wrap; gap: 10px 18px; min-height: 36px; color: var(--ink-soft); font-size: 14px; }
.question-index { display: grid; place-items: center; flex-shrink: 0; min-width: 34px; height: 34px; padding: 0 8px; border: 1px solid #e8eaf0; border-radius: 10px; background: #f7f8fb; color: var(--ink-soft); font-size: 16px; font-weight: 650; }
.question-source { display: flex; align-items: center; flex: 0 1 auto; gap: 10px; min-width: 0; max-width: 58%; font-size: 14px; font-weight: 500; line-height: 1.5; }
.question-source > span:first-child, .question-source > a { min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.question-source > a { display: inline-flex; align-items: center; gap: 7px; }.question-source > a:hover { color: var(--accent-dark); }
.question-source > a svg { width: 14px; height: 14px; }.exam-number { white-space: nowrap; font-size: 12px; }
.mastery-record { flex-shrink: 0; color: var(--ink-soft); font-size: 14px; white-space: nowrap; }
.mastery-record.error-record { color: var(--danger); }
.question-knowledge, .question-management { position: relative; }
summary { display: flex; align-items: center; justify-content: center; gap: 9px; min-height: 36px; list-style: none; color: var(--ink-soft); }
summary::-webkit-details-marker { display: none; }
.question-knowledge summary { border-radius: 7px; font-size: 14px; font-weight: 600; }.question-knowledge summary small { display: grid; place-items: center; width: 23px; height: 23px; border-radius: 50%; background: #f7f8fb; font-size: 11px; font-weight: 400; }
.question-knowledge summary:hover, .question-knowledge[open] summary { color: var(--ink); }
.question-meta-actions { display: flex; align-items: center; gap: 8px; margin-inline-start: auto; }
.breakpoint-toggle { display: inline-flex; align-items: center; gap: 6px; min-height: 44px; padding: 0 9px; border-radius: 7px; color: var(--ink-soft); font-size: 13px; white-space: nowrap; }
.breakpoint-toggle:hover, .breakpoint-toggle.is-breakpoint { background: var(--accent-tint); color: var(--accent-dark); }
.breakpoint-toggle.is-breakpoint svg { fill: currentColor; }
.question-management summary { width: 36px; border-radius: 7px; }.question-management summary:hover, .question-management[open] summary { background: #f7f8fb; }
.knowledge-panel, .management-panel { position: absolute; z-index: 5; top: calc(100% + 7px); border: 1px solid var(--line); border-radius: 10px; padding: 14px; background: #fff; box-shadow: 0 8px 24px #1f293712; }
.knowledge-panel { left: 0; width: 300px; max-width: 70vw; font-size: 13px; line-height: 1.7; }.knowledge-panel strong { display: block; color: var(--ink); font-size: 13px; }.knowledge-panel > div { padding-top: 10px; margin-top: 10px; border-top: 1px solid var(--line); }.knowledge-panel small { display: block; margin-top: 3px; color: var(--muted); font-size: 11px; }.knowledge-level { margin: 6px 0 0; font-size: 12px; color: var(--muted); }
.management-panel { right: 0; min-width: 150px; padding: 5px; }.question-manage { display: flex; align-items: center; gap: 9px; width: 100%; min-height: 38px; border: 0; border-radius: 6px; padding: 0 10px; background: #fff; color: var(--danger); font-size: 13px; }.question-manage:hover { background: var(--danger-tint); }.question-manage.restore { color: var(--accent-dark); }.question-manage.restore:hover { background: var(--accent-tint); }
.removal-deadline { margin: 10px 0 0; color: var(--muted); font-size: 12px; }
.question-card .question-stem { margin: 20px 0 24px; font-size: 18px; line-height: 1.8; font-weight: 400; }
.question-card .question-stem :deep(p) { line-height: 1.8; }.question-card .question-stem :deep(.reading-math) { display: inline; overflow: visible; padding: 0; vertical-align: baseline; }.question-card .question-stem :deep(.katex) { font-size: 1.21em; }.question-card .question-stem :deep(.katex-display) { margin: 20px 0; padding: 2px 0; }.question-card .question-stem :deep(.katex-display > .katex) { text-align: center; }
.image-preview-trigger { display: block; width: 100%; border: 0; padding: 0; background: transparent; cursor: zoom-in; }.image-preview-trigger:focus-visible { outline: 3px solid var(--accent); outline-offset: 3px; }
.source-images { display: grid; gap: 12px; max-width: 780px; margin: 22px auto 24px; }.source-images .image-preview-trigger { min-width: 0; background: #fff; border-radius: 6px; }.source-images img { display: block; max-width: 100%; width: 100%; height: auto; margin: 0 auto; }
.question-figures { display: flex; flex-wrap: wrap; justify-content: center; gap: 16px; margin: 12px 0 20px; }.question-figures figure { margin: 0; width: 340px; max-width: 100%; text-align: center; }.question-figures img { display: block; width: 100%; max-height: 260px; height: auto; object-fit: contain; margin: auto; border-radius: 6px; background: #fff; }.question-figures figcaption { margin-top: 6px; color: var(--muted); font-size: 12px; }
.options { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 6px 16px; min-width: 0; margin: 0 0 20px; padding: 0; border: 0; }.option { position: relative; display: flex; align-items: center; gap: 8px; min-width: 0; min-height: 48px; border: 1px solid #dfe3e9; border-radius: 10px; padding: 8px 12px; color: var(--ink); font-size: 18px; line-height: 1.65; cursor: pointer; }.option input { position: absolute; inset: 0; opacity: 0; width: 100%; height: 100%; cursor: pointer; }.option:focus-within { outline: 3px solid var(--focus-ring); border-color: var(--accent); }.option:hover, .option.selected { border-color: var(--accent); background: var(--accent-tint); }.option-key { flex-shrink: 0; font-weight: 500; }.option :deep(.math-markdown) { min-width: 0; }.question-card .option :deep(.reading-math) { display: inline; overflow: visible; padding: 0; vertical-align: baseline; }.question-card .option :deep(.katex) { font-size: 1.21em; }.option.correct { border-color: #48ad77; background: #e1f8e9; }.option.wrong { border-color: var(--danger); background: var(--danger-tint); }.option-result { margin-left: auto; color: var(--success); }.option-result.incorrect { color: var(--danger); }
.question-actions { display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 12px; border-top: 1px solid #e8eaef; padding-top: 12px; }
.reading-controls, .mastery-controls, .favorite-controls { display: flex; align-items: center; }
.reading-controls { gap: 14px; }.mastery-controls { flex-wrap: wrap; gap: 8px; margin-left: auto; }
.reading-controls button { display: inline-flex; align-items: center; justify-content: center; gap: 8px; min-height: 40px; border: 0; border-radius: 7px; padding: 0 5px; background: transparent; color: var(--ink); font-size: 14px; font-weight: 600; }.reading-controls button:hover { background: #f7f8fb; }.reading-controls button.active { color: var(--accent-dark); }
.reading-controls .collapse-all { color: var(--ink-soft); white-space: nowrap; }
.reading-controls .note-toggle.has-note { color: var(--danger); background: var(--danger-tint); }
.mastery-controls button, .favorite-reason { display: inline-flex; align-items: center; justify-content: center; gap: 8px; min-height: 40px; border: 1px solid #dfe3e9; border-radius: 10px; padding: 0 14px; background: #fff; color: var(--ink-soft); font-size: 14px; font-weight: 600; white-space: nowrap; }
.mastery-controls button:hover, .favorite-reason:hover { background: #f7f8fb; border-color: #c3cad5; }
.mastery-controls .remove-mistake { color: var(--danger); }
.mastery-controls .remove-mistake:hover { border-color: #e0959e; background: var(--danger-tint); }
.favorite-controls { flex-basis: 100%; flex-wrap: wrap; gap: 8px; }
.favorite-caption { display: inline-flex; align-items: center; gap: 6px; margin: 0 4px; color: var(--ink-soft); font-size: 13px; white-space: nowrap; }
.favorite-reason { min-height: 36px; padding: 0 10px; border-radius: 8px; font-size: 13px; }
.quick-favorite { min-height: 44px; }
.favorite-reason[aria-pressed="true"] { border-color: #d8ae69; color: var(--warning); background: var(--warning-tint); }
.clear-favorite { min-height: 36px; border: 0; padding: 0 6px; background: transparent; color: var(--ink-soft); font-size: 12px; white-space: nowrap; }
.clear-favorite:hover { color: var(--danger); text-decoration: underline; }
.mastery-controls .marked:not(.mastered) { border-color: #e0959e; background: var(--danger-tint); color: var(--danger); }
.mastery-controls .mastered.marked, .mastery-main.marked { border-color: #45b078; background: #dff9e9; color: #227346; }
.answer-panel { margin: 16px 0 0; border-top: 1px solid var(--line); padding: 18px 0 4px; font-size: 16px; line-height: 1.8; }.answer-panel h4 { margin: 0 0 8px; color: var(--ink); font-size: 14px; font-weight: 600; }.answer-panel h4:not(:first-child) { margin-top: 18px; }.choice-feedback { display: flex; align-items: center; gap: 8px; margin: 0 0 16px; border-radius: 8px; padding: 10px 12px; font-size: 14px; line-height: 1.6; }.choice-feedback.correct { background: var(--success-tint); color: var(--success); }.choice-feedback.incorrect { background: var(--danger-tint); color: var(--danger); }
.auto-hide-hint { margin: 10px 0 0; color: var(--muted); font-size: 12px; line-height: 1.7; }.visually-hidden { position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px; overflow: hidden; clip: rect(0, 0, 0, 0); white-space: nowrap; border: 0; }
.question-classifications { display: contents; }
.mobile-image-hint { display: none; }
.exam-question {
  --ink: var(--exam-ink);
  --ink-soft: var(--exam-muted);
  --line: var(--exam-line);
  scroll-margin-top: 82px;
  border-color: var(--line);
  border-radius: 12px;
  padding: 18px 24px 8px;
  background: var(--paper);
  box-shadow: 0 1px 2px #26342608;
}
.exam-question .question-meta { gap: 3px 10px; min-height: 44px; }
.exam-question .question-index {
  min-width: 36px;
  height: 34px;
  border-color: transparent;
  border-radius: 6px;
  background: var(--exam-surface);
  color: var(--accent-dark);
  font-size: 14px;
  font-variant-numeric: tabular-nums;
}
.exam-question .question-source { flex: 1 1 0; max-width: none; font-size: 13px; }
.exam-question .mastery-record { font-size: 12px; }
.exam-question .question-meta-actions { flex-shrink: 0; gap: 0; margin-inline-start: 0; }
.exam-question .question-knowledge summary { min-height: 44px; gap: 6px; padding: 0 6px; font-size: 13px; }
.exam-question .question-knowledge summary small { display: none; }
.exam-question .knowledge-panel { right: 0; left: auto; }
.exam-question .breakpoint-toggle, .exam-question .question-management summary { width: 44px; min-height: 44px; justify-content: center; }
.exam-question .breakpoint-toggle > span { display: none; }
.exam-question .question-stem { margin: 15px 0 18px; }
.exam-question .question-stem :deep(.katex-display) { margin: 16px 0; }
.exam-question .options { gap: 8px 12px; margin-bottom: 16px; }
.exam-question .option { border-color: var(--line); border-radius: 7px; font-size: 17px; }
.exam-question .option.correct { border-color: #48ad77; }
.exam-question .option.wrong { border-color: var(--danger); }
.exam-question .option-key { color: var(--ink-soft); font-size: 13px; font-weight: 660; }
.exam-question .question-actions {
  justify-content: flex-start;
  gap: 0 6px;
  border-top-color: var(--line);
  padding-top: 5px;
}
.exam-question .reading-controls { gap: 2px; }
.exam-question .quick-favorite { margin-inline-start: auto; }
.exam-question .question-classifications {
  display: flex;
  align-items: baseline;
  flex: 0 0 100%;
  flex-wrap: wrap;
  gap: 0 16px;
  margin-top: 4px;
  padding-top: 3px;
  border-top: 1px solid var(--line);
}
.exam-question .question-classifications :is(.mastery-controls, .favorite-controls) {
  flex-basis: auto;
  max-width: 100%;
  gap: 0 2px;
  margin-inline-start: 0;
}
.exam-question .question-actions button {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  min-height: 44px;
  min-width: 44px;
  border: 0;
  border-radius: 6px;
  padding: 0 8px;
  font-size: 13px;
  font-weight: 540;
  white-space: nowrap;
}
.exam-question .question-actions svg { width: 15px; height: 15px; }
.exam-question .question-actions button:not([aria-pressed="true"], .has-note):hover {
  background: var(--exam-surface);
  color: var(--accent-dark);
}
.exam-question .quick-favorite[aria-pressed="true"],
.exam-question .favorite-reason[aria-pressed="true"] { background: var(--warning-tint); color: var(--warning); }
.exam-question .quick-favorite[aria-pressed="true"] svg { fill: currentColor; }
.exam-question .answer-panel { margin: 5px 0 8px; padding-top: 12px; }
.exam-question .auto-hide-hint { margin: 4px 0 8px; }
@media (max-width: 760px) {
  .exam-question { padding: 12px 16px 7px; }
  .exam-question .question-meta { position: relative; }
  .exam-question .question-knowledge { position: static; }
  .exam-question .question-knowledge summary { width: 44px; padding: 0; }
  .exam-question .question-knowledge summary > span { position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); white-space: nowrap; }
  .exam-question .knowledge-panel { width: min(300px, 100%); max-width: none; }
  .exam-question .question-source .exam-number { display: none; }
  .exam-question .question-actions { gap: 0 4px; }
  .exam-question .question-actions button { gap: 4px; padding: 0 4px; }
  .exam-question .question-classifications :is(.mastery-controls, .favorite-controls) { flex-basis: 100%; }
}
@media (max-width: 600px) {
  .exam-question { scroll-margin-top: 100px; }
  .exam-question .options { grid-template-columns: minmax(0, 1fr); }
  .exam-question .question-meta { gap: 0 5px; }
  .exam-question .question-index { min-width: 30px; padding: 0 5px; }
  .exam-question .question-stem { margin: 12px 0 14px; font-size: 16px; }
  .exam-question .question-stem :deep(.katex-display) { margin: 12px 0; }
  .exam-question .options { margin-bottom: 12px; }
  .exam-question .option { min-height: 44px; font-size: 16px; }
  .exam-question .mastery-record { order: 1; flex-basis: 100%; }
  .question-card:not(.exam-question) .reading-controls { flex-wrap: wrap; gap: 4px; }
  .question-card:not(.exam-question) .reading-controls button { min-height: 44px; min-width: 44px; white-space: nowrap; }
  .mobile-image-hint { display: block; margin: 0; color: var(--muted); font-size: 12px; text-align: center; }
  .question-card .option input { inset: auto; width: 1px; height: 1px; }
  .question-card .option :deep(.reading-math),
  .question-card .question-stem :deep(.reading-math) {
    display: inline-block;
    max-width: 100%;
    overflow-x: auto;
    overflow-y: hidden;
    padding-block: 3px;
    vertical-align: middle;
  }
}
</style>
