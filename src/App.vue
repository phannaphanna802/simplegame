<script setup>
import { computed, onBeforeUnmount, ref } from 'vue'

const duration = 30
const timeLeft = ref(duration)
const score = ref(0)
const best = ref(Number(localStorage.getItem('action-flow-best') || 0))
const running = ref(false)
const hasPlayed = ref(false)
const target = ref(4)
const combo = ref(0)
const lastAction = ref('Ready when you are')
let timer
let moveTimer

const progress = computed(() => (timeLeft.value / duration) * 100)
const status = computed(() => running.value ? 'LIVE SESSION' : hasPlayed.value ? 'SESSION COMPLETE' : 'READY TO PLAY')
const targets = [
  { emoji: '⚡', label: 'SHIP IT', color: 'from-violet-500 to-indigo-500' },
  { emoji: '🎯', label: 'FOCUS', color: 'from-rose-500 to-orange-400' },
  { emoji: '🧪', label: 'TEST IT', color: 'from-emerald-400 to-teal-500' },
  { emoji: '🚀', label: 'LAUNCH', color: 'from-sky-400 to-blue-600' },
  { emoji: '💎', label: 'CLEAN UP', color: 'from-fuchsia-500 to-purple-600' },
  { emoji: '🔥', label: 'HOTFIX', color: 'from-amber-400 to-red-500' },
  { emoji: '🛠️', label: 'BUILD', color: 'from-lime-400 to-green-600' },
  { emoji: '✨', label: 'POLISH', color: 'from-pink-400 to-violet-500' },
]

function endGame() {
  running.value = false
  clearInterval(timer)
  clearInterval(moveTimer)
  lastAction.value = 'Nice run — workflow complete!'
  if (score.value > best.value) {
    best.value = score.value
    localStorage.setItem('action-flow-best', String(best.value))
  }
}
function startGame() {
  clearInterval(timer)
  clearInterval(moveTimer)
  score.value = 0
  combo.value = 0
  timeLeft.value = duration
  running.value = true
  hasPlayed.value = true
  lastAction.value = 'Session started — take action!'
  target.value = Math.floor(Math.random() * targets.length)
  timer = setInterval(() => {
    if (timeLeft.value <= 1) { timeLeft.value = 0; endGame() }
    else timeLeft.value--
  }, 1000)
  moveTimer = setInterval(() => { target.value = Math.floor(Math.random() * targets.length) }, 1700)
}
function hit(index) {
  if (!running.value) return
  if (index === target.value) {
    combo.value++
    const points = 10 + Math.min(combo.value - 1, 5) * 2
    score.value += points
    lastAction.value = combo.value > 1 ? `Combo x${combo.value}! +${points} points` : `Great action! +${points} points`
    target.value = Math.floor(Math.random() * targets.length)
  } else {
    combo.value = 0
    lastAction.value = 'Missed the workflow — keep going!'
  }
}
onBeforeUnmount(() => { clearInterval(timer); clearInterval(moveTimer) })
</script>

<template>
  <main class="min-h-screen overflow-hidden px-4 py-8 sm:px-8">
    <div class="mx-auto max-w-6xl">
      <header class="mb-10 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3" aria-label="Action Flow home">
          <div class="brand-mark">AF</div><span class="text-[15px] font-bold tracking-tight">action<span class="text-violet-400">flow</span></span>
        </a>
        <div class="flex items-center gap-2 rounded-full border border-white/10 bg-white/[.035] px-3 py-2 text-[11px] font-semibold tracking-[.12em] text-slate-300">
          <span class="h-2 w-2 rounded-full" :class="running ? 'bg-emerald-400 shadow-[0_0_10px_#34d399]' : 'bg-slate-500'"></span>{{ status }}
        </div>
      </header>

      <section class="mb-8 grid items-end gap-6 md:grid-cols-[1fr_auto]">
        <div><p class="eyebrow mb-3">THE ACTION WORKFLOW ARCADE</p><h1 class="max-w-3xl text-4xl font-extrabold leading-[1.05] tracking-[-.045em] sm:text-6xl">Make moves.<br/><span class="gradient-text">Build momentum.</span></h1><p class="mt-4 max-w-lg text-sm leading-6 text-slate-400 sm:text-base">A tiny action game for testing your workflow. Hit the glowing action before it changes. How much can you ship in 30 seconds?</p></div>
        <div class="hidden rounded-2xl border border-white/[.08] bg-white/[.03] px-5 py-4 text-right md:block"><div class="text-[10px] font-bold tracking-[.16em] text-slate-500">PERSONAL BEST</div><div class="mt-1 text-3xl font-black tabular-nums">{{ String(best).padStart(3, '0') }}<span class="ml-2 text-xs font-semibold text-slate-500">PTS</span></div></div>
      </section>

      <section class="game-shell">
        <div class="flex flex-wrap items-center justify-between gap-4 border-b border-white/[.07] px-5 py-4 sm:px-7">
          <div class="flex items-center gap-3"><div class="flex h-9 w-9 items-center justify-center rounded-xl bg-violet-400/10 text-lg">◈</div><div><p class="text-sm font-bold">Quick sprint</p><p class="text-[11px] text-slate-500">30 seconds · click the active workflow</p></div></div>
          <div class="flex gap-6 sm:gap-10"><div class="text-right"><div class="metric-label">SCORE</div><div class="metric-value">{{ String(score).padStart(3, '0') }}</div></div><div class="text-right"><div class="metric-label">TIME</div><div class="metric-value" :class="timeLeft <= 5 && running ? 'text-rose-400' : ''">00:{{ String(timeLeft).padStart(2, '0') }}</div></div></div>
        </div>
        <div class="h-1 w-full bg-white/[.04]"><div class="h-full bg-gradient-to-r from-violet-500 via-fuchsia-400 to-cyan-300 transition-all duration-1000" :style="{ width: `${progress}%` }"></div></div>

        <div class="p-5 sm:p-7">
          <div class="mb-4 flex items-center justify-between"><div class="flex items-center gap-2 text-[11px] font-bold uppercase tracking-[.12em] text-slate-500"><span class="text-violet-300">01</span> Choose your next action</div><span v-if="combo > 1 && running" class="rounded-full border border-amber-300/20 bg-amber-300/10 px-3 py-1 text-[10px] font-bold text-amber-200">🔥 {{ combo }} ACTION COMBO</span></div>
          <div class="grid grid-cols-2 gap-3 sm:grid-cols-4">
            <button v-for="(item, i) in targets" :key="item.label" @click="hit(i)" class="action-card group relative" :class="running && target === i ? 'active-card' : ''" :aria-label="`Select ${item.label}`">
              <span class="absolute right-3 top-3 text-[9px] font-bold tracking-widest text-white/25">0{{ i + 1 }}</span>
              <span class="mb-3 flex h-12 w-12 items-center justify-center rounded-2xl text-2xl transition duration-200" :class="running && target === i ? `bg-gradient-to-br ${item.color} shadow-lg shadow-violet-950/30 scale-110` : 'bg-white/[.05] group-hover:bg-white/[.08]'">{{ item.emoji }}</span>
              <span class="text-[10px] font-extrabold tracking-[.12em]" :class="running && target === i ? 'text-white' : 'text-slate-400'">{{ item.label }}</span>
              <span v-if="running && target === i" class="absolute bottom-3 right-3 h-1.5 w-1.5 rounded-full bg-emerald-300 shadow-[0_0_8px_#6ee7b7]"></span>
            </button>
          </div>
          <div class="mt-5 flex flex-col items-center justify-between gap-4 rounded-2xl border border-white/[.06] bg-[#0a0d15]/80 px-4 py-4 sm:flex-row sm:px-5">
            <div class="flex items-center gap-3"><div class="flex h-9 w-9 items-center justify-center rounded-xl bg-white/[.05] text-sm">⌁</div><div><p class="text-xs font-semibold text-slate-200">{{ lastAction }}</p><p class="mt-1 text-[10px] text-slate-500">{{ running ? 'Stay sharp — action changes every 1.7 seconds' : 'Ready to run your first sprint?' }}</p></div></div>
            <button @click="running ? endGame() : startGame()" class="primary-btn">{{ running ? 'END SPRINT' : hasPlayed ? 'PLAY AGAIN' : 'START SPRINT' }}<span class="ml-2">{{ running ? '■' : '↗' }}</span></button>
          </div>
        </div>
      </section>
      <footer class="mt-6 flex flex-col items-center justify-between gap-2 text-[10px] font-medium tracking-wide text-slate-600 sm:flex-row"><span>BUILT FOR BETTER FLOWS. ONE CLICK AT A TIME.</span><span>DEMO MODE <span class="mx-1 text-slate-700">·</span> NO SIGN-IN REQUIRED</span></footer>
    </div>
  </main>
</template>
