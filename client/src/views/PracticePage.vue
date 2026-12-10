<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, onMounted, reactive, ref, watch } from 'vue'
import { onBeforeRouteLeave, onBeforeRouteUpdate, useRoute, useRouter } from 'vue-router'
import { ArrowLeft, Bookmark, ChevronDown, ChevronLeft, ChevronRight, Ellipsis, ListOrdered, PanelLeft, SlidersHorizontal, Target, X } from '@lucide/vue'
import MathHeader from '@/components/MathHeader.vue'
import MathMarkdown from '@/components/MathMarkdown.vue'
import PracticeQuestionCard from '@/components/PracticeQuestionCard.vue'
import PracticeImagePreview from '@/components/PracticeImagePreview.vue'
import PracticeIcon from '@/components/PracticeIcon.vue'
import PracticeToolbar from '@/components/PracticeToolbar.vue'
import WorkbookExport from '@/components/WorkbookExport.vue'
import { backupNoteImages, noteBackupLimit, restoreNoteImages } from '@/math/noteImages'
import { workbookPaperSections, workbookQuestion, type WorkbookSection } from '@/math/workbook'
import { usePracticeAutoHide } from '@/composables/usePracticeAutoHide'
import { usePracticePosition } from '@/composables/usePracticePosition'
import { createPracticeCatalog, groupChallengeChapters, groupMistakesByChapter, groupPracticeChallenges, paperKey, practicePaperSeries } from '@/math/practiceCatalog'
import ll880Chapters from '@/content/ll880-classification.json'
import challengeTopics from '@/content/practice-challenge-topics.json'
import { demoQuestion } from '@/math/practiceDemo'
import { clearPracticeMasteryPatch, hasNote, isFavoriteFilter, isPending, matchesPracticeStatus, mergeProgress, MISSED_POINT_FAVORITE, MISSED_POINT_MASTERY, normalizeProgress, PRACTICE_STORAGE_KEY, PRACTICE_PROGRESS_SAVED_EVENT, PRACTICE_REMOVALS_CHANGED_EVENT, REMOVED_RETENTION_MS, practiceAutoHideKey, practiceMasteryPatch, practiceStatusLabels, readPracticeProgress, savePracticeProgress, togglePracticeFavorite, type FavoriteReason, type Mastery, type PracticeStatus, type QuestionImage, type QuestionProgress, type PracticeQuestion, type PracticeProgress } from '@/math/practice'
import { practiceBreakpointKey, practiceLocationContext, readPracticeBreakpoints, readPracticeLocations, savePracticeBreakpoints, type PracticeLocation } from '@/math/practiceLocation'

const props = withDefaults(defineProps<{ collection?: 'exams' | 'll880'; source: PracticeQuestion[] }>(), { collection: 'exams' })
const isBook = props.collection === 'll880'
const routeName = isBook ? 'll880' : 'practice'
const favoriteTitle = isBook ? '我的收藏' : '好题收藏'
const challengeTitle = '难点攻克'
const route = useRoute()
const router = useRouter()
const baseUrl = import.meta.env.BASE_URL
const imagePreview = ref<InstanceType<typeof PracticeImagePreview>>()
function openImage(image: QuestionImage, trigger: HTMLElement) { imagePreview.value?.open(image, trigger) }
watch(() => route.fullPath, () => imagePreview.value?.close())
const catalog = createPracticeCatalog(props.source, props.collection)
const questions = catalog.questions
const questionById = new Map([...questions, demoQuestion].map(q => [q.id, q]))
const progress = ref<PracticeProgress>(readPracticeProgress())
const breakpoints = ref(readPracticeBreakpoints(props.collection))
const breakpointIds = computed(() => new Set(breakpoints.value.map(item => item.questionId)))
const breakpointEntries = computed(() => breakpoints.value.map(location => {
  const question = questionById.get(location.questionId)
  const label = question ? `${question.paperTitle || question.year + ' 年'} · ${question.number} 题` : '断点题目已不可用'
  return { location, label, available: Boolean(question && !progress.value[location.questionId]?.deletedAt) }
}))
const latestBreakpoint = computed(() => breakpointEntries.value.find(entry => entry.available))
const storedLocations = readPracticeLocations(props.collection).filter(location => questions.some(q => q.id === location.questionId) && !progress.value[location.questionId]?.deletedAt)
const lastInteractedQuestion = questions.filter(q => !progress.value[q.id]?.removed && progress.value[q.id]?.updatedAt > 0).sort((a, b) => progress.value[b.id].updatedAt - progress.value[a.id].updatedAt)[0]
const fallbackLocation: PracticeLocation | undefined = lastInteractedQuestion ? {
  questionId: lastInteractedQuestion.id, view: lastInteractedQuestion.challenge === 'standalone' ? 'challenge' : 'all', year: String(lastInteractedQuestion.year), paper: paperKey(lastInteractedQuestion), status: 'all', type: 'all', level: 'all', keyword: '', offset: 0, updatedAt: progress.value[lastInteractedQuestion.id].updatedAt,
} : undefined
const lastLocations = ref<PracticeLocation[]>(storedLocations.length ? storedLocations : fallbackLocation ? [fallbackLocation] : [])
const selectedLocationContext = ref(lastLocations.value[0] ? practiceLocationContext(lastLocations.value[0]) : '')
const lastLocation = computed(() => lastLocations.value.find(location => practiceLocationContext(location) === selectedLocationContext.value) ?? lastLocations.value[0])
function savedLocationView(location: PracticeLocation, question: PracticeQuestion): PracticeLocation['view'] | 'favorites' {
  if (!isBook && practiceLocationContext(location) === 'favorites') return question.challenge ? 'challenge' : 'favorites'
  return location.view === 'all' && question.challenge === 'standalone' ? 'challenge' : location.view
}
const resumeOptions = computed(() => lastLocations.value.map((location, index) => {
  const q = questionById.get(location.questionId)!
  const context = savedLocationView(location, q)
  const title = context === 'challenge' ? q.source : q.bookId ? `${q.paperTitle} · ${q.source.replace('李林880 · ', '')}` : `${q.paperTitle ?? `${q.year} 年`} · ${q.kind === 'exercise' ? '补充练习' : '第'} ${q.number} 题`
  const view = { all: '练习', review: practiceLocationContext(location) === 'favorites' ? favoriteTitle : '错题库', notes: '笔记', removed: '已移除', favorites: favoriteTitle, challenge: challengeTitle }[context]
  const date = new Date(location.updatedAt)
  const time = Number.isNaN(date.getTime()) ? '' : date.toLocaleString('zh-CN', { month: 'numeric', day: 'numeric', hour: '2-digit', minute: '2-digit', hour12: false })
  return { key: practiceLocationContext(location), label: `${index ? '上一次' : '最近一次'} · ${view} · ${title}${time ? ` · ${time}` : ''}` }
}))
function refreshResumeLocations(selectNew = false) {
  const history = readPracticeLocations(props.collection).filter(location => questions.some(q => q.id === location.questionId) && !progress.value[location.questionId]?.deletedAt)
  if (!history.length) {
    lastLocations.value = lastLocations.value.filter(location => !progress.value[location.questionId]?.deletedAt)
    selectedLocationContext.value = lastLocations.value[0] ? practiceLocationContext(lastLocations.value[0]) : ''
    return
  }
  const previousContext = lastLocations.value[0] ? practiceLocationContext(lastLocations.value[0]) : ''
  lastLocations.value = history
  if ((selectNew && previousContext !== practiceLocationContext(history[0])) || !history.some(location => practiceLocationContext(location) === selectedLocationContext.value)) selectedLocationContext.value = practiceLocationContext(history[0])
}
const resuming = ref(false)
const demoProgress = ref<PracticeProgress>({})
const noteDrafts = reactive(new Map<string, string>())
let noteSaveTimer: number | undefined
let noteSaveStarted = 0
const demoMode = ref(questions.length === 0)
const linkedQuestion = computed(() => questionById.get(String(route.query.question ?? '')))
const goodQuestionView = computed(() => !isBook && route.query.view === 'favorites' && !linkedQuestion.value?.challenge)
const mode = computed(() => {
  const view = route.query.view
  if (view === 'removed' || view === 'notes') return view
  if (view === 'review' || goodQuestionView.value) return 'review'
  if (!isBook && (view === 'challenge' || linkedQuestion.value?.challenge === 'standalone' || (view === 'favorites' && linkedQuestion.value?.challenge))) return 'challenge'
  return 'all'
})
const selectedYear = computed(() => {
  if (mode.value === 'review' || mode.value === 'challenge' || linkedQuestion.value?.challenge === 'standalone') return ''
  const requestedPaper = catalog.papers.find(paper => paper.id === String(route.query.paper ?? ''))
  if (requestedPaper) return String(requestedPaper.year)
  const requested = Number(route.query.year)
  if (catalog.papers.some(paper => paper.year === requested)) return String(requested)
  return String(linkedQuestion.value?.year || (['notes', 'removed'].includes(mode.value) ? '' : catalog.papers[0]?.year) || '')
})
const selectedPaper = computed(() => {
  if (!selectedYear.value) return ''
  const group = catalog.papers.filter(paper => String(paper.year) === selectedYear.value)
  const requested = String(route.query.paper ?? '')
  if (group.some(paper => paper.id === requested)) return requested
  const linked = linkedQuestion.value
  if (linked && String(linked.year) === selectedYear.value) return paperKey(linked)
  return group[0]?.id ?? ''
})
const keyword = ref('')
const normalizedKeyword = computed(() => keyword.value.trim().toLowerCase())
const defaultStatus = () => goodQuestionView.value ? 'favorites' : mode.value === 'review' ? 'pending' : 'all'
const statusFilter = ref<PracticeStatus>(defaultStatus())
const viewingFavorites = computed(() => mode.value === 'review' && isFavoriteFilter(statusFilter.value))
const viewingMistakes = computed(() => mode.value === 'review' && !viewingFavorites.value)
const typeFilter = ref('all')
const levelFilter = ref('all')
const revealedBreakpointId = ref('')
const selectedChapter = computed(() => ll880Chapters.find(chapter => chapter.id === selectedPaper.value))
const chapterTypes = computed(() => selectedChapter.value?.types ?? [])
const directoryOpen = ref(false)
const directoryPanel = ref<HTMLElement>()
const selectingPaper = ref(false)
const paperDirectoryHeading = ref<HTMLElement>()
const practiceBar = ref<HTMLElement>()
const practiceTools = ref<HTMLDetailsElement>()
const filtersOpen = ref(false)
const notice = ref('')
const undoRemovalId = ref('')
const storageFailed = ref(false)
const exportingPdf = ref(false)
const importInput = ref<HTMLInputElement>()
const queueIds = ref<string[]>([])
const round = ref(0)
const collapseRequest = ref(0)
const activeProgress = computed(() => demoMode.value ? demoProgress.value : progress.value)
const sourceQuestions = computed(() => demoMode.value ? [demoQuestion] : questions)
const queueIdSet = computed(() => new Set(queueIds.value))
const { deadlines: autoHideDeadlines, hidden: hiddenMastered, previous: autoHidePriorProgress, cancel: cancelAutoHide, save: saveAutoHides, restore: restoreAutoHides, schedule: scheduleAutoHide, flush: flushAutoHides, reconcile: reconcileAutoHides, reveal: revealHidden } = usePracticeAutoHide({
  collection: props.collection, progress: activeProgress, paused: exportingPdf, demo: demoMode,
  canAutoHide: id => {
    const question = questionById.get(id)
    return Boolean(question && !question.challenge)
  },
  isRemovedView: () => mode.value === 'removed',
  onHide: id => { if (mode.value !== 'challenge' && !viewingMistakes.value && id !== revealedBreakpointId.value) removeFromQueue(id) },
  onFailure: () => { storageFailed.value = true },
})

function currentLocation(id: string, offset = 0): PracticeLocation {
  return {
    questionId: id, view: mode.value, year: selectedYear.value, paper: selectedPaper.value,
    status: statusFilter.value, type: typeFilter.value, level: levelFilter.value, keyword: keyword.value,
    offset, updatedAt: Date.now(),
  }
}

function updateBreakpoints(id: string, location?: PracticeLocation) {
  const next = readPracticeBreakpoints(props.collection).filter(item => item.questionId !== id)
  if (location) next.unshift(location)
  if (savePracticeBreakpoints(props.collection, next)) {
    breakpoints.value = next
    notice.value = location ? '已设为断点。' : '已取消断点。'
  } else notice.value = '浏览器暂时无法保存断点。'
}

function toggleBreakpoint(id: string) {
  if (demoMode.value || !queueIdSet.value.has(id) || progress.value[id]?.deletedAt) return
  updateBreakpoints(id, breakpointIds.value.has(id) ? undefined : currentLocation(id))
}

const { interaction: trackQuestionInteraction, schedule: scheduleLocationSave, finish: finishLocationTracking, remember: rememberQuestion, isActive: locationPageActive } = usePracticePosition({
  collection: props.collection, paused: computed(() => resuming.value || exportingPdf.value),
  capture: (id, element) => {
    if (demoMode.value || mode.value === 'removed' || !queueIdSet.value.has(id) || progress.value[id]?.removed) return
    return currentLocation(id, Math.round(-element.getBoundingClientRect().top))
  },
  onFinish: () => refreshResumeLocations(), onSaved: () => refreshResumeLocations(true),
  onFailure: () => { notice.value = '浏览器暂时无法保存上次做题位置。' },
})
const retainedCount = computed(() => questions.filter(q => !progress.value[q.id]?.deletedAt).length)
const visibleQuestions = computed(() => questions.filter(q => !progress.value[q.id]?.removed && !progress.value[q.id]?.deletedAt))
const challengeSections = computed(() => groupPracticeChallenges(catalog.challenges.filter(q => !progress.value[q.id]?.removed && !progress.value[q.id]?.deletedAt), challengeTopics))
const challengeChapters = computed(() => groupChallengeChapters(challengeSections.value))
const activeChallengeSection = computed(() => {
  if (mode.value !== 'challenge') return undefined
  const linked = linkedQuestion.value
  return (linked ? challengeSections.value.find(section => section.questions.includes(linked)) : undefined)
    ?? challengeSections.value.find(section => section.id === route.query.topic)
    ?? challengeSections.value[0]
})
const activeChallengeTopic = computed(() => activeChallengeSection.value?.id)
const removedCount = computed(() => questions.filter(q => progress.value[q.id]?.removed && !progress.value[q.id]?.deletedAt).length)
const pendingCount = computed(() => visibleQuestions.value.filter(q => isPending(progress.value[q.id])).length)
const notedCount = computed(() => visibleQuestions.value.filter(q => hasNote(progress.value[q.id])).length)
const favoriteCount = computed(() => visibleQuestions.value.filter(q => !q.challenge && progress.value[q.id]?.favorite).length)
const challengeCount = computed(() => catalog.challenges.filter(q => !progress.value[q.id]?.removed && !progress.value[q.id]?.deletedAt).length)
const hiddenInScope = computed(() => mode.value === 'challenge' ? 0 : questions.filter(q => hiddenMastered.value.has(q.id) && isCurrentScope(q)).length)
const workspaceTitle = computed(() => mode.value === 'all' ? (papers.value.find(paper => paper.id === selectedPaper.value)?.title.replace('李林880 · ', '') ?? heading.value) : mode.value === 'challenge' ? challengeTitle : mode.value === 'review' ? viewingFavorites.value ? favoriteTitle : '错题库' : mode.value === 'notes' ? '题目笔记' : '已移除题目')
const selectedMockPaper = computed(() => catalog.papers.some(paper => paper.id === selectedPaper.value && paper.series !== 'real'))
const workspaceSubtitle = computed(() => mode.value === 'removed' ? '移除满 5 小时后自动清理，到期前可恢复。' : mode.value === 'all' ? isBook ? `2027 版 · ${selectedChapter.value?.types.length ?? 0} 个题型` : selectedMockPaper.value ? '模拟试卷与配套练习' : '数学二真题与配套练习' : `${isBook ? '李林 880' : '试卷题库'} · ${selectedYear.value ? papers.value.find(paper => paper.id === selectedPaper.value)?.title ?? '' : '全部' + (isBook ? '章节' : '试卷')}`)
const masteredCount = computed(() => visibleQuestions.value.filter(q => progress.value[q.id]?.mastery === 'mastered').length)
function isCurrentScope(q: (typeof questions)[number]) {
  if (mode.value === 'challenge') return activeChallengeSection.value?.questions.includes(q) ?? false
  return mode.value === 'review' || demoMode.value || (['notes', 'removed'].includes(mode.value) && !selectedYear.value) || (q.challenge !== 'standalone' && paperKey(q) === selectedPaper.value)
}
function matchesQuestion(q: (typeof questions)[number], view = mode.value) {
  const item = activeProgress.value[q.id]
  const retainPriorStatus = view !== 'challenge' && autoHideDeadlines.value[q.id] && statusFilter.value !== 'mastered' && !isFavoriteFilter(statusFilter.value)
  const filterItem = retainPriorStatus ? autoHidePriorProgress.get(q.id) : item
  return !item?.deletedAt && (view === 'removed' ? Boolean(item?.removed) : !item?.removed)
    && (view !== 'review' || !viewingMistakes.value || isPending(item))
    && (view !== 'review' || !goodQuestionView.value || !q.challenge)
    && (view !== 'notes' || hasNote(item))
    && (typeFilter.value === 'all' || q.questionTypes?.some(type => type.id === typeFilter.value))
    && (levelFilter.value === 'all' || q.level === levelFilter.value)
    && matchesPracticeStatus(filterItem, statusFilter.value)
    && (!normalizedKeyword.value || `${catalog.searchText.get(q.id) ?? q.stem.toLowerCase()} ${view === 'notes' ? item?.note?.toLowerCase() ?? '' : ''}`.includes(normalizedKeyword.value))
}
function isListed(q: (typeof questions)[number], view = mode.value) {
  if (view === mode.value && isCurrentScope(q)) return queueIdSet.value.has(q.id)
  return matchesQuestion(q, view) && (!hiddenMastered.value.has(q.id) || Boolean(activeProgress.value[q.id]?.favorite))
}
const allDisplayCount = computed(() => questions.filter(q => q.challenge !== 'standalone' && (mode.value === 'challenge' ? !progress.value[q.id]?.removed && !progress.value[q.id]?.deletedAt : isListed(q, 'all'))).length)
const papers = computed(() => catalog.papers.flatMap(({ questions: group, ...paper }) => {
  const retained = group.filter(q => !progress.value[q.id]?.deletedAt)
  return retained.length ? [{ ...paper, count: retained.filter(q => isListed(q)).length, practiceCount: retained.filter(q => !progress.value[q.id]?.removed).length }] : []
}))
const directoryPapers = computed(() => ['removed', 'notes'].includes(mode.value) ? papers.value.filter(item => item.count > 0) : papers.value)
const directoryTotal = computed(() => papers.value.reduce((sum, item) => sum + item.count, 0)
  + catalog.challenges.filter(q => q.challenge === 'standalone' && isListed(q)).length)
const bookDirectory = computed(() => directoryPapers.value.filter(item => item.book))
const examDirectoryView = computed(() => !selectingPaper.value && (mode.value === 'notes' || mode.value === 'removed') ? mode.value : 'all')
const examDirectory = computed(() => examDirectoryView.value === mode.value ? directoryPapers.value : papers.value.map(item => ({ ...item, count: item.practiceCount })))
const examGroups = computed(() => practicePaperSeries.map(series => ({
  ...series, papers: examDirectory.value.filter(paper => paper.series === series.id),
})).filter(group => group.papers.length))
const expandedGroups = ref<string[]>([])
watch(selectedPaper, id => {
  const group = examGroups.value.find(group => group.papers.some(paper => paper.id === id))
  if (group && !expandedGroups.value.includes(group.id)) expandedGroups.value.push(group.id)
}, { immediate: true })
function toggleGroup(id: string, event: Event) {
  const open = (event.target as HTMLDetailsElement).open
  expandedGroups.value = open ? [...new Set([...expandedGroups.value, id])] : expandedGroups.value.filter(value => value !== id)
}
const filtered = computed(() => (mode.value === 'challenge' ? catalog.challenges : sourceQuestions.value).filter(q => isCurrentScope(q) && matchesQuestion(q)))
const queue = computed(() => queueIds.value.map(id => questionById.get(id)).filter(q => q !== undefined))
const heading = computed(() => demoMode.value ? '错题示例' : mode.value === 'removed' ? (isBook ? '880 · 已移除题目' : '试卷 · 已移除题目') : mode.value === 'notes' ? (isBook ? '880 · 题目笔记' : '试卷 · 题目笔记') : mode.value === 'review' ? `${isBook ? '李林 880' : '试卷'} · ${practiceStatusLabels[statusFilter.value]}` : isBook ? '李林 880 · 按题型练习' : '数学二试卷错题本')
const markedInQueue = computed(() => queue.value.filter(q => activeProgress.value[q.id]?.mastery).length)
const paperScope = computed(() => {
  const selected = papers.value.find(item => item.id === selectedPaper.value)
  return selected ? selected.title : isBook ? '李林 880' : '错题卷'
})
const questionGroupKey = (q: PracticeQuestion) => q.challenge === 'standalone' ? 'challenge' : paperKey(q)
const yearGroups = computed(() => [...new Set(queue.value.map(questionGroupKey))].map(id => {
  const group = queue.value.filter(q => questionGroupKey(q) === id)
  if (id === 'challenge') return { id, title: challengeTitle, label: '', questions: group, sections: [{ id, title: '', questions: group }] }
  const chapter = ll880Chapters.find(item => item.id === id)
  const types = chapter?.types ?? [...new Map(group.flatMap(q => q.questionTypes ?? []).map(type => [type.id, type])).values()]
  const sections = types.filter(type => typeFilter.value === 'all' || type.id === typeFilter.value).map(type => ({ id: type.id, title: type.title, questions: group.filter(q => typeFilter.value === 'all' ? q.questionTypes?.[0]?.id === type.id : q.questionTypes?.some(item => item.id === type.id)) })).filter(section => section.questions.length)
  const ungrouped = group.filter(q => !q.questionTypes?.length)
  if (ungrouped.length) sections.push({ id, title: '', questions: ungrouped })
  const label = mode.value === 'removed' ? '已移除题目' : mode.value === 'notes' ? '有笔记的题目' : chapter ? '2027 版 · 原分类题型' : group.every(q => q.kind === 'exercise') ? '非真题配套练习' : group[0].paperId ? '模拟卷与配套练习' : '真题与配套练习'
  return { id, title: group[0].paperTitle ?? `${group[0].year} 年数学二`, label, questions: group, sections }
}))
type PracticeSection = { id: string; title: string; questions: PracticeQuestion[]; guide?: string; guideTitle?: string }
type PracticeGroup = { id: string; title: string; label: string; questions: PracticeQuestion[]; sections: PracticeSection[] }
const displayGroups = computed<PracticeGroup[]>(() => {
  if (mode.value === 'challenge') {
    const section = activeChallengeSection.value
    return section ? [{ id: 'challenge', title: challengeTitle, label: '', questions: queue.value, sections: [{ ...section, questions: queue.value }] }] : []
  }
  if (viewingMistakes.value || goodQuestionView.value) return groupMistakesByChapter(queue.value, ll880Chapters).map(group => ({
    ...group, sections: [{ id: group.id, title: '', questions: group.questions }],
  }))
  return viewingFavorites.value ? [] : yearGroups.value
})
const readingOrder = computed(() => displayGroups.value.flatMap(group => group.sections.flatMap(section => section.questions)))
const readingNumbers = computed(() => new Map(readingOrder.value.map((question, index) => [question.id, index + 1])))
const readingIndex = ref(0)
const narrowedPractice = computed(() => Boolean(normalizedKeyword.value) || statusFilter.value !== defaultStatus())
let readingFrame = 0
let readingCards: HTMLElement[] = []

function updateReadingPosition() {
  if (!readingCards.length) {
    readingIndex.value = 0
    return
  }
  const anchor = (practiceBar.value?.getBoundingClientRect().bottom ?? 0) + 54
  let first = 0
  let last = readingCards.length - 1
  while (first < last) {
    const middle = Math.floor((first + last) / 2)
    if (readingCards[middle].getBoundingClientRect().bottom > anchor) last = middle
    else first = middle + 1
  }
  const atEnd = window.scrollY > 0 && window.scrollY + window.innerHeight >= document.documentElement.scrollHeight - 2
  readingIndex.value = atEnd ? readingCards.length - 1 : first
}

function scheduleReadingPosition() {
  if (readingFrame) return
  readingFrame = window.requestAnimationFrame(() => {
    readingFrame = 0
    updateReadingPosition()
  })
}

function refreshReadingCards() {
  readingCards = readingOrder.value.flatMap(question => {
    const card = document.getElementById(question.id)
    return card ? [card] : []
  })
  scheduleReadingPosition()
}
if (!isBook) watch([readingOrder, round], refreshReadingCards, { flush: 'post' })

function jumpToQuestion(index: number) {
  const card = readingCards[index]
  if (!card) return
  readingIndex.value = index
  card.scrollIntoView({ block: 'start', behavior: 'instant' })
  card.focus({ preventScroll: true })
  rememberQuestion(card.id)
}

async function openDirectory(choosePaper = false) {
  finishLocationTracking()
  selectingPaper.value = choosePaper
  if (!(directoryPanel.value instanceof HTMLDialogElement)) return
  directoryPanel.value.showModal()
  if (choosePaper) {
    await nextTick()
    paperDirectoryHeading.value?.focus()
  }
}
function closeDirectory() {
  directoryOpen.value = false
  if (directoryPanel.value instanceof HTMLDialogElement) directoryPanel.value.close()
}
function closePracticeTools(event: FocusEvent) {
  const tools = practiceTools.value
  if (tools && !tools.contains(event.relatedTarget as Node | null)) tools.open = false
}
function togglePracticeFilters() {
  finishLocationTracking()
  filtersOpen.value = !filtersOpen.value
  if (filtersOpen.value) window.scrollTo({ top: 0, behavior: 'instant' })
}
let noticeTimer: number | undefined

async function collapseAllQuestions(trigger: HTMLButtonElement) {
  const top = trigger.getBoundingClientRect().top
  collapseRequest.value += 1
  await nextTick()
  // 前面的卡片缩短后，尽量让刚点击的按钮留在原来的视口位置。
  if (trigger.isConnected) {
    window.scrollBy({ top: trigger.getBoundingClientRect().top - top, behavior: 'instant' })
  }
}

function restartQueue() {
  // 标记后先保留当前卡片，由独立计时器在 30 秒后移出。
  updateQueue()
  round.value += 1
}
function updateQueue() {
  const next = filtered.value
    .filter(q => mode.value === 'challenge' || viewingMistakes.value || q.id === revealedBreakpointId.value || !hiddenMastered.value.has(q.id) || activeProgress.value[q.id]?.favorite)
    .map(q => q.id)
  if (next.length !== queueIds.value.length || next.some((id, index) => queueIds.value[index] !== id)) queueIds.value = next
}
function removeFromQueue(id: string) {
  const card = document.getElementById(id)
  const hadFocus = Boolean(card?.contains(document.activeElement))
  const cards = Array.from(document.querySelectorAll<HTMLElement>('.question-card'))
  const index = cards.findIndex(element => element.id === id)
  const focusTarget = cards[index + 1] ?? cards[index - 1]
  queueIds.value = queueIds.value.filter(value => value !== id)
  if (hadFocus) nextTick(() => { if (focusTarget?.isConnected) focusTarget.focus({ preventScroll: true }); else document.getElementById('practice-main')?.focus({ preventScroll: true }) })
}
function showHiddenMastered() {
  revealHidden()
  statusFilter.value = 'all'
  restartQueue()
}
restoreAutoHides()
watch(statusFilter, value => { if (!resuming.value && (value === 'all' || value === 'mastered')) revealHidden() }, { flush: 'sync' })
watch([mode, goodQuestionView], () => { statusFilter.value = defaultStatus() })
watch([mode, selectedYear, selectedPaper, demoMode, activeChallengeTopic], () => {
  if (!resuming.value) revealedBreakpointId.value = ''
  restartQueue()
}, { immediate: true })
watch([keyword, statusFilter, typeFilter, levelFilter], () => {
  if (!resuming.value) revealedBreakpointId.value = ''
  updateQueue()
})
watch(selectedPaper, () => { typeFilter.value = 'all'; levelFilter.value = 'all' })
watch(notice, () => {
  if (noticeTimer) window.clearTimeout(noticeTimer)
  if (notice.value) noticeTimer = window.setTimeout(() => { notice.value = '' }, 3500)
})

async function jumpToRoute() {
  if (resuming.value) return
  await nextTick()
  const requested = String(route.query.question ?? '')
  const questionElement = queueIds.value.includes(requested) ? document.getElementById(requested) : null
  const topicElement = activeChallengeTopic.value && (route.query.topic || requested)
    ? document.getElementById('practice-challenge-topic-' + activeChallengeTopic.value) : null
  const destination = questionElement ?? topicElement
  const yearElement = document.getElementById('practice-main')
  if (!isBook && !destination) {
    window.scrollTo({ top: 0, behavior: 'instant' })
    return
  }
  const target = destination ?? yearElement
  if (target) {
    target.scrollIntoView({ block: 'start', behavior: isBook ? 'auto' : 'instant' })
    destination?.focus({ preventScroll: true })
  }
}
watch(() => [route.query.year, route.query.paper, route.query.question, route.query.view, route.query.topic], jumpToRoute)

const challengeTopicLocation = (topic: string) => ({ name: routeName, query: { view: 'challenge', topic } })

function selectChallengeTopic(event: MouseEvent, topic: string) {
  if (event.button !== 0 || event.metaKey || event.ctrlKey || event.shiftKey || event.altKey) return
  event.preventDefault()
  finishLocationTracking()
  if (route.query.topic === topic && !route.query.question) return jumpToRoute()
  return router.push(challengeTopicLocation(topic))
}
async function selectView(view: PracticeLocation['view'] | 'favorites', targetYear = ['notes', 'removed'].includes(view) ? '' : selectedYear.value, targetPaper = view === 'all' ? selectedPaper.value : '') {
  finishLocationTracking()
  closeDirectory()
  if (view === 'favorites') statusFilter.value = 'favorites'
  else if (view === 'review') statusFilter.value = 'pending'
  else if (view !== mode.value) statusFilter.value = 'all'
  typeFilter.value = 'all'
  levelFilter.value = 'all'
  const showPaper = (view === 'all' || view === 'notes' || view === 'removed') && targetYear
  await router.push({ name: routeName, query: { ...(view !== 'all' ? { view } : {}), ...(showPaper ? { year: targetYear } : {}), ...(showPaper && targetPaper && targetPaper !== targetYear ? { paper: targetPaper } : {}) } })
  await jumpToRoute()
}
async function selectFavorites() {
  if (!isBook) return selectView('favorites')
  await selectView('review')
  statusFilter.value = 'favorites'
}
type ProgressPatch = Partial<Omit<QuestionProgress, 'deletedAt' | 'updatedAt'>>
function persist(id: string, patch: ProgressPatch | ((previous: QuestionProgress) => ProgressPatch | undefined)) {
  if (!demoMode.value) progress.value = mergeProgress(readPracticeProgress(), progress.value)
  const target = demoMode.value ? demoProgress : progress
  const previous = target.value[id] ?? { note: '', updatedAt: 0, reviews: 0 }
  if (previous.deletedAt || (previous.removed && previous.removedAt && Date.now() >= previous.removedAt + REMOVED_RETENTION_MS)) {
    window.dispatchEvent(new Event(PRACTICE_PROGRESS_SAVED_EVENT))
    notice.value = '这道题已到期自动清理。'
    return false
  }
  const changes = typeof patch === 'function' ? patch(previous) : patch
  if (!changes) return false
  target.value = { ...target.value, [id]: { ...previous, ...changes, updatedAt: Date.now() } }
  if (!demoMode.value) {
    progress.value = mergeProgress(readPracticeProgress(), progress.value)
    storageFailed.value = !savePracticeProgress(progress.value)
    rememberQuestion(id)
  }
  return true
}
function markPatch(current: QuestionProgress, mastery: Mastery): ProgressPatch {
  return {
    ...practiceMasteryPatch(current, mastery),
    attemptedAt: Date.now(),
  }
}
const missedPointNotice = (id: string) => questionById.get(id)?.challenge ? '已标记「之前没有注意的点」。' : '已标记「之前没有注意的点」，并加入收藏。'
function mark(id: string, mastery: Mastery, cancel = false) {
  const previous = autoHidePriorProgress.has(id) ? autoHidePriorProgress.get(id) : activeProgress.value[id]
  if (!persist(id, current => cancel ? clearPracticeMasteryPatch(current, mastery) : markPatch(current, mastery))) return
  cancelAutoHide(id)
  hiddenMastered.value.delete(id)
  if (!cancel && mastery === 'mastered') scheduleAutoHide(id, previous)
  else saveAutoHides()
  if (statusFilter.value !== 'unmarked' && queueIdSet.value.has(id) && !matchesQuestion(questionById.get(id)!)) removeFromQueue(id)
  notice.value = demoMode.value ? '示例状态已更新' : cancel ? (mastery === 'mastered' ? '已取消掌握标记。' : '已取消错因。') : mastery === MISSED_POINT_MASTERY ? missedPointNotice(id) : mastery === 'mastered' ? (questionById.get(id)?.challenge || mode.value === 'removed' ? '已标记为掌握。' : activeProgress.value[id]?.favorite ? '已掌握，收藏仍保留。' : '已掌握，30 秒后自动隐藏；改标错因可取消。') : isBook ? '已加入 880 错题库' : '已加入试卷错题库'
}
function removeMistake(id: string) {
  if (!viewingMistakes.value || !persist(id, current => {
    if (!current.removed && isPending(current)) return { ...markPatch(current, 'mastered'), mistakeReason: undefined }
  })) return
  cancelAutoHide(id)
  hiddenMastered.value.delete(id)
  saveAutoHides()
  removeFromQueue(id)
  notice.value = '已从错题库删除，原题已标为掌握。'
}
function changeFavorite(id: string, reason?: FavoriteReason) {
  cancelAutoHide(id)
  hiddenMastered.value.delete(id)
  if (!persist(id, current => {
    if (reason === MISSED_POINT_FAVORITE && !current.favoriteReasons?.includes(reason)) {
      return markPatch(current, MISSED_POINT_MASTERY)
    }
    return togglePracticeFavorite(current, reason)
  })) return
  const updated = activeProgress.value[id]
  const markedMissedPoint = reason === MISSED_POINT_FAVORITE && updated?.favoriteReasons?.includes(reason)
  if (!updated?.favorite && updated?.mastery === 'mastered') scheduleAutoHide(id, updated)
  else saveAutoHides()
  const checkFilter = isFavoriteFilter(statusFilter.value) || (markedMissedPoint && statusFilter.value !== 'unmarked')
  if (checkFilter && queueIdSet.value.has(id) && !matchesQuestion(questionById.get(id)!)) removeFromQueue(id)
  notice.value = markedMissedPoint ? missedPointNotice(id) : questionById.get(id)?.challenge ? '已更新难点攻克标签。' : updated?.favorite ? reason ? '已更新收藏原因。' : '已加入好题收藏。' : '已取消收藏。'
}
function recordAttempt(id: string, correct: boolean | undefined) {
  if (correct === false) mark(id, 'wrong')
  else persist(id, { attemptedAt: Date.now() })
}
function saveNote(id: string, note: string) {
  if (demoMode.value) { persist(id, { note }); return }
  noteDrafts.set(id, note)
  const now = performance.now()
  if (noteSaveTimer === undefined) noteSaveStarted = now
  else window.clearTimeout(noteSaveTimer)
  noteSaveTimer = window.setTimeout(flushNotes, Math.min(300, Math.max(0, 1500 - (now - noteSaveStarted))))
}
function flushNotes() {
  if (noteSaveTimer !== undefined) window.clearTimeout(noteSaveTimer)
  noteSaveTimer = undefined
  for (const [id, note] of noteDrafts) {
    persist(id, { note })
    noteDrafts.delete(id)
  }
}
function flushNotesWhenHidden() { if (document.hidden) flushNotes() }
function refreshNotesQueue() {
  flushNotes()
  // 清空笔记后等编辑结束再移出，避免输入途中卡片消失。
  if (mode.value === 'notes') updateQueue()
}
function removeQuestion(id: string) {
  cancelAutoHide(id)
  hiddenMastered.value.delete(id)
  saveAutoHides()
  if (!persist(id, { removed: true, removedAt: Date.now() })) return
  queueIds.value = queueIds.value.filter(item => item !== id)
  undoRemovalId.value = id
  notice.value = '已移除，5 小时后自动清理；到期前可恢复。'
}
function restoreQuestion(id: string) {
  if (!persist(id, { removed: false, removedAt: undefined })) return
  updateQueue()
  undoRemovalId.value = ''
  notice.value = '题目已恢复，做题状态、笔记和收藏已保留。'
}
const workbookTitle = computed(() => {
  if (isBook) return `李林 880 · ${workspaceTitle.value}`
  return mode.value === 'all' ? workspaceTitle.value : `数学二试卷 · ${workspaceTitle.value}`
})
function workbookSections(): WorkbookSection[] {
  const includeSource = mode.value !== 'all' || isBook || queue.value.some(question => question.kind !== 'original')
  if (!isBook && mode.value === 'all') return workbookPaperSections(queue.value, includeSource)
  if (viewingFavorites.value && !goodQuestionView.value) return [{ title: '', questions: queue.value.map(question => workbookQuestion(question, includeSource)) }]
  return displayGroups.value.flatMap(group => group.sections.map(section => ({
    title: displayGroups.value.length === 1 && group.title === workspaceTitle.value ? section.title : [group.title, section.title].filter(Boolean).join(' · '),
    questions: section.questions.map(question => workbookQuestion(question, includeSource)),
  })))
}
watch(exportingPdf, busy => { if (!busy) flushAutoHides() })

async function exportBackup() {
  flushNotes()
  const snapshot = progress.value
  try {
    const noteImages = await backupNoteImages(Object.values(snapshot).map(item => item.note))
    const blob = new Blob([JSON.stringify({ version: 1, exportedAt: new Date().toISOString(), progress: snapshot, noteImages }, null, 2)], { type: 'application/json' })
    const url = URL.createObjectURL(blob)
    const link = document.createElement('a')
    link.href = url; link.download = '数学二错题复习进度.json'; link.click()
    window.setTimeout(() => URL.revokeObjectURL(url), 1000)
    notice.value = '已导出做题状态、笔记、收藏和移除记录。'
  } catch { notice.value = '无法读取笔记图片，导出进度失败，请重试。' }
}
async function importBackup(event: Event) {
  const input = event.target as HTMLInputElement
  const file = input.files?.[0]
  if (!file) return
  try {
    if (file.size > noteBackupLimit) throw new Error('文件过大')
    const data = JSON.parse(await file.text())
    if (data.version !== 1 || !data.progress || typeof data.progress !== 'object' || Array.isArray(data.progress)) throw new Error('备份格式不正确')
    const incoming = normalizeProgress(data.progress)
    await restoreNoteImages(data.noteImages, Object.values(incoming).map(item => item.note))
    flushNotes()
    progress.value = mergeProgress(progress.value, incoming)
    reconcileAutoHides()
    saveAutoHides()
    storageFailed.value = !savePracticeProgress(progress.value)
    restartQueue()
    notice.value = '进度已恢复，同一道题保留较新的记录。'
  } catch { notice.value = '无法恢复，请检查 JSON 进度备份及图片文件大小（总大小不超过 100 MB）。' }
  input.value = ''
}
function syncProgress(event: Event) {
  if (event instanceof CustomEvent && event.detail?.saved === false) { storageFailed.value = true; return }
  const key = event instanceof StorageEvent ? event.key : null
  if (key === PRACTICE_STORAGE_KEY || key === practiceAutoHideKey(props.collection) || key === null) {
    progress.value = readPracticeProgress()
    restoreAutoHides()
    updateQueue()
  }
  if (!key || key === PRACTICE_STORAGE_KEY || key.startsWith('math2-practice-location-')) refreshResumeLocations()
  if (!key || key === practiceBreakpointKey(props.collection)) breakpoints.value = readPracticeBreakpoints(props.collection)
}
async function resumeLocation(saved: PracticeLocation | undefined, exact = false) {
  const original = questionById.get(saved?.questionId ?? '')
  if (!saved || !original || resuming.value || (exact && progress.value[original.id]?.deletedAt)) return
  if (exact) finishLocationTracking()
  resuming.value = true
  revealedBreakpointId.value = exact ? saved.questionId : ''
  let resumedId = ''
  try {
    closeDirectory()
    if (practiceTools.value) practiceTools.value.open = false
    const view = savedLocationView(saved, original)
    const topic = view === 'challenge' ? challengeSections.value.find(section => section.questions.includes(original))?.id : undefined
    const showPaper = view !== 'challenge' && original.challenge !== 'standalone'
    await router.push({ name: routeName, query: {
      ...(view !== 'all' ? { view } : {}),
      ...(topic ? { topic } : {}),
      ...(showPaper && saved.year ? { year: saved.year } : {}),
      ...(showPaper && saved.paper && saved.paper !== saved.year ? { paper: saved.paper } : {}),
    } })
    await nextTick()
    if (!locationPageActive()) return
    statusFilter.value = view === 'challenge' && saved.view !== view ? 'all' : saved.view === 'review' && ['all', 'mastered', 'unmarked'].includes(saved.status) ? 'pending' : saved.status
    typeFilter.value = chapterTypes.value.some(type => type.id === saved.type) ? saved.type : 'all'
    levelFilter.value = saved.level
    keyword.value = saved.keyword
    await nextTick()
    restartQueue()
    await nextTick()
    let target = queue.value.find(q => q.id === saved.questionId)
    if (!target && !exact) {
      const available = new Set(queueIds.value)
      const index = questions.findIndex(q => q.id === saved.questionId)
      target = questions.slice(index + 1).find(q => available.has(q.id)) ?? questions.slice(0, index).reverse().find(q => available.has(q.id))
    }
    if (!target) {
      const removed = progress.value[original.id]?.removed
      const query = original.challenge === 'standalone'
        ? { view: removed ? 'removed' : 'challenge', ...(!removed && topic ? { topic } : {}) }
        : { year: String(original.year), ...(original.paperId ? { paper: original.paperId } : {}), ...(removed ? { view: 'removed' } : {}) }
      await router.replace({ name: routeName, query })
      await nextTick()
      statusFilter.value = 'all'; typeFilter.value = 'all'; levelFilter.value = 'all'; keyword.value = ''
      await nextTick()
      restartQueue()
      await nextTick()
      target = queue.value.find(q => q.id === saved.questionId) ?? (exact ? undefined : queue.value[0])
    }
    const element = target ? document.getElementById(target.id) : null
    if (element && target) {
      element.scrollIntoView({ block: 'start' })
      await Promise.all([document.fonts.ready, ...Array.from(element.querySelectorAll('img')).map(img => { img.loading = 'eager'; return img.decode().catch(() => undefined) })])
      if (!locationPageActive()) return
      if (exact) {
        element.scrollIntoView({ block: 'start', behavior: 'instant' })
      } else {
        const offset = target.id === saved.questionId ? Math.max(-Math.min(160, window.innerHeight / 4), Math.min(saved.offset, element.getBoundingClientRect().height - 80)) : 0
        const visibleOffset = practiceBar.value && offset <= 0 ? Math.min(offset, -practiceBar.value.offsetHeight - 12) : offset
        window.scrollTo({ top: Math.max(0, window.scrollY + element.getBoundingClientRect().top + visibleOffset), behavior: 'instant' })
      }
      element.focus({ preventScroll: true })
      resumedId = target.id
      notice.value = exact ? '已返回断点。' : target.id === saved.questionId ? '已回到上次做题位置。' : '上次题目已不在当前筛选中，已定位到附近的题目。'
    } else notice.value = exact ? '断点题目已不可用。' : '上次题目已隐藏，当前筛选下暂无待做题目；可重新显示已隐藏题目。'
  } finally {
    resuming.value = false
    if (!exact && locationPageActive() && resumedId) rememberQuestion(resumedId)
  }
}
watch([keyword, statusFilter, typeFilter, levelFilter], () => { nextTick(scheduleLocationSave) })
onBeforeRouteLeave(flushNotes)
onBeforeRouteUpdate(flushNotes)
onMounted(() => {
  window.addEventListener('storage', syncProgress)
  window.addEventListener(PRACTICE_REMOVALS_CHANGED_EVENT, syncProgress)
  window.addEventListener('pagehide', flushNotes)
  document.addEventListener('visibilitychange', flushNotesWhenHidden)
  if (!isBook) {
    refreshReadingCards()
    window.addEventListener('scroll', scheduleReadingPosition, { passive: true })
    window.addEventListener('resize', scheduleReadingPosition)
  }
  jumpToRoute()
})
onBeforeUnmount(() => {
  flushNotes()
  window.removeEventListener('storage', syncProgress)
  window.removeEventListener(PRACTICE_REMOVALS_CHANGED_EVENT, syncProgress)
  window.removeEventListener('pagehide', flushNotes)
  document.removeEventListener('visibilitychange', flushNotesWhenHidden)
  window.removeEventListener('scroll', scheduleReadingPosition)
  window.removeEventListener('resize', scheduleReadingPosition)
  if (readingFrame) window.cancelAnimationFrame(readingFrame)
  if (noticeTimer) window.clearTimeout(noticeTimer)
})
</script>

<template>
  <div class="practice-page" :class="{ 'exam-practice': !isBook }">
    <PracticeImagePreview ref="imagePreview" />
    <MathHeader v-if="isBook" hide-search />
    <header v-else ref="practiceBar" class="practice-bar">
      <div class="practice-bar-inner">
        <button type="button" class="practice-bar-icon practice-back" aria-label="返回选卷目录" title="返回选卷目录" aria-haspopup="dialog" aria-controls="exam-directory" @click="openDirectory(true)"><ArrowLeft aria-hidden="true" /></button>
        <h1 class="practice-bar-title" :aria-label="workspaceTitle">
          <button type="button" class="practice-directory-toggle" aria-label="打开试卷与复习目录" aria-haspopup="dialog" aria-controls="exam-directory" @click="openDirectory()">
            <PanelLeft aria-hidden="true" /><span>{{ workspaceTitle }}</span><ChevronDown aria-hidden="true" />
          </button>
        </h1>
        <div class="practice-bar-actions">
          <div v-if="readingOrder.length" class="question-navigation" role="group" aria-label="题目定位">
            <button type="button" class="practice-bar-icon step-question" aria-label="上一题" title="上一题" :disabled="readingIndex <= 0" @click="jumpToQuestion(readingIndex - 1)"><ChevronLeft aria-hidden="true" /></button>
            <label class="question-jump">
              <ListOrdered aria-hidden="true" />
              <span aria-hidden="true">{{ readingIndex + 1 }} / {{ readingOrder.length }}</span>
              <select :value="readingIndex" aria-label="跳转题目" @change="jumpToQuestion(Number(($event.target as HTMLSelectElement).value))">
                <option v-for="(question, index) in readingOrder" :key="question.id" :value="index">{{ index + 1 }} / {{ readingOrder.length }} · {{ question.source }}</option>
              </select>
            </label>
            <button type="button" class="practice-bar-icon step-question" aria-label="下一题" title="下一题" :disabled="readingIndex >= readingOrder.length - 1" @click="jumpToQuestion(readingIndex + 1)"><ChevronRight aria-hidden="true" /></button>
          </div>
          <button type="button" class="practice-bar-icon practice-filter-toggle" :class="{ 'is-filtered': narrowedPractice }" :aria-expanded="filtersOpen" aria-controls="practice-filters" aria-label="筛选题目" title="筛选题目" @click="togglePracticeFilters"><SlidersHorizontal aria-hidden="true" /></button>
          <details ref="practiceTools" class="practice-tools" @focusout="closePracticeTools" @keydown.esc="practiceTools?.querySelector('summary')?.focus(); practiceTools && (practiceTools.open = false)">
            <summary class="practice-bar-icon" aria-label="练习工具" title="练习工具"><Ellipsis aria-hidden="true" /></summary>
            <div class="practice-tools-panel">
              <section v-if="resumeOptions.length" class="practice-recent" aria-label="继续做题">
                <h2>继续做题</h2>
                <button v-for="(option, index) in resumeOptions" :key="option.key" type="button" class="practice-tools-item" :title="option.label" :disabled="resuming" @click="resumeLocation(lastLocations[index])">
                  <PracticeIcon name="clock" /><span>{{ option.label }}</span>
                </button>
              </section>
              <WorkbookExport v-model:busy="exportingPdf" :disabled="!queue.length" :title="workbookTitle" :sections="workbookSections" />
              <button type="button" class="practice-tools-item" :disabled="!queue.length" @click="collapseAllQuestions($event.currentTarget as HTMLButtonElement)"><PracticeIcon name="close" />一键收起展开内容</button>
              <RouterLink class="practice-tools-item" to="/"><ArrowLeft aria-hidden="true" />返回数学站首页</RouterLink>
            </div>
          </details>
        </div>
      </div>
      <progress class="practice-reading-progress" :style="{ visibility: readingOrder.length ? 'visible' : 'hidden' }" :value="readingOrder.length ? readingIndex + 1 : 0" :max="readingOrder.length || 1" aria-label="当前题目位置" />
    </header>
    <div class="practice-layout" :class="{ 'challenge-layout': mode === 'challenge' }">
      <component :is="isBook ? 'aside' : 'dialog'" ref="directoryPanel" :id="isBook ? undefined : 'exam-directory'" class="directory" :class="{ 'exam-directory': !isBook }" :aria-label="isBook ? '880章节与复习目录' : '试卷与复习目录'" @click.self="!isBook && closeDirectory()">
        <div v-if="!isBook" class="exam-directory-heading">
          <h2>试卷与复习目录</h2>
          <button type="button" class="practice-bar-icon" aria-label="关闭目录" title="关闭目录" autofocus @click="closeDirectory"><X aria-hidden="true" /></button>
        </div>
        <button class="return-breakpoint" :class="{ 'no-breakpoint': !latestBreakpoint && !breakpoints.length }" type="button" :disabled="!latestBreakpoint || resuming" @click="resumeLocation(latestBreakpoint?.location, true)">
          <Bookmark aria-hidden="true" />
          <span>
            <strong>返回断点</strong>
            <small v-if="latestBreakpoint" :title="latestBreakpoint.label">{{ latestBreakpoint.label }}</small>
            <small v-else>{{ breakpoints.length ? '断点题目已不可用' : '在题卡右上角设定' }}</small>
          </span>
        </button>
        <details v-if="breakpointEntries.length" class="breakpoint-directory">
          <summary><span class="folder-chevron" aria-hidden="true"></span>全部断点 <span>{{ breakpointEntries.length }}</span></summary>
          <ul class="breakpoint-list">
            <li v-for="entry in breakpointEntries" :key="entry.location.questionId">
              <button type="button" class="breakpoint-jump" :disabled="!entry.available || resuming" :title="entry.label"
                @click="resumeLocation(entry.location, true)">
                {{ entry.label }}<small v-if="!entry.available">题目已不可用</small>
              </button>
              <button type="button" class="breakpoint-remove" :aria-label="`取消断点：${entry.label}`" title="取消断点"
                @click="updateBreakpoints(entry.location.questionId)">
                <X aria-hidden="true" />
              </button>
            </li>
          </ul>
        </details>
        <button v-if="isBook" class="mobile-directory" :aria-expanded="directoryOpen" aria-controls="directory-content" @click="directoryOpen = !directoryOpen">
          <PracticeIcon name="book" />{{ isBook ? '880 章节与复习目录' : '试卷与复习目录' }}<span class="folder-chevron" aria-hidden="true"></span>
        </button>
        <div id="directory-content" class="directory-content" :class="{ open: directoryOpen }">
          <div class="directory-brand"><strong>{{ isBook ? '李林 880' : '试卷题库' }}</strong><span>{{ retainedCount }} 题</span></div>
          <nav class="collection-nav" :class="{ 'exam-collections': !isBook }" aria-label="练习与复习">
            <button :aria-pressed="mode === 'all'" :class="{ active: mode === 'all' }" @click="selectView('all')"><PracticeIcon name="book" />{{ isBook ? '章节练习' : '试卷练习' }}<span>{{ allDisplayCount }}</span></button>
            <button :aria-pressed="viewingMistakes" :class="{ active: viewingMistakes }" @click="selectView('review')"><PracticeIcon name="repeat" />错题库<span>{{ pendingCount }}</span></button>
            <button :aria-pressed="viewingFavorites" :class="{ active: viewingFavorites }" @click="selectFavorites"><PracticeIcon name="star" />{{ favoriteTitle }}<span>{{ favoriteCount }}</span></button>
            <button :aria-pressed="mode === 'notes'" :class="{ active: mode === 'notes' }" @click="selectView('notes')"><PracticeIcon name="note" />题目笔记<span>{{ notedCount }}</span></button>
            <button :aria-pressed="mode === 'removed'" :class="{ active: mode === 'removed' }" @click="selectView('removed')"><PracticeIcon name="trash" />已移除题目<span>{{ removedCount }}</span></button>
            <button v-if="!isBook" type="button" class="challenge-entry" :aria-pressed="mode === 'challenge'" :class="{ active: mode === 'challenge' }" @click="selectView('challenge')"><Target aria-hidden="true" />{{ challengeTitle }}<span>{{ challengeCount }}</span></button>
          </nav>
          <nav v-if="mode === 'notes' || mode === 'removed'" class="year-nav all-notes" aria-label="汇总题目">
            <button :aria-pressed="!selectedYear" :class="{ active: !selectedYear }" @click="selectView(mode)"><span>全部题目</span><span>{{ directoryTotal }}</span></button>
          </nav>
          <template v-if="mode !== 'review' && isBook"><div class="directory-heading">章节目录<span>{{ bookDirectory.length }} 章</span></div><nav class="year-nav book-nav" aria-label="李林880章节"><button v-for="item in bookDirectory" :key="item.id" :aria-pressed="selectedPaper === item.id" :class="{ active: selectedPaper === item.id }" @click="selectView(mode, String(item.year), item.id)"><span>{{ item.title.replace('李林880 · ', '') }}</span><span>{{ item.count }}</span></button></nav></template>
          <template v-if="!isBook && (mode !== 'review' || selectingPaper)">
            <h3 ref="paperDirectoryHeading" class="directory-heading" tabindex="-1">{{ examDirectoryView === 'removed' ? '移除试卷' : examDirectoryView === 'notes' ? '笔记试卷' : '试卷目录' }}<span>{{ examDirectory.length }} 张试卷</span></h3>
            <details v-for="group in examGroups" :key="group.id" class="exam-folder" :open="expandedGroups.includes(group.id)" @toggle="toggleGroup(group.id, $event)">
              <summary><span class="folder-chevron" aria-hidden="true"></span><span>{{ group.title }}</span><small>{{ group.papers.length }} {{ group.unit }}</small></summary>
              <nav class="year-nav" :aria-label="`${group.title}试卷目录`">
                <button v-for="item in group.papers" :key="item.id" :aria-pressed="mode === examDirectoryView && selectedPaper === item.id" :class="{ active: mode === examDirectoryView && selectedPaper === item.id }" @click="selectView(examDirectoryView, String(item.year), item.id)"><span>{{ group.id === 'real' ? item.title : item.title.split(' · ').at(-1) }}</span><span>{{ item.count }}</span></button>
              </nav>
            </details>
          </template>
          <p v-if="!papers.length" class="directory-empty">题目上传后，这里会按真题年份和模拟卷套数生成目录。</p>
          <div class="progress-card">
            <div class="progress-total"><span>已掌握</span><strong>{{ masteredCount }} <small>/ {{ visibleQuestions.length }}</small></strong></div>
            <progress :value="masteredCount" :max="visibleQuestions.length || 1" :aria-label="isBook ? '880掌握进度' : '试卷错题掌握进度'" />
            <div class="backup-actions">
              <button type="button" @click="exportBackup"><PracticeIcon name="download" />导出进度</button>
              <button type="button" @click="importInput?.click()"><PracticeIcon name="upload" />恢复进度</button>
              <input ref="importInput" hidden type="file" accept=".json,application/json" aria-label="选择进度备份" @change="importBackup" />
            </div>
            <p class="storage-hint" :class="{ 'save-failed': storageFailed }">{{ storageFailed ? '进度保存失败' : '进度保存在此浏览器' }}</p>
          </div>
        </div>
      </component>
      <main id="practice-main" tabindex="-1" @pointerdown="trackQuestionInteraction" @focusin="trackQuestionInteraction">
        <header v-if="isBook" class="workspace-heading">
          <div><p class="workspace-path">数学二<span>/</span>{{ isBook ? '880 题库' : '试卷题库' }}</p><h1>{{ workspaceTitle }}</h1><p class="workspace-subtitle">{{ workspaceSubtitle }}</p></div>
          <div class="workspace-actions"><WorkbookExport v-model:busy="exportingPdf" :disabled="!queue.length" :title="workbookTitle" :sections="workbookSections" /></div>
        </header>
        <section v-if="isBook" class="resume-card" aria-label="最近做题位置" @pointerdown.capture="finishLocationTracking" @focusin="finishLocationTracking"><PracticeIcon name="clock" /><span class="resume-caption">继续做题</span><template v-if="resumeOptions.length"><label class="visually-hidden" for="resume-location">最近两次做题记录</label><select id="resume-location" v-model="selectedLocationContext" :disabled="resuming"><option v-for="option in resumeOptions" :key="option.key" :value="option.key">{{ option.label }}</option></select><button :disabled="resuming" @click="resumeLocation(lastLocation)">{{ resuming ? '正在定位…' : '跳转' }}<PracticeIcon name="arrow" /></button></template><p v-else class="resume-empty">开始练习后，这里会保留最近两次做题位置。</p></section>
        <section v-if="!questions.length" class="preview-banner"><PracticeIcon name="book" /><div><strong>错题本已就绪，等待录入你的题目</strong><p>下方使用你提供的截图演示操作，年份尚未确认，不计入正式题库和复习统计。</p></div><button @click="demoMode = !demoMode">{{ demoMode ? '收起示例' : '体验示例' }}</button></section>
        <p v-if="storageFailed" role="alert" class="storage-error">浏览器暂时无法保存进度，请立即导出备份以保留本次标记和笔记。</p>
        <section v-if="selectedChapter && mode !== 'review'" class="chapter-filters" aria-label="880题型筛选">
          <div class="chapter-filter-controls"><label>题型<select v-model="typeFilter" aria-label="按具体题型筛选"><option value="all">全部题型</option><option v-for="item in chapterTypes" :key="item.id" :value="item.id">{{ item.order }}. {{ item.title }}</option></select></label><label>分层<select v-model="levelFilter" aria-label="按原书基础综合拓展筛选"><option value="all">基础、综合与拓展</option><option v-for="level in ['基础题', '综合题', '拓展题']" :key="level" :value="level">{{ level }}</option></select></label></div>
          <a v-if="selectedChapter.sourceFile" :href="`${baseUrl}${selectedChapter.sourceFile}`" target="_blank" rel="noopener">原分类总结<PracticeIcon name="arrow" /></a>
        </section>
        <p v-if="!isBook && mode === 'removed' && queue.length" class="removal-hint">{{ workspaceSubtitle }}</p>
        <PracticeToolbar v-show="isBook || filtersOpen" id="practice-filters" v-model:status="statusFilter" v-model:keyword="keyword" :count="queue.length" :marked="markedInQueue" :hidden="viewingMistakes || goodQuestionView ? 0 : hiddenInScope" :removed="mode === 'removed'" :notes="mode === 'notes'" :mistake-book="viewingMistakes" :good-questions="goodQuestionView" @reveal="showHiddenMastered" />
        <div v-if="queue.length || activeChallengeSection" class="question-list" :class="{ 'challenge-question-list': mode === 'challenge' }">
          <nav v-if="mode === 'challenge'" class="challenge-directory" aria-labelledby="challenge-directory-title">
            <h2 id="challenge-directory-title">章节目录</h2>
            <div class="challenge-directory-chapters">
              <section v-for="chapter in challengeChapters" :key="chapter.id" class="challenge-directory-chapter" :aria-labelledby="`challenge-directory-${chapter.id}`">
                <h3 :id="`challenge-directory-${chapter.id}`">{{ chapter.label ? `${chapter.label} · ` : '' }}{{ chapter.title }}</h3>
                <div class="challenge-directory-links">
                  <a v-for="section in chapter.sections" :key="section.id" :href="router.resolve(challengeTopicLocation(section.id)).href" :aria-current="activeChallengeTopic === section.id ? 'location' : undefined" @click="selectChallengeTopic($event, section.id)">
                    <span>{{ section.title }}</span><small>{{ section.questions.length }} 题</small>
                  </a>
                </div>
              </section>
            </div>
          </nav>
          <div v-if="viewingFavorites && !goodQuestionView" class="year-questions review-questions"><PracticeQuestionCard v-for="(question, index) in queue" :key="`${round}-${question.id}`" :question="question" :index="index + 1" :progress="activeProgress[question.id]" :note-drafts="noteDrafts" :breakpoint="breakpointIds.has(question.id)" @toggle-breakpoint="toggleBreakpoint" :auto-hide-pending="Boolean(autoHideDeadlines[question.id])" :storage-failed="storageFailed" :collapse-request="collapseRequest" @collapse-all="collapseAllQuestions" :manageable="!demoMode" @remove="removeQuestion" @restore="restoreQuestion" @note-blur="refreshNotesQueue" @mark="mark" @favorite="changeFavorite" @attempt="recordAttempt" @note="saveNote" @preview="openImage" /></div>
          <section v-for="group in displayGroups" :id="`practice-year-${group.id}`" :key="group.id" class="year-section" :class="{ 'single-paper': mode !== 'review' && displayGroups.length === 1 }" :aria-labelledby="`year-title-${group.id}`">
            <header class="paper-heading"><div><span class="paper-label">{{ group.label }}</span><h2 :id="`year-title-${group.id}`">{{ group.title }}{{ mode === 'removed' ? ' · 已移除题目' : mode === 'notes' ? ' · 笔记题目' : '' }}</h2></div><span>{{ group.questions.length }} 题</span></header>
            <section v-for="section in group.sections" :key="section.id" class="type-section" :class="{ 'challenge-topic': mode === 'challenge' }" :aria-label="section.title || group.title">
              <h3 v-if="section.title" class="type-heading" :id="mode === 'challenge' ? 'practice-challenge-topic-' + section.id : undefined" :tabindex="mode === 'challenge' ? -1 : undefined">{{ section.title }}<small>{{ section.questions.length }} 题</small></h3>
              <div v-if="section.guide" class="challenge-guide">
                <h4>{{ section.guideTitle ?? '题型提示' }}</h4>
                <MathMarkdown :source="section.guide" compact />
              </div>
              <p v-if="!section.questions.length" class="empty-state">本考点暂无符合筛选条件的题目。</p>
              <div class="year-questions"><PracticeQuestionCard v-for="(question, index) in section.questions" :key="`${round}-${question.id}`" :question="question" :index="(mode === 'challenge' ? readingNumbers.get(question.id) : undefined) ?? index + 1" :progress="activeProgress[question.id]" :note-drafts="noteDrafts" :breakpoint="breakpointIds.has(question.id)" @toggle-breakpoint="toggleBreakpoint" :auto-hide-pending="mode !== 'challenge' && !viewingMistakes && Boolean(autoHideDeadlines[question.id])" :storage-failed="storageFailed" :collapse-request="collapseRequest" @collapse-all="collapseAllQuestions" :show-note="mode === 'notes' || mode === 'removed'" :default-expanded="mode === 'challenge'" :manageable="!demoMode" :mistake-book="viewingMistakes" :exam-layout="!isBook" :removed="mode === 'removed'" @remove-mistake="removeMistake" @remove="removeQuestion" @restore="restoreQuestion" @note-blur="refreshNotesQueue" @mark="mark" @favorite="changeFavorite" @attempt="recordAttempt" @note="saveNote" @preview="openImage" /></div>
            </section>
          </section>
          <footer class="paper-end"><strong>{{ mode === 'review' ? viewingFavorites ? `${favoriteTitle} · 本页结束` : '错题库 · 本页结束' : mode === 'removed' ? '已移除题目 · 本页结束' : mode === 'notes' ? '笔记汇总 · 本页结束' : mode === 'challenge' ? `${activeChallengeSection?.title} · 本考点结束` : `${paperScope} · ${isBook ? '本章' : '本卷'}结束` }}</strong></footer>
        </div>
        <section v-else class="empty-state"><PracticeIcon :name="mode === 'review' ? 'check' : 'book'" /><h2>{{ mode === 'removed' ? '暂无符合条件的已移除题目' : mode === 'notes' ? '暂无符合条件的笔记题目' : mode === 'review' ? viewingFavorites ? '暂无符合条件的收藏题' : '没有符合条件的错题' : mode === 'challenge' ? '暂无符合条件的难点攻克题目' : questions.length ? '没有符合筛选条件的题目' : '准备好收集你的第一道错题' }}</h2><p>{{ mode === 'removed' ? '移除的题目保留 5 小时，到期前可恢复；清理后不再显示。' : mode === 'notes' ? '在题目下方写下笔记后，会自动收集到这里；也可以调整目录、状态或搜索条件。' : mode === 'review' ? viewingFavorites ? favoriteCount ? '试试切换收藏原因或清空搜索关键词。' : isBook ? '在题目下方直接点选收藏原因。' : '在试卷题目下方点击「收藏好题」，就能在这里找到。' : '标记任一错因或答错选择题后，题目会收录到错题里。' : mode === 'challenge' ? '可以调整做题状态或清空搜索关键词。' : questions.length ? '试试其他目录、状态，或清空搜索关键词。' : '上传题目时附上年份，我会把题干、答案和解析一起录入。' }}</p><button v-if="mode !== 'all'" class="primary-button" @click="selectView('all')">{{ isBook ? '返回 880 章节' : goodQuestionView || mode === 'challenge' ? '返回试卷练习' : '返回错题本' }}</button></section>
        <p v-if="notice" class="notice" role="status" aria-live="polite">{{ notice }}<button v-if="undoRemovalId && notice.startsWith('已移除')" @click="restoreQuestion(undoRemovalId)">撤销</button></p>
      </main>
    </div>
  </div>
</template>

<style scoped src="@/styles/practice.css"></style>
