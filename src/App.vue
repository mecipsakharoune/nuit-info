<script setup>
import LaserGame from './components/LaserGame.vue'
</script>

<template>
  <div class="h-dvh overflow-hidden flex flex-col bg-[#040711] text-slate-100 selection:bg-cyan-400 selection:text-slate-950">
    <!-- Barre supérieure néon compacte -->
    <header class="shrink-0 z-30 border-b border-cyan-400/20 bg-gradient-to-r from-slate-950 via-[#081326] to-[#140824] backdrop-blur-md">
      <div class="max-w-7xl mx-auto px-3 sm:px-5 py-2 flex items-center justify-between gap-3">
        <div class="flex items-center gap-2.5 min-w-0">
          <div class="w-8 h-8 rounded-lg bg-gradient-to-br from-cyan-400 via-sky-400 to-fuchsia-500 flex items-center justify-center font-black text-xs text-slate-950 shadow-lg shadow-cyan-500/30 ring-1 ring-white/25 shrink-0">
            LGE
          </div>
          <div class="flex flex-wrap items-center gap-2 min-w-0">
            <span class="text-[10px] uppercase tracking-widest text-cyan-300 font-extrabold shrink-0">
              Laser Game Evolution
            </span>
            <span class="px-2 py-0.5 text-[9px] font-extrabold rounded-full bg-emerald-500/15 text-emerald-300 border border-emerald-400/35 shadow-sm shadow-emerald-500/20 shrink-0">
              ● EN LIGNE
            </span>
            <h1 class="text-sm sm:text-base font-black tracking-tight bg-gradient-to-r from-white via-cyan-100 to-fuchsia-200 bg-clip-text text-transparent truncate">
              Dédale Emagresal of ze Night
            </h1>
          </div>
        </div>

        <span class="hidden md:inline-flex items-center px-3 py-1 rounded-full bg-slate-900/90 border border-fuchsia-400/30 text-[11px] text-slate-200 shadow-inner shrink-0">
          Combo : <strong class="text-fuchsia-300 ml-1">3 portes différentes = +350 pts</strong>
        </span>
      </div>
    </header>

    <!-- Contenu principal : Arène 2D sans scroll -->
    <main class="flex-1 min-h-0 w-full max-w-7xl mx-auto px-3 sm:px-5 py-2 overflow-hidden">
      <LaserGame />
    </main>

    <!-- Pied de page compact -->
    <footer class="shrink-0 border-t border-cyan-500/15 bg-slate-950/95 py-1.5 px-4 text-center text-[11px] text-slate-400">
      Nuit de l'Info — Défi Laser Game Evolution <span class="text-cyan-400/80">« Dédale Emagresal of ze Night »</span>
    </footer>
  </div>
</template>