<script setup>
import { ref } from 'vue'
import LaserGame from './components/LaserGame.vue'

const activeTab = ref('arena') // 'arena' | 'rules' | 'about'

const doorLegend = [
  { color: '#22c55e', name: 'Porte Émeraude', desc: 'Bonus immédiat de +150 points.' },
  { color: '#38bdf8', name: 'Porte Cyan', desc: 'Recharge complète du chargeur de munitions.' },
  { color: '#06b6d4', name: 'Porte Overdrive', desc: 'Active le tir laser triple rafale pendant 7 secondes.' },
  { color: '#a855f7', name: 'Porte Quantique', desc: 'Téléporte instantanément vers une autre porte du dédale.' },
  { color: '#f43f5e', name: 'Porte Piège', desc: 'Inverse tes commandes pendant 5 secondes !' },
  { color: '#eab308', name: 'Porte Mirage', desc: 'Inverse les gains/pertes de points pendant 6 secondes.' }
]
</script>

<template>
  <div class="min-h-screen flex flex-col">
    <!-- Barre de navigation supérieure -->
    <header class="sticky top-0 z-30 border-b border-cyan-500/20 bg-slate-950/85 backdrop-blur-md">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 py-3.5 flex flex-wrap items-center justify-between gap-4">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-cyan-400 to-fuchsia-500 flex items-center justify-center font-black text-slate-950 shadow-lg shadow-cyan-500/25">
            LGE
          </div>
          <div>
            <div class="flex items-center gap-2">
              <span class="text-[11px] uppercase tracking-widest text-cyan-400 font-bold">
                Laser Game Evolution
              </span>
              <span class="px-2 py-0.5 text-[10px] font-bold rounded-full bg-emerald-500/15 text-emerald-300 border border-emerald-500/30">
                EN LIGNE
              </span>
            </div>
            <h1 class="text-lg sm:text-xl font-black tracking-tight text-white">
              Dédale Emagresal of ze Night
            </h1>
          </div>
        </div>

        <!-- Onglets de navigation -->
        <nav class="flex items-center gap-1.5 bg-slate-900/90 p-1 rounded-xl border border-slate-800">
          <button
            type="button"
            class="px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition cursor-pointer"
            :class="activeTab === 'arena' ? 'bg-cyan-400 text-slate-950 shadow' : 'text-slate-300 hover:text-white'"
            @click="activeTab = 'arena'"
          >
            Arène 2D
          </button>
          <button
            type="button"
            class="px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition cursor-pointer"
            :class="activeTab === 'rules' ? 'bg-cyan-400 text-slate-950 shadow' : 'text-slate-300 hover:text-white'"
            @click="activeTab = 'rules'"
          >
            Briefing & Portes
          </button>
          <button
            type="button"
            class="px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-bold transition cursor-pointer"
            :class="activeTab === 'about' ? 'bg-cyan-400 text-slate-950 shadow' : 'text-slate-300 hover:text-white'"
            @click="activeTab = 'about'"
          >
            Le Défi & Centres
          </button>
        </nav>
      </div>
    </header>

    <!-- Bandeau Hero compact -->
    <section class="border-b border-slate-800/80 bg-gradient-to-r from-cyan-950/30 via-slate-900/40 to-fuchsia-950/30">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 py-4 flex flex-wrap items-center justify-between gap-4">
        <p class="text-xs sm:text-sm text-slate-300 max-w-2xl">
          Traverse le labyrinthe néon, franchis un maximum de <strong class="text-cyan-300">portes évolutives</strong>, ouvre des raccourcis dans les <strong class="text-amber-300">murs orange</strong> et atteins <strong class="text-emerald-400">EXIT</strong> avant la fin du chrono.
        </p>
        <div class="flex items-center gap-2 text-xs">
          <span class="px-3 py-1.5 rounded-lg bg-slate-900 border border-slate-700 text-slate-300">
            Combo : <strong class="text-fuchsia-400">3 portes différentes = +350 pts</strong>
          </span>
        </div>
      </div>
    </section>

    <!-- Contenu principal -->
    <main class="flex-1 max-w-6xl w-full mx-auto px-4 sm:px-6 py-6">
      <!-- ONGLET 1 : L'ARÈNE DE JEU -->
      <div v-show="activeTab === 'arena'">
        <LaserGame />
      </div>

      <!-- ONGLET 2 : BRIEFING & CODES DES PORTES -->
      <div v-if="activeTab === 'rules'" class="space-y-6">
        <div class="bg-slate-900/90 border border-cyan-500/25 rounded-2xl p-6 space-y-4">
          <h2 class="text-xl font-black text-cyan-300">Commandes & Équipement du Joueur</h2>
          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-3 text-sm">
            <div class="bg-slate-950/80 border border-slate-800 p-4 rounded-xl">
              <span class="text-xs text-cyan-400 font-bold block mb-1">DÉPLACEMENT</span>
              <p class="font-bold text-white">Touches Z Q S D</p>
              <p class="text-xs text-slate-400 mt-1">Ou flèches directionnelles en mode Solo.</p>
            </div>
            <div class="bg-slate-950/80 border border-slate-800 p-4 rounded-xl">
              <span class="text-xs text-cyan-400 font-bold block mb-1">VISÉE & ROTATION</span>
              <p class="font-bold text-white">Souris ou Q / E</p>
              <p class="text-xs text-slate-400 mt-1">Rotation fluide pour viser les ennemis et les murs.</p>
            </div>
            <div class="bg-slate-950/80 border border-slate-800 p-4 rounded-xl">
              <span class="text-xs text-cyan-400 font-bold block mb-1">TIR & RECHARGE</span>
              <p class="font-bold text-white">Clic / Espace · Touche R</p>
              <p class="text-xs text-slate-400 mt-1">24 munitions par chargeur, packs bleus au sol.</p>
            </div>
            <div class="bg-slate-950/80 border border-slate-800 p-4 rounded-xl">
              <span class="text-xs text-cyan-400 font-bold block mb-1">OBSTACLES</span>
              <p class="font-bold text-white">Orange = Destructible</p>
              <p class="text-xs text-slate-400 mt-1">Bleu = Mur blindé (rebond laser et -5 HP).</p>
            </div>
          </div>
        </div>

        <div class="bg-slate-900/90 border border-slate-800 rounded-2xl p-6 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <h2 class="text-xl font-black text-white">Les Portes Dynamiques</h2>
            <span class="text-xs text-amber-300 font-semibold">
              Attention : chaque porte change d'effet toutes les 10 secondes !
            </span>
          </div>
          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-4">
            <div
              v-for="door in doorLegend"
              :key="door.name"
              class="bg-slate-950/80 border rounded-xl p-4 space-y-1.5"
              :style="{ borderColor: door.color + '66' }"
            >
              <div class="flex items-center gap-2">
                <span class="w-3.5 h-3.5 rounded-sm inline-block" :style="{ backgroundColor: door.color }" />
                <h3 class="font-bold text-sm" :style="{ color: door.color }">{{ door.name }}</h3>
              </div>
              <p class="text-xs text-slate-300">{{ door.desc }}</p>
            </div>
          </div>
        </div>

        <div class="flex justify-center">
          <button
            type="button"
            class="px-6 py-3 rounded-xl bg-cyan-400 hover:bg-cyan-300 text-slate-950 font-black text-sm shadow-lg shadow-cyan-500/25 cursor-pointer"
            @click="activeTab = 'arena'"
          >
            Retourner dans l'Arène
          </button>
        </div>
      </div>

      <!-- ONGLET 3 : PRÉSENTATION DU DÉFI & CENTRES -->
      <div v-if="activeTab === 'about'" class="grid md:grid-cols-2 gap-6">
        <div class="bg-slate-900/90 border border-slate-800 rounded-2xl p-6 space-y-3">
          <span class="text-xs uppercase tracking-widest text-cyan-400 font-bold">À propos du défi</span>
          <h2 class="text-xl font-black text-white">Laser Game Evolution</h2>
          <p class="text-sm text-slate-300 leading-relaxed">
            Leader français du jeu laser en salle avec près de 110 établissements, Laser Game Evolution propose ce défi autour de la gamification : un dédale nerveux où chaque porte peut renverser la partie, entre bonus, téléportation, inversion des commandes et mode multijoueur local.
          </p>
          <div class="pt-2">
            <a
              href="https://lasergame-evolution.com/les-centres/"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-cyan-500/15 hover:bg-cyan-500/25 text-cyan-300 border border-cyan-500/40 text-xs font-bold transition"
            >
              Découvrir les centres partenaires →
            </a>
          </div>
        </div>

        <div class="bg-slate-900/90 border border-fuchsia-500/25 rounded-2xl p-6 space-y-3">
          <span class="text-xs uppercase tracking-widest text-fuchsia-400 font-bold">Récompense & Modes</span>
          <h2 class="text-xl font-black text-white">Ce que le site propose</h2>
          <ul class="text-sm text-slate-300 space-y-2 list-disc list-inside">
            <li><strong class="text-white">Mode Solo :</strong> affronte les patrouilleurs et tireurs IA tout en gérant ta santé et tes munitions.</li>
            <li><strong class="text-white">Mode 2 Joueurs Local :</strong> joue à deux sur le même clavier (<code class="text-cyan-300">ZQSD</code> vs <code class="text-fuchsia-300">Flèches</code>).</li>
            <li><strong class="text-white">Mode Visiteur :</strong> laisse un spectateur suivre une démonstration en direct.</li>
            <li><strong class="text-white">Classement multi-critères :</strong> tri par score, portes franchies ou précision (moins de clics).</li>
          </ul>
        </div>
      </div>
    </main>

    <!-- Pied de page -->
    <footer class="border-t border-slate-800/80 bg-slate-950/90 py-4 px-6 text-center text-xs text-slate-500">
      Nuit de l'Info — Défi Laser Game Evolution « Dédale Emagresal of ze Night »
    </footer>
  </div>
</template>