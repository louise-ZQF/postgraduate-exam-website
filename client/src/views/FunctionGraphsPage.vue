<script setup lang="ts">
import { computed, nextTick, ref } from 'vue'
import { useRoute } from 'vue-router'
import MathHeader from '@/components/MathHeader.vue'
import MathMarkdown from '@/components/MathMarkdown.vue'
import FunctionPlot from '@/components/FunctionPlot.vue'
import { functionGraphs, graphCategories, type FunctionGraph, type GraphCategory } from '@/math/functionGraphs'

const route = useRoute()
const selectedCategory = ref<'全部' | GraphCategory>(graphCategories.find((category) => category === route.query.category) ?? '全部')
const graphQuery = ref('')
const plotDialog = ref<HTMLDialogElement>()
const enlargedGraph = ref<FunctionGraph | null>(null)

const filteredGraphs = computed(() => {
  const keyword = graphQuery.value.trim().toLowerCase()
  return functionGraphs.filter((graph) => {
    const categoryMatches = selectedCategory.value === '全部' || graph.category === selectedCategory.value
    const textMatches = !keyword || `${graph.title} ${graph.formula} ${graph.aliases} ${graph.conclusion}`.toLowerCase().includes(keyword)
    return categoryMatches && textMatches
  })
})

function categoryCount(category: GraphCategory) {
  return functionGraphs.filter((graph) => graph.category === category).length
}

async function enlargeGraph(graph: FunctionGraph) {
  enlargedGraph.value = graph
  await nextTick()
  plotDialog.value?.showModal()
}
</script>

<template>
  <div class="graphs-page">
    <MathHeader />

    <main>
      <section class="graphs-hero">
        <div class="hero-copy">
          <span class="eyebrow">数学二 · 常见图像</span>
          <h1>考研常见函数<br><em>图像图鉴</em></h1>
          <p>把常用函数的形状、定义域、值域、单调性、对称性、关键点和渐近线放在同一个地方，做极限、导数、积分和二重积分时随时对照。</p>
        </div>
        <div class="hero-summary" aria-label="图像库统计">
          <strong>{{ functionGraphs.length }}</strong>
          <span>幅函数与积分曲线</span>
          <small>公式实时绘制 · 关键结论随图记忆</small>
        </div>
      </section>

      <section class="graph-tools" aria-label="图像筛选">
        <label class="graph-search">
          <svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="11" cy="11" r="7"/><path d="m16.5 16.5 4 4"/></svg>
          <input v-model="graphQuery" aria-label="搜索函数与积分曲线" placeholder="搜索图像，例如：双纽线、心形线、反正切" />
        </label>
        <div class="category-tabs">
          <button :class="{ active: selectedCategory === '全部' }" @click="selectedCategory = '全部'">全部 <span>{{ functionGraphs.length }}</span></button>
          <button
            v-for="category in graphCategories"
            :key="category"
            :aria-pressed="selectedCategory === category"
            :class="{ active: selectedCategory === category }"
            @click="selectedCategory = category"
          >{{ category }} <span>{{ categoryCount(category) }}</span></button>
        </div>
      </section>

      <section class="atlas">
        <div class="atlas-heading">
          <div><span>{{ selectedCategory === '全部' ? 'ALL GRAPHS' : selectedCategory }}</span><h2>{{ selectedCategory === '全部' ? '全部常见图像' : selectedCategory }}</h2></div>
          <p>当前显示 {{ filteredGraphs.length }} 幅</p>
        </div>

        <div v-if="filteredGraphs.length" class="graph-grid" :class="{ 'detail-grid': filteredGraphs.every(graph => graph.detail) }">
          <article v-for="(graph, index) in filteredGraphs" :id="graph.id" :key="graph.id" class="graph-card" :class="{ 'integral-card': graph.diagram }">
            <header>
              <span class="graph-index">{{ String(index + 1).padStart(2, '0') }}</span>
              <div><small>{{ graph.category }}</small><h3>{{ graph.title }}</h3></div>
              <strong v-if="!graph.diagram"><MathMarkdown :source="graph.formula" inline /></strong>
            </header>
            <div class="graph-body">
              <div v-if="graph.detail" class="graph-preview">
                <FunctionPlot :graph="graph" />
                <button type="button" class="enlarge-graph" :aria-label="`放大${graph.title}图像`" @click="enlargeGraph(graph)">放大图像</button>
              </div>
              <FunctionPlot v-else :graph="graph" />
              <div class="graph-facts">
                <MathMarkdown v-if="graph.diagram" class="integral-formulas" :source="graph.formula" compact />
                <dl>
                  <div class="graph-domain"><dt>{{ graph.diagram ? '参数范围' : '定义域' }}</dt><dd><MathMarkdown :source="graph.domain" inline /></dd></div>
                  <div v-if="graph.diagram?.arcLength"><dt>弧长</dt><dd><MathMarkdown :source="graph.diagram.arcLength" inline /></dd></div>
                  <div><dt>{{ graph.diagram ? '围成面积' : '值域' }}</dt><dd><MathMarkdown :source="graph.range" inline /></dd></div>
                  <div v-if="graph.detail" class="graph-derivative"><dt>导数</dt><dd><MathMarkdown :source="graph.detail.derivative" inline /></dd></div>
                </dl>
                <p class="conclusion"><MathMarkdown :source="graph.conclusion" inline /></p>
                <p v-if="graph.detail" class="graph-note"><MathMarkdown :source="graph.detail.note" inline /></p>
                <div v-if="graph.region" class="integral-region"><MathMarkdown :source="graph.region" compact /></div>
              </div>
            </div>
          </article>
        </div>

        <div v-else class="empty-state">
          <strong>没有找到对应图像</strong>
          <p>可以换一个函数名称，或切换到“全部”。</p>
          <button @click="graphQuery = ''; selectedCategory = '全部'">查看全部图像</button>
        </div>
      </section>
    </main>

    <dialog ref="plotDialog" class="plot-dialog" aria-labelledby="plot-dialog-title" @close="enlargedGraph = null" @click.self="plotDialog?.close()">
      <div v-if="enlargedGraph" class="plot-dialog-content">
        <header>
          <div>
            <h2 id="plot-dialog-title">{{ enlargedGraph.title }}</h2>
            <MathMarkdown :source="enlargedGraph.formula" inline />
          </div>
          <button type="button" class="enlarge-graph" autofocus @click="plotDialog?.close()">关闭</button>
        </header>
        <FunctionPlot :graph="enlargedGraph" />
        <p class="graph-note"><MathMarkdown :source="enlargedGraph.detail?.note ?? ''" inline /></p>
      </div>
    </dialog>
  </div>
</template>

<style scoped>
.graphs-page { min-height: 100vh; color: var(--ink-950); }
main { min-width: 0; overflow: hidden; }
.graphs-hero { display: grid; grid-template-columns: minmax(0, 1fr) 250px; gap: 64px; align-items: end; width: min(1120px, calc(100% - 48px)); margin: 0 auto; padding: 70px 0 54px; }
.eyebrow { color: var(--amber-700); font-family: ui-monospace, SFMono-Regular, Menlo, monospace; font-size: 11px; font-weight: 800; letter-spacing: .18em; }
h1 { margin: 18px 0 18px; font-family: ui-serif, "Songti SC", STSong, serif; font-size: clamp(44px, 6vw, 72px); line-height: 1.12; letter-spacing: -.045em; }
h1 em { color: var(--brand-600); font-style: normal; }
.hero-copy p { max-width: 700px; margin: 0; color: var(--ink-600); font-size: 16px; line-height: 1.9; }
.hero-summary { display: grid; border-left: 3px solid var(--accent); padding: 4px 0 4px 24px; }
.hero-summary strong { color: var(--brand-700); font-family: Georgia, serif; font-size: 52px; line-height: 1; }
.hero-summary span { margin-top: 9px; color: var(--ink-800); font-weight: 750; }
.hero-summary small { margin-top: 7px; color: var(--ink-400); line-height: 1.6; }
.graph-tools { position: relative; z-index: 1; display: grid; gap: 14px; border-block: 1px solid var(--line); padding: 18px max(24px, calc((100vw - 1120px) / 2)); background: var(--paper); }
.graph-search { display: flex; align-items: center; gap: 10px; width: min(520px, 100%); height: 44px; border: 1px solid var(--line-strong); border-radius: 6px; padding: 0 14px; background: var(--paper); }
.graph-search:focus-within { border-color: var(--accent); outline: 3px solid var(--focus-ring); }
.graph-search svg { width: 18px; fill: none; stroke: #6e8176; stroke-width: 1.8; }
.graph-search input { min-width: 0; flex: 1; border: 0; outline: 0; background: transparent; color: var(--ink-950); font-size: 14px; }
.category-tabs { display: flex; gap: 7px; overflow-x: auto; padding-bottom: 2px; scrollbar-width: none; }
.category-tabs::-webkit-scrollbar { display: none; }
.category-tabs button { flex: 0 0 auto; min-height: 40px; border: 1px solid var(--line-strong); border-radius: 6px; padding: 7px 12px; background: var(--paper); color: var(--ink-soft); font-size: 12px; font-weight: 650; }
.category-tabs button:hover { border-color: var(--accent); color: var(--accent-dark); }
.category-tabs button.active { border-color: var(--accent); background: var(--accent); color: white; }
.category-tabs span { margin-left: 4px; opacity: .7; font-family: ui-monospace, monospace; font-size: 10px; }
.atlas { width: min(1120px, calc(100% - 48px)); margin: 0 auto; padding: 62px 0 90px; }
.atlas-heading { display: flex; align-items: end; justify-content: space-between; margin-bottom: 28px; }
.atlas-heading span { color: var(--amber-700); font-family: ui-monospace, monospace; font-size: 10px; font-weight: 800; letter-spacing: .16em; }
.atlas-heading h2 { margin: 6px 0 0; font-family: ui-serif, "Songti SC", STSong, serif; font-size: 32px; }
.atlas-heading p { margin: 0; color: var(--ink-400); font-size: 12px; }
.graph-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 14px; }
.graph-grid.detail-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
.graph-card { min-width: 0; overflow: hidden; border: 1px solid var(--line); border-radius: 10px; padding: 16px; background: var(--paper); }
.graph-card :deep(.function-plot) { max-width: 340px; margin: 0 auto; }
.graph-preview { display: grid; justify-items: end; }
.graph-preview :deep(.function-plot) { max-width: none; }
.enlarge-graph { min-height: 44px; padding: 6px 12px; border: 1px solid var(--line-strong); border-radius: 6px; background: var(--paper); color: var(--accent-dark); font-size: 13px; font-weight: 650; }
.enlarge-graph:hover { border-color: var(--accent); background: var(--accent-tint); }
.enlarge-graph:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
.graph-card:hover { border-color: var(--line-strong); }
.graph-card header { display: grid; grid-template-columns: 24px minmax(0, 1fr) auto; align-items: center; gap: 8px; margin-bottom: 8px; }
.graph-index { color: var(--accent-dark); font-family: ui-monospace, monospace; font-size: 11px; font-weight: 800; }
.graph-card header small { color: var(--ink-400); font-size: 10px; letter-spacing: .1em; }
.graph-card h3 { margin: 2px 0 0; color: var(--ink-800); font-size: 17px; }
.graph-card header strong { border-radius: 9px; padding: 7px 10px; background: var(--amber-100); color: var(--accent-dark); font-family: Georgia, "Times New Roman", serif; font-size: 17px; white-space: nowrap; }
.graph-card dl { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin: 8px 0; }
.graph-card dl div { display: flex; justify-content: space-between; gap: 10px; border: 1px solid var(--line); border-radius: 6px; padding: 8px 10px; background: var(--surface-soft); }
.graph-card dt { flex: 0 0 auto; color: var(--ink-400); font-size: 11px; white-space: nowrap; }
.graph-card dd { margin: 0; color: var(--ink-800); font-family: Georgia, "Times New Roman", serif; font-size: 12px; }
.graph-card dl .graph-derivative { grid-column: 1 / -1; align-items: baseline; justify-content: start; gap: 14px; }
.graph-derivative dd { font-size: 14px; }
.graph-note { margin: 8px 0 0; color: var(--ink-600); font-size: 13px; line-height: 1.7; }
.graph-facts:has(.graph-note) .conclusion { min-height: 0; }
.plot-dialog { width: min(860px, calc(100vw - 24px)); max-width: none; max-height: calc(100dvh - 24px); margin: auto; padding: 0; overflow: auto; border: 1px solid var(--line); border-radius: 12px; background: var(--paper); color: var(--ink-950); }
.plot-dialog::backdrop { background: rgba(17, 24, 39, .48); }
.plot-dialog-content { padding: clamp(12px, 3vw, 28px); }
.plot-dialog-content header { display: flex; align-items: flex-start; justify-content: space-between; gap: 12px; margin-bottom: 12px; color: var(--accent-dark); }
.plot-dialog-content h2 { margin: 0 0 4px; color: var(--ink-950); font-size: 22px; }
.plot-dialog-content :deep(.function-plot) { width: min(100%, 110dvh); margin-inline: auto; }
.conclusion { min-height: 48px; margin: 12px 0 0; border-left: 3px solid var(--accent); padding: 5px 0 5px 12px; color: var(--ink-soft); font-size: 13px; line-height: 1.7; }
.integral-region { margin-top: 12px; padding: 10px 12px; border-radius: 6px; background: var(--surface-soft); color: var(--ink-800); font-size: 13px; }
.graph-card header strong { max-width: min(160px, 100%); overflow-x: auto; }
.graph-card dd { min-width: 0; overflow-x: auto; }
.integral-card { grid-column: 1 / -1; padding: 18px 22px; }
.integral-card header { grid-template-columns: 24px minmax(0, 1fr); margin-bottom: 4px; }
.integral-card .graph-body { display: grid; grid-template-columns: minmax(0, 440px) minmax(0, 1fr); gap: 16px; align-items: center; }
.integral-card :deep(.function-plot) { max-width: 440px; }
.graph-facts { min-width: 0; }
.integral-formulas { font-size: 17px; line-height: 1.8; }
.integral-card dl { grid-template-columns: repeat(2, minmax(0, max-content)); gap: 4px 24px; margin: 12px 0 0; }
.integral-card dl div { align-items: baseline; justify-content: start; border: 0; padding: 0; background: none; }
.integral-card .graph-domain { grid-column: 1 / -1; }
.integral-card dt, .integral-card dd { font-size: 14px; }
.integral-card dl div:not(.graph-domain) dt, .integral-card dl div:not(.graph-domain) :deep(.katex) { color: #a0352e; font-weight: 650; }
.integral-card .conclusion { min-height: 0; margin: 12px 0 0; border: 0; padding: 0; }
.integral-card .integral-region { margin-top: 8px; overflow-x: auto; }
.empty-state { border: 1px dashed #c8d7cf; border-radius: 18px; padding: 70px 20px; background: rgba(255,255,255,.65); text-align: center; }
.empty-state strong { color: var(--ink-800); font-size: 20px; }.empty-state p { color: var(--ink-400); }.empty-state button { border: 0; border-radius: 10px; padding: 10px 16px; background: var(--brand-700); color: white; }
@media (max-width: 1100px) { .graph-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); } }
@media (max-width: 980px) { .graphs-hero { grid-template-columns: 1fr; gap: 28px; }.hero-summary { width: fit-content; } }
@media (max-width: 720px) { .graph-grid, .graph-grid.detail-grid { grid-template-columns: 1fr; } }
@media (max-width: 840px) { .integral-card .graph-body { grid-template-columns: 1fr; gap: 0; } }
@media (max-width: 600px) { .graphs-hero { width: calc(100% - 36px); padding: 42px 0 34px; }.graphs-hero h1 { font-size: 39px; }.hero-copy p { font-size: 14px; }.hero-summary strong { font-size: 42px; }.graph-tools { position: relative; top: auto; padding: 14px 18px; }.atlas { width: calc(100% - 28px); padding: 44px 0 64px; }.graph-card { padding: 16px 12px; }.graph-card header { grid-template-columns: 28px 1fr; }.graph-card header strong { grid-column: 2; justify-self: start; }.graph-card dl { grid-template-columns: 1fr; }.atlas-heading h2 { font-size: 27px; } }
@media (max-width: 600px) {
  .category-tabs { flex-wrap: wrap; overflow: visible; }
  .category-tabs button { min-height: 44px; }
}
</style>
