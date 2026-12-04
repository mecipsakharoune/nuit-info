<script setup>
import { ref, reactive, computed, onMounted, onBeforeUnmount } from 'vue'

const canvasRef = ref(null)
const pseudo = ref('Joueur_01')
const pseudoP2 = ref('Joueur_02')
const gameMode = ref('solo') // 'solo' | 'duo' | 'spectator'
const difficulty = ref('normal') // 'easy' | 'normal' | 'hard'
const gameState = ref('menu') // 'menu' | 'playing' | 'paused' | 'stage_clear' | 'gameover' | 'victory' | 'duel_end'
const menuTab = ref('play') // 'play' | 'briefing' | 'doors' | 'controls' | 'ranking'
const pausePanel = ref('main') // 'main' | 'controls'
const gameOverReason = ref('')
const duelWinnerName = ref('')
const duelSummary = ref('')
const isDuelDraw = ref(false)
const soundEnabled = ref(true)
const listeningAction = ref(null)

const DEFAULT_CONTROLS = {
  up: 'KeyW',
  down: 'KeyS',
  left: 'KeyA',
  right: 'KeyD',
  dash: 'ShiftLeft',
  reload: 'KeyR',
  aimLeft: 'KeyQ',
  aimRight: 'KeyE',
  shootP1: 'Space',
  shootP2: 'Enter'
}

const controls = reactive({ ...DEFAULT_CONTROLS })

const CONTROL_LABELS = [
  { key: 'up', label: 'Avancer (J1)' },
  { key: 'down', label: 'Reculer (J1)' },
  { key: 'left', label: 'Gauche (J1)' },
  { key: 'right', label: 'Droite (J1)' },
  { key: 'dash', label: 'Dash (J1)' },
  { key: 'reload', label: 'Recharger (J1)' },
  { key: 'aimLeft', label: 'Viser Gauche (J1)' },
  { key: 'aimRight', label: 'Viser Droite (J1)' },
  { key: 'shootP1', label: 'Tirer (J1)' },
  { key: 'shootP2', label: 'Tirer (J2)' }
]

const DOOR_CATALOG = [
  {
    id: 'bonus',
    name: 'Porte Bonus',
    color: '#22c55e',
    badge: '+150 PTS',
    desc: 'Ajoute immédiatement 150 points au score (ou -150 pts si les points sont inversés).'
  },
  {
    id: 'ammo_pack',
    name: 'Porte Munitions',
    color: '#38bdf8',
    badge: 'CHARGEUR PLEIN',
    desc: 'Remplit instantanément le chargeur laser à 24/24, annule la recharge et donne +90 pts.'
  },
  {
    id: 'triple_shot',
    name: 'Porte Laser Triple',
    color: '#06b6d4',
    badge: 'TRIPLE TIR · 7S',
    desc: 'Tire 3 rayons laser en éventail pendant 7 secondes, ajoute +8 munitions et rapporte +100 pts.'
  },
  {
    id: 'teleport',
    name: 'Porte Téléportation',
    color: '#a855f7',
    badge: 'TÉLÉPORTATION',
    desc: 'Téléporte vers une autre porte dynamique aléatoire du labyrinthe et rapporte +120 pts.'
  },
  {
    id: 'invert_controls',
    name: 'Porte Inversion Contrôles',
    color: '#f43f5e',
    badge: 'COMMANDES INVERSÉES · 5S',
    desc: 'Inverse les directions de déplacement pendant 5 secondes tout en donnant +75 pts.'
  },
  {
    id: 'invert_points',
    name: 'Porte Inversion Points',
    color: '#eab308',
    badge: 'POINTS INVERSÉS · 6S',
    desc: 'Pendant 6 secondes, les gains de points deviennent des pertes de points. Attention au timing !'
  }
]

function formatKeyCode(code) {
  if (!code) return '—'
  if (code.startsWith('Key')) return code.slice(3)
  if (code.startsWith('Digit')) return code.slice(5)
  if (code.startsWith('Arrow')) return `Flèche ${code.slice(5)}`
  if (code === 'ShiftLeft' || code === 'ShiftRight') return 'Shift'
  if (code === 'Space') return 'Espace'
  if (code === 'Enter') return 'Entrée'
  if (code === 'ControlLeft' || code === 'ControlRight') return 'Ctrl'
  if (code === 'AltLeft' || code === 'AltRight') return 'Alt'
  return code
}

function startListening(actionKey) {
  listeningAction.value = actionKey
}

function resetControls() {
  Object.assign(controls, DEFAULT_CONTROLS)
  listeningAction.value = null
}

const currentStage = ref(1)
const totalStages = computed(() => (gameMode.value === 'duo' ? 1 : 3))
const score = ref(0)
const scoreP2 = ref(0)
const hp = ref(100)
const hpP2 = ref(100)
const maxHp = 100
const ammo = ref(24)
const ammoP2 = ref(24)
const maxAmmo = 24
const isReloading = ref(false)
const isReloadingP2 = ref(false)
const dashReady = ref(true)
const doorsPassed = ref(0)
const clicksCount = ref(0)
const timeLeft = ref(90)
const monstersRemaining = ref(0)
const activeEffectLabel = ref('AUCUN EFFET')
const activeEffectColor = ref('#38bdf8')
const comboBanner = ref('')
const sortBy = ref('score')

const leaderboard = ref([
  { pseudo: 'Nuit_Pro', score: 2450, doors: 18, clicks: 42, mode: 'Solo · Normal' },
  { pseudo: 'LaserKing', score: 1820, doors: 14, clicks: 51, mode: 'Solo · Facile' },
  { pseudo: 'SIO_Lyon', score: 1590, doors: 12, clicks: 35, mode: 'Duo 1v1' }
])

const sortedLeaderboard = computed(() => {
  return [...leaderboard.value].sort((a, b) => {
    if (sortBy.value === 'clicks') return a.clicks - b.clicks
    return b[sortBy.value] - a[sortBy.value]
  })
})

let audioCtx = null
function playTone(freq, type, duration, slideTo) {
  if (!soundEnabled.value) return
  try {
    if (!audioCtx) {
      const Ctx = window.AudioContext || window.webkitAudioContext
      audioCtx = new Ctx()
    }
    const osc = audioCtx.createOscillator()
    const gain = audioCtx.createGain()
    osc.type = type
    osc.frequency.setValueAtTime(freq, audioCtx.currentTime)
    if (slideTo) {
      osc.frequency.exponentialRampToValueAtTime(slideTo, audioCtx.currentTime + duration)
    }
    gain.gain.setValueAtTime(0.1, audioCtx.currentTime)
    gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + duration)
    osc.connect(gain)
    gain.connect(audioCtx.destination)
    osc.start()
    osc.stop(audioCtx.currentTime + duration)
  } catch {
    // Ignore si l'audio n'est pas encore débloqué
  }
}

const TILE = 52
const COLS = 15
const ROWS = 11

// 0: sol, 1: mur blindé, 2: mur destructible, 3: porte dynamique, 4: sortie (solo & visiteur)
const STAGE_MAPS = [
  [
    [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
    [1,0,0,0,3,0,0,2,0,0,3,0,0,0,1],
    [1,0,1,1,1,0,1,0,1,0,1,1,1,0,1],
    [1,0,0,3,0,0,0,0,0,0,0,3,0,0,1],
    [1,0,1,0,1,2,1,3,1,2,1,0,1,0,1],
    [1,0,0,0,0,0,0,0,0,0,0,0,0,0,1],
    [1,0,1,0,1,1,1,0,1,1,1,0,1,0,1],
    [1,0,0,3,0,0,2,0,2,0,0,3,0,0,1],
    [1,0,1,1,1,0,1,0,1,0,1,1,1,0,1],
    [1,0,0,0,3,0,0,0,0,0,3,0,0,4,1],
    [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1]
  ],
  [
    [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
    [1,0,0,2,0,3,0,1,0,3,0,2,0,0,1],
    [1,0,1,1,0,1,0,1,0,1,0,1,1,0,1],
    [1,0,3,0,0,0,0,3,0,0,0,0,3,0,1],
    [1,2,1,0,1,1,2,0,2,1,1,0,1,2,1],
    [1,0,0,0,3,0,0,0,0,0,3,0,0,0,1],
    [1,1,0,1,1,0,1,2,1,0,1,1,0,1,1],
    [1,0,3,0,0,0,0,0,0,0,0,0,3,0,1],
    [1,0,1,2,1,3,1,0,1,3,1,2,1,0,1],
    [1,0,0,0,0,0,1,0,1,0,0,3,0,4,1],
    [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1]
  ],
  [
    [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1],
    [1,0,3,0,2,0,3,0,3,0,2,0,3,0,1],
    [1,0,1,0,1,1,0,1,0,1,1,0,1,0,1],
    [1,0,2,0,0,3,0,0,0,3,0,0,2,0,1],
    [1,0,1,1,2,1,0,1,0,1,2,1,1,0,1],
    [1,0,0,3,0,0,0,3,0,0,0,3,0,0,1],
    [1,2,1,0,1,2,1,0,1,2,1,0,1,2,1],
    [1,0,3,0,0,0,3,0,3,0,0,0,3,0,1],
    [1,0,1,1,2,0,1,0,1,0,2,1,1,0,1],
    [1,0,0,3,0,0,0,0,0,3,0,0,0,4,1],
    [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1]
  ]
]

let grid = []
let doors = []
let lasers = []
let enemies = []
let pickups = []
let particles = []

const redHeart = {
  active: false,
  x: 0,
  y: 0,
  life: 0,
  maxLife: 7.0,
  spawnCooldown: 5.5
}

const p1 = {
  x: TILE * 1.5,
  y: TILE * 1.5,
  angle: 0,
  targetAngle: 0,
  radius: 13,
  invuln: 0,
  recoil: 0,
  dashTimer: 0,
  dashCooldown: 0,
  dashVx: 0,
  dashVy: 0,
  botFireTimer: 0,
  botMoveDirX: 1,
  botMoveDirY: 0,
  botDirTimer: 0
}

const p2 = {
  x: TILE * 13.5,
  y: TILE * 9.5,
  angle: Math.PI,
  radius: 13,
  invuln: 0,
  recoil: 0,
  dashTimer: 0
}

let invertControlsTimer = 0
let invertPointsTimer = 0
let tripleShotTimer = 0
let reloadTimer = 0
let reloadTimerP2 = 0
let doorSequence = []
let animId = 0
let lastTime = 0
let timerInterval = null
const keys = {}

const DOOR_EFFECTS = ['bonus', 'ammo_pack', 'invert_controls', 'invert_points', 'teleport', 'triple_shot']

function getNameP1() {
  return pseudo.value.trim() || 'Joueur 1'
}

function getNameP2() {
  return pseudoP2.value.trim() || 'Joueur 2'
}

function clearTimers() {
  if (timerInterval) {
    clearInterval(timerInterval)
    timerInterval = null
  }
}

function togglePause() {
  if (gameState.value === 'playing') {
    pausePanel.value = 'main'
    listeningAction.value = null
    gameState.value = 'paused'
    Object.keys(keys).forEach((k) => {
      keys[k] = false
    })
    playTone(330, 'sine', 0.12, 220)
  } else if (gameState.value === 'paused') {
    pausePanel.value = 'main'
    listeningAction.value = null
    gameState.value = 'playing'
    lastTime = performance.now()
    playTone(440, 'sine', 0.12, 660)
  }
}

function getDiffConfig() {
  if (gameMode.value === 'duo') {
    return { hpMul: 1, speedMul: 1, fireIntervalMul: 1, stageTime: 75 }
  }
  if (gameMode.value !== 'solo') {
    return { hpMul: 1, speedMul: 1, fireIntervalMul: 1, stageTime: 90 }
  }
  if (difficulty.value === 'easy') {
    return { hpMul: 0.75, speedMul: 0.8, fireIntervalMul: 1.35, stageTime: 110 }
  }
  if (difficulty.value === 'hard') {
    return { hpMul: 1.4, speedMul: 1.25, fireIntervalMul: 0.75, stageTime: 75 }
  }
  return { hpMul: 1, speedMul: 1, fireIntervalMul: 1, stageTime: 90 }
}

function randomDoorEffect() {
  const effect = DOOR_EFFECTS[Math.floor(Math.random() * DOOR_EFFECTS.length)]
  const found = DOOR_CATALOG.find((d) => d.id === effect)
  return { effect, color: found ? found.color : '#38bdf8' }
}

function spawnRandomRedHeart() {
  const freeTiles = []
  for (let y = 1; y < ROWS - 1; y++) {
    for (let x = 1; x < COLS - 1; x++) {
      if (grid[y]?.[x] !== 0) continue
      const cx = (x + 0.5) * TILE
      const cy = (y + 0.5) * TILE
      if (Math.hypot(cx - p1.x, cy - p1.y) < TILE * 2) continue
      if (gameMode.value === 'duo' && Math.hypot(cx - p2.x, cy - p2.y) < TILE * 2) continue
      freeTiles.push({ x: cx, y: cy })
    }
  }
  if (freeTiles.length === 0) return
  const spot = freeTiles[Math.floor(Math.random() * freeTiles.length)]
  redHeart.x = spot.x
  redHeart.y = spot.y
  redHeart.life = redHeart.maxLife
  redHeart.active = true
  playTone(587, 'sine', 0.14, 880)
}

function addPoints(pts, target = 'p1') {
  const delta = invertPointsTimer > 0 ? -pts : pts
  if (target === 'p2') {
    scoreP2.value += delta
  } else {
    score.value += delta
  }
}

function spawnBurst(x, y, color, count = 18) {
  for (let i = 0; i < count; i++) {
    const a = (Math.PI * 2 * i) / count + Math.random() * 0.4
    const spd = 60 + Math.random() * 190
    particles.push({
      x,
      y,
      vx: Math.cos(a) * spd,
      vy: Math.sin(a) * spd,
      color,
      life: 0.6 + Math.random() * 0.5,
      size: 3 + Math.random() * 4
    })
  }
}

function finishDuel(winnerLabel, summaryText, isDraw = false) {
  clearTimers()
  isDuelDraw.value = isDraw
  duelWinnerName.value = winnerLabel
  duelSummary.value = summaryText
  gameState.value = 'duel_end'

  const palette = isDraw ? ['#38bdf8', '#a855f7'] : ['#00f5d4', '#f72585', '#facc15', '#22c55e']
  for (let b = 0; b < 5; b++) {
    spawnBurst((3 + b * 2) * TILE, 5.5 * TILE, palette[b % palette.length], 22)
  }

  playTone(isDraw ? 390 : 587, 'triangle', 0.25, isDraw ? 330 : 880)

  const n1 = getNameP1()
  const n2 = getNameP2()
  leaderboard.value.push({
    pseudo: isDraw ? `${n1} & ${n2}` : winnerLabel,
    score: Math.max(score.value, scoreP2.value),
    doors: doorsPassed.value,
    clicks: clicksCount.value,
    mode: 'Duo 1v1'
  })
}

function damagePlayer(amount, reason = 'Éliminé !', victim = 'p1') {
  if (gameState.value !== 'playing') return

  if (victim === 'p2' && gameMode.value === 'duo') {
    if (p2.invuln > 0) return
    hpP2.value = Math.max(0, hpP2.value - amount)
    p2.invuln = 0.65
    playTone(170, 'sawtooth', 0.2, 80)
    if (hpP2.value <= 0) {
      spawnBurst(p2.x, p2.y, '#f72585', 24)
      addPoints(300, 'p1')
      finishDuel(
        getNameP1(),
        `${getNameP1()} a mis ${getNameP2()} K.O. (${score.value} pts contre ${scoreP2.value} pts).`,
        false
      )
    }
    return
  }

  if (p1.invuln > 0 || p1.dashTimer > 0) return
  hp.value = Math.max(0, hp.value - amount)
  p1.invuln = 0.75
  playTone(150, 'sawtooth', 0.25, 65)

  if (hp.value <= 0) {
    spawnBurst(p1.x, p1.y, '#00f5d4', 24)
    if (gameMode.value === 'duo') {
      addPoints(300, 'p2')
      finishDuel(
        getNameP2(),
        `${getNameP2()} a mis ${getNameP1()} K.O. (${scoreP2.value} pts contre ${score.value} pts).`,
        false
      )
    } else {
      failGame(reason)
    }
  }
}

function startReload(player = 'p1') {
  if (gameState.value !== 'playing') return
  if (player === 'p2') {
    if (isReloadingP2.value || ammoP2.value >= maxAmmo) return
    isReloadingP2.value = true
    reloadTimerP2 = 1.05
    playTone(340, 'triangle', 0.18, 540)
    return
  }
  if (isReloading.value || ammo.value >= maxAmmo) return
  isReloading.value = true
  reloadTimer = 1.05
  playTone(320, 'triangle', 0.2, 520)
}

function triggerDash(dirX, dirY) {
  if (p1.dashCooldown > 0 || p1.dashTimer > 0 || gameState.value !== 'playing' || gameMode.value === 'spectator') return
  let vx = dirX
  let vy = dirY
  if (vx === 0 && vy === 0) {
    vx = Math.cos(p1.angle)
    vy = Math.sin(p1.angle)
  } else {
    const len = Math.hypot(vx, vy)
    vx /= len
    vy /= len
  }
  p1.dashVx = vx * 520
  p1.dashVy = vy * 520
  p1.dashTimer = 0.16
  p1.dashCooldown = 1.4
  dashReady.value = false
  playTone(620, 'sine', 0.12, 980)
}

function setupStage(stageNum, resetTotalScore = false) {
  clearTimers()
  pausePanel.value = 'main'
  listeningAction.value = null
  const isDuo = gameMode.value === 'duo'
  const cfg = getDiffConfig()
  currentStage.value = isDuo ? 1 : stageNum

  grid = STAGE_MAPS[(isDuo ? 1 : stageNum) - 1].map((row) =>
    row.map((cell) => (isDuo && cell === 4 ? 0 : cell))
  )
  doors = []
  lasers = []
  enemies = []
  pickups = []

  redHeart.active = false
  redHeart.life = 0
  redHeart.spawnCooldown = 5.0

  if (resetTotalScore) {
    score.value = 0
    scoreP2.value = 0
    doorsPassed.value = 0
    clicksCount.value = 0
  }

  hp.value = maxHp
  hpP2.value = maxHp
  ammo.value = maxAmmo
  ammoP2.value = maxAmmo
  isReloading.value = false
  isReloadingP2.value = false
  reloadTimer = 0
  reloadTimerP2 = 0
  dashReady.value = true
  timeLeft.value = cfg.stageTime
  doorSequence = []
  comboBanner.value = ''
  gameOverReason.value = ''
  duelWinnerName.value = ''
  duelSummary.value = ''
  isDuelDraw.value = false
  invertControlsTimer = 0
  invertPointsTimer = 0
  tripleShotTimer = 0
  activeEffectLabel.value = isDuo
    ? `DUO 1V1 · ${getNameP1()} VS ${getNameP2()}`
    : gameMode.value === 'spectator'
      ? `MODE VISITEUR IA · STAGE ${stageNum} / 3`
      : `STAGE ${stageNum} / 3`
  activeEffectColor.value = isDuo ? '#f72585' : '#38bdf8'

  p1.x = TILE * 1.5
  p1.y = TILE * 1.5
  p1.angle = 0
  p1.targetAngle = 0
  p1.invuln = 0
  p1.recoil = 0
  p1.dashTimer = 0
  p1.dashCooldown = 0
  p1.botFireTimer = 0.25
  p1.botMoveDirX = 1
  p1.botMoveDirY = 0
  p1.botDirTimer = 0.12

  p2.x = TILE * 13.5
  p2.y = TILE * 9.5
  p2.angle = Math.PI
  p2.invuln = 0
  p2.recoil = 0

  for (let y = 0; y < ROWS; y++) {
    for (let x = 0; x < COLS; x++) {
      if (grid[y][x] === 3) {
        const { effect, color } = randomDoorEffect()
        doors.push({ gx: x, gy: y, effect, color, cooldown: 0 })
      }
    }
  }

  if (!isDuo) {
    const baseSpawnsByStage = [
      [
        { x: 7.5 * TILE, y: 1.5 * TILE, vx: 95, vy: 0, hp: 2, kind: 'patrol', angle: 0, shootTimer: 1.6 },
        { x: 5.5 * TILE, y: 5.5 * TILE, vx: 0, vy: 90, hp: 2, kind: 'patrol', angle: Math.PI / 2, shootTimer: 1.9 },
        { x: 11.5 * TILE, y: 5.5 * TILE, vx: -80, vy: 0, hp: 3, kind: 'gunner', angle: Math.PI, shootTimer: 1.3 },
        { x: 12.5 * TILE, y: 1.5 * TILE, vx: -110, vy: 0, hp: 2, kind: 'rusher', angle: Math.PI, shootTimer: 2.2 }
      ],
      [
        { x: 7.5 * TILE, y: 3.5 * TILE, vx: 105, vy: 0, hp: 2, kind: 'patrol', angle: 0, shootTimer: 1.5 },
        { x: 3.5 * TILE, y: 7.5 * TILE, vx: 0, vy: -95, hp: 3, kind: 'gunner', angle: -Math.PI / 2, shootTimer: 1.4 },
        { x: 11.5 * TILE, y: 7.5 * TILE, vx: -100, vy: 0, hp: 3, kind: 'gunner', angle: Math.PI, shootTimer: 1.3 },
        { x: 7.5 * TILE, y: 9.5 * TILE, vx: 120, vy: 0, hp: 2, kind: 'rusher', angle: 0, shootTimer: 2.0 },
        { x: 12.5 * TILE, y: 1.5 * TILE, vx: 0, vy: 115, hp: 2, kind: 'rusher', angle: Math.PI / 2, shootTimer: 2.1 }
      ],
      [
        { x: 5.5 * TILE, y: 3.5 * TILE, vx: 110, vy: 0, hp: 3, kind: 'gunner', angle: 0, shootTimer: 1.3 },
        { x: 9.5 * TILE, y: 3.5 * TILE, vx: -110, vy: 0, hp: 3, kind: 'gunner', angle: Math.PI, shootTimer: 1.3 },
        { x: 7.5 * TILE, y: 5.5 * TILE, vx: 0, vy: 105, hp: 3, kind: 'patrol', angle: Math.PI / 2, shootTimer: 1.5 },
        { x: 3.5 * TILE, y: 9.5 * TILE, vx: 130, vy: 0, hp: 2, kind: 'rusher', angle: 0, shootTimer: 1.9 },
        { x: 11.5 * TILE, y: 9.5 * TILE, vx: -130, vy: 0, hp: 2, kind: 'rusher', angle: Math.PI, shootTimer: 1.9 },
        { x: 12.5 * TILE, y: 5.5 * TILE, vx: 0, vy: -100, hp: 3, kind: 'gunner', angle: -Math.PI / 2, shootTimer: 1.4 }
      ]
    ]

    enemies = baseSpawnsByStage[stageNum - 1].map((sp) => {
      const scaledHp = Math.max(1, Math.round(sp.hp * cfg.hpMul))
      return {
        ...sp,
        vx: sp.vx * cfg.speedMul,
        vy: sp.vy * cfg.speedMul,
        hp: scaledHp,
        maxHp: scaledHp,
        shootTimer: sp.shootTimer * cfg.fireIntervalMul
      }
    })
  }

  monstersRemaining.value = enemies.length

  pickups = [
    { x: 3.5 * TILE, y: 5.5 * TILE, type: 'ammo', active: true, respawn: 0 },
    { x: 9.5 * TILE, y: 3.5 * TILE, type: 'heal', active: true, respawn: 0 },
    { x: 12.5 * TILE, y: 7.5 * TILE, type: 'ammo', active: true, respawn: 0 }
  ]

  gameState.value = 'playing'
  lastTime = performance.now()
  playTone(440, 'sawtooth', 0.2, 880)

  timerInterval = setInterval(() => {
    if (gameState.value !== 'playing') return
    timeLeft.value -= 1

    if (timeLeft.value % 10 === 0) {
      doors.forEach((d) => {
        const next = randomDoorEffect()
        d.effect = next.effect
        d.color = next.color
      })
    }

    if (timeLeft.value <= 0) {
      if (gameMode.value === 'duo') {
        const n1 = getNameP1()
        const n2 = getNameP2()
        if (score.value > scoreP2.value || (score.value === scoreP2.value && hp.value > hpP2.value)) {
          finishDuel(n1, `Temps écoulé : ${n1} l'emporte (${score.value} pts contre ${scoreP2.value} pts).`, false)
        } else if (scoreP2.value > score.value || (score.value === scoreP2.value && hpP2.value > hp.value)) {
          finishDuel(n2, `Temps écoulé : ${n2} l'emporte (${scoreP2.value} pts contre ${score.value} pts).`, false)
        } else {
          finishDuel('Égalité', `Temps écoulé : ${n1} et ${n2} sont à égalité (${score.value} pts).`, true)
        }
      } else {
        failGame('Temps écoulé !')
      }
    }
  }, 1000)
}

function startNewRun() {
  setupStage(1, true)
}

function nextStage() {
  if (currentStage.value < totalStages.value) {
    setupStage(currentStage.value + 1, false)
  } else {
    triggerFinalVictory()
  }
}

function returnToMainMenu() {
  clearTimers()
  pausePanel.value = 'main'
  listeningAction.value = null
  particles = []
  gameState.value = 'menu'
}

function triggerDoor(door, entity, playerKey = 'p1') {
  if (door.cooldown > 0) return
  door.cooldown = 2.0
  doorsPassed.value += 1

  const eff = door.effect
  doorSequence = [...doorSequence.slice(-2), eff]

  if (doorSequence.length === 3 && new Set(doorSequence).size === 3) {
    addPoints(350, playerKey)
    comboBanner.value = 'COMBO 3 PORTES DIFFÉRENTES ! +350 PTS'
    playTone(523, 'square', 0.35, 1046)
    setTimeout(() => {
      comboBanner.value = ''
    }, 2800)
    doorSequence = []
  }

  if (eff === 'bonus') {
    addPoints(150, playerKey)
    activeEffectLabel.value = 'BONUS +150 PTS'
    activeEffectColor.value = '#22c55e'
    playTone(660, 'sine', 0.2, 990)
  } else if (eff === 'ammo_pack') {
    if (playerKey === 'p2') {
      ammoP2.value = maxAmmo
      isReloadingP2.value = false
    } else {
      ammo.value = maxAmmo
      isReloading.value = false
    }
    addPoints(90, playerKey)
    activeEffectLabel.value = 'CHARGEUR COMPLET (+MUNITIONS)'
    activeEffectColor.value = '#38bdf8'
    playTone(540, 'triangle', 0.2, 880)
  } else if (eff === 'invert_controls') {
    invertControlsTimer = 5
    addPoints(75, playerKey)
    activeEffectLabel.value = 'COMMANDES INVERSÉES (5s)'
    activeEffectColor.value = '#f43f5e'
    playTone(220, 'sawtooth', 0.3, 110)
  } else if (eff === 'invert_points') {
    invertPointsTimer = 6
    activeEffectLabel.value = 'POINTS INVERSÉS (6s)'
    activeEffectColor.value = '#eab308'
    playTone(300, 'triangle', 0.3, 150)
  } else if (eff === 'triple_shot') {
    tripleShotTimer = 7
    ammo.value = Math.min(maxAmmo, ammo.value + 8)
    addPoints(100, playerKey)
    activeEffectLabel.value = 'LASER TRIPLE (7s)'
    activeEffectColor.value = '#06b6d4'
    playTone(580, 'square', 0.25, 1160)
  } else if (eff === 'teleport') {
    const others = doors.filter((d) => d !== door)
    if (others.length > 0) {
      const target = others[Math.floor(Math.random() * others.length)]
      entity.x = (target.gx + 0.5) * TILE
      entity.y = (target.gy + 0.5) * TILE
      target.cooldown = 2.2
    }
    addPoints(120, playerKey)
    activeEffectLabel.value = 'TÉLÉPORTATION !'
    activeEffectColor.value = '#a855f7'
    playTone(330, 'sine', 0.3, 1320)
  }

  const next = randomDoorEffect()
  door.effect = next.effect
  door.color = next.color
}

function shootLaser(x, y, angle, owner) {
  if (owner === 'p1') {
    clicksCount.value += 1
    if (isReloading.value) return
    if (ammo.value <= 0) {
      startReload('p1')
      playTone(140, 'square', 0.08, 110)
      return
    }
    ammo.value -= 1
    p1.recoil = 6
    if (ammo.value === 0) startReload('p1')
  } else if (owner === 'p2') {
    if (isReloadingP2.value) return
    if (ammoP2.value <= 0) {
      startReload('p2')
      playTone(140, 'square', 0.08, 110)
      return
    }
    ammoP2.value -= 1
    p2.recoil = 6
    if (ammoP2.value === 0) startReload('p2')
  }

  const speed = owner === 'enemy' ? 295 : 510
  const color = owner === 'p1' ? '#00f5d4' : owner === 'p2' ? '#f72585' : '#ff5400'
  const angles = owner === 'p1' && tripleShotTimer > 0 ? [angle - 0.16, angle, angle + 0.16] : [angle]

  angles.forEach((a) => {
    lasers.push({
      x: x + Math.cos(a) * 18,
      y: y + Math.sin(a) * 18,
      vx: Math.cos(a) * speed,
      vy: Math.sin(a) * speed,
      owner,
      color,
      life: 1.6
    })
  })

  playTone(owner === 'enemy' ? 260 : 920, 'sawtooth', 0.08, 190)
}

function recordScore() {
  if (gameMode.value === 'spectator' || gameMode.value === 'duo') return
  const modeLabel = `Solo · ${difficulty.value === 'easy' ? 'Facile' : difficulty.value === 'hard' ? 'Difficile' : 'Normal'}`

  leaderboard.value.push({
    pseudo: getNameP1(),
    score: score.value,
    doors: doorsPassed.value,
    clicks: clicksCount.value,
    mode: modeLabel
  })
}

function completeStage() {
  clearTimers()
  score.value += timeLeft.value * 10 + hp.value * 2 + currentStage.value * 250
  playTone(523, 'triangle', 0.35, 1046)

  if (currentStage.value >= totalStages.value) {
    triggerFinalVictory()
  } else {
    gameState.value = 'stage_clear'
  }
}

function triggerFinalVictory() {
  clearTimers()
  gameState.value = 'victory'
  const palette = ['#00f5d4', '#22c55e', '#facc15', '#e879f9', '#38bdf8']
  for (let b = 0; b < 6; b++) {
    spawnBurst(
      (2 + b * 2.2) * TILE,
      (2.5 + (b % 2) * 5) * TILE,
      palette[b % palette.length],
      26
    )
  }
  playTone(523, 'triangle', 0.2, 784)
  setTimeout(() => playTone(784, 'triangle', 0.35, 1046), 180)
  recordScore()
}

function failGame(reason = 'Partie terminée') {
  clearTimers()
  gameState.value = 'gameover'
  gameOverReason.value = reason
  playTone(210, 'sawtooth', 0.45, 75)
  recordScore()
}

function canMoveTo(nx, ny, radius) {
  const corners = [
    [nx - radius, ny - radius],
    [nx + radius, ny - radius],
    [nx - radius, ny + radius],
    [nx + radius, ny + radius]
  ]
  for (const [px, py] of corners) {
    const gx = Math.floor(px / TILE)
    const gy = Math.floor(py / TILE)
    if (gy < 0 || gy >= ROWS || gx < 0 || gx >= COLS) return false
    const cell = grid[gy][gx]
    if (cell === 1 || cell === 2) return false
  }
  return true
}

function findNextTileDirectionBFS(fromX, fromY, targetX, targetY, avoidMonsters = false) {
  const startGx = Math.max(0, Math.min(COLS - 1, Math.floor(fromX / TILE)))
  const startGy = Math.max(0, Math.min(ROWS - 1, Math.floor(fromY / TILE)))
  const goalGx = Math.max(0, Math.min(COLS - 1, Math.floor(targetX / TILE)))
  const goalGy = Math.max(0, Math.min(ROWS - 1, Math.floor(targetY / TILE)))

  if (startGx === goalGx && startGy === goalGy) {
    const dx = targetX - fromX
    const dy = targetY - fromY
    const len = Math.hypot(dx, dy)
    return len > 1 ? { x: dx / len, y: dy / len } : { x: 0, y: 0 }
  }

  const dangerTiles = new Set()
  if (avoidMonsters && enemies.length > 0) {
    for (const en of enemies) {
      const egx = Math.floor(en.x / TILE)
      const egy = Math.floor(en.y / TILE)
      for (let oy = -1; oy <= 1; oy++) {
        for (let ox = -1; ox <= 1; ox++) {
          const dgx = egx + ox
          const dgy = egy + oy
          if (dgx === goalGx && dgy === goalGy) continue
          if (dgx >= 0 && dgx < COLS && dgy >= 0 && dgy < ROWS) {
            dangerTiles.add(`${dgx},${dgy}`)
          }
        }
      }
    }
  }

  const runSearch = (ignoreDanger) => {
    const visited = Array.from({ length: ROWS }, () => Array(COLS).fill(false))
    const parent = Array.from({ length: ROWS }, () => Array(COLS).fill(null))
    const queue = [[startGx, startGy]]
    visited[startGy][startGx] = true

    const dirs = [
      [1, 0],
      [-1, 0],
      [0, 1],
      [0, -1]
    ]

    let found = false
    while (queue.length > 0) {
      const [cx, cy] = queue.shift()
      if (cx === goalGx && cy === goalGy) {
        found = true
        break
      }
      for (const [ox, oy] of dirs) {
        const nx = cx + ox
        const ny = cy + oy
        if (nx < 0 || nx >= COLS || ny < 0 || ny >= ROWS || visited[ny][nx]) continue
        const cell = grid[ny]?.[nx]
        if (cell === 1 || cell === 2) continue
        if (!ignoreDanger && dangerTiles.has(`${nx},${ny}`)) continue
        visited[ny][nx] = true
        parent[ny][nx] = [cx, cy]
        queue.push([nx, ny])
      }
    }

    let stepGx = goalGx
    let stepGy = goalGy
    if (found) {
      while (parent[stepGy]?.[stepGx]) {
        const [px, py] = parent[stepGy][stepGx]
        if (px === startGx && py === startGy) break
        stepGx = px
        stepGy = py
      }
      return { x: stepGx, y: stepGy, ok: true }
    }

    let bestDist = Infinity
    let bestTile = null
    for (let y = 0; y < ROWS; y++) {
      for (let x = 0; x < COLS; x++) {
        if (!visited[y][x]) continue
        if (x === startGx && y === startGy) continue
        const d = Math.hypot(x - goalGx, y - goalGy)
        if (d < bestDist) {
          bestDist = d
          let tx = x
          let ty = y
          while (parent[ty]?.[tx]) {
            const [px, py] = parent[ty][tx]
            if (px === startGx && py === startGy) break
            tx = px
            ty = py
          }
          bestTile = { x: tx, y: ty, ok: true }
        }
      }
    }
    return bestTile || { x: goalGx, y: goalGy, ok: false }
  }

  let nextTile = runSearch(false)
  if (!nextTile.ok) {
    nextTile = runSearch(true)
  }

  const centerX = (nextTile.x + 0.5) * TILE
  const centerY = (nextTile.y + 0.5) * TILE
  const dx = centerX - fromX
  const dy = centerY - fromY
  const len = Math.hypot(dx, dy)
  return len > 1 ? { x: dx / len, y: dy / len } : { x: 0, y: 0 }
}

function normalizeAngle(a) {
  while (a > Math.PI) a -= Math.PI * 2
  while (a < -Math.PI) a += Math.PI * 2
  return a
}

onMounted(() => {
  const canvas = canvasRef.value
  if (!canvas) return
  const ctx = canvas.getContext('2d')

  const onKeyDown = (e) => {
    if (listeningAction.value) {
      e.preventDefault()
      if (e.code !== 'Escape') {
        controls[listeningAction.value] = e.code
      }
      listeningAction.value = null
      return
    }

    if (e.code === 'Escape' && (gameState.value === 'playing' || gameState.value === 'paused')) {
      e.preventDefault()
      if (gameState.value === 'paused' && pausePanel.value === 'controls') {
        pausePanel.value = 'main'
        return
      }
      togglePause()
      return
    }

    keys[e.code] = true
    if (gameState.value !== 'playing') return

    if (e.code === controls.reload && gameMode.value !== 'spectator') {
      startReload('p1')
    }
    if (e.code === controls.dash && gameMode.value !== 'spectator') {
      const inv = invertControlsTimer > 0 ? -1 : 1
      let dx = 0
      let dy = 0
      if (keys[controls.up] || (gameMode.value === 'solo' && keys['ArrowUp'])) dy -= inv
      if (keys[controls.down] || (gameMode.value === 'solo' && keys['ArrowDown'])) dy += inv
      if (keys[controls.left] || (gameMode.value === 'solo' && keys['ArrowLeft'])) dx -= inv
      if (keys[controls.right] || (gameMode.value === 'solo' && keys['ArrowRight'])) dx += inv
      triggerDash(dx, dy)
    }
    if (e.code === controls.shootP1 && gameMode.value !== 'spectator') {
      e.preventDefault()
      shootLaser(p1.x, p1.y, p1.angle, 'p1')
    }
    if (e.code === controls.shootP2 && gameMode.value === 'duo') {
      e.preventDefault()
      shootLaser(p2.x, p2.y, p2.angle, 'p2')
    }
  }

  const onKeyUp = (e) => {
    keys[e.code] = false
  }

  const onMouseMove = (e) => {
    if (gameState.value !== 'playing' || gameMode.value === 'spectator') return
    const rect = canvas.getBoundingClientRect()
    const mx = ((e.clientX - rect.left) / rect.width) * canvas.width
    const my = ((e.clientY - rect.top) / rect.height) * canvas.height
    p1.targetAngle = Math.atan2(my - p1.y, mx - p1.x)
  }

  const onMouseDown = () => {
    if (gameState.value === 'playing' && gameMode.value !== 'spectator') {
      shootLaser(p1.x, p1.y, p1.angle, 'p1')
    }
  }

  window.addEventListener('keydown', onKeyDown)
  window.addEventListener('keyup', onKeyUp)
  canvas.addEventListener('mousemove', onMouseMove)
  canvas.addEventListener('mousedown', onMouseDown)

  function drawHunter(player, mainColor, trimColor, isMoving, nowMs) {
    const walkSwing = isMoving ? Math.sin(nowMs * 0.018) * 5 : 0

    ctx.save()
    ctx.translate(player.x, player.y)
    ctx.rotate(player.angle)
    ctx.globalAlpha = player.invuln > 0 ? 0.45 : player.dashTimer > 0 ? 0.75 : 1
    ctx.shadowBlur = 16
    ctx.shadowColor = mainColor

    ctx.fillStyle = '#0f172a'
    ctx.strokeStyle = mainColor
    ctx.lineWidth = 2
    ctx.beginPath()
    ctx.ellipse(-2 + walkSwing, -8, 6, 4, 0, 0, Math.PI * 2)
    ctx.fill()
    ctx.stroke()

    ctx.beginPath()
    ctx.ellipse(-2 - walkSwing, 8, 6, 4, 0, 0, Math.PI * 2)
    ctx.fill()
    ctx.stroke()

    ctx.fillStyle = '#111827'
    ctx.strokeStyle = mainColor
    ctx.lineWidth = 2.5
    ctx.beginPath()
    ctx.roundRect(-8, -13, 16, 26, 7)
    ctx.fill()
    ctx.stroke()

    ctx.fillStyle = mainColor
    ctx.beginPath()
    ctx.roundRect(2 - player.recoil * 0.6, 4, 13, 6, 3)
    ctx.fill()

    ctx.fillStyle = '#e2e8f0'
    ctx.fillRect(12 - player.recoil, 5, 9, 4)
    ctx.fillStyle = trimColor
    ctx.fillRect(20 - player.recoil, 5, 3, 4)

    ctx.fillStyle = mainColor
    ctx.beginPath()
    ctx.arc(0, 0, 9.5, 0, Math.PI * 2)
    ctx.fill()

    ctx.fillStyle = '#05070f'
    ctx.beginPath()
    ctx.arc(3, 0, 6.5, -0.9, 0.9)
    ctx.fill()

    ctx.fillStyle = '#ffffff'
    ctx.fillRect(5, -4, 3, 2.5)
    ctx.fillRect(5, 1.5, 3, 2.5)

    ctx.restore()
  }

  function drawMonster(en, nowMs) {
    const bodyColor = en.kind === 'gunner' ? '#ef4444' : en.kind === 'rusher' ? '#e879f9' : '#f97316'
    const pulse = Math.sin(nowMs * 0.012 + en.x * 0.05) * 1.5

    ctx.save()
    ctx.translate(en.x, en.y)
    ctx.rotate(en.angle)
    ctx.shadowBlur = 14
    ctx.shadowColor = bodyColor

    ctx.fillStyle = bodyColor
    const spikes = [-12, -4, 4, 12]
    spikes.forEach((sy, idx) => {
      const len = idx % 2 === 0 ? 15 + pulse : 12 - pulse
      ctx.beginPath()
      ctx.moveTo(-4, sy - 3)
      ctx.lineTo(-len, sy)
      ctx.lineTo(-4, sy + 3)
      ctx.closePath()
      ctx.fill()
    })

    ctx.strokeStyle = '#fecaca'
    ctx.lineWidth = 2.5
    ctx.beginPath()
    ctx.moveTo(8, -10)
    ctx.lineTo(17, -7)
    ctx.moveTo(8, 10)
    ctx.lineTo(17, 7)
    ctx.stroke()

    ctx.fillStyle = bodyColor
    ctx.beginPath()
    ctx.arc(0, 0, 13, 0, Math.PI * 2)
    ctx.fill()

    ctx.fillStyle = '#1f0707'
    ctx.beginPath()
    ctx.arc(7, 0, 6.5, -1.1, 1.1)
    ctx.fill()

    ctx.fillStyle = '#ffffff'
    ctx.fillRect(10, -4, 3, 2)
    ctx.fillRect(10, 2, 3, 2)

    ctx.fillStyle = '#fef08a'
    ctx.beginPath()
    ctx.arc(3, -5.5, 3.3, 0, Math.PI * 2)
    ctx.arc(3, 5.5, 3.3, 0, Math.PI * 2)
    ctx.fill()

    ctx.fillStyle = '#090d16'
    ctx.beginPath()
    ctx.arc(4.2, -5.5, 1.5, 0, Math.PI * 2)
    ctx.arc(4.2, 5.5, 1.5, 0, Math.PI * 2)
    ctx.fill()

    ctx.restore()

    const barW = 24
    const ratio = Math.max(0, en.hp / en.maxHp)
    ctx.fillStyle = 'rgba(15, 23, 42, 0.85)'
    ctx.fillRect(en.x - barW / 2, en.y - 23, barW, 4)
    ctx.fillStyle = bodyColor
    ctx.fillRect(en.x - barW / 2, en.y - 23, barW * ratio, 4)
  }

  function drawRedHeart(nowMs) {
    if (!redHeart.active) return
    if (redHeart.life < 2.0 && Math.floor(nowMs * 0.016) % 2 === 0) return

    const beat = 1 + Math.sin(nowMs * 0.012) * 0.12
    ctx.save()
    ctx.translate(redHeart.x, redHeart.y)
    ctx.scale(beat, beat)
    ctx.shadowBlur = 16
    ctx.shadowColor = '#f43f5e'
    ctx.fillStyle = '#f43f5e'

    ctx.beginPath()
    ctx.moveTo(0, 8)
    ctx.bezierCurveTo(-13, -2, -13, -13, 0, -5)
    ctx.bezierCurveTo(13, -13, 13, -2, 0, 8)
    ctx.fill()

    ctx.fillStyle = '#fda4af'
    ctx.beginPath()
    ctx.arc(-4.5, -6, 2.2, 0, Math.PI * 2)
    ctx.fill()

    ctx.restore()
  }

  lastTime = performance.now()

  const loop = (now) => {
    animId = requestAnimationFrame(loop)
    const dt = gameState.value === 'paused' ? 0 : Math.min((now - lastTime) / 1000, 0.05)
    lastTime = now

    if (gameState.value !== 'paused') {
      for (let pi = particles.length - 1; pi >= 0; pi--) {
        const pt = particles[pi]
        pt.life -= dt
        if (pt.life <= 0) {
          particles.splice(pi, 1)
          continue
        }
        pt.x += pt.vx * dt
        pt.y += pt.vy * dt
        pt.vx *= 0.96
        pt.vy *= 0.96
      }

      if ((gameState.value === 'victory' || gameState.value === 'duel_end') && Math.random() < 0.14) {
        const palette = ['#00f5d4', '#22c55e', '#facc15', '#e879f9', '#38bdf8']
        spawnBurst(
          (2 + Math.random() * (COLS - 4)) * TILE,
          (2 + Math.random() * (ROWS - 4)) * TILE,
          palette[Math.floor(Math.random() * palette.length)],
          14
        )
      }
    }

    if (gameState.value === 'playing') {
      if (p1.invuln > 0) p1.invuln = Math.max(0, p1.invuln - dt)
      if (p2.invuln > 0) p2.invuln = Math.max(0, p2.invuln - dt)
      if (p1.recoil > 0) p1.recoil = Math.max(0, p1.recoil - dt * 36)
      if (p2.recoil > 0) p2.recoil = Math.max(0, p2.recoil - dt * 36)
      if (p1.dashTimer > 0) p1.dashTimer = Math.max(0, p1.dashTimer - dt)
      if (p1.dashCooldown > 0) {
        p1.dashCooldown = Math.max(0, p1.dashCooldown - dt)
        if (p1.dashCooldown === 0) dashReady.value = true
      }

      if (invertControlsTimer > 0) invertControlsTimer = Math.max(0, invertControlsTimer - dt)
      if (invertPointsTimer > 0) invertPointsTimer = Math.max(0, invertPointsTimer - dt)
      if (tripleShotTimer > 0) tripleShotTimer = Math.max(0, tripleShotTimer - dt)

      if (redHeart.active) {
        redHeart.life -= dt
        if (redHeart.life <= 0) {
          redHeart.active = false
          redHeart.spawnCooldown = 9.5
        }
      } else {
        redHeart.spawnCooldown -= dt
        if (redHeart.spawnCooldown <= 0) {
          spawnRandomRedHeart()
          redHeart.spawnCooldown = 11.0
        }
      }

      if (isReloading.value) {
        reloadTimer -= dt
        if (reloadTimer <= 0) {
          ammo.value = maxAmmo
          isReloading.value = false
          playTone(760, 'sine', 0.12, 980)
        }
      }

      if (isReloadingP2.value) {
        reloadTimerP2 -= dt
        if (reloadTimerP2 <= 0) {
          ammoP2.value = maxAmmo
          isReloadingP2.value = false
          playTone(760, 'sine', 0.12, 980)
        }
      }

      doors.forEach((d) => {
        if (d.cooldown > 0) d.cooldown = Math.max(0, d.cooldown - dt)
      })

      pickups.forEach((pk) => {
        if (!pk.active) {
          pk.respawn -= dt
          if (pk.respawn <= 0) pk.active = true
        }
      })

      let nearestEnemy = null
      let nearestDist = Infinity
      for (const en of enemies) {
        const d = Math.hypot(en.x - p1.x, en.y - p1.y)
        if (d < nearestDist) {
          nearestDist = d
          nearestEnemy = en
        }
      }

      const exitX = 13.5 * TILE
      const exitY = 9.5 * TILE

      const needsHeartNow = redHeart.active && hp.value < maxHp
      const turnSpeed = 4.0
      if (gameMode.value === 'spectator') {
        if (nearestEnemy) {
          p1.targetAngle = Math.atan2(nearestEnemy.y - p1.y, nearestEnemy.x - p1.x)
        } else {
          p1.targetAngle = Math.atan2(p1.botMoveDirY, p1.botMoveDirX)
        }
      } else {
        if (keys[controls.aimLeft]) p1.targetAngle -= turnSpeed * dt
        if (keys[controls.aimRight]) p1.targetAngle += turnSpeed * dt
      }
      const diff = normalizeAngle(p1.targetAngle - p1.angle)
      p1.angle = normalizeAngle(p1.angle + diff * Math.min(1, dt * 15))

      if (p1.dashTimer > 0) {
        if (canMoveTo(p1.x + p1.dashVx * dt, p1.y, p1.radius)) p1.x += p1.dashVx * dt
        if (canMoveTo(p1.x, p1.y + p1.dashVy * dt, p1.radius)) p1.y += p1.dashVy * dt
      } else {
        const moveSpeed = 195
        let dx1 = 0
        let dy1 = 0
        if (gameMode.value === 'spectator') {
          p1.botDirTimer -= dt
          if (p1.botDirTimer <= 0) {
            p1.botDirTimer = 0.1
            const goalX = needsHeartNow ? redHeart.x : nearestEnemy ? nearestEnemy.x : exitX
            const goalY = needsHeartNow ? redHeart.y : nearestEnemy ? nearestEnemy.y : exitY
            const stepDir = findNextTileDirectionBFS(p1.x, p1.y, goalX, goalY, Boolean(nearestEnemy))

            let repX = 0
            let repY = 0
            for (const en of enemies) {
              const rx = p1.x - en.x
              const ry = p1.y - en.y
              const dist = Math.hypot(rx, ry)
              if (dist > 0.1 && dist < 56) {
                const weight = (56 - dist) / 56
                repX += (rx / dist) * weight * 1.4
                repY += (ry / dist) * weight * 1.4
              }
            }

            const mixX = stepDir.x + repX
            const mixY = stepDir.y + repY
            const mixLen = Math.hypot(mixX, mixY)
            if (mixLen > 0.01) {
              p1.botMoveDirX = mixX / mixLen
              p1.botMoveDirY = mixY / mixLen
            } else {
              p1.botMoveDirX = stepDir.x
              p1.botMoveDirY = stepDir.y
            }
          }

          const stepX = p1.botMoveDirX * moveSpeed * dt
          const stepY = p1.botMoveDirY * moveSpeed * dt
          if (canMoveTo(p1.x + stepX, p1.y, p1.radius)) {
            dx1 = p1.botMoveDirX * moveSpeed
          }
          if (canMoveTo(p1.x, p1.y + stepY, p1.radius)) {
            dy1 = p1.botMoveDirY * moveSpeed
          }
          if (dx1 === 0 && dy1 === 0) {
            const fallback = findNextTileDirectionBFS(p1.x, p1.y, exitX, exitY, false)
            if (canMoveTo(p1.x + fallback.x * moveSpeed * dt, p1.y, p1.radius)) {
              dx1 = fallback.x * moveSpeed
            } else if (canMoveTo(p1.x, p1.y + fallback.y * moveSpeed * dt, p1.radius)) {
              dy1 = fallback.y * moveSpeed
            }
          }
        } else {
          const inv = invertControlsTimer > 0 ? -1 : 1
          if (keys[controls.up] || (gameMode.value === 'solo' && keys['ArrowUp'])) dy1 -= moveSpeed * inv
          if (keys[controls.down] || (gameMode.value === 'solo' && keys['ArrowDown'])) dy1 += moveSpeed * inv
          if (keys[controls.left] || (gameMode.value === 'solo' && keys['ArrowLeft'])) dx1 -= moveSpeed * inv
          if (keys[controls.right] || (gameMode.value === 'solo' && keys['ArrowRight'])) dx1 += moveSpeed * inv
        }

        if (canMoveTo(p1.x + dx1 * dt, p1.y, p1.radius)) p1.x += dx1 * dt
        if (canMoveTo(p1.x, p1.y + dy1 * dt, p1.radius)) p1.y += dy1 * dt
      }

      if (gameMode.value === 'spectator' && !isReloading.value) {
        if (ammo.value <= 0) {
          startReload('p1')
        } else if (nearestEnemy && nearestDist < 420 && Math.abs(diff) < 0.35) {
          p1.botFireTimer -= dt
          if (p1.botFireTimer <= 0) {
            p1.botFireTimer = 0.24
            shootLaser(p1.x, p1.y, p1.angle, 'p1')
          }
        }
      }

      if (gameMode.value === 'duo') {
        let dx2 = 0
        let dy2 = 0
        const moveSpeed = 195
        if (keys['ArrowUp']) dy2 -= moveSpeed
        if (keys['ArrowDown']) dy2 += moveSpeed
        if (keys['ArrowLeft']) dx2 -= moveSpeed
        if (keys['ArrowRight']) dx2 += moveSpeed
        if (dx2 !== 0 || dy2 !== 0) p2.angle = Math.atan2(dy2, dx2)
        if (canMoveTo(p2.x + dx2 * dt, p2.y, p2.radius)) p2.x += dx2 * dt
        if (canMoveTo(p2.x, p2.y + dy2 * dt, p2.radius)) p2.y += dy2 * dt
      }

      if (redHeart.active) {
        if (Math.hypot(p1.x - redHeart.x, p1.y - redHeart.y) < p1.radius + 15) {
          hp.value = maxHp
          redHeart.active = false
          redHeart.spawnCooldown = 11.0
          spawnBurst(redHeart.x, redHeart.y, '#f43f5e', 16)
          activeEffectLabel.value = 'CŒUR ROUGE · HP RECHARGÉS À 100 !'
          activeEffectColor.value = '#f43f5e'
          playTone(587, 'sine', 0.14, 987)
        } else if (gameMode.value === 'duo' && Math.hypot(p2.x - redHeart.x, p2.y - redHeart.y) < p2.radius + 15) {
          hpP2.value = maxHp
          redHeart.active = false
          redHeart.spawnCooldown = 11.0
          spawnBurst(redHeart.x, redHeart.y, '#f43f5e', 16)
          activeEffectLabel.value = `CŒUR ROUGE · ${getNameP2()} HP À 100 !`
          activeEffectColor.value = '#f43f5e'
          playTone(587, 'sine', 0.14, 987)
        }
      }

      pickups.forEach((pk) => {
        if (!pk.active) return
        if (Math.hypot(p1.x - pk.x, p1.y - pk.y) < p1.radius + 14) {
          pk.active = false
          pk.respawn = 12
          if (pk.type === 'ammo') {
            ammo.value = Math.min(maxAmmo, ammo.value + 12)
            isReloading.value = false
            if (gameMode.value !== 'spectator') {
              activeEffectLabel.value = '+12 MUNITIONS'
              activeEffectColor.value = '#38bdf8'
              playTone(620, 'triangle', 0.15, 880)
            }
          } else if (pk.type === 'heal') {
            hp.value = Math.min(maxHp, hp.value + 25)
            if (gameMode.value !== 'spectator') {
              activeEffectLabel.value = '+25 SANTÉ (HP)'
              activeEffectColor.value = '#22c55e'
              playTone(480, 'sine', 0.2, 720)
            }
          }
        } else if (gameMode.value === 'duo' && Math.hypot(p2.x - pk.x, p2.y - pk.y) < p2.radius + 14) {
          pk.active = false
          pk.respawn = 12
          if (pk.type === 'ammo') {
            ammoP2.value = Math.min(maxAmmo, ammoP2.value + 12)
            isReloadingP2.value = false
            playTone(620, 'triangle', 0.15, 880)
          } else if (pk.type === 'heal') {
            hpP2.value = Math.min(maxHp, hpP2.value + 25)
            playTone(480, 'sine', 0.2, 720)
          }
        }
      })

      const playersToCheck = gameMode.value === 'duo' ? [p1, p2] : [p1]
      for (const pl of playersToCheck) {
        if (gameState.value !== 'playing') break
        const playerKey = pl === p2 ? 'p2' : 'p1'
        const gx = Math.floor(pl.x / TILE)
        const gy = Math.floor(pl.y / TILE)
        if (grid[gy]?.[gx] === 3) {
          const door = doors.find((d) => d.gx === gx && d.gy === gy)
          if (door && gameMode.value !== 'spectator') triggerDoor(door, pl, playerKey)
        } else if (grid[gy]?.[gx] === 4 && gameMode.value !== 'duo') {
          if (enemies.length === 0) {
            completeStage()
            break
          } else {
            activeEffectLabel.value = `ÉLIMINE TOUS LES MONSTRES (${enemies.length} RESTANTS) AVANT EXIT !`
            activeEffectColor.value = '#f43f5e'
          }
        }
      }

      for (let ei = enemies.length - 1; ei >= 0; ei--) {
        const en = enemies[ei]
        const toPlayerX = p1.x - en.x
        const toPlayerY = p1.y - en.y
        const distToPlayer = Math.hypot(toPlayerX, toPlayerY)

        if (en.kind === 'rusher' && distToPlayer < 250 && distToPlayer > 1) {
          const chaseSpeed = 145 * getDiffConfig().speedMul
          const rvx = (toPlayerX / distToPlayer) * chaseSpeed
          const rvy = (toPlayerY / distToPlayer) * chaseSpeed
          if (canMoveTo(en.x + rvx * dt, en.y, 13)) en.x += rvx * dt
          if (canMoveTo(en.x, en.y + rvy * dt, 13)) en.y += rvy * dt
          en.angle = Math.atan2(toPlayerY, toPlayerX)
        } else {
          if (!canMoveTo(en.x + en.vx * dt, en.y, 13)) en.vx *= -1
          else en.x += en.vx * dt

          if (!canMoveTo(en.x, en.y + en.vy * dt, 13)) en.vy *= -1
          else en.y += en.vy * dt

          if (distToPlayer < 270) {
            en.angle = Math.atan2(toPlayerY, toPlayerX)
          } else if (en.vx !== 0 || en.vy !== 0) {
            en.angle = Math.atan2(en.vy, en.vx)
          }
        }

        if (distToPlayer < p1.radius + 13) {
          if (gameMode.value === 'spectator' && distToPlayer > 0.1) {
            const pushX = toPlayerX / distToPlayer
            const pushY = toPlayerY / distToPlayer
            const sepDist = (p1.radius + 13 - distToPlayer) + 4
            if (canMoveTo(p1.x + pushX * sepDist, p1.y, p1.radius)) {
              p1.x += pushX * sepDist
            }
            if (canMoveTo(p1.x, p1.y + pushY * sepDist, p1.radius)) {
              p1.y += pushY * sepDist
            }
            p1.botMoveDirX = pushX
            p1.botMoveDirY = pushY
            p1.botDirTimer = 0.05
          }
          damagePlayer(en.kind === 'rusher' ? 25 : 20, 'Touché par un monstre !', 'p1')
          if (gameState.value !== 'playing') break
        }

        en.shootTimer -= dt
        if (en.shootTimer <= 0 && distToPlayer < 360) {
          en.shootTimer = (en.kind === 'gunner' ? 1.35 : en.kind === 'rusher' ? 2.4 : 2.0) * getDiffConfig().fireIntervalMul
          shootLaser(en.x, en.y, en.angle, 'enemy')
        }
      }

      for (let i = lasers.length - 1; i >= 0; i--) {
        const l = lasers[i]
        l.life -= dt
        if (l.life <= 0) {
          lasers.splice(i, 1)
          continue
        }
        const nx = l.x + l.vx * dt
        const ny = l.y + l.vy * dt
        const gx = Math.floor(nx / TILE)
        const gy = Math.floor(ny / TILE)
        const cell = grid[gy]?.[gx]

        if (cell === 2) {
          grid[gy][gx] = 0
          spawnBurst(nx, ny, '#fb923c', 10)
          if (l.owner !== 'enemy' && gameMode.value !== 'spectator') {
            addPoints(60, l.owner === 'p2' ? 'p2' : 'p1')
          }
          playTone(180, 'square', 0.18, 60)
          lasers.splice(i, 1)
          continue
        } else if (cell === 1) {
          if (l.owner === 'p1') damagePlayer(5, 'Trop de tirs sur mur blindé !', 'p1')
          else if (l.owner === 'p2') damagePlayer(5, 'Trop de tirs sur mur blindé !', 'p2')
          const prevGx = Math.floor(l.x / TILE)
          if (prevGx !== gx) l.vx *= -1
          else l.vy *= -1
          playTone(520, 'sine', 0.05)
          continue
        }

        l.x = nx
        l.y = ny

        if (gameMode.value === 'duo') {
          if (l.owner === 'p1' && Math.hypot(l.x - p2.x, l.y - p2.y) < 16) {
            lasers.splice(i, 1)
            addPoints(100, 'p1')
            spawnBurst(p2.x, p2.y, '#f72585', 12)
            damagePlayer(20, 'Touché par J1', 'p2')
            continue
          }
          if (l.owner === 'p2' && Math.hypot(l.x - p1.x, l.y - p1.y) < 16) {
            lasers.splice(i, 1)
            addPoints(100, 'p2')
            spawnBurst(p1.x, p1.y, '#00f5d4', 12)
            damagePlayer(20, 'Touché par J2', 'p1')
            continue
          }
        } else if (l.owner !== 'enemy') {
          for (let ei = enemies.length - 1; ei >= 0; ei--) {
            const en = enemies[ei]
            if (Math.hypot(l.x - en.x, l.y - en.y) < 18) {
              en.hp -= 1
              lasers.splice(i, 1)
              if (en.hp <= 0) {
                spawnBurst(en.x, en.y, '#ef4444', 18)
                enemies.splice(ei, 1)
                monstersRemaining.value = enemies.length
                if (gameMode.value !== 'spectator') {
                  addPoints(en.kind === 'gunner' ? 250 : 200, 'p1')
                }
                playTone(720, 'sawtooth', 0.22, 220)
                if (enemies.length === 0) {
                  activeEffectLabel.value = 'TOUS LES MONSTRES ÉLIMINÉS ! VA À EXIT !'
                  activeEffectColor.value = '#10b981'
                }
              }
              break
            }
          }
        } else if (Math.hypot(l.x - p1.x, l.y - p1.y) < 16) {
          lasers.splice(i, 1)
          damagePlayer(15, 'Touché par un laser de monstre !', 'p1')
          if (gameState.value !== 'playing') break
        }
      }
    }

    // --- RENDU CANVAS ---
    ctx.fillStyle = '#05070f'
    ctx.fillRect(0, 0, canvas.width, canvas.height)

    ctx.strokeStyle = 'rgba(56, 189, 248, 0.07)'
    ctx.lineWidth = 1
    for (let x = 0; x <= COLS; x++) {
      ctx.beginPath()
      ctx.moveTo(x * TILE, 0)
      ctx.lineTo(x * TILE, ROWS * TILE)
      ctx.stroke()
    }
    for (let y = 0; y <= ROWS; y++) {
      ctx.beginPath()
      ctx.moveTo(0, y * TILE)
      ctx.lineTo(COLS * TILE, y * TILE)
      ctx.stroke()
    }

    for (let y = 0; y < ROWS; y++) {
      for (let x = 0; x < COLS; x++) {
        const cell = grid[y]?.[x]
        const px = x * TILE
        const py = y * TILE
        if (cell === 1) {
          ctx.fillStyle = '#0f172a'
          ctx.fillRect(px + 3, py + 3, TILE - 6, TILE - 6)
          ctx.strokeStyle = '#38bdf8'
          ctx.lineWidth = 2
          ctx.strokeRect(px + 4, py + 4, TILE - 8, TILE - 8)
        } else if (cell === 2) {
          ctx.fillStyle = 'rgba(249, 115, 22, 0.16)'
          ctx.fillRect(px + 4, py + 4, TILE - 8, TILE - 8)
          ctx.strokeStyle = '#fb923c'
          ctx.setLineDash([5, 4])
          ctx.strokeRect(px + 5, py + 5, TILE - 10, TILE - 10)
          ctx.setLineDash([])
        } else if (cell === 4 && gameMode.value !== 'duo') {
          const exitReady = enemies.length === 0
          ctx.fillStyle = exitReady ? 'rgba(16, 185, 129, 0.32)' : 'rgba(100, 116, 139, 0.16)'
          ctx.fillRect(px + 3, py + 3, TILE - 6, TILE - 6)
          ctx.strokeStyle = exitReady ? '#10b981' : '#64748b'
          ctx.lineWidth = 3
          ctx.strokeRect(px + 5, py + 5, TILE - 10, TILE - 10)
          ctx.fillStyle = exitReady ? '#6ee7b7' : '#94a3b8'
          ctx.font = 'bold 11px monospace'
          ctx.fillText('EXIT', px + 12, py + 30)
        }
      }
    }

    doors.forEach((d) => {
      const px = d.gx * TILE
      const py = d.gy * TILE
      ctx.save()
      ctx.shadowBlur = 12
      ctx.shadowColor = d.color
      ctx.strokeStyle = d.color
      ctx.lineWidth = 3
      ctx.strokeRect(px + 8, py + 8, TILE - 16, TILE - 16)
      ctx.fillStyle = d.color + '2b'
      ctx.fillRect(px + 8, py + 8, TILE - 16, TILE - 16)
      ctx.restore()
    })

    pickups.forEach((pk) => {
      if (!pk.active) return
      ctx.save()
      ctx.translate(pk.x, pk.y)
      ctx.fillStyle = pk.type === 'ammo' ? '#38bdf8' : '#22c55e'
      ctx.fillRect(-9, -9, 18, 18)
      ctx.fillStyle = '#05070f'
      ctx.font = 'bold 11px sans-serif'
      ctx.fillText(pk.type === 'ammo' ? 'A' : '+', -4, 4)
      ctx.restore()
    })

    drawRedHeart(now)

    enemies.forEach((en) => {
      drawMonster(en, now)
    })

    if (gameState.value === 'playing' || gameState.value === 'paused') {
      ctx.save()
      ctx.strokeStyle = 'rgba(0, 245, 212, 0.24)'
      ctx.setLineDash([4, 6])
      ctx.lineWidth = 1.5
      ctx.beginPath()
      ctx.moveTo(p1.x + Math.cos(p1.angle) * 22, p1.y + Math.sin(p1.angle) * 22)
      ctx.lineTo(p1.x + Math.cos(p1.angle) * 82, p1.y + Math.sin(p1.angle) * 82)
      ctx.stroke()
      ctx.restore()
    }

    const p1Moving = Boolean(
      keys[controls.up] ||
        keys[controls.down] ||
        keys[controls.left] ||
        keys[controls.right] ||
        (gameMode.value === 'solo' &&
          (keys['ArrowUp'] || keys['ArrowDown'] || keys['ArrowLeft'] || keys['ArrowRight'])) ||
        gameMode.value === 'spectator'
    )
    drawHunter(p1, '#00f5d4', '#38bdf8', p1Moving, now)

    if (gameMode.value === 'duo') {
      const p2Moving = Boolean(keys['ArrowUp'] || keys['ArrowDown'] || keys['ArrowLeft'] || keys['ArrowRight'])
      drawHunter(p2, '#f72585', '#f472b6', p2Moving, now)
    }

    lasers.forEach((l) => {
      ctx.save()
      ctx.shadowBlur = 10
      ctx.shadowColor = l.color
      ctx.strokeStyle = l.color
      ctx.lineWidth = 4
      ctx.beginPath()
      ctx.moveTo(l.x, l.y)
      ctx.lineTo(l.x - l.vx * 0.03, l.y - l.vy * 0.03)
      ctx.stroke()
      ctx.restore()
    })

    particles.forEach((pt) => {
      ctx.save()
      ctx.globalAlpha = Math.max(0, pt.life)
      ctx.fillStyle = pt.color
      ctx.beginPath()
      ctx.arc(pt.x, pt.y, pt.size, 0, Math.PI * 2)
      ctx.fill()
      ctx.restore()
    })
  }

  animId = requestAnimationFrame(loop)

  onBeforeUnmount(() => {
    cancelAnimationFrame(animId)
    clearTimers()
    window.removeEventListener('keydown', onKeyDown)
    window.removeEventListener('keyup', onKeyUp)
    canvas.removeEventListener('mousemove', onMouseMove)
    canvas.removeEventListener('mousedown', onMouseDown)
  })
})
</script>

<template>
  <div class="h-full min-h-0 bg-gradient-to-b from-slate-950 via-[#070d1b] to-slate-950 text-slate-100 rounded-2xl border border-cyan-400/25 p-3 flex flex-col gap-2 overflow-hidden shadow-2xl shadow-cyan-950/50">
    <!-- HUD compact attirant -->
    <div class="shrink-0 grid grid-cols-2 sm:grid-cols-6 gap-2 bg-slate-900/85 border border-cyan-500/15 px-3 py-2 rounded-xl items-center shadow-inner">
      <div>
        <div class="flex justify-between text-[11px] mb-0.5">
          <span class="text-slate-300 font-semibold truncate">{{ gameMode === 'duo' ? `HP ${getNameP1()}` : 'HP' }}</span>
          <span class="font-black" :class="hp <= 30 ? 'text-rose-400' : 'text-emerald-400'">{{ hp }}/{{ maxHp }}</span>
        </div>
        <div class="w-full h-2 bg-slate-800/90 rounded-full overflow-hidden ring-1 ring-white/5">
          <div
            class="h-full transition-all duration-150"
            :class="hp <= 30 ? 'bg-gradient-to-r from-rose-600 to-rose-400' : 'bg-gradient-to-r from-emerald-500 to-teal-300'"
            :style="{ width: `${(hp / maxHp) * 100}%` }"
          />
        </div>
        <div v-if="gameMode === 'duo'" class="mt-1">
          <div class="flex justify-between text-[10px] mb-0.5">
            <span class="text-pink-300 font-semibold truncate">{{ getNameP2() }}</span>
            <span class="font-black text-pink-400">{{ hpP2 }}/{{ maxHp }}</span>
          </div>
          <div class="w-full h-1.5 bg-slate-800 rounded-full overflow-hidden">
            <div
              class="h-full bg-gradient-to-r from-pink-600 to-fuchsia-400 transition-all duration-150"
              :style="{ width: `${(hpP2 / maxHp) * 100}%` }"
            />
          </div>
        </div>
      </div>

      <div>
        <div class="flex justify-between text-[11px] mb-0.5">
          <span class="text-slate-300 font-semibold">MUNITIONS</span>
          <span class="font-black text-cyan-300">
            {{ isReloading ? 'RECHARGE...' : `${ammo}/${maxAmmo}` }}
          </span>
        </div>
        <div class="w-full h-2 bg-slate-800/90 rounded-full overflow-hidden ring-1 ring-white/5">
          <div
            class="h-full bg-gradient-to-r from-sky-500 to-cyan-300 transition-all duration-150"
            :style="{ width: `${(ammo / maxAmmo) * 100}%` }"
          />
        </div>
        <div v-if="gameMode === 'duo'" class="mt-1 text-[10px] text-pink-300 font-semibold truncate">
          {{ getNameP2() }} : {{ isReloadingP2 ? 'Recharge...' : `${ammoP2}/${maxAmmo}` }}
        </div>
      </div>

      <div>
        <span class="text-[10px] text-slate-400 block">{{ gameMode === 'duo' ? 'FORMAT' : 'STAGE' }}</span>
        <span class="text-sm font-black text-cyan-300">
          {{ gameMode === 'duo' ? 'DUO 1V1' : `${currentStage} / 3` }}
        </span>
        <span
          class="text-[10px] block font-bold truncate"
          :class="gameMode === 'duo' ? 'text-pink-400' : monstersRemaining === 0 ? 'text-emerald-400' : 'text-rose-400'"
        >
          {{ gameMode === 'duo' ? '1 manche · Sans monstres' : `${monstersRemaining} monstre${monstersRemaining > 1 ? 's' : ''}` }}
        </span>
      </div>

      <div>
        <span class="text-[10px] text-slate-400 block truncate">{{ gameMode === 'duo' ? `SCORE ${getNameP1()}` : 'SCORE' }}</span>
        <span class="text-base sm:text-lg font-black text-amber-300 leading-tight">{{ score }}</span>
        <span v-if="gameMode === 'duo'" class="text-[10px] block font-bold text-pink-300 truncate">
          {{ getNameP2() }} : {{ scoreP2 }} pts
        </span>
      </div>

      <div>
        <span class="text-[10px] text-slate-400 block">CHRONO / DASH</span>
        <span class="text-xs font-black text-purple-300 block">{{ timeLeft }}s · {{ doorsPassed }}p</span>
        <span class="text-[10px] font-bold" :class="dashReady ? 'text-cyan-300' : 'text-slate-500'">
          {{ dashReady ? `DASH [${formatKeyCode(controls.dash).toUpperCase()}]` : 'RECHARGE' }}
        </span>
      </div>

      <div class="flex flex-wrap items-center justify-end gap-1">
        <button
          type="button"
          class="px-2 py-1 rounded-lg bg-slate-800/90 hover:bg-slate-700 border border-slate-700 text-[11px] font-semibold transition cursor-pointer"
          @click="soundEnabled = !soundEnabled"
        >
          Son : {{ soundEnabled ? 'ON' : 'OFF' }}
        </button>
        <button
          v-if="gameState === 'playing' || gameState === 'paused'"
          type="button"
          class="px-2 py-1 rounded-lg bg-amber-500/20 hover:bg-amber-500/30 text-amber-300 border border-amber-400/40 text-[11px] font-bold transition cursor-pointer"
          @click="togglePause"
        >
          {{ gameState === 'paused' ? 'Reprendre' : 'Pause [Échap]' }}
        </button>
        <button
          v-if="gameState === 'playing' || gameState === 'paused'"
          type="button"
          class="px-2 py-1 rounded-lg bg-rose-500/20 hover:bg-rose-500/30 text-rose-300 border border-rose-400/40 text-[11px] font-bold transition cursor-pointer"
          @click="failGame('Partie arrêtée')"
        >
          Stop
        </button>
      </div>
    </div>

    <!-- Statut & Rappel compact -->
    <div class="shrink-0 flex flex-wrap items-center justify-between gap-2 text-[11px]">
      <span
        class="px-2.5 py-1 rounded-lg font-bold tracking-wider border truncate shadow-sm"
        :style="{ borderColor: activeEffectColor, color: activeEffectColor, backgroundColor: activeEffectColor + '1c' }"
      >
        {{ activeEffectLabel }}
      </span>
      <span v-if="comboBanner" class="px-2.5 py-1 rounded-lg bg-fuchsia-500/25 border border-fuchsia-400 text-fuchsia-200 font-black shadow-sm shadow-fuchsia-500/20">
        {{ comboBanner }}
      </span>
      <span class="text-slate-400 hidden lg:inline">
        <strong class="text-cyan-300">Échap</strong> : Pause ·
        <strong class="text-rose-400">Cœur rouge</strong> : HP à 100 (disparaît après quelques secondes) ·
        <template v-if="gameMode === 'duo'">
          Duel <strong class="text-pink-400">1v1</strong> sans monstres
        </template>
        <template v-else-if="gameMode === 'spectator'">
          IA Visiteur : élimine les monstres puis rejoint <strong class="text-emerald-400">EXIT</strong>
        </template>
        <template v-else>
          Éliminer tous les monstres puis franchir <strong class="text-emerald-400">EXIT</strong> · 3 stages
        </template>
      </span>
    </div>

    <!-- ARÈNE + MENU TOUT-EN-UN ADAPTÉ À L'ÉCRAN SANS SCROLL -->
    <div class="relative flex-1 min-h-0 w-full flex items-center justify-center overflow-hidden rounded-xl border border-cyan-400/25 bg-[#05070f] shadow-inner shadow-cyan-950/60">
      <canvas
        ref="canvasRef"
        :width="COLS * TILE"
        :height="ROWS * TILE"
        class="block max-w-full max-h-full aspect-[15/11] object-contain cursor-crosshair"
      />

      <!-- MENU PAUSE [ÉCHAP] AVEC ÉDITION DES COMMANDES SUR PLACE -->
      <div
        v-if="gameState === 'paused'"
        class="absolute inset-0 z-20 bg-slate-950/88 backdrop-blur-md flex items-center justify-center p-4 overflow-y-auto"
      >
        <div class="laser-bg pointer-events-none absolute inset-0 overflow-hidden" aria-hidden="true">
          <div class="laser-grid" />
          <div class="laser-glow-cyan" />
          <div class="laser-glow-pink" />
          <div class="laser-beam laser-beam-1" />
          <div class="laser-beam laser-beam-2" />
          <div class="laser-beam laser-beam-3" />
        </div>

        <!-- Vue principale de la pause -->
        <div
          v-if="pausePanel === 'main'"
          class="relative z-10 w-full max-w-md rounded-2xl border border-cyan-400/35 bg-slate-900/90 backdrop-blur-xl p-5 sm:p-6 text-center shadow-2xl shadow-cyan-950/70 space-y-4"
        >
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-400/15 border border-amber-400/35 text-[11px] font-extrabold uppercase tracking-widest text-amber-300">
            <span>Pause</span>
            <span>·</span>
            <span>{{ gameMode === 'duo' ? 'Duo 1v1' : `Stage ${currentStage} / 3` }}</span>
          </div>

          <h2 class="text-2xl sm:text-3xl font-black tracking-wide text-white">
            JEU EN PAUSE
          </h2>

          <div class="grid grid-cols-3 gap-2 rounded-xl bg-slate-950/80 border border-slate-800/90 p-2.5 text-xs">
            <div>
              <span class="block text-[10px] uppercase tracking-wider text-slate-400">Temps</span>
              <strong class="text-sm font-black text-purple-300">{{ timeLeft }}s</strong>
            </div>
            <div>
              <span class="block text-[10px] uppercase tracking-wider text-slate-400">Score</span>
              <strong class="text-sm font-black text-amber-300">{{ score }} pts</strong>
            </div>
            <div>
              <span class="block text-[10px] uppercase tracking-wider text-slate-400">Santé</span>
              <strong class="text-sm font-black" :class="hp <= 30 ? 'text-rose-400' : 'text-emerald-400'">{{ hp }} HP</strong>
            </div>
          </div>

          <p v-if="gameMode === 'duo'" class="text-xs font-semibold text-pink-300">
            {{ getNameP2() }} : {{ scoreP2 }} pts · {{ hpP2 }} HP
          </p>

          <div class="flex flex-col gap-2.5 pt-1">
            <button
              type="button"
              class="w-full py-3 px-4 rounded-xl bg-gradient-to-r from-cyan-400 via-teal-300 to-emerald-300 hover:brightness-110 text-slate-950 font-black text-sm shadow-lg shadow-cyan-500/25 transition cursor-pointer"
              @click="togglePause"
            >
              Reprendre la partie [Échap]
            </button>

            <div class="grid grid-cols-2 gap-2">
              <button
                type="button"
                class="py-2.5 px-3 rounded-xl bg-amber-500/15 hover:bg-amber-500/25 text-amber-300 font-bold text-xs border border-amber-400/30 transition cursor-pointer"
                @click="pausePanel = 'controls'"
              >
                Commandes
              </button>
              <button
                type="button"
                class="py-2.5 px-3 rounded-xl bg-slate-800/90 hover:bg-slate-700 text-slate-100 font-bold text-xs border border-slate-700 transition cursor-pointer"
                @click="soundEnabled = !soundEnabled"
              >
                Son : {{ soundEnabled ? 'Activé' : 'Coupé' }}
              </button>
            </div>

            <div class="grid grid-cols-2 gap-2">
              <button
                type="button"
                class="py-2.5 px-3 rounded-xl bg-slate-800/90 hover:bg-slate-700 text-slate-100 font-bold text-xs border border-slate-700 transition cursor-pointer"
                @click="setupStage(currentStage, true)"
              >
                Recommencer
              </button>
              <button
                type="button"
                class="py-2.5 px-3 rounded-xl bg-rose-500/15 hover:bg-rose-500/25 text-rose-300 font-bold text-xs border border-rose-400/35 transition cursor-pointer"
                @click="returnToMainMenu"
              >
                Menu principal
              </button>
            </div>
          </div>
        </div>

        <!-- Sous-panneau Commandes directement dans la pause -->
        <div
          v-else
          class="relative z-10 w-full max-w-2xl rounded-2xl border border-amber-400/35 bg-slate-900/95 backdrop-blur-xl p-4 sm:p-5 shadow-2xl shadow-cyan-950/70 space-y-3"
        >
          <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-800 pb-2.5">
            <div>
              <p class="text-[10px] uppercase tracking-widest text-amber-300 font-extrabold">
                Pause · Partie en cours conservée
              </p>
              <h3 class="text-lg sm:text-xl font-black text-white">
                Modifier les commandes
              </h3>
            </div>

            <div class="flex items-center gap-2">
              <button
                type="button"
                class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-700 font-bold text-xs text-amber-300 transition cursor-pointer"
                @click="resetControls"
              >
                Par défaut
              </button>
              <button
                type="button"
                class="px-3.5 py-1.5 rounded-lg bg-gradient-to-r from-cyan-400 to-teal-300 hover:brightness-110 font-black text-xs text-slate-950 transition cursor-pointer"
                @click="pausePanel = 'main'; listeningAction = null"
              >
                Retour à la pause
              </button>
            </div>
          </div>

          <p class="text-xs text-slate-400">
            Clique sur une touche puis appuie sur la nouvelle touche (Échap pour annuler). Tes changements s'appliquent immédiatement.
          </p>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-1.5 max-h-60 overflow-y-auto pr-1">
            <div
              v-for="item in CONTROL_LABELS"
              :key="item.key"
              class="flex items-center justify-between bg-slate-950/85 border border-slate-800 px-3 py-1.5 rounded-xl text-xs"
            >
              <span class="font-semibold text-slate-200">{{ item.label }}</span>
              <button
                type="button"
                class="px-3 py-1 rounded-lg font-black min-w-[92px] text-center transition cursor-pointer"
                :class="
                  listeningAction === item.key
                    ? 'bg-amber-400 text-slate-950 animate-pulse'
                    : 'bg-cyan-500/15 hover:bg-cyan-500/25 text-cyan-300 border border-cyan-500/40'
                "
                @click="startListening(item.key)"
              >
                {{ listeningAction === item.key ? 'Appuie...' : formatKeyCode(controls[item.key]) }}
              </button>
            </div>
          </div>

          <div class="flex justify-end pt-1">
            <button
              type="button"
              class="px-5 py-2.5 rounded-xl bg-gradient-to-r from-cyan-400 via-teal-300 to-emerald-300 hover:brightness-110 text-slate-950 font-black text-xs sm:text-sm shadow-lg shadow-cyan-500/25 transition cursor-pointer"
              @click="togglePause"
            >
              Reprendre la partie [Échap]
            </button>
          </div>
        </div>
      </div>

      <!-- MENU PRINCIPAL TOUT-EN-UN -->
      <div
        v-if="gameState === 'menu'"
        class="absolute inset-0 bg-gradient-to-b from-slate-950/92 via-[#070f20]/94 to-slate-950/95 backdrop-blur-md flex flex-col justify-between p-3 sm:p-5 overflow-y-auto"
      >
        <div class="space-y-3 max-w-4xl w-full mx-auto">
          <div class="flex flex-wrap items-center justify-between gap-2 border-b border-cyan-500/15 pb-2.5">
            <div>
              <p class="text-[10px] uppercase tracking-widest text-cyan-300 font-extrabold">
                Laser Game Evolution — 1 Page · Solo (3 Stages) & Duo (1v1)
              </p>
              <h2 class="text-lg sm:text-2xl font-black bg-gradient-to-r from-white via-cyan-200 to-fuchsia-200 bg-clip-text text-transparent">
                Dédale des Monstres
              </h2>
            </div>

            <div class="flex flex-wrap gap-1.5 text-xs">
              <button
                type="button"
                class="px-3 py-1.5 rounded-xl font-black transition cursor-pointer"
                :class="menuTab === 'play' ? 'bg-gradient-to-r from-cyan-400 to-teal-300 text-slate-950 shadow-md shadow-cyan-500/25' : 'bg-slate-900/90 text-slate-300 hover:bg-slate-800 hover:text-white border border-slate-700/80'"
                @click="menuTab = 'play'"
              >
                Jouer
              </button>
              <button
                type="button"
                class="px-3 py-1.5 rounded-xl font-black transition cursor-pointer"
                :class="menuTab === 'briefing' ? 'bg-gradient-to-r from-emerald-400 to-teal-300 text-slate-950 shadow-md shadow-emerald-500/25' : 'bg-slate-900/90 text-slate-300 hover:bg-slate-800 hover:text-white border border-slate-700/80'"
                @click="menuTab = 'briefing'"
              >
                Briefing
              </button>
              <button
                type="button"
                class="px-3 py-1.5 rounded-xl font-black transition cursor-pointer"
                :class="menuTab === 'doors' ? 'bg-gradient-to-r from-purple-400 to-fuchsia-400 text-slate-950 shadow-md shadow-purple-500/25' : 'bg-slate-900/90 text-slate-300 hover:bg-slate-800 hover:text-white border border-slate-700/80'"
                @click="menuTab = 'doors'"
              >
                Portes
              </button>
              <button
                type="button"
                class="px-3 py-1.5 rounded-xl font-black transition cursor-pointer"
                :class="menuTab === 'controls' ? 'bg-gradient-to-r from-amber-400 to-yellow-300 text-slate-950 shadow-md shadow-amber-500/25' : 'bg-slate-900/90 text-slate-300 hover:bg-slate-800 hover:text-white border border-slate-700/80'"
                @click="menuTab = 'controls'"
              >
                Commandes
              </button>
              <button
                type="button"
                class="px-3 py-1.5 rounded-xl font-black transition cursor-pointer"
                :class="menuTab === 'ranking' ? 'bg-gradient-to-r from-pink-400 to-fuchsia-400 text-slate-950 shadow-md shadow-pink-500/25' : 'bg-slate-900/90 text-slate-300 hover:bg-slate-800 hover:text-white border border-slate-700/80'"
                @click="menuTab = 'ranking'"
              >
                Classement
              </button>
            </div>
          </div>

          <!-- ONGLET JOUER AVEC FOND LASER ANIMÉ -->
          <div
            v-if="menuTab === 'play'"
            class="relative overflow-hidden rounded-2xl border border-cyan-400/30 bg-[#040814]/90 p-4 sm:p-6 flex flex-col items-center text-center space-y-4 shadow-2xl shadow-cyan-950/60"
          >
            <div class="laser-bg pointer-events-none absolute inset-0 overflow-hidden" aria-hidden="true">
              <div class="laser-grid" />
              <div class="laser-glow-cyan" />
              <div class="laser-glow-pink" />
              <div class="laser-beam laser-beam-1" />
              <div class="laser-beam laser-beam-2" />
              <div class="laser-beam laser-beam-3" />
            </div>

            <div class="relative z-10 flex flex-wrap items-center justify-center gap-2.5">
              <input
                v-if="gameMode !== 'spectator'"
                v-model="pseudo"
                type="text"
                maxlength="16"
                placeholder="Pseudo Joueur 1..."
                class="px-3.5 py-2 rounded-xl bg-slate-950/85 backdrop-blur-sm border border-cyan-400/45 focus:border-cyan-300 text-white text-sm font-semibold focus:outline-none shadow-md shadow-cyan-950/50 transition"
              />

              <input
                v-if="gameMode === 'duo'"
                v-model="pseudoP2"
                type="text"
                maxlength="16"
                placeholder="Pseudo Joueur 2..."
                class="px-3.5 py-2 rounded-xl bg-slate-950/85 backdrop-blur-sm border border-pink-400/50 focus:border-pink-300 text-pink-200 text-sm font-semibold focus:outline-none shadow-md shadow-pink-950/40 transition"
              />

              <select
                v-model="gameMode"
                class="px-3.5 py-2 rounded-xl bg-slate-950/85 backdrop-blur-sm border border-cyan-400/45 text-cyan-200 text-sm font-semibold focus:outline-none shadow-md transition cursor-pointer"
              >
                <option value="solo">Solo vs Monstres (3 Stages)</option>
                <option value="duo">Duo 1v1 Local (1 Manche · Sans monstres)</option>
                <option value="spectator">Mode Visiteur</option>
              </select>

              <select
                v-if="gameMode === 'solo'"
                v-model="difficulty"
                class="px-3.5 py-2 rounded-xl bg-slate-950/85 backdrop-blur-sm border border-amber-400/45 text-amber-200 text-sm font-semibold focus:outline-none shadow-md transition cursor-pointer"
              >
                <option value="easy">Niveau : Facile</option>
                <option value="normal">Niveau : Normal</option>
                <option value="hard">Niveau : Difficile</option>
              </select>
            </div>

            <div
              v-if="gameMode === 'duo'"
              class="relative z-10 max-w-xl w-full bg-slate-950/80 backdrop-blur-md border border-pink-400/40 rounded-xl p-3 text-xs text-pink-100 shadow-lg shadow-pink-950/40"
            >
              <strong class="text-pink-300">Mode Duo 1v1 :</strong> duel direct sur <strong>1 seule manche</strong> sans monstres.
              <span class="block mt-1 text-slate-300">
                <strong class="text-cyan-300">{{ getNameP1() }}</strong> : {{ formatKeyCode(controls.up) }}{{ formatKeyCode(controls.left) }}{{ formatKeyCode(controls.down) }}{{ formatKeyCode(controls.right) }} + {{ formatKeyCode(controls.shootP1) }} ·
                <strong class="text-pink-300">{{ getNameP2() }}</strong> : Flèches + {{ formatKeyCode(controls.shootP2) }}.
              </span>
            </div>

            <div v-else class="relative z-10 grid grid-cols-1 sm:grid-cols-3 gap-2.5 w-full max-w-2xl text-left text-xs">
              <div class="bg-slate-950/80 backdrop-blur-md hover:border-cyan-300/60 hover:-translate-y-0.5 border border-cyan-500/25 rounded-xl p-3 transition shadow-lg">
                <div class="flex items-center justify-between mb-1">
                  <span class="font-black text-cyan-300">Stage 1 · Entrée</span>
                  <span class="text-[10px] px-1.5 py-0.5 rounded bg-cyan-500/15 text-cyan-300 font-bold">01</span>
                </div>
                <span class="text-slate-300">4 monstres · Dédale d'initiation</span>
              </div>

              <div class="bg-slate-950/80 backdrop-blur-md hover:border-purple-300/60 hover:-translate-y-0.5 border border-purple-500/25 rounded-xl p-3 transition shadow-lg">
                <div class="flex items-center justify-between mb-1">
                  <span class="font-black text-purple-300">Stage 2 · Bastion</span>
                  <span class="text-[10px] px-1.5 py-0.5 rounded bg-purple-500/15 text-purple-300 font-bold">02</span>
                </div>
                <span class="text-slate-300">5 monstres · Couloirs piégés</span>
              </div>

              <div class="bg-slate-950/80 backdrop-blur-md hover:border-amber-300/60 hover:-translate-y-0.5 border border-amber-500/25 rounded-xl p-3 transition shadow-lg">
                <div class="flex items-center justify-between mb-1">
                  <span class="font-black text-amber-300">Stage 3 · Sanctuaire</span>
                  <span class="text-[10px] px-1.5 py-0.5 rounded bg-amber-500/15 text-amber-300 font-bold">03</span>
                </div>
                <span class="text-slate-300">6 monstres · Victoire finale</span>
              </div>
            </div>

            <button
              type="button"
              class="relative z-10 px-7 py-3 rounded-xl bg-gradient-to-r from-cyan-400 via-teal-300 to-emerald-300 hover:brightness-110 hover:-translate-y-0.5 text-slate-950 font-black text-sm sm:text-base shadow-[0_0_28px_rgba(34,211,238,0.45)] ring-1 ring-white/40 transition cursor-pointer"
              @click="startNewRun"
            >
              {{ gameMode === 'duo' ? `Lancer le Duel 1v1 (${getNameP1()} vs ${getNameP2()})` : gameMode === 'spectator' ? 'Lancer la Demo Visiteur IA' : 'Commencer au Stage 1' }}
            </button>
          </div>

          <div v-if="menuTab === 'briefing'" class="grid grid-cols-1 md:grid-cols-2 gap-2.5 text-xs">
            <div class="bg-slate-900/90 border border-emerald-500/20 rounded-xl p-3 space-y-1">
              <h3 class="font-black text-emerald-400">Solo (3 Stages) & Duo (1v1)</h3>
              <p class="text-slate-300 leading-snug">
                En <strong>Solo</strong>, traverse <strong>3 stages</strong> en éliminant tous les monstres avant <strong>EXIT</strong>. En <strong>Duo 1v1</strong>, <strong>1 seule manche</strong> sans monstres avec pseudo du Joueur 2.
              </p>
            </div>
            <div class="bg-slate-900/90 border border-rose-500/20 rounded-xl p-3 space-y-1">
              <h3 class="font-black text-rose-400">Cœur Rouge & Soins</h3>
              <p class="text-slate-300 leading-snug">
                Un <strong>cœur rouge</strong> apparaît de temps en temps et recharge les <strong>HP à 100</strong> dans tous les modes, mais disparaît après quelques secondes s'il n'est pas ramassé.
              </p>
            </div>
            <div class="bg-slate-900/90 border border-cyan-500/20 rounded-xl p-3 space-y-1">
              <h3 class="font-black text-cyan-300">Pause [Échap] & Dash</h3>
              <p class="text-slate-300 leading-snug">
                Appuie sur <strong>Échap</strong> pour mettre en pause. Utilise le <strong>Dash</strong> pour esquiver et ramasse les packs <strong>A</strong> (+12 munitions) et <strong>+</strong> (+25 HP).
              </p>
            </div>
            <div class="bg-slate-900/90 border border-amber-500/20 rounded-xl p-3 space-y-1">
              <h3 class="font-black text-amber-300">Murs, Combo & Victoire</h3>
              <p class="text-slate-300 leading-snug">
                Murs orange destructibles (+60 pts), murs bleus blindés (rebond, -5 HP). <strong>3 portes différentes d'affilée</strong> = <strong>+350 pts</strong>.
              </p>
            </div>
          </div>

          <div v-if="menuTab === 'doors'" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-2 text-xs">
            <div
              v-for="door in DOOR_CATALOG"
              :key="door.id"
              class="bg-slate-900/90 border rounded-xl p-2.5 space-y-1 transition hover:-translate-y-0.5"
              :style="{ borderColor: door.color + '66' }"
            >
              <div class="flex items-center justify-between gap-2">
                <span class="font-black text-xs sm:text-sm" :style="{ color: door.color }">{{ door.name }}</span>
                <span
                  class="px-1.5 py-0.5 rounded-md text-[10px] font-black shrink-0"
                  :style="{ backgroundColor: door.color + '22', color: door.color }"
                >
                  {{ door.badge }}
                </span>
              </div>
              <p class="text-slate-300 leading-snug">{{ door.desc }}</p>
            </div>
          </div>

          <div v-if="menuTab === 'controls'" class="space-y-2.5">
            <div class="flex flex-wrap items-center justify-between gap-2 text-xs">
              <span class="text-slate-400">Clique sur une touche puis appuie sur la touche souhaitée (Échap pour annuler).</span>
              <button
                type="button"
                class="px-3 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-700 font-bold text-amber-300 transition cursor-pointer"
                @click="resetControls"
              >
                Réinitialiser par défaut
              </button>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-1.5">
              <div
                v-for="item in CONTROL_LABELS"
                :key="item.key"
                class="flex items-center justify-between bg-slate-900/90 border border-slate-800 px-3 py-1.5 rounded-xl text-xs"
              >
                <span class="font-semibold text-slate-200">{{ item.label }}</span>
                <button
                  type="button"
                  class="px-3 py-1 rounded-lg font-black min-w-[90px] text-center transition cursor-pointer"
                  :class="
                    listeningAction === item.key
                      ? 'bg-amber-400 text-slate-950 animate-pulse'
                      : 'bg-cyan-500/15 hover:bg-cyan-500/25 text-cyan-300 border border-cyan-500/40'
                  "
                  @click="startListening(item.key)"
                >
                  {{ listeningAction === item.key ? 'Appuie...' : formatKeyCode(controls[item.key]) }}
                </button>
              </div>
            </div>
          </div>

          <div v-if="menuTab === 'ranking'" class="space-y-2.5">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <h3 class="font-bold text-sm text-cyan-300">Classement</h3>
              <div class="flex gap-1.5 text-xs">
                <button
                  type="button"
                  class="px-2.5 py-1 rounded-lg font-semibold cursor-pointer"
                  :class="sortBy === 'score' ? 'bg-cyan-400 text-slate-950 font-bold' : 'bg-slate-800 text-slate-300'"
                  @click="sortBy = 'score'"
                >
                  Score
                </button>
                <button
                  type="button"
                  class="px-2.5 py-1 rounded-lg font-semibold cursor-pointer"
                  :class="sortBy === 'doors' ? 'bg-purple-400 text-slate-950 font-bold' : 'bg-slate-800 text-slate-300'"
                  @click="sortBy = 'doors'"
                >
                  Portes
                </button>
                <button
                  type="button"
                  class="px-2.5 py-1 rounded-lg font-semibold cursor-pointer"
                  :class="sortBy === 'clicks' ? 'bg-amber-400 text-slate-950 font-bold' : 'bg-slate-800 text-slate-300'"
                  @click="sortBy = 'clicks'"
                >
                  Moins de clics
                </button>
              </div>
            </div>

            <div class="overflow-x-auto bg-slate-900/90 border border-slate-800 rounded-xl p-2">
              <table class="w-full text-left text-xs">
                <thead class="text-slate-400 border-b border-slate-800">
                  <tr>
                    <th class="py-1.5">#</th>
                    <th class="py-1.5">Pseudo</th>
                    <th class="py-1.5">Score</th>
                    <th class="py-1.5">Portes</th>
                    <th class="py-1.5">Clics</th>
                    <th class="py-1.5">Mode</th>
                  </tr>
                </thead>
                <tbody>
                  <tr
                    v-for="(entry, i) in sortedLeaderboard"
                    :key="i"
                    class="border-b border-slate-800/60"
                  >
                    <td class="py-1.5 font-bold text-cyan-300">#{{ i + 1 }}</td>
                    <td class="py-1.5 font-semibold">{{ entry.pseudo }}</td>
                    <td class="py-1.5 font-black text-emerald-400">{{ entry.score }} pts</td>
                    <td class="py-1.5 text-purple-300">{{ entry.doors }}</td>
                    <td class="py-1.5 text-amber-300">{{ entry.clicks }}</td>
                    <td class="py-1.5 text-slate-400">{{ entry.mode }}</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
        </div>

        <div class="pt-2 text-center text-[11px] text-slate-500">
          Les effets des portes changent aussi toutes les 10 secondes dans l'arène.
        </div>
      </div>

      <!-- FIN DU DUEL 1V1 (AFFICHAGE DU GAGNANT) -->
      <div
        v-if="gameState === 'duel_end'"
        class="absolute inset-0 z-20 bg-slate-950/90 backdrop-blur-md flex flex-col items-center justify-center p-6 text-center space-y-4"
      >
        <p class="text-xs uppercase tracking-widest text-pink-300 font-extrabold">
          Fin de la manche Duo 1v1
        </p>
        <h2
          class="text-3xl sm:text-5xl font-black bg-gradient-to-r from-cyan-300 via-pink-400 to-amber-300 bg-clip-text text-transparent drop-shadow"
        >
          {{ isDuelDraw ? 'MATCH NUL !' : `${duelWinnerName} A GAGNÉ !` }}
        </h2>
        <p class="text-sm sm:text-base text-slate-200 max-w-lg">
          {{ duelSummary }}
        </p>
        <div class="flex flex-wrap items-center justify-center gap-3 pt-1">
          <button
            type="button"
            class="px-6 py-3 rounded-xl bg-gradient-to-r from-pink-500 to-fuchsia-500 hover:brightness-110 hover:-translate-y-0.5 text-white font-black text-sm shadow-lg shadow-pink-500/30 transition cursor-pointer"
            @click="startNewRun"
          >
            Rejouer un Duel 1v1
          </button>
          <button
            type="button"
            class="px-5 py-3 rounded-xl bg-slate-800 hover:bg-slate-700 hover:-translate-y-0.5 text-slate-100 font-bold text-sm border border-slate-700 transition cursor-pointer"
            @click="returnToMainMenu"
          >
            Menu principal
          </button>
        </div>
      </div>

      <!-- BRAVO -->
      <div
        v-if="gameState === 'stage_clear'"
        class="absolute inset-0 bg-slate-950/90 backdrop-blur-md flex flex-col items-center justify-center p-6 text-center space-y-4"
      >
        <p class="text-xs uppercase tracking-widest text-emerald-300 font-extrabold">
          Stage {{ currentStage }} / 3 validé !
        </p>
        <h2 class="text-3xl sm:text-4xl font-black text-emerald-400">
          BRAVO !
        </h2>
        <p class="text-sm text-slate-300">
          Tous les monstres sont éliminés et la sortie est franchie. Score actuel : <strong class="text-amber-300">{{ score }} pts</strong>.
        </p>
        <div class="flex flex-wrap items-center justify-center gap-3">
          <button
            type="button"
            class="px-6 py-3 rounded-xl bg-gradient-to-r from-emerald-400 to-teal-300 hover:brightness-110 hover:-translate-y-0.5 text-slate-950 font-black text-sm shadow-lg shadow-emerald-500/25 transition cursor-pointer"
            @click="nextStage"
          >
            Passer au Stage {{ currentStage + 1 }} →
          </button>
          <button
            type="button"
            class="px-4 py-3 rounded-xl bg-slate-800 hover:bg-slate-700 hover:-translate-y-0.5 text-slate-200 font-bold text-sm transition cursor-pointer"
            @click="returnToMainMenu"
          >
            Menu principal
          </button>
        </div>
      </div>

      <!-- PERDU -->
      <div
        v-if="gameState === 'gameover'"
        class="absolute inset-0 bg-slate-950/92 backdrop-blur-md flex flex-col items-center justify-center p-6 text-center space-y-4"
      >
        <p class="text-xs uppercase tracking-widest text-rose-400 font-extrabold">
          Stage {{ currentStage }} / 3 · {{ gameOverReason }}
        </p>
        <h2 class="text-4xl sm:text-5xl font-black text-rose-500 tracking-wide">
          PERDU
        </h2>
        <p class="text-sm text-slate-300">
          Score final : <strong class="text-amber-300">{{ score }} pts</strong>
        </p>
        <div class="flex flex-wrap items-center justify-center gap-3">
          <button
            type="button"
            class="px-6 py-3 rounded-xl bg-gradient-to-r from-rose-500 to-pink-500 hover:brightness-110 hover:-translate-y-0.5 text-white font-black text-sm shadow-lg shadow-rose-500/30 transition cursor-pointer"
            @click="setupStage(currentStage, false)"
          >
            Réessayer le Stage {{ currentStage }}
          </button>
          <button
            type="button"
            class="px-5 py-3 rounded-xl bg-slate-800 hover:bg-slate-700 hover:-translate-y-0.5 text-slate-100 font-bold text-sm border border-slate-700 transition cursor-pointer"
            @click="returnToMainMenu"
          >
            Retour au menu principal
          </button>
        </div>
      </div>

      <!-- VICTOIRE FINALE SOLO -->
      <div
        v-if="gameState === 'victory'"
        class="absolute inset-0 bg-slate-950/85 backdrop-blur-xs flex flex-col items-center justify-center p-6 text-center space-y-4"
      >
        <p class="text-xs uppercase tracking-widest text-amber-300 font-extrabold animate-bounce">
          3 Labyrinthes Terminés !
        </p>
        <h2 class="text-3xl sm:text-5xl font-black bg-gradient-to-r from-cyan-300 via-emerald-300 to-amber-300 bg-clip-text text-transparent animate-pulse">
          VOUS AVEZ GAGNÉ !
        </h2>
        <p class="text-sm sm:text-base text-slate-200">
          Bravo <strong class="text-cyan-300">{{ getNameP1() }}</strong> ! Score total : <strong class="text-amber-300">{{ score }} pts</strong>.
        </p>
        <div class="flex flex-wrap items-center justify-center gap-3 pt-1">
          <button
            type="button"
            class="px-6 py-3 rounded-xl bg-gradient-to-r from-cyan-400 to-teal-300 hover:brightness-110 hover:-translate-y-0.5 text-slate-950 font-black text-sm shadow-lg shadow-cyan-500/30 transition cursor-pointer"
            @click="startNewRun"
          >
            Rejouer (Stage 1)
          </button>
          <button
            type="button"
            class="px-5 py-3 rounded-xl bg-slate-800 hover:bg-slate-700 hover:-translate-y-0.5 text-slate-100 font-bold text-sm border border-slate-700 transition cursor-pointer"
            @click="returnToMainMenu"
          >
            Menu principal
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.laser-grid {
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(to right, rgba(34, 211, 238, 0.08) 1px, transparent 1px),
    linear-gradient(to bottom, rgba(34, 211, 238, 0.08) 1px, transparent 1px);
  background-size: 32px 32px;
  mask-image: radial-gradient(circle at center, black 45%, transparent 100%);
}

.laser-glow-cyan {
  position: absolute;
  top: -25%;
  left: 12%;
  width: 320px;
  height: 320px;
  border-radius: 9999px;
  background: radial-gradient(circle, rgba(34, 211, 238, 0.22), transparent 70%);
  filter: blur(18px);
}

.laser-glow-pink {
  position: absolute;
  bottom: -30%;
  right: 10%;
  width: 340px;
  height: 340px;
  border-radius: 9999px;
  background: radial-gradient(circle, rgba(232, 121, 249, 0.2), transparent 70%);
  filter: blur(20px);
}

.laser-beam {
  position: absolute;
  left: -20%;
  width: 140%;
  height: 2px;
  opacity: 0.65;
  filter: blur(0.4px);
}

.laser-beam-1 {
  top: 22%;
  background: linear-gradient(90deg, transparent, rgba(34, 211, 238, 0.85), rgba(167, 243, 208, 0.9), transparent);
  transform: rotate(-7deg);
  animation: laserSweepA 5.5s ease-in-out infinite alternate;
}

.laser-beam-2 {
  top: 56%;
  background: linear-gradient(90deg, transparent, rgba(244, 63, 94, 0.75), rgba(232, 121, 249, 0.85), transparent);
  transform: rotate(6deg);
  animation: laserSweepB 6.5s ease-in-out infinite alternate;
}

.laser-beam-3 {
  top: 82%;
  background: linear-gradient(90deg, transparent, rgba(250, 204, 21, 0.7), rgba(34, 211, 238, 0.75), transparent);
  transform: rotate(-4deg);
  animation: laserSweepC 7s ease-in-out infinite alternate;
}

@keyframes laserSweepA {
  0% {
    transform: translateY(-10px) rotate(-7deg);
    opacity: 0.35;
  }
  100% {
    transform: translateY(14px) rotate(-7deg);
    opacity: 0.85;
  }
}

@keyframes laserSweepB {
  0% {
    transform: translateY(12px) rotate(6deg);
    opacity: 0.3;
  }
  100% {
    transform: translateY(-14px) rotate(6deg);
    opacity: 0.8;
  }
}

@keyframes laserSweepC {
  0% {
    transform: translateY(-8px) rotate(-4deg);
    opacity: 0.25;
  }
  100% {
    transform: translateY(8px) rotate(-4deg);
    opacity: 0.75;
  }
}
</style>