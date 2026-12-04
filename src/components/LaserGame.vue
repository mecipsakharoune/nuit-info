<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

const canvasRef = ref(null)
const pseudo = ref('Joueur_01')
const gameMode = ref('solo') // 'solo' | 'duo' | 'spectator'
const gameState = ref('menu') // 'menu' | 'playing' | 'gameover'
const gameOverReason = ref('')
const soundEnabled = ref(true)

const score = ref(0)
const hp = ref(100)
const maxHp = 100
const ammo = ref(24)
const maxAmmo = 24
const isReloading = ref(false)
const dashReady = ref(true)
const doorsPassed = ref(0)
const clicksCount = ref(0)
const timeLeft = ref(90)
const activeEffectLabel = ref('AUCUN EFFET')
const activeEffectColor = ref('#38bdf8')
const comboBanner = ref('')
const sortBy = ref('score')

const leaderboard = ref([
  { pseudo: 'Nuit_Pro', score: 1450, doors: 10, clicks: 28, mode: 'Solo' },
  { pseudo: 'LaserKing', score: 1120, doors: 8, clicks: 36, mode: 'Solo' },
  { pseudo: 'SIO_Lyon', score: 890, doors: 7, clicks: 22, mode: 'Duo' }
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

// 0: sol, 1: mur blindé, 2: mur destructible, 3: porte dynamique, 4: sortie
const SIMPLE_MAP = [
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
]

let grid = []
let doors = []
let lasers = []
let enemies = []
let pickups = []

const p1 = {
  x: TILE * 1.5,
  y: TILE * 1.5,
  angle: 0,
  targetAngle: 0,
  radius: 14,
  invuln: 0,
  recoil: 0,
  dashTimer: 0,
  dashCooldown: 0,
  dashVx: 0,
  dashVy: 0
}

const p2 = {
  x: TILE * 1.5,
  y: TILE * 9.5,
  angle: 0,
  radius: 14,
  invuln: 0,
  recoil: 0,
  dashTimer: 0
}

let invertControlsTimer = 0
let invertPointsTimer = 0
let tripleShotTimer = 0
let reloadTimer = 0
let doorSequence = []
let animId = 0
let timerInterval = null
const keys = {}

const DOOR_EFFECTS = ['bonus', 'ammo_pack', 'invert_controls', 'invert_points', 'teleport', 'triple_shot']

function randomDoorEffect() {
  const effect = DOOR_EFFECTS[Math.floor(Math.random() * DOOR_EFFECTS.length)]
  const palette = {
    bonus: '#22c55e',
    ammo_pack: '#38bdf8',
    invert_controls: '#f43f5e',
    invert_points: '#eab308',
    teleport: '#a855f7',
    triple_shot: '#06b6d4'
  }
  return { effect, color: palette[effect] }
}

function addPoints(pts) {
  score.value += invertPointsTimer > 0 ? -pts : pts
}

function damagePlayer(amount, reason = 'Éliminé dans le dédale !') {
  if (p1.invuln > 0 || p1.dashTimer > 0 || gameState.value !== 'playing' || gameMode.value === 'spectator') return
  hp.value = Math.max(0, hp.value - amount)
  p1.invuln = 0.75
  playTone(150, 'sawtooth', 0.25, 65)
  if (hp.value <= 0) {
    endGame(false, reason)
  }
}

function startReload() {
  if (isReloading.value || ammo.value >= maxAmmo || gameState.value !== 'playing') return
  isReloading.value = true
  reloadTimer = 1.1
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

function initGame() {
  grid = SIMPLE_MAP.map((row) => [...row])
  doors = []
  lasers = []
  enemies = []
  pickups = []

  score.value = 0
  hp.value = maxHp
  ammo.value = maxAmmo
  isReloading.value = false
  reloadTimer = 0
  dashReady.value = true
  doorsPassed.value = 0
  clicksCount.value = 0
  timeLeft.value = 90
  doorSequence = []
  comboBanner.value = ''
  gameOverReason.value = ''
  invertControlsTimer = 0
  invertPointsTimer = 0
  tripleShotTimer = 0
  activeEffectLabel.value = 'AUCUN EFFET'
  activeEffectColor.value = '#38bdf8'

  p1.x = TILE * 1.5
  p1.y = TILE * 1.5
  p1.angle = 0
  p1.targetAngle = 0
  p1.invuln = 0
  p1.recoil = 0
  p1.dashTimer = 0
  p1.dashCooldown = 0

  p2.x = TILE * 1.5
  p2.y = TILE * 9.5
  p2.angle = 0

  for (let y = 0; y < ROWS; y++) {
    for (let x = 0; x < COLS; x++) {
      if (grid[y][x] === 3) {
        const { effect, color } = randomDoorEffect()
        doors.push({ gx: x, gy: y, effect, color, cooldown: 0 })
      }
    }
  }

  enemies = [
    { x: 7.5 * TILE, y: 1.5 * TILE, vx: 95, vy: 0, hp: 2, maxHp: 2, kind: 'patrol', angle: 0, shootTimer: 1.6 },
    { x: 5.5 * TILE, y: 5.5 * TILE, vx: 0, vy: 90, hp: 2, maxHp: 2, kind: 'patrol', angle: Math.PI / 2, shootTimer: 1.9 },
    { x: 11.5 * TILE, y: 5.5 * TILE, vx: -80, vy: 0, hp: 3, maxHp: 3, kind: 'gunner', angle: Math.PI, shootTimer: 1.3 },
    { x: 9.5 * TILE, y: 9.5 * TILE, vx: 80, vy: 0, hp: 3, maxHp: 3, kind: 'gunner', angle: 0, shootTimer: 1.5 },
    { x: 12.5 * TILE, y: 1.5 * TILE, vx: -110, vy: 0, hp: 2, maxHp: 2, kind: 'rusher', angle: Math.PI, shootTimer: 2.2 }
  ]

  pickups = [
    { x: 3.5 * TILE, y: 5.5 * TILE, type: 'ammo', active: true, respawn: 0 },
    { x: 9.5 * TILE, y: 3.5 * TILE, type: 'heal', active: true, respawn: 0 },
    { x: 12.5 * TILE, y: 7.5 * TILE, type: 'ammo', active: true, respawn: 0 }
  ]

  gameState.value = 'playing'
  playTone(440, 'sawtooth', 0.2, 880)

  if (timerInterval) clearInterval(timerInterval)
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
      endGame(false, 'Temps écoulé !')
    }
  }, 1000)
}

function triggerDoor(door, entity) {
  if (door.cooldown > 0) return
  door.cooldown = 2.0
  doorsPassed.value += 1

  const eff = door.effect
  doorSequence = [...doorSequence.slice(-2), eff]

  if (doorSequence.length === 3 && new Set(doorSequence).size === 3) {
    score.value += 350
    comboBanner.value = 'COMBO 3 PORTES DIFFÉRENTES ! +350 PTS'
    playTone(523, 'square', 0.35, 1046)
    setTimeout(() => {
      comboBanner.value = ''
    }, 2800)
    doorSequence = []
  }

  if (eff === 'bonus') {
    addPoints(150)
    activeEffectLabel.value = 'BONUS +150 PTS'
    activeEffectColor.value = '#22c55e'
    playTone(660, 'sine', 0.2, 990)
  } else if (eff === 'ammo_pack') {
    ammo.value = maxAmmo
    isReloading.value = false
    addPoints(90)
    activeEffectLabel.value = 'CHARGEUR COMPLET (+MUNITIONS)'
    activeEffectColor.value = '#38bdf8'
    playTone(540, 'triangle', 0.2, 880)
  } else if (eff === 'invert_controls') {
    invertControlsTimer = 5
    addPoints(75)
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
    addPoints(100)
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
    addPoints(120)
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
      startReload()
      playTone(140, 'square', 0.08, 110)
      return
    }
    ammo.value -= 1
    p1.recoil = 6
    if (ammo.value === 0) startReload()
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

function endGame(reachedExit, reason = '') {
  gameState.value = 'gameover'
  gameOverReason.value = reachedExit ? 'Sortie atteinte !' : reason || 'Partie terminée'
  if (timerInterval) clearInterval(timerInterval)
  if (reachedExit) {
    score.value += timeLeft.value * 10 + hp.value * 2
    playTone(523, 'triangle', 0.45, 1046)
  }

  if (gameMode.value !== 'spectator') {
    leaderboard.value.push({
      pseudo: pseudo.value.trim() || 'Anonyme',
      score: score.value,
      doors: doorsPassed.value,
      clicks: clicksCount.value,
      mode: gameMode.value === 'duo' ? 'Duo' : 'Solo'
    })
  }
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
    keys[e.code] = true
    if (gameState.value !== 'playing') return
    if (e.code === 'KeyR' && gameMode.value !== 'spectator') {
      startReload()
    }
    if ((e.code === 'ShiftLeft' || e.code === 'ShiftRight') && gameMode.value !== 'spectator') {
      const inv = invertControlsTimer > 0 ? -1 : 1
      let dx = 0
      let dy = 0
      if (keys['KeyW'] || (gameMode.value === 'solo' && keys['ArrowUp'])) dy -= inv
      if (keys['KeyS'] || (gameMode.value === 'solo' && keys['ArrowDown'])) dy += inv
      if (keys['KeyA'] || (gameMode.value === 'solo' && keys['ArrowLeft'])) dx -= inv
      if (keys['KeyD'] || (gameMode.value === 'solo' && keys['ArrowRight'])) dx += inv
      triggerDash(dx, dy)
    }
    if (e.code === 'Space' && gameMode.value !== 'spectator') {
      e.preventDefault()
      shootLaser(p1.x, p1.y, p1.angle, 'p1')
    }
    if (e.code === 'Enter' && gameMode.value === 'duo') {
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

    // Pieds animés à la marche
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

    // Épaules / combinaison
    ctx.fillStyle = '#111827'
    ctx.strokeStyle = mainColor
    ctx.lineWidth = 2.5
    ctx.beginPath()
    ctx.roundRect(-8, -13, 16, 26, 7)
    ctx.fill()
    ctx.stroke()

    // Bras + blaster laser avec recul
    ctx.fillStyle = mainColor
    ctx.beginPath()
    ctx.roundRect(2 - player.recoil * 0.6, 4, 13, 6, 3)
    ctx.fill()

    ctx.fillStyle = '#e2e8f0'
    ctx.fillRect(12 - player.recoil, 5, 9, 4)
    ctx.fillStyle = trimColor
    ctx.fillRect(20 - player.recoil, 5, 3, 4)

    // Tête + visière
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

    // Piquants dorsaux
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

    // Griffes avant
    ctx.strokeStyle = '#fecaca'
    ctx.lineWidth = 2.5
    ctx.beginPath()
    ctx.moveTo(8, -10)
    ctx.lineTo(17, -7)
    ctx.moveTo(8, 10)
    ctx.lineTo(17, 7)
    ctx.stroke()

    // Tête / corps du monstre
    ctx.fillStyle = bodyColor
    ctx.beginPath()
    ctx.arc(0, 0, 14, 0, Math.PI * 2)
    ctx.fill()

    // Gueule + crocs
    ctx.fillStyle = '#1f0707'
    ctx.beginPath()
    ctx.arc(7, 0, 6.5, -1.1, 1.1)
    ctx.fill()

    ctx.fillStyle = '#ffffff'
    ctx.fillRect(10, -4, 3, 2)
    ctx.fillRect(10, 2, 3, 2)

    // Yeux menaçants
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

    // Barre de vie au-dessus du monstre
    const barW = 24
    const ratio = Math.max(0, en.hp / en.maxHp)
    ctx.fillStyle = 'rgba(15, 23, 42, 0.85)'
    ctx.fillRect(en.x - barW / 2, en.y - 23, barW, 4)
    ctx.fillStyle = bodyColor
    ctx.fillRect(en.x - barW / 2, en.y - 23, barW * ratio, 4)
  }

  let lastTime = performance.now()

  const loop = (now) => {
    animId = requestAnimationFrame(loop)
    const dt = Math.min((now - lastTime) / 1000, 0.05)
    lastTime = now

    if (gameState.value === 'playing') {
      if (p1.invuln > 0) p1.invuln = Math.max(0, p1.invuln - dt)
      if (p1.recoil > 0) p1.recoil = Math.max(0, p1.recoil - dt * 36)
      if (p1.dashTimer > 0) p1.dashTimer = Math.max(0, p1.dashTimer - dt)
      if (p1.dashCooldown > 0) {
        p1.dashCooldown = Math.max(0, p1.dashCooldown - dt)
        if (p1.dashCooldown === 0) dashReady.value = true
      }

      if (invertControlsTimer > 0) invertControlsTimer = Math.max(0, invertControlsTimer - dt)
      if (invertPointsTimer > 0) invertPointsTimer = Math.max(0, invertPointsTimer - dt)
      if (tripleShotTimer > 0) tripleShotTimer = Math.max(0, tripleShotTimer - dt)

      if (isReloading.value) {
        reloadTimer -= dt
        if (reloadTimer <= 0) {
          ammo.value = maxAmmo
          isReloading.value = false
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

      const turnSpeed = 4.0
      if (gameMode.value === 'spectator') {
        p1.targetAngle = Math.atan2(Math.sin(now * 0.0016), Math.cos(now * 0.0012))
      } else {
        if (keys['KeyQ']) p1.targetAngle -= turnSpeed * dt
        if (keys['KeyE']) p1.targetAngle += turnSpeed * dt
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
          dx1 = Math.cos(now * 0.0012) * moveSpeed
          dy1 = Math.sin(now * 0.0016) * moveSpeed
          if (Math.random() < 0.03) shootLaser(p1.x, p1.y, p1.angle, 'p1')
        } else {
          const inv = invertControlsTimer > 0 ? -1 : 1
          if (keys['KeyW'] || (gameMode.value === 'solo' && keys['ArrowUp'])) dy1 -= moveSpeed * inv
          if (keys['KeyS'] || (gameMode.value === 'solo' && keys['ArrowDown'])) dy1 += moveSpeed * inv
          if (keys['KeyA'] || (gameMode.value === 'solo' && keys['ArrowLeft'])) dx1 -= moveSpeed * inv
          if (keys['KeyD'] || (gameMode.value === 'solo' && keys['ArrowRight'])) dx1 += moveSpeed * inv
        }

        if (canMoveTo(p1.x + dx1 * dt, p1.y, p1.radius)) p1.x += dx1 * dt
        if (canMoveTo(p1.x, p1.y + dy1 * dt, p1.radius)) p1.y += dy1 * dt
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

      pickups.forEach((pk) => {
        if (!pk.active) return
        if (Math.hypot(p1.x - pk.x, p1.y - pk.y) < p1.radius + 14) {
          pk.active = false
          pk.respawn = 12
          if (pk.type === 'ammo') {
            ammo.value = Math.min(maxAmmo, ammo.value + 12)
            isReloading.value = false
            activeEffectLabel.value = '+12 MUNITIONS'
            activeEffectColor.value = '#38bdf8'
            playTone(620, 'triangle', 0.15, 880)
          } else if (pk.type === 'heal') {
            hp.value = Math.min(maxHp, hp.value + 25)
            activeEffectLabel.value = '+25 SANTÉ (HP)'
            activeEffectColor.value = '#22c55e'
            playTone(480, 'sine', 0.2, 720)
          }
        }
      })

      const gx1 = Math.floor(p1.x / TILE)
      const gy1 = Math.floor(p1.y / TILE)
      if (grid[gy1]?.[gx1] === 3) {
        const door = doors.find((d) => d.gx === gx1 && d.gy === gy1)
        if (door) triggerDoor(door, p1)
      } else if (grid[gy1]?.[gx1] === 4) {
        endGame(true)
      }

      for (let ei = enemies.length - 1; ei >= 0; ei--) {
        const en = enemies[ei]
        const toPlayerX = p1.x - en.x
        const toPlayerY = p1.y - en.y
        const distToPlayer = Math.hypot(toPlayerX, toPlayerY)

        if (en.kind === 'rusher' && distToPlayer < 250 && distToPlayer > 1) {
          const chaseSpeed = 145
          const rvx = (toPlayerX / distToPlayer) * chaseSpeed
          const rvy = (toPlayerY / distToPlayer) * chaseSpeed
          if (canMoveTo(en.x + rvx * dt, en.y, 14)) en.x += rvx * dt
          if (canMoveTo(en.x, en.y + rvy * dt, 14)) en.y += rvy * dt
          en.angle = Math.atan2(toPlayerY, toPlayerX)
        } else {
          if (!canMoveTo(en.x + en.vx * dt, en.y, 14)) en.vx *= -1
          else en.x += en.vx * dt

          if (!canMoveTo(en.x, en.y + en.vy * dt, 14)) en.vy *= -1
          else en.y += en.vy * dt

          if (distToPlayer < 270) {
            en.angle = Math.atan2(toPlayerY, toPlayerX)
          } else if (en.vx !== 0 || en.vy !== 0) {
            en.angle = Math.atan2(en.vy, en.vx)
          }
        }

        if (distToPlayer < p1.radius + 14) {
          damagePlayer(en.kind === 'rusher' ? 25 : 20, 'Touché par un ennemi !')
        }

        en.shootTimer -= dt
        if (en.shootTimer <= 0 && distToPlayer < 360) {
          en.shootTimer = en.kind === 'gunner' ? 1.35 : en.kind === 'rusher' ? 2.4 : 2.0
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
          if (l.owner !== 'enemy') addPoints(60)
          playTone(180, 'square', 0.18, 60)
          lasers.splice(i, 1)
          continue
        } else if (cell === 1) {
          if (l.owner === 'p1') damagePlayer(5, 'Trop de tirs sur mur blindé !')
          const prevGx = Math.floor(l.x / TILE)
          if (prevGx !== gx) l.vx *= -1
          else l.vy *= -1
          playTone(520, 'sine', 0.05)
          continue
        }

        l.x = nx
        l.y = ny

        if (l.owner !== 'enemy') {
          for (let ei = enemies.length - 1; ei >= 0; ei--) {
            const en = enemies[ei]
            if (Math.hypot(l.x - en.x, l.y - en.y) < 18) {
              en.hp -= 1
              lasers.splice(i, 1)
              if (en.hp <= 0) {
                enemies.splice(ei, 1)
                addPoints(en.kind === 'gunner' ? 250 : 200)
                playTone(720, 'sawtooth', 0.22, 220)
              }
              break
            }
          }
        } else if (Math.hypot(l.x - p1.x, l.y - p1.y) < 16) {
          lasers.splice(i, 1)
          damagePlayer(15, 'Touché par un laser ennemi !')
        }
      }
    }

    // --- RENDU CANVAS ---
    ctx.fillStyle = '#05070f'
    ctx.fillRect(0, 0, canvas.width, canvas.height)

    ctx.strokeStyle = 'rgba(56, 189, 248, 0.06)'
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
        } else if (cell === 4) {
          ctx.fillStyle = 'rgba(16, 185, 129, 0.25)'
          ctx.fillRect(px + 3, py + 3, TILE - 6, TILE - 6)
          ctx.strokeStyle = '#10b981'
          ctx.lineWidth = 3
          ctx.strokeRect(px + 5, py + 5, TILE - 10, TILE - 10)
          ctx.fillStyle = '#6ee7b7'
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

    // Monstres
    enemies.forEach((en) => {
      drawMonster(en, now)
    })

    // Ligne de visée du joueur 1
    if (gameState.value === 'playing' && gameMode.value !== 'spectator') {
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
      keys['KeyW'] ||
        keys['KeyS'] ||
        keys['KeyA'] ||
        keys['KeyD'] ||
        (gameMode.value === 'solo' &&
          (keys['ArrowUp'] || keys['ArrowDown'] || keys['ArrowLeft'] || keys['ArrowRight']))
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
  }

  animId = requestAnimationFrame(loop)

  onBeforeUnmount(() => {
    cancelAnimationFrame(animId)
    if (timerInterval) clearInterval(timerInterval)
    window.removeEventListener('keydown', onKeyDown)
    window.removeEventListener('keyup', onKeyUp)
    canvas.removeEventListener('mousemove', onMouseMove)
    canvas.removeEventListener('mousedown', onMouseDown)
  })
})
</script>

<template>
  <div class="bg-slate-950 text-slate-100 rounded-2xl border border-cyan-500/30 p-4 sm:p-6 space-y-5 shadow-2xl">
    <div class="grid grid-cols-2 sm:grid-cols-5 gap-3 bg-slate-900/90 border border-slate-800 px-4 py-3 rounded-xl items-center">
      <div>
        <div class="flex justify-between text-xs mb-1">
          <span class="text-slate-400 font-semibold">SANTÉ (HP)</span>
          <span class="font-black" :class="hp <= 30 ? 'text-rose-400' : 'text-emerald-400'">{{ hp }}/{{ maxHp }}</span>
        </div>
        <div class="w-full h-2.5 bg-slate-800 rounded-full overflow-hidden">
          <div
            class="h-full transition-all duration-150"
            :class="hp <= 30 ? 'bg-rose-500' : 'bg-emerald-400'"
            :style="{ width: `${(hp / maxHp) * 100}\%` }" /> </div> </div>  <div> <div class="flex justify-between text-xs mb-1"> <span class="text-slate-400 font-semibold">MUNITIONS</span> <span class="font-black text-cyan-300"> {{ isReloading ? 'RECHARGE...' : `${ammo}/${maxAmmo}` }} </span> </div> <div class="w-full h-2.5 bg-slate-800 rounded-full overflow-hidden"> <div class="h-full bg-cyan-400 transition-all duration-150" :style="{ width: `${(ammo / maxAmmo) * 100}%` }"
          />
        </div>
      </div>

      <div>
        <span class="text-xs text-slate-400 block">SCORE</span>
        <span class="text-xl font-black text-amber-400">{{ score }}</span>
      </div>

      <div>
        <span class="text-xs text-slate-400 block">CHRONO / DASH</span>
        <span class="text-sm font-black text-purple-300 block">{{ timeLeft }}s · {{ doorsPassed }}p</span>
        <span class="text-[11px] font-bold" :class="dashReady ? 'text-cyan-400' : 'text-slate-500'">
          {{ dashReady ? 'DASH PRÊT [SHIFT]' : 'DASH EN RECHARGE' }}
        </span>
      </div>

      <div class="col-span-2 sm:col-span-1 flex items-center justify-end gap-2">
        <button
          type="button"
          class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs font-semibold cursor-pointer"
          @click="soundEnabled = !soundEnabled"
        >
          Son : {{ soundEnabled ? 'ON' : 'OFF' }}
        </button>
        <button
          v-if="gameState === 'playing'"
          type="button"
          class="px-3 py-1.5 rounded-lg bg-rose-500/20 text-rose-300 border border-rose-500/40 text-xs font-bold cursor-pointer"
          @click="endGame(false, 'Partie arrêtée')"
        >
          Stop
        </button>
      </div>
    </div>

    <div class="flex flex-wrap items-center justify-between gap-2 text-xs">
      <span
        class="px-3 py-1.5 rounded-lg font-bold tracking-wider border"
        :style="{ borderColor: activeEffectColor, color: activeEffectColor, backgroundColor: activeEffectColor + '18' }"
      >
        {{ activeEffectLabel }}
      </span>
      <span v-if="comboBanner" class="px-3 py-1.5 rounded-lg bg-fuchsia-500/20 border border-fuchsia-400 text-fuchsia-300 font-black">
        {{ comboBanner }}
      </span>
      <span class="text-slate-400">
        <strong class="text-slate-200">ZQSD</strong> : Bouger · <strong class="text-slate-200">Shift</strong> : Dash · <strong class="text-slate-200">Souris / Q-E</strong> : Viser · <strong class="text-slate-200">Clic / Espace</strong> : Tirer · <strong class="text-slate-200">R</strong> : Recharger
      </span>
    </div>

    <div class="relative flex justify-center overflow-hidden rounded-xl border border-cyan-500/20 bg-[#05070f]">
      <canvas ref="canvasRef" :width="COLS * TILE" :height="ROWS * TILE" class="max-w-full h-auto cursor-crosshair" />

      <div
        v-if="gameState !== 'playing'"
        class="absolute inset-0 bg-slate-950/90 backdrop-blur-sm flex flex-col items-center justify-center p-6 text-center space-y-4"
      >
        <p class="text-xs uppercase tracking-widest text-cyan-400 font-bold">
          Laser Game Evolution — Dédale Emagresal of ze Night
        </p>
        <h2 class="text-2xl sm:text-3xl font-black text-white">
          {{ gameState === 'gameover' ? `${gameOverReason} (${score} pts)` : 'Prêt pour le dédale ?' }}
        </h2>

        <div class="flex flex-wrap items-center justify-center gap-3">
          <input
            v-model="pseudo"
            type="text"
            maxlength="16"
            placeholder="Ton pseudo..."
            class="px-3.5 py-2 rounded-xl bg-slate-900 border border-cyan-500/40 text-white font-semibold focus:outline-none"
          />

          <select
            v-model="gameMode"
            class="px-3.5 py-2 rounded-xl bg-slate-900 border border-cyan-500/40 text-cyan-300 font-semibold"
          >
            <option value="solo">Solo vs Ennemis</option>
            <option value="duo">2 Joueurs Local (ZQSD vs Flèches)</option>
            <option value="spectator">Mode Visiteur</option>
          </select>
        </div>

        <button
          type="button"
          class="px-6 py-3 rounded-xl bg-cyan-400 hover:bg-cyan-300 text-slate-950 font-black text-base shadow-lg shadow-cyan-500/30 transition cursor-pointer"
          @click="initGame"
        >
          {{ gameState === 'gameover' ? 'Rejouer' : 'Lancer la partie' }}
        </button>
      </div>
    </div>

    <div class="bg-slate-900/80 border border-slate-800 rounded-xl p-4 space-y-3">
      <div class="flex flex-wrap items-center justify-between gap-2">
        <h3 class="font-bold text-cyan-300">Classement</h3>
        <div class="flex gap-1.5 text-xs">
          <button
            type="button"
            class="px-2.5 py-1 rounded-lg font-semibold cursor-pointer"
            :class="sortBy === 'score' ? 'bg-cyan-500 text-slate-950' : 'bg-slate-800 text-slate-300'"
            @click="sortBy = 'score'"
          >
            Score
          </button>
          <button
            type="button"
            class="px-2.5 py-1 rounded-lg font-semibold cursor-pointer"
            :class="sortBy === 'doors' ? 'bg-purple-500 text-white' : 'bg-slate-800 text-slate-300'"
            @click="sortBy = 'doors'"
          >
            Portes
          </button>
          <button
            type="button"
            class="px-2.5 py-1 rounded-lg font-semibold cursor-pointer"
            :class="sortBy === 'clicks' ? 'bg-amber-500 text-slate-950' : 'bg-slate-800 text-slate-300'"
            @click="sortBy = 'clicks'"
          >
            Moins de clics
          </button>
        </div>
      </div>

      <div class="overflow-x-auto">
        <table class="w-full text-left text-xs sm:text-sm">
          <thead class="text-slate-400 border-b border-slate-800">
            <tr>
              <th class="py-2">#</th>
              <th class="py-2">Pseudo</th>
              <th class="py-2">Score</th>
              <th class="py-2">Portes</th>
              <th class="py-2">Clics</th>
              <th class="py-2">Mode</th>
            </tr>
          </thead>
          <tbody>
            <tr
              v-for="(entry, i) in sortedLeaderboard"
              :key="i"
              class="border-b border-slate-800/60"
            >
              <td class="py-2 font-bold text-cyan-400">#{{ i + 1 }}</td>
              <td class="py-2 font-semibold">{{ entry.pseudo }}</td>
              <td class="py-2 font-black text-emerald-400">{{ entry.score }} pts</td>
              <td class="py-2 text-purple-300">{{ entry.doors }}</td>
              <td class="py-2 text-amber-300">{{ entry.clicks }}</td>
              <td class="py-2 text-slate-400">{{ entry.mode }}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>