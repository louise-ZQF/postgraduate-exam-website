<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { useRouter } from 'vue-router'
import { Menu, X } from '@lucide/vue'
import { FAVORITES_CHANGED_EVENT, readFavorites } from '@/math/favorites'
import { clearRecentSearches, readRecentSearches, rememberSearch } from '@/math/recentSearches'
import BrandLogo from './BrandLogo.vue'

const props = defineProps<{ initialQuery?: string; hideSearch?: boolean }>()
const router = useRouter()
const query = ref(props.initialQuery ?? '')
const historyOpen = ref(false)
const recentSearches = ref<string[]>([])
const favoriteCount = ref(0)
const navigationOpen = ref(false)
const navigationToggle = ref<HTMLButtonElement>()
watch(() => router.currentRoute.value.fullPath, () => { navigationOpen.value = false })
let closeTimer: number | undefined

function dismissNavigation() {
  if (!navigationOpen.value) return
  navigationOpen.value = false
  navigationToggle.value?.focus()
}

function refreshFavorites() {
  favoriteCount.value = readFavorites().length
}

function submit(value = query.value) {
  const q = value.trim().slice(0, 30)
  if (!q) return
  recentSearches.value = rememberSearch(q)
  historyOpen.value = false
  router.push({ name: 'home', query: { q } })
}

function openHistory() {
  if (closeTimer) window.clearTimeout(closeTimer)
  recentSearches.value = readRecentSearches()
  historyOpen.value = true
}

function scheduleCloseHistory() {
  closeTimer = window.setTimeout(() => { historyOpen.value = false }, 120)
}

function clearHistory() {
  clearRecentSearches()
  recentSearches.value = []
}

onMounted(() => {
  recentSearches.value = readRecentSearches()
  refreshFavorites()
  window.addEventListener(FAVORITES_CHANGED_EVENT, refreshFavorites)
  window.addEventListener('storage', refreshFavorites)
})

onBeforeUnmount(() => {
  if (closeTimer) window.clearTimeout(closeTimer)
  window.removeEventListener(FAVORITES_CHANGED_EVENT, refreshFavorites)
  window.removeEventListener('storage', refreshFavorites)
})
</script>

<template>
  <header class="site-header" @keydown.esc="dismissNavigation">
    <div class="header-inner" :class="{ 'without-search': props.hideSearch }">
      <BrandLogo />
      <button ref="navigationToggle" class="mobile-nav-toggle" type="button" :aria-expanded="navigationOpen" aria-controls="math-site-nav" @click="navigationOpen = !navigationOpen">
        <X v-if="navigationOpen" :size="18" aria-hidden="true" /><Menu v-else :size="18" aria-hidden="true" />{{ navigationOpen ? '关闭菜单' : '菜单' }}
      </button>
      <div v-if="!props.hideSearch" class="header-search-wrap">
        <form class="header-search" role="search" @submit.prevent="submit()">
          <svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="11" cy="11" r="7"/><path d="m16.5 16.5 4 4"/></svg>
          <input v-model="query" maxlength="30" aria-label="搜索数学公式" placeholder="搜索公式或结论"
            @focus="openHistory" @blur="scheduleCloseHistory" @keydown.esc="historyOpen = false" />
        </form>
        <section v-if="historyOpen && recentSearches.length" class="search-history" aria-label="最近搜索">
          <div class="history-heading"><span>最近搜索</span><button type="button" @mousedown.prevent @click="clearHistory">清空</button></div>
          <button v-for="item in recentSearches" :key="item" class="history-item" type="button"
            @mousedown.prevent @click="submit(item)">{{ item }}</button>
        </section>
      </div>
      <nav id="math-site-nav" :class="{ 'nav-open': navigationOpen }" aria-label="主导航" @click="navigationOpen = false">
        <RouterLink to="/" :class="{ current: $route.name === 'search' }" :aria-current="$route.name === 'search' ? 'page' : undefined">公式检索</RouterLink>
        <RouterLink to="/favorites">待背公式<span v-if="favoriteCount" class="favorite-count">（{{ favoriteCount }}）</span></RouterLink>
        <RouterLink to="/practice">试卷练习</RouterLink>
        <RouterLink to="/880">李林 880</RouterLink>
        <RouterLink to="/graphs">常见图像</RouterLink>
        <RouterLink to="/proofs">证明题专场</RouterLink>
      </nav>
    </div>
  </header>
</template>

<style scoped>
.site-header {
  position: relative;
  z-index: 20;
  border-bottom: 1px solid var(--line);
  background: var(--paper);
}
.header-inner {
  display: grid;
  grid-template-columns: auto minmax(144px, 240px) 1fr;
  align-items: center;
  gap: clamp(10px, 2vw, 28px);
  width: min(1320px, calc(100% - 48px));
  min-height: 60px;
  margin: auto;
}
.header-inner.without-search { grid-template-columns: auto 1fr; }
.header-search-wrap { position: relative; min-width: 0; }
.header-search {
  display: flex;
  align-items: center;
  gap: 8px;
  min-height: 44px;
  border: 1px solid var(--line);
  border-radius: 7px;
  padding: 0 10px;
  background: var(--paper);
}
.header-search:focus-within { border-color: var(--accent-dark); box-shadow: 0 0 0 3px var(--focus-ring); }
.header-search svg { width: 17px; flex: 0 0 auto; fill: none; stroke: var(--muted); stroke-width: 1.8; }
.header-search input { width: 100%; min-width: 0; border: 0; outline: none; background: transparent; color: var(--ink); font-size: 16px; }
.header-search input::placeholder { color: var(--muted); }
nav { display: flex; justify-self: end; align-items: center; gap: clamp(6px, 1.4vw, 20px); }
nav a {
  position: relative;
  display: inline-flex;
  min-height: 44px;
  align-items: center;
  justify-content: center;
  padding: 0 3px;
  color: var(--muted);
  font-size: 13px;
  font-weight: 520;
  white-space: nowrap;
}
nav a:hover { color: var(--accent-dark); }
nav a.router-link-exact-active, nav a.current { color: var(--accent-dark); font-weight: 700; }
nav a.router-link-exact-active::after, nav a.current::after {
  position: absolute;
  inset: auto 3px 1px;
  height: 2px;
  border-radius: 2px;
  background: currentColor;
  content: "";
}
.favorite-count { margin-inline-start: 1px; font-size: 11px; font-variant-numeric: tabular-nums; }
.search-history {
  position: absolute;
  top: calc(100% + 7px);
  left: 0;
  z-index: 30;
  width: 100%;
  border: 1px solid var(--line);
  border-radius: 8px;
  padding: 7px;
  background: var(--paper);
  box-shadow: 0 8px 24px #1f293714;
}
.history-heading { display: flex; justify-content: space-between; padding: 5px 8px 7px; color: var(--muted); font-size: 12px; }
.history-heading button { color: var(--accent-dark); }
.history-item { display: block; width: 100%; min-height: 44px; border-radius: 5px; padding: 7px 8px; color: var(--ink); text-align: left; }
.history-item:hover { background: var(--accent-tint); }
.mobile-nav-toggle { display: none; }
@media (max-width: 1000px) {
  .header-inner { grid-template-columns: auto 1fr; gap: 4px 18px; }
  .header-inner:not(.without-search) { padding-bottom: 8px; }
  .header-search-wrap { grid-column: 1 / -1; grid-row: 2; }
}
@media (max-width: 680px) {
  .header-inner, .header-inner.without-search {
    grid-template-columns: minmax(0, 1fr) auto;
    width: calc(100% - 28px);
    min-height: 52px;
    gap: 0 8px;
    padding: 3px 0;
  }
  .header-inner:not(.without-search) { padding-bottom: 8px; }
  .header-search-wrap { grid-row: 2; }
  .mobile-nav-toggle {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 6px;
    min-height: 44px;
    padding-inline: 9px;
    border-radius: 7px;
    color: var(--ink-soft);
    font-size: 13px;
  }
  .mobile-nav-toggle[aria-expanded="true"] { background: var(--accent-tint); color: var(--accent-dark); }
  nav { display: none; grid-column: 1 / -1; }
  nav.nav-open {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    justify-self: stretch;
    gap: 2px 8px;
    margin-block: 4px 6px;
    padding-top: 5px;
    border-top: 1px solid var(--line);
  }
}
</style>
