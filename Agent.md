# Project: tetris-codex (简化可运行版)

下面文档包含一个可以直接复制到本地的最小可运行项目结构（React + TypeScript + Vite + Tailwind 简化版）。

---

## 文件列表与内容（将每个文件保存为对应路径）

### package.json
```json
{
  "name": "tetris-codex",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  },
  "devDependencies": {
    "typescript": "^5.1.6",
    "vite": "^5.0.0",
    "@vitejs/plugin-react": "^4.0.0"
  }
}
```

---

### index.html
```html
<!doctype html>
<html>
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Tetris Codex</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

---

### vite.config.ts
```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
})
```

---

### tsconfig.json
```json
{
  "compilerOptions": {
    "target": "ESNext",
    "useDefineForClassFields": true,
    "lib": ["DOM", "ESNext"],
    "skipLibCheck": true,
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "react-jsx"
  },
  "include": ["src"]
}
```

---

### src/main.tsx
```tsx
import React from 'react'
import { createRoot } from 'react-dom/client'
import App from './App'
import './styles.css'

createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
)
```

---

### src/styles.css
```css
:root{--bg:#0b1020;--panel:#0f1724;--accent:#00e0ff}
*{box-sizing:border-box}
html,body,#root{height:100%}
body{margin:0;font-family:Inter,ui-sans-serif,system-ui,Segoe UI,Roboto,'Helvetica Neue',Arial;background:linear-gradient(135deg,#05060a, #07102a);color:#e6eef8}
.app{display:flex;gap:20px;align-items:flex-start;justify-content:center;padding:24px}
.panel{background:rgba(255,255,255,0.03);padding:12px;border-radius:12px;box-shadow:0 6px 30px rgba(0,0,0,0.6)}
.canvas-wrap{width:360px;height:720px}
.controls{display:flex;flex-direction:column;gap:8px}
.button{background:linear-gradient(90deg,var(--accent),#6b6bff);border:none;color:#021;padding:8px 12px;border-radius:8px;cursor:pointer}
.small{font-size:14px}
.score{font-family:monospace;font-size:18px}
```

---

### src/App.tsx
```tsx
import React, { useEffect, useRef, useState } from 'react'
import { GameEngine, GameState } from './engine'

export default function App(){
  const canvasRef = useRef<HTMLCanvasElement | null>(null)
  const engineRef = useRef<GameEngine | null>(null)
  const [state, setState] = useState<GameState | null>(null)

  useEffect(()=>{
    const canvas = canvasRef.current!
    const engine = new GameEngine(canvas)
    engineRef.current = engine
    setState(engine.getState())
    engine.onChange = ()=> setState(engine.getState())
    engine.start()
    return ()=> engine.destroy()
  },[])

  useEffect(()=>{
    const onKey = (e: KeyboardEvent)=>{
      if(!engineRef.current) return
      const g = engineRef.current
      if(e.key === 'ArrowLeft') g.moveLeft()
      if(e.key === 'ArrowRight') g.moveRight()
      if(e.key === 'ArrowDown') g.softDrop()
      if(e.key === ' ') g.hardDrop()
      if(e.key.toLowerCase() === 'z') g.rotateCCW()
      if(e.key.toLowerCase() === 'x') g.rotateCW()
      if(e.key.toLowerCase() === 'p') g.togglePause()
    }
    window.addEventListener('keydown', onKey)
    return ()=> window.removeEventListener('keydown', onKey)
  },[])

  return (
    <div className="app">
      <div className="panel canvas-wrap">
        <canvas ref={canvasRef} width={300} height={600} style={{width: '300px', height:'600px', display:'block'}} />
      </div>
      <div className="panel controls">
        <div className="score">Score: {state?.score ?? 0}</div>
        <div className="score">Level: {state?.level ?? 0}</div>
        <div className="small">Lines: {state?.lines ?? 0}</div>
        <div style={{marginTop:12}}>
          <button className="button" onClick={()=>engineRef.current?.togglePause()}>Pause / Resume (P)</button>
        </div>
        <div style={{marginTop:8}}>
          <div className="small">Controls: ← → (移动) · ↓ (软降) · 空格(硬降) · Z/X (旋转) · P(暂停)</div>
        </div>
      </div>
    </div>
  )
}
```

---

### src/engine/index.ts
```ts
export type Cell = number // 0 empty, >0 color index
export type Board = Cell[][]

export type GameState = {
  board: Board
  score: number
  level: number
  lines: number
  paused: boolean
}

const COLS = 10
const ROWS = 20
const CELL = 30

export class GameEngine{
  canvas: HTMLCanvasElement
  ctx: CanvasRenderingContext2D
  board: Board
  score = 0
  level = 0
  lines = 0
  dropCounter = 0
  dropInterval = 1000
  lastTime = 0
  running = false
  current: {shape:number[][],x:number,y:number,color:number}|null = null
  onChange: (()=>void)|null = null

  constructor(canvas: HTMLCanvasElement){
    this.canvas = canvas
    const ctx = canvas.getContext('2d')!
    this.ctx = ctx
    this.board = Array.from({length:ROWS}, ()=> Array(COLS).fill(0))
    this.resetPiece()
    this.draw()
  }

  start(){
    this.running = true
    this.lastTime = performance.now()
    requestAnimationFrame(this.updateLoop)
  }
  destroy(){ this.running = false }

  updateLoop = (t: number)=>{
    if(!this.running) return
    const delta = t - this.lastTime
    this.lastTime = t
    this.dropCounter += delta
    if(!this.current) this.resetPiece()
    if(this.dropCounter > this.dropInterval){
      this.drop()
      this.dropCounter = 0
    }
    this.draw()
    requestAnimationFrame(this.updateLoop)
  }

  getState(): GameState{ return {board:this.board,score:this.score,level:this.level,lines:this.lines,paused:!this.running}}

  colors = ['#000000','#00f0f0','#0000f0','#f0a000','#f0f000','#00f000','#a000f0','#f00000']

  pieces = [
    [[1,1,1,1]], // I
    [[2,0,0],[2,2,2]], // J
    [[0,0,3],[3,3,3]], // L
    [[4,4],[4,4]], // O
    [[0,5,5],[5,5,0]], // S
    [[0,6,0],[6,6,6]], // T
    [[7,7,0],[0,7,7]]  // Z
  ]

  randPiece(){
    const i = Math.floor(Math.random()*this.pieces.length)
    return {shape: this.pieces[i].map(r=>r.slice()), x: Math.floor(COLS/2)-Math.ceil(this.pieces[i][0].length/2), y:0, color: i+1}
  }

  resetPiece(){ this.current = this.randPiece() }

  collide(matrix: number[][], offsetX:number, offsetY:number){
    for(let y=0;y<matrix.length;y++){
      for(let x=0;x<matrix[y].length;x++){
        if(matrix[y][x]!==0){
          const bx = x+offsetX
          const by = y+offsetY
          if(by<0 || bx<0 || bx>=COLS || by>=ROWS) return true
          if(this.board[by][bx]!==0) return true
        }
      }
    }
    return false
  }

  merge(){
    if(!this.current) return
    const m = this.current.shape
    for(let y=0;y<m.length;y++){
      for(let x=0;x<m[y].length;x++){
        if(m[y][x]) this.board[y+this.current.y][x+this.current.x]=this.current.color
      }
    }
  }

  clearLines(){
    let rowCount=0
    outer: for(let y=ROWS-1;y>=0;y--){
      for(let x=0;x<COLS;x++) if(this.board[y][x]===0) continue outer
      const row = this.board.splice(y,1)[0]
      this.board.unshift(Array(COLS).fill(0))
      rowCount++
      y++
    }
    if(rowCount>0){
      const points = [0,100,300,500,800]
      this.score += (points[rowCount] || 0) * (this.level+1)
      this.lines += rowCount
      this.level = Math.floor(this.lines/10)
      this.dropInterval = Math.max(100, 1000 - this.level*100)
    }
  }

  drop(){
    if(!this.current) return
    this.current.y++
    if(this.collide(this.current.shape,this.current.x,this.current.y)){
      this.current.y--
      this.merge()
      this.clearLines()
      this.resetPiece()
      if(this.collide(this.current.shape,this.current.x,this.current.y)){
        // game over -> reset
        this.board = Array.from({length:ROWS}, ()=> Array(COLS).fill(0))
        this.score = 0; this.level = 0; this.lines = 0
      }
      this.onChange?.()
    }
  }

  moveLeft(){ if(!this.current) return; this.current.x--; if(this.collide(this.current.shape,this.current.x,this.current.y)) this.current.x++ }
  moveRight(){ if(!this.current) return; this.current.x++; if(this.collide(this.current.shape,this.current.x,this.current.y)) this.current.x-- }
  softDrop(){ this.drop(); this.score += 1 }
  hardDrop(){ if(!this.current) return; while(!this.collide(this.current.shape,this.current.x,this.current.y+1)){ this.current.y++ ; this.score += 2 } this.drop(); }

  rotateCW(){ if(!this.current) return; this.current.shape = this.rotate(this.current.shape); if(this.collide(this.current.shape,this.current.x,this.current.y)) this.current.shape = this.rotate(this.current.shape,true) }
  rotateCCW(){ if(!this.current) return; this.current.shape = this.rotate(this.current.shape,true); if(this.collide(this.current.shape,this.current.x,this.current.y)) this.current.shape = this.rotate(this.current.shape) }

  rotate(matrix:number[][], ccw=false){
    const m = matrix.map(r=>r.slice())
    const N = m.length
    const out = Array.from({length:N}, ()=> Array(m[0].length).fill(0))
    for(let y=0;y<N;y++) for(let x=0;x<m[y].length;x++){
      if(ccw) out[N-1-x][y]=m[y][x]
      else out[x][N-1-y]=m[y][x]
    }
    return out
  }

  togglePause(){ this.running = !this.running }

  draw(){
    const ctx = this.ctx
    ctx.clearRect(0,0,this.canvas.width,this.canvas.height)
    // background
    ctx.fillStyle = '#071028'
    ctx.fillRect(0,0,this.canvas.width,this.canvas.height)

    // draw board
    const cellW = this.canvas.width / 10
    const cellH = this.canvas.height / 20

    for(let y=0;y<ROWS;y++){
      for(let x=0;x<COLS;x++){
        const v = this.board[y][x]
        ctx.fillStyle = v? this.colors[v] : '#071028'
        ctx.fillRect(x*cellW, y*cellH, cellW-1, cellH-1)
      }
    }
    // draw current
    if(this.current){
      const m = this.current.shape
      for(let y=0;y<m.length;y++){
        for(let x=0;x<m[y].length;x++){
          if(m[y][x]){
            ctx.fillStyle = this.colors[this.current.color]
            ctx.fillRect((this.current.x+x)*cellW, (this.current.y+y)*cellH, cellW-1, cellH-1)
          }
        }
      }
    }
  }
}
```

---

## 使用方法
1. 在新文件夹中按上面路径创建文件。
2. 运行 `npm install`。
3. 运行 `npm run dev`，打开浏览器访问终端显示的本地地址（通常是 http://localhost:5173/）。

该版本为简化的可运行实现，包含核心玩法（方块、旋转、消行、记分、关卡）。你可以告诉我要我：

- 把项目拆成真实的仓库并打包为 zip 下载；
- 增加 Next preview、Hold、Next 多个预览、粒子特效、声音；
- 用 Tailwind 美化 UI 并加入移动触控按钮；
- 或者直接让我把 engine 模块扩展为更完整的 SRS 旋转与 lock delay。
