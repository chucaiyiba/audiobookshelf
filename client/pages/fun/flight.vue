<template>
  <div class="min-h-screen w-full bg-gradient-to-b from-slate-900 via-slate-950 to-black text-white">
    <div class="max-w-6xl mx-auto px-4 py-8">
      <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-4 mb-6">
        <div>
          <p class="text-3xl font-semibold tracking-tight">飞行器小乐园</p>
          <p class="text-sm text-gray-300 mt-1">躲避气泡、收集能量，给自己在听书之余加点小乐趣。</p>
        </div>
        <div class="flex gap-3">
          <button
            class="px-4 py-2 rounded bg-primary text-white font-semibold shadow-md disabled:opacity-50"
            :disabled="running && !gameOver"
            @click="startGame"
          >
            {{ gameOver ? '重新起飞' : '开始冒险' }}
          </button>
          <button
            class="px-4 py-2 rounded bg-slate-700 text-white font-semibold shadow-md"
            @click="togglePause"
          >
            {{ running && !gameOver ? '暂停' : '暂停后继续' }}
          </button>
        </div>
      </div>

      <div class="grid gap-4 md:grid-cols-3">
        <div class="md:col-span-2">
          <div class="relative border border-white border-opacity-10 bg-slate-950 rounded-xl overflow-hidden shadow-xl">
            <canvas
              ref="gameCanvas"
              :width="canvasWidth"
              :height="canvasHeight"
              class="w-full h-full block"
            />
            <div
              v-if="gameOver"
              class="absolute inset-0 bg-black bg-opacity-70 backdrop-blur-sm flex flex-col items-center justify-center gap-3"
            >
              <p class="text-2xl font-semibold">飞行器受损</p>
              <p class="text-gray-200 text-sm">在躲避气泡的同时尽量收集能量光球来加速冲刺。</p>
              <p class="text-lg">本次得分：<span class="text-primary font-semibold">{{ score.toFixed(0) }}</span></p>
              <p class="text-sm text-gray-300">历史最佳：{{ bestScore.toFixed(0) }}</p>
              <button class="mt-2 px-4 py-2 rounded bg-primary text-white font-semibold" @click="startGame">重新起飞</button>
            </div>
          </div>
        </div>

        <div class="space-y-3">
          <div class="rounded-lg bg-slate-900 border border-white border-opacity-10 p-4 shadow">
            <p class="text-lg font-semibold mb-2">操作说明</p>
            <ul class="text-sm text-gray-200 space-y-1">
              <li>WSAD 或方向键：上下左右移动</li>
              <li>空格：耗费能量的短时间加速冲刺</li>
              <li>回车键：在坠毁后快速重开</li>
            </ul>
            <p class="text-sm text-primary mt-2">保持能量充沛，冲刺时还能制造漂亮的尾迹！</p>
          </div>

          <div class="rounded-lg bg-slate-900 border border-white border-opacity-10 p-4 shadow space-y-2">
            <p class="text-lg font-semibold">飞行数据</p>
            <p class="text-sm text-gray-200">得分：<span class="text-primary font-semibold">{{ score.toFixed(0) }}</span></p>
            <p class="text-sm text-gray-200">最佳：<span class="text-primary font-semibold">{{ bestScore.toFixed(0) }}</span></p>
            <p class="text-sm text-gray-200">飞行时间：{{ timeAlive.toFixed(1) }}s</p>
            <p class="text-sm text-gray-200">能量：{{ energy.toFixed(0) }} / {{ maxEnergy }}</p>
            <p class="text-sm text-gray-200">难度等级：{{ dangerLevel }}</p>
            <p class="text-xs text-gray-400 leading-relaxed">
              右下角的微光是能量光球，撞上它们可以补充能量并清除屏幕。
              随着时间推移，气泡会越来越多，别忘了巧用冲刺杀出一条路！
            </p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      canvasWidth: 960,
      canvasHeight: 540,
      ctx: null,
      running: false,
      gameOver: false,
      score: 0,
      bestScore: 0,
      timeAlive: 0,
      energy: 70,
      maxEnergy: 120,
      energyRegen: 7,
      plane: null,
      obstacles: [],
      pickups: [],
      particles: [],
      stars: [],
      keys: {},
      lastFrame: 0,
      obstacleTimer: 0,
      pickupTimer: 0,
      starFieldTimer: 0,
      dangerLevel: 1,
      rafId: null
    }
  },
  mounted() {
    this.ctx = this.$refs.gameCanvas.getContext('2d')
    this.generateStars()
    window.addEventListener('keydown', this.handleKeyDown)
    window.addEventListener('keyup', this.handleKeyUp)
    this.startGame()
  },
  beforeDestroy() {
    window.removeEventListener('keydown', this.handleKeyDown)
    window.removeEventListener('keyup', this.handleKeyUp)
    cancelAnimationFrame(this.rafId)
  },
  methods: {
    startGame() {
      this.resetState()
      this.running = true
      this.gameOver = false
      this.lastFrame = performance.now()
      this.rafId = requestAnimationFrame(this.loop)
    },
    togglePause() {
      if (this.gameOver) return
      this.running = !this.running
      if (this.running) {
        this.lastFrame = performance.now()
        this.rafId = requestAnimationFrame(this.loop)
      } else {
        cancelAnimationFrame(this.rafId)
      }
    },
    resetState() {
      this.plane = {
        x: this.canvasWidth * 0.2,
        y: this.canvasHeight / 2,
        vx: 0,
        vy: 0,
        size: 16,
        angle: 0,
        trail: []
      }
      this.obstacles = []
      this.pickups = []
      this.particles = []
      this.score = 0
      this.timeAlive = 0
      this.energy = 70
      this.dangerLevel = 1
      this.obstacleTimer = 0
      this.pickupTimer = 0
      this.starFieldTimer = 0
    },
    loop(timestamp) {
      if (!this.running) return
      const delta = Math.min((timestamp - this.lastFrame) / 1000, 0.05)
      this.lastFrame = timestamp
      this.update(delta)
      this.draw()
      this.rafId = requestAnimationFrame(this.loop)
    },
    handleKeyDown(e) {
      this.keys[e.key.toLowerCase()] = true
      if (e.key === 'Enter' && this.gameOver) {
        this.startGame()
      }
    },
    handleKeyUp(e) {
      this.keys[e.key.toLowerCase()] = false
    },
    update(delta) {
      this.timeAlive += delta
      this.score += delta * 25
      this.energy = Math.min(this.maxEnergy, this.energy + this.energyRegen * delta)
      this.dangerLevel = Math.min(6, 1 + Math.floor(this.timeAlive / 18))

      this.updatePlane(delta)
      this.spawnElements(delta)
      this.updateObstacles(delta)
      this.updatePickups(delta)
      this.updateParticles(delta)
      this.updateStars(delta)
    },
    updatePlane(delta) {
      const acc = 420
      const drag = 0.94
      const moveUp = this.keys['w'] || this.keys['arrowup']
      const moveDown = this.keys['s'] || this.keys['arrowdown']
      const moveLeft = this.keys['a'] || this.keys['arrowleft']
      const moveRight = this.keys['d'] || this.keys['arrowright']
      const boosting = this.keys[' '] && this.energy > 10

      if (moveUp) this.plane.vy -= acc * delta
      if (moveDown) this.plane.vy += acc * delta
      if (moveLeft) this.plane.vx -= acc * delta
      if (moveRight) this.plane.vx += acc * delta

      if (boosting) {
        this.energy -= 25 * delta
        const boostPower = 600
        this.plane.vx += boostPower * delta
        this.spawnTrail()
      }

      this.plane.vx *= drag
      this.plane.vy *= drag

      this.plane.x += this.plane.vx * delta
      this.plane.y += this.plane.vy * delta

      this.plane.x = Math.max(20, Math.min(this.canvasWidth - 20, this.plane.x))
      this.plane.y = Math.max(20, Math.min(this.canvasHeight - 20, this.plane.y))

      this.plane.angle = Math.atan2(this.plane.vy, Math.max(120, this.plane.vx + 150))
    },
    spawnElements(delta) {
      this.obstacleTimer -= delta
      this.pickupTimer -= delta
      this.starFieldTimer -= delta

      const obstacleInterval = Math.max(0.8, 1.6 - this.timeAlive * 0.03)
      if (this.obstacleTimer <= 0) {
        this.obstacles.push(this.createObstacle())
        this.obstacleTimer = obstacleInterval
      }

      const pickupInterval = 2.4 - Math.min(1, this.timeAlive / 60)
      if (this.pickupTimer <= 0) {
        this.pickups.push(this.createPickup())
        this.pickupTimer = pickupInterval
      }

      if (this.starFieldTimer <= 0 && this.stars.length < 140) {
        this.stars.push(this.createStar())
        this.starFieldTimer = 0.05
      }
    },
    createObstacle() {
      const baseSpeed = 140 + this.timeAlive * 2.5
      const radius = 16 + Math.random() * 18
      return {
        x: this.canvasWidth + radius + Math.random() * 120,
        y: 30 + Math.random() * (this.canvasHeight - 60),
        r: radius,
        speed: baseSpeed + Math.random() * 90,
        wobble: Math.random() * Math.PI * 2,
        wobbleSpeed: 1.2 + Math.random() * 1.8
      }
    },
    createPickup() {
      const radius = 10 + Math.random() * 6
      return {
        x: this.canvasWidth + 40,
        y: 60 + Math.random() * (this.canvasHeight - 120),
        r: radius,
        speed: 160,
        pulse: 0
      }
    },
    createStar() {
      return {
        x: Math.random() * this.canvasWidth,
        y: Math.random() * this.canvasHeight,
        speed: 50 + Math.random() * 40,
        size: Math.random() * 1.6 + 0.4
      }
    },
    generateStars() {
      this.stars = Array.from({ length: 120 }, () => this.createStar())
    },
    updateStars(delta) {
      for (const star of this.stars) {
        star.x -= star.speed * delta
        if (star.x < 0) {
          star.x = this.canvasWidth
          star.y = Math.random() * this.canvasHeight
        }
      }
    },
    updateObstacles(delta) {
      const difficultyPush = this.dangerLevel * 8
      for (const obstacle of this.obstacles) {
        obstacle.wobble += obstacle.wobbleSpeed * delta
        obstacle.x -= (obstacle.speed + difficultyPush) * delta
        obstacle.y += Math.sin(obstacle.wobble) * 18 * delta
        if (this.checkCollision(this.plane, obstacle)) {
          this.triggerExplosion()
          return
        }
      }
      this.obstacles = this.obstacles.filter((o) => o.x + o.r > -40)
    },
    updatePickups(delta) {
      for (const pickup of this.pickups) {
        pickup.x -= pickup.speed * delta
        pickup.pulse += delta * 3
        if (this.checkCollision(this.plane, pickup, 0.6)) {
          this.energy = Math.min(this.maxEnergy, this.energy + 35)
          this.score += 80
          this.pickups = []
          this.obstacles = this.obstacles.filter((o) => o.x < this.canvasWidth * 0.7)
          this.sprayParticles(this.plane.x, this.plane.y, '#7dd3fc')
          return
        }
      }
      this.pickups = this.pickups.filter((p) => p.x + p.r > -20)
    },
    updateParticles(delta) {
      for (const particle of this.particles) {
        particle.life -= delta
        particle.x += particle.vx * delta
        particle.y += particle.vy * delta
        particle.vx *= 0.98
        particle.vy *= 0.98
      }
      this.particles = this.particles.filter((p) => p.life > 0)
    },
    spawnTrail() {
      this.particles.push({
        x: this.plane.x - 10,
        y: this.plane.y,
        vx: -40 + Math.random() * -10,
        vy: -10 + Math.random() * 20,
        life: 0.6,
        color: 'rgba(56,189,248,0.8)'
      })
    },
    sprayParticles(x, y, color) {
      for (let i = 0; i < 14; i++) {
        const angle = Math.random() * Math.PI * 2
        const speed = 80 + Math.random() * 120
        this.particles.push({
          x,
          y,
          vx: Math.cos(angle) * speed,
          vy: Math.sin(angle) * speed,
          life: 0.8,
          color
        })
      }
    },
    checkCollision(plane, obj, tolerance = 1) {
      const dx = plane.x - obj.x
      const dy = plane.y - obj.y
      const distance = Math.sqrt(dx * dx + dy * dy)
      return distance < plane.size + obj.r * tolerance
    },
    triggerExplosion() {
      this.running = false
      this.gameOver = true
      this.bestScore = Math.max(this.bestScore, this.score)
      this.sprayParticles(this.plane.x, this.plane.y, '#fca5a5')
    },
    draw() {
      this.ctx.clearRect(0, 0, this.canvasWidth, this.canvasHeight)
      this.drawBackground()
      this.drawPickups()
      this.drawObstacles()
      this.drawPlane()
      this.drawParticles()
      this.drawHud()
    },
    drawBackground() {
      const gradient = this.ctx.createLinearGradient(0, 0, 0, this.canvasHeight)
      gradient.addColorStop(0, '#0f172a')
      gradient.addColorStop(1, '#020617')
      this.ctx.fillStyle = gradient
      this.ctx.fillRect(0, 0, this.canvasWidth, this.canvasHeight)

      this.ctx.fillStyle = 'rgba(255,255,255,0.5)'
      for (const star of this.stars) {
        this.ctx.fillRect(star.x, star.y, star.size, star.size)
      }
    },
    drawPlane() {
      const { x, y, angle, size } = this.plane
      this.ctx.save()
      this.ctx.translate(x, y)
      this.ctx.rotate(angle)
      this.ctx.fillStyle = '#38bdf8'
      this.ctx.beginPath()
      this.ctx.moveTo(size, 0)
      this.ctx.lineTo(-size, size * 0.7)
      this.ctx.lineTo(-size * 0.6, 0)
      this.ctx.lineTo(-size, -size * 0.7)
      this.ctx.closePath()
      this.ctx.fill()

      this.ctx.fillStyle = '#67e8f9'
      this.ctx.beginPath()
      this.ctx.arc(-size * 0.4, 0, size * 0.35, 0, Math.PI * 2)
      this.ctx.fill()
      this.ctx.restore()
    },
    drawObstacles() {
      for (const obstacle of this.obstacles) {
        const gradient = this.ctx.createRadialGradient(
          obstacle.x,
          obstacle.y,
          4,
          obstacle.x,
          obstacle.y,
          obstacle.r
        )
        gradient.addColorStop(0, 'rgba(255,255,255,0.8)')
        gradient.addColorStop(1, 'rgba(248,113,113,0.8)')
        this.ctx.fillStyle = gradient
        this.ctx.beginPath()
        this.ctx.arc(obstacle.x, obstacle.y, obstacle.r, 0, Math.PI * 2)
        this.ctx.fill()
      }
    },
    drawPickups() {
      for (const pickup of this.pickups) {
        const glow = 0.5 + Math.sin(pickup.pulse * 3) * 0.3
        const gradient = this.ctx.createRadialGradient(
          pickup.x,
          pickup.y,
          4,
          pickup.x,
          pickup.y,
          pickup.r * 2
        )
        gradient.addColorStop(0, `rgba(125, 211, 252, 0.95)`)
        gradient.addColorStop(1, `rgba(56, 189, 248, ${glow})`)
        this.ctx.fillStyle = gradient
        this.ctx.beginPath()
        this.ctx.arc(pickup.x, pickup.y, pickup.r, 0, Math.PI * 2)
        this.ctx.fill()
      }
    },
    drawParticles() {
      for (const particle of this.particles) {
        this.ctx.fillStyle = particle.color || 'rgba(255,255,255,0.8)'
        this.ctx.globalAlpha = Math.max(0, particle.life * 1.2)
        this.ctx.beginPath()
        this.ctx.arc(particle.x, particle.y, 3, 0, Math.PI * 2)
        this.ctx.fill()
        this.ctx.globalAlpha = 1
      }
    },
    drawHud() {
      this.ctx.fillStyle = 'rgba(15,23,42,0.7)'
      this.ctx.fillRect(0, this.canvasHeight - 46, this.canvasWidth, 46)

      this.ctx.fillStyle = '#fff'
      this.ctx.font = '14px Inter, system-ui'
      this.ctx.fillText(`得分: ${this.score.toFixed(0)}`, 16, this.canvasHeight - 18)
      this.ctx.fillText(`时间: ${this.timeAlive.toFixed(1)}s`, 120, this.canvasHeight - 18)
      this.ctx.fillText(`能量: ${this.energy.toFixed(0)}/${this.maxEnergy}`, 230, this.canvasHeight - 18)
      this.ctx.fillText(`难度: ${this.dangerLevel}`, 380, this.canvasHeight - 18)

      this.ctx.fillStyle = '#0ea5e9'
      const barWidth = 240
      const energyRatio = this.energy / this.maxEnergy
      this.ctx.fillRect(this.canvasWidth - barWidth - 24, this.canvasHeight - 32, barWidth * energyRatio, 12)
      this.ctx.strokeStyle = 'rgba(255,255,255,0.5)'
      this.ctx.strokeRect(this.canvasWidth - barWidth - 24, this.canvasHeight - 32, barWidth, 12)
    }
  }
}
</script>
