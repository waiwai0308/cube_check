<script setup>
import { ref, onMounted, onUnmounted, computed, watch } from 'vue'

// Grid setup
const gridSize = 8
const grid = ref(
  Array.from({ length: gridSize * gridSize }, (_, i) => ({
    id: i,
    filled: false,
    isPreview: false,
    isClearing: false,
    clearingColor: null
  }))
)

const CLEARING_COLORS = [
  '#ffd6e7',
  '#ffe29a',
  '#c9f7b8',
  '#9ee7ff',
  '#cdb8ff',
  '#ffb7e1',
  '#ffd0a8',
]

const THEME_PRESETS = {
  macaron: {
    label: '馬卡龍',
    description: '柔和、奶油感的糖果配色',
    colors: {
      big_square: '#7bdff2',
      l_shape: '#ffb86c',
      corner_4: '#7dd87d',
      corner_4_v: '#8be8a5',
      z_shape: '#ff7aa2',
      s_shape: '#8ce99a',
      diag_2: '#82cfff',
      diag_3: '#f7a8ff',
      rect: '#6ee7d8',
      line_2: '#e599f7',
      line_3: '#b8a1ff',
      square_2: '#5ad1e6',
      single: '#ffd86b',
      t_shape: '#d8b4fe',
      l_small: '#ff9f9f',
      line_4: '#74c0fc',
      line_5: '#3db8ff',
    }
  },
  retro_arcade: {
    label: '復古電玩',
    description: '高對比霓虹，街機感更強',
    colors: {
      big_square: '#00e5ff',
      l_shape: '#ff9e00',
      corner_4: '#39d98a',
      corner_4_v: '#00e2b3',
      z_shape: '#ff006e',
      s_shape: '#70e000',
      diag_2: '#00bbf9',
      diag_3: '#ff4dff',
      rect: '#00f5d4',
      line_2: '#f15bb5',
      line_3: '#9b5de5',
      square_2: '#00d1ff',
      single: '#fee440',
      t_shape: '#c77dff',
      l_small: '#ff595e',
      line_4: '#3a86ff',
      line_5: '#0066ff',
    }
  }
}

// -- Block Shapes Definitions --
const SHAPES = [
  { name: 'big_square', themeKey: 'big_square', cells: [[1, 1, 1], [1, 1, 1], [1, 1, 1]] },
  { name: 'l_shape_left', themeKey: 'l_shape', cells: [[1, 0, 0], [1, 0, 0], [1, 1, 1]] },
  { name: 'l_shape_up', themeKey: 'l_shape', cells: [[1, 1, 1], [1, 0, 0], [1, 0, 0]] },
  { name: 'l_shape_right', themeKey: 'l_shape', cells: [[1, 1, 1], [0, 0, 1], [0, 0, 1]] },
  { name: 'l_shape_down', themeKey: 'l_shape', cells: [[0, 0, 1], [0, 0, 1], [1, 1, 1]] },
  { name: 'z_shape', themeKey: 'z_shape', cells: [[1, 1, 0], [0, 1, 1]] },
  { name: 'z_shape_vertical', themeKey: 'z_shape', cells: [[0, 1], [1, 1], [1, 0]] },
  { name: 's_shape', themeKey: 's_shape', cells: [[0, 1, 1], [1, 1, 0]] },
  { name: 's_shape_vertical', themeKey: 's_shape', cells: [[1, 0], [1, 1], [0, 1]] },
  { name: 'diag_2_main', themeKey: 'diag_2', cells: [[1, 0], [0, 1]] },
  { name: 'diag_2_anti', themeKey: 'diag_2', cells: [[0, 1], [1, 0]] },
  { name: 'diag_3_main', themeKey: 'diag_3', cells: [[1, 0, 0], [0, 1, 0], [0, 0, 1]] },
  { name: 'diag_3_anti', themeKey: 'diag_3', cells: [[0, 0, 1], [0, 1, 0], [1, 0, 0]] },
  { name: 'rect_2x3', themeKey: 'rect', cells: [[1, 1, 1], [1, 1, 1]] },
  { name: 'rect_3x2', themeKey: 'rect', cells: [[1, 1], [1, 1], [1, 1]] },
  { name: 'corner_4_tl', themeKey: 'corner_4', cells: [[1, 0, 0], [1, 1, 1]] },
  { name: 'corner_4_bl', themeKey: 'corner_4', cells: [[1, 1, 1], [1, 0, 0]] },
  { name: 'corner_4_tr', themeKey: 'corner_4', cells: [[0, 0, 1], [1, 1, 1]] },
  { name: 'corner_4_br', themeKey: 'corner_4', cells: [[1, 1, 1], [0, 0, 1]] },
  { name: 'corner_4_v_tl', themeKey: 'corner_4_v', cells: [[1, 1], [1, 0], [1, 0]] },
  { name: 'corner_4_v_tr', themeKey: 'corner_4_v', cells: [[1, 1], [0, 1], [0, 1]] },
  { name: 'corner_4_v_bl', themeKey: 'corner_4_v', cells: [[1, 0], [1, 0], [1, 1]] },
  { name: 'corner_4_v_br', themeKey: 'corner_4_v', cells: [[0, 1], [0, 1], [1, 1]] },
  { name: 'i_row_2', themeKey: 'line_2', cells: [[1, 1]] },
  { name: 'i_col_2', themeKey: 'line_2', cells: [[1], [1]] },
  { name: 'i_row_3', themeKey: 'line_3', cells: [[1, 1, 1]] },
  { name: 'i_col_3', themeKey: 'line_3', cells: [[1], [1], [1]] },
  { name: 'square_2', themeKey: 'square_2', cells: [[1, 1], [1, 1]] },
  { name: 'single', themeKey: 'single', cells: [[1]] },
  { name: 't_shape_up', themeKey: 't_shape', cells: [[0, 1, 0], [1, 1, 1]] },
  { name: 't_shape_right', themeKey: 't_shape', cells: [[1, 0], [1, 1], [1, 0]] },
  { name: 't_shape_down', themeKey: 't_shape', cells: [[1, 1, 1], [0, 1, 0]] },
  { name: 't_shape_left', themeKey: 't_shape', cells: [[0, 1], [1, 1], [0, 1]] },
  { name: 'l_small_left', themeKey: 'l_small', cells: [[1, 0], [1, 1]] },
  { name: 'l_small_up', themeKey: 'l_small', cells: [[1, 1], [1, 0]] },
  { name: 'l_small_right', themeKey: 'l_small', cells: [[1, 1], [0, 1]] },
  { name: 'l_small_down', themeKey: 'l_small', cells: [[0, 1], [1, 1]] },
  { name: 'i_row_4', themeKey: 'line_4', cells: [[1, 1, 1, 1]] },
  { name: 'i_col_4', themeKey: 'line_4', cells: [[1], [1], [1], [1]] },
  { name: 'i_row_5', themeKey: 'line_5', cells: [[1, 1, 1, 1, 1]] },
  { name: 'i_col_5', themeKey: 'line_5', cells: [[1], [1], [1], [1], [1]] },
]

const SHAPE_OPTIONS = [
  { key: 'random', label: '隨機', description: '每次放下後重新隨機產生方塊' },
  ...SHAPES.map(shape => ({
    key: shape.name,
    label: shape.name,
    description: '固定產生這個方塊'
  }))
]

const activeTheme = ref('macaron')

const createPieceFromShape = (shape, slotConfig) => ({
  ...shape,
  color: THEME_PRESETS[activeTheme.value].colors[shape.themeKey],
  id: Math.random(),
  slotId: slotConfig.slotId,
  generationMode: slotConfig.mode,
  fixedShapeName: slotConfig.fixedShapeName
})

const getShapeByName = (name) => SHAPES.find(shape => shape.name === name)

const createPieceForSlot = (slotConfig) => {
  const shape = slotConfig.mode === 'fixed'
    ? getShapeByName(slotConfig.fixedShapeName) || SHAPES[0]
    : SHAPES[Math.floor(Math.random() * SHAPES.length)]

  return createPieceFromShape(shape, slotConfig)
}

const createDefaultSlotConfigs = () => Array.from({ length: 3 }, (_, slotId) => ({
  slotId,
  mode: 'random',
  fixedShapeName: null
}))

const slotConfigs = ref(createDefaultSlotConfigs())

// Current pieces available at the bottom
const availablePieces = ref(slotConfigs.value.map(createPieceForSlot))

const cloneGridState = (cells) => cells.map(cell => ({
  id: cell.id,
  filled: cell.filled,
  isPreview: false,
  isClearing: false,
  clearingColor: null
}))

const clonePiece = (piece) => {
  if (!piece) return null

  return {
    ...piece,
    cells: piece.cells.map(row => [...row])
  }
}

const clonePieces = (pieces) => pieces.map(clonePiece)
const cloneSlotConfigs = (configs) => configs.map(config => ({ ...config }))

const moveHistory = ref([])
const maxUndoSteps = 3
const score = ref(0)
const displayedScore = ref(0)
let clearAnimationTimeoutId = null
let scoreAnimationFrameId = null
const previewGap = 3
const boardGap = 3
const boardPadding = 6

const preventDefaultGesture = (event) => {
  event.preventDefault()
}

// -- Dragging State --
const isDraggingPiece = ref(false)
const draggedPiece = ref(null)
const draggedSourceId = ref(null)
const mousePos = ref({ x: 0, y: 0 })
const dragOffset = ref({ x: 0, y: 0 })
const dragAnchorRatio = ref({ x: 0.5, y: 0.5 })
const hoverGridIndex = ref(null) // Top-left cell of the drop target
const cachedBoardRect = ref(null) // For optimized hover checking
const previewIndices = ref([])
const activePointerId = ref(null)
let activeDragTarget = null
const shapePickerState = ref({
  isOpen: false,
  slotId: null
})
const settingsState = ref({
  isOpen: false
})
const showPaintHint = ref(false)

// Painting functionality (for manual fill)
const isPainting = ref(false)
const paintMode = ref('fill')

const handlePointerDownBoard = (index) => {
  if (isDraggingPiece.value) return
  isPainting.value = true
  paintMode.value = grid.value[index].filled ? 'erase' : 'fill'
  grid.value[index].filled = (paintMode.value === 'fill')
}

// -- Drag Piece Logic --
const startDragPiece = (e, piece) => {
  e.preventDefault()
  isDraggingPiece.value = true
  draggedSourceId.value = piece.id
  draggedPiece.value = piece
  activePointerId.value = e.pointerId ?? null
  
  const clientX = e.clientX || (e.touches && e.touches[0].clientX)
  const clientY = e.clientY || (e.touches && e.touches[0].clientY)
  
  mousePos.value = { x: clientX, y: clientY }
  
  const target = e.currentTarget
  activeDragTarget = target
  if (target?.setPointerCapture && e.pointerId !== undefined) {
    target.setPointerCapture(e.pointerId)
  }
  const pieceElement = target?.querySelector('.piece-container, .piece-placeholder')
  const rect = (pieceElement || target).getBoundingClientRect()
  const clampedX = Math.min(Math.max(clientX, rect.left), rect.right)
  const clampedY = Math.min(Math.max(clientY, rect.top), rect.bottom)
  
  // Cache the board rect to avoid calling getBoundingClientRect repeatedly in the drag loop
  if (boardRef.value) {
    cachedBoardRect.value = boardRef.value.getBoundingClientRect()
  }

  dragAnchorRatio.value = {
    x: rect.width ? (clampedX - rect.left) / rect.width : 0.5,
    y: rect.height ? (clampedY - rect.top) / rect.height : 0.5
  }

  const boardCellSize = cachedBoardRect.value
    ? getBoardMetrics(cachedBoardRect.value).cellSize
    : getPreviewCellSize()
  const fullSize = getPieceDimensions(piece, boardCellSize)

  dragOffset.value = {
    x: fullSize.width * dragAnchorRatio.value.x,
    y: fullSize.height * dragAnchorRatio.value.y
  }

  latestPointerX = clientX
  latestPointerY = clientY
  scheduleDragFrame()
}

const resetDragState = () => {
  if (
    activeDragTarget?.releasePointerCapture &&
    activePointerId.value !== null &&
    activeDragTarget.hasPointerCapture?.(activePointerId.value)
  ) {
    activeDragTarget.releasePointerCapture(activePointerId.value)
  }

  activeDragTarget = null
  isDraggingPiece.value = false
  draggedPiece.value = null
  draggedSourceId.value = null
  activePointerId.value = null
  dragAnchorRatio.value = { x: 0.5, y: 0.5 }
  hoverGridIndex.value = null
  cachedBoardRect.value = null
  clearPreview()
}

const openShapePicker = (slotId) => {
  shapePickerState.value = {
    isOpen: true,
    slotId
  }
}

const closeShapePicker = () => {
  shapePickerState.value = {
    isOpen: false,
    slotId: null
  }
}

const openSettings = () => {
  settingsState.value.isOpen = true
}

const closeSettings = () => {
  settingsState.value.isOpen = false
}

const closePaintHint = () => {
  showPaintHint.value = false
}

const getThemeColor = (shapeOrThemeKey) => {
  const themeKey = typeof shapeOrThemeKey === 'string'
    ? shapeOrThemeKey
    : shapeOrThemeKey?.themeKey

  return THEME_PRESETS[activeTheme.value].colors[themeKey] || '#ffffff'
}

const getSlotConfigById = (slotId) => slotConfigs.value.find(config => config.slotId === slotId)

const getSlotLabel = (piece) => {
  if (piece.generationMode === 'fixed' && piece.fixedShapeName) {
    return `${piece.fixedShapeName}`
  }

  return '隨機'
}

const getSlotLabelFromConfig = (slotConfig) => {
  if (slotConfig.mode === 'fixed' && slotConfig.fixedShapeName) {
    return `${slotConfig.fixedShapeName}`
  }

  return '隨機'
}

const applyThemeToAvailablePieces = () => {
  availablePieces.value = availablePieces.value.map(piece => {
    if (!piece) return null
    return {
      ...piece,
      color: getThemeColor(piece)
    }
  })

  if (draggedPiece.value) {
    draggedPiece.value = {
      ...draggedPiece.value,
      color: getThemeColor(draggedPiece.value)
    }
  }
}

const selectTheme = (themeKey) => {
  activeTheme.value = themeKey
}

const selectShapeForSlot = (optionKey) => {
  const { slotId } = shapePickerState.value
  if (slotId === null) return

  const slotIndex = slotConfigs.value.findIndex(config => config.slotId === slotId)
  if (slotIndex === -1) return

  const nextConfig = optionKey === 'random'
    ? { ...slotConfigs.value[slotIndex], mode: 'random', fixedShapeName: null }
    : { ...slotConfigs.value[slotIndex], mode: 'fixed', fixedShapeName: optionKey }

  slotConfigs.value[slotIndex] = nextConfig
  if (availablePieces.value[slotIndex]) {
    availablePieces.value[slotIndex] = createPieceForSlot(nextConfig)
  }
  closeShapePicker()
}

// Calculate which grid cell the piece is currently over
const updateHoverIndex = (x, y) => {
  const boardRect = cachedBoardRect.value
  if (!boardRect) return

  const { pitch } = getBoardMetrics(boardRect)
  const localX = x - boardRect.left - boardPadding
  const localY = y - boardRect.top - boardPadding

  if (localX < 0 || localY < 0) {
    if (hoverGridIndex.value !== null) {
      hoverGridIndex.value = null
      clearPreview()
    }
    return
  }

  const col = Math.floor(localX / pitch)
  const row = Math.floor(localY / pitch)

  if (col < 0 || col >= gridSize || row < 0 || row >= gridSize) {
    if (hoverGridIndex.value !== null) {
      hoverGridIndex.value = null
      clearPreview()
    }
    return
  }

  const colOffset = localX - col * pitch
  const rowOffset = localY - row * pitch

  if (colOffset > pitch - boardGap || rowOffset > pitch - boardGap) {
    if (hoverGridIndex.value !== null) {
      hoverGridIndex.value = null
      clearPreview()
    }
    return
  }

  const newIndex = row * 8 + col
  if (newIndex !== hoverGridIndex.value) {
    hoverGridIndex.value = newIndex
    updatePreview(row, col)
  }
}

const clearPreview = () => {
  previewIndices.value.forEach(index => {
    grid.value[index].isPreview = false
  })
  previewIndices.value = []
}

const updatePreview = (row, col) => {
  clearPreview()
  if (!draggedPiece.value) return

  const shapeCells = draggedPiece.value.cells
  const canPlace = checkCanPlace(row, col, shapeCells)

  if (canPlace) {
    for (let r = 0; r < shapeCells.length; r++) {
      for (let c = 0; c < shapeCells[r].length; c++) {
        if (shapeCells[r][c]) {
          const gridIndex = (row + r) * 8 + (col + c)
          grid.value[gridIndex].isPreview = true
          previewIndices.value.push(gridIndex)
        }
      }
    }
  }
}

const checkCanPlace = (startRow, startCol, shapeCells) => {
  for (let r = 0; r < shapeCells.length; r++) {
    for (let c = 0; c < shapeCells[r].length; c++) {
      if (shapeCells[r][c]) {
        const targetRow = startRow + r
        const targetCol = startCol + c
        
        // Out of bounds
        if (targetRow < 0 || targetRow >= 8 || targetCol < 0 || targetCol >= 8) return false
        
        // Already filled
        const gridIndex = targetRow * 8 + targetCol
        if (grid.value[gridIndex].filled) return false
      }
    }
  }
  return true
}

const boardRef = ref(null)

let latestPointerX = 0
let latestPointerY = 0
let dragFrameId = null

const flushDragFrame = () => {
  dragFrameId = null

  if (!isDraggingPiece.value) return

  const x = latestPointerX - dragOffset.value.x
  const y = latestPointerY - dragOffset.value.y

  const boardCellSize = cachedBoardRect.value
    ? getBoardMetrics(cachedBoardRect.value).cellSize
    : 0
  updateHoverIndex(x + boardCellSize / 2, y + boardCellSize / 2)
}

const scheduleDragFrame = () => {
  if (dragFrameId !== null) return
  dragFrameId = requestAnimationFrame(flushDragFrame)
}

const handlePointerMove = (e) => {
  const clientX = e.clientX || (e.touches && e.touches[0].clientX)
  const clientY = e.clientY || (e.touches && e.touches[0].clientY)

  if (isDraggingPiece.value) {
    latestPointerX = clientX
    latestPointerY = clientY
    mousePos.value = { x: clientX, y: clientY }
    scheduleDragFrame()
  } else if (isPainting.value) {
    const target = document.elementFromPoint(clientX, clientY)
    const cellElement = target?.closest('.grid-cell')
    if (cellElement) {
      const index = parseInt(cellElement.getAttribute('data-index'))
      grid.value[index].filled = (paintMode.value === 'fill')
    }
  }
}

const getClearScore = (clearedLines) => {
  const scoreTiers = {
    1: 10,
    2: 100,
    3: 250,
    4: 500,
    5: 900,
    6: 1400,
    7: 2000,
    8: 3000,
    9: 4500,
    10: 6500,
    11: 9000,
    12: 12000,
    13: 16000,
    14: 21000,
    15: 27000,
    16: 34000
  }

  return scoreTiers[clearedLines] ?? 0
}

const getRandomClearingColor = () => (
  CLEARING_COLORS[Math.floor(Math.random() * CLEARING_COLORS.length)]
)

const animateDisplayedScore = (nextScore) => {
  if (scoreAnimationFrameId !== null) {
    cancelAnimationFrame(scoreAnimationFrameId)
    scoreAnimationFrameId = null
  }

  const startScore = displayedScore.value
  if (startScore === nextScore) return

  const scoreDelta = nextScore - startScore
  const duration = Math.min(900, Math.max(280, Math.abs(scoreDelta) * 0.45))
  const startTime = performance.now()

  const tick = (now) => {
    const progress = Math.min((now - startTime) / duration, 1)
    const eased = 1 - Math.pow(1 - progress, 3)
    displayedScore.value = Math.round(startScore + scoreDelta * eased)

    if (progress < 1) {
      scoreAnimationFrameId = requestAnimationFrame(tick)
      return
    }

    displayedScore.value = nextScore
    scoreAnimationFrameId = null
  }

  scoreAnimationFrameId = requestAnimationFrame(tick)
}

const placePiece = () => {
  if (hoverGridIndex.value === null || !draggedPiece.value) return false
  
  const row = Math.floor(hoverGridIndex.value / 8)
  const col = hoverGridIndex.value % 8
  const shapeCells = draggedPiece.value.cells
  
  if (checkCanPlace(row, col, shapeCells)) {
    moveHistory.value.push({
      grid: cloneGridState(grid.value),
      availablePieces: clonePieces(availablePieces.value),
      slotConfigs: cloneSlotConfigs(slotConfigs.value),
      score: score.value
    })
    if (moveHistory.value.length > maxUndoSteps) {
      moveHistory.value.shift()
    }

    // Fill cells
    for (let r = 0; r < shapeCells.length; r++) {
      for (let c = 0; c < shapeCells[r].length; c++) {
        if (shapeCells[r][c]) {
          const idx = (row + r) * 8 + (col + c)
          grid.value[idx].filled = true
        }
      }
    }
    
    // Replace the piece in the shelf
    const pIndex = availablePieces.value.findIndex(p => p?.id === draggedPiece.value.id)
    const slotConfig = getSlotConfigById(draggedPiece.value.slotId)
    if (pIndex !== -1 && slotConfig) {
      availablePieces.value[pIndex] = null
    }

    if (availablePieces.value.every(piece => piece === null)) {
      availablePieces.value = slotConfigs.value.map(createPieceForSlot)
    }
    
    checkLines()
    return true
  }
  return false
}

const checkLines = () => {
  const fullRows = []
  const fullCols = []

  // Check Rows
  for (let r = 0; r < 8; r++) {
    let full = true
    for (let c = 0; c < 8; c++) {
      if (!grid.value[r * 8 + c].filled) { full = false; break }
    }
    if (full) fullRows.push(r)
  }

  // Check Cols
  for (let c = 0; c < 8; c++) {
    let full = true
    for (let r = 0; r < 8; r++) {
      if (!grid.value[r * 8 + c].filled) { full = false; break }
    }
    if (full) fullCols.push(c)
  }

  if (fullRows.length > 0 || fullCols.length > 0) {
    const clearedLines = fullRows.length + fullCols.length
    score.value += getClearScore(clearedLines)
    const clearingColor = getRandomClearingColor()

    // Mark for clearing animation
    fullRows.forEach(r => {
      for (let c = 0; c < 8; c++) {
        const cell = grid.value[r * 8 + c]
        cell.isClearing = true
        cell.clearingColor = clearingColor
      }
    })
    fullCols.forEach(c => {
      for (let r = 0; r < 8; r++) {
        const cell = grid.value[r * 8 + c]
        cell.isClearing = true
        cell.clearingColor = clearingColor
      }
    })

    // Short delay for animation, then remove
    clearAnimationTimeoutId = window.setTimeout(() => {
      grid.value.forEach(cell => {
        if (cell.isClearing) {
          cell.filled = false
          cell.isClearing = false
          cell.clearingColor = null
        }
      })
      clearAnimationTimeoutId = null
    }, 400)
  }
}

const undoLastMove = () => {
  const previousSnapshot = moveHistory.value.pop()
  if (!previousSnapshot) return

  if (clearAnimationTimeoutId !== null) {
    clearTimeout(clearAnimationTimeoutId)
    clearAnimationTimeoutId = null
  }

  grid.value = cloneGridState(previousSnapshot.grid)
  availablePieces.value = clonePieces(previousSnapshot.availablePieces)
  slotConfigs.value = cloneSlotConfigs(previousSnapshot.slotConfigs ?? createDefaultSlotConfigs())
  score.value = previousSnapshot.score ?? 0

  resetDragState()
}

const stopEverything = () => {
  if (dragFrameId !== null) {
    cancelAnimationFrame(dragFrameId)
    dragFrameId = null
  }

  if (isDraggingPiece.value) {
    placePiece()
  }
  isPainting.value = false
  resetDragState()
}

const clearGrid = () => {
  if (clearAnimationTimeoutId !== null) {
    clearTimeout(clearAnimationTimeoutId)
    clearAnimationTimeoutId = null
  }
  grid.value.forEach(cell => cell.filled = false)
  availablePieces.value = slotConfigs.value.map(createPieceForSlot)
  resetDragState()
  moveHistory.value = []
  score.value = 0
}

const getPieceDimensions = (piece, cellSize) => {
  const rows = piece.cells.length
  const cols = Math.max(...piece.cells.map(row => row.length))

  return {
    width: cols * cellSize + (cols - 1) * previewGap,
    height: rows * cellSize + (rows - 1) * previewGap
  }
}

const getBoardMetrics = (boardRect) => {
  const cellSize = (boardRect.width - boardPadding * 2 - boardGap * (gridSize - 1)) / gridSize

  return {
    cellSize,
    pitch: cellSize + boardGap
  }
}

const getPreviewCellSize = () => {
  const root = document.documentElement
  const value = getComputedStyle(root).getPropertyValue('--preview-cell-size').trim()
  return parseFloat(value) || 0
}

const getPiecePreviewStyle = (piece) => {
  const rows = piece.cells.length
  const cols = Math.max(...piece.cells.map(row => row.length))

  return {
    width: `calc(${cols} * var(--preview-cell-size) + ${(cols - 1) * previewGap}px)`,
    height: `calc(${rows} * var(--preview-cell-size) + ${(rows - 1) * previewGap}px)`
  }
}

onMounted(() => {
  window.addEventListener('pointermove', handlePointerMove)
  window.addEventListener('pointerup', stopEverything)
  document.addEventListener('selectstart', preventDefaultGesture)
  document.addEventListener('dragstart', preventDefaultGesture)
  document.addEventListener('gesturestart', preventDefaultGesture)
  document.addEventListener('gesturechange', preventDefaultGesture)
  showPaintHint.value = true
})

onUnmounted(() => {
  if (dragFrameId !== null) {
    cancelAnimationFrame(dragFrameId)
  }
  if (scoreAnimationFrameId !== null) {
    cancelAnimationFrame(scoreAnimationFrameId)
  }
  if (clearAnimationTimeoutId !== null) {
    clearTimeout(clearAnimationTimeoutId)
  }
  window.removeEventListener('pointermove', handlePointerMove)
  window.removeEventListener('pointerup', stopEverything)
  document.removeEventListener('selectstart', preventDefaultGesture)
  document.removeEventListener('dragstart', preventDefaultGesture)
  document.removeEventListener('gesturestart', preventDefaultGesture)
  document.removeEventListener('gesturechange', preventDefaultGesture)
})

const draggedPieceStyle = computed(() => {
  if (!draggedPiece.value) return { display: 'none' }
  
  const boardCellSize = cachedBoardRect.value
    ? getBoardMetrics(cachedBoardRect.value).cellSize
    : getPreviewCellSize()
  const pieceSize = getPieceDimensions(draggedPiece.value, boardCellSize)
  const x = mousePos.value.x - dragOffset.value.x
  const y = mousePos.value.y - dragOffset.value.y
  
  return {
    position: 'fixed',
    left: `${x}px`,
    top: `${y}px`,
    width: `${pieceSize.width}px`,
    height: `${pieceSize.height}px`,
    zIndex: 9999,
    pointerEvents: 'none',
    willChange: 'left, top',
    display: 'flex',
    opacity: 0.96
  }
})

const canUndo = computed(() => moveHistory.value.length > 0)
const undoStepsLeft = computed(() => moveHistory.value.length)
const formattedDisplayedScore = computed(() => displayedScore.value.toLocaleString())
const selectedSlotConfig = computed(() => {
  if (shapePickerState.value.slotId === null) return null
  return getSlotConfigById(shapePickerState.value.slotId) || null
})

watch(score, (nextScore) => {
  animateDisplayedScore(nextScore)
}, { immediate: true })

watch(activeTheme, () => {
  applyThemeToAvailablePieces()
})
</script>

<template>
  <div class="app-container">
    <Teleport to="body">
      <div
        v-if="showPaintHint"
        class="paint-hint-backdrop"
        @click="closePaintHint"
      >
        <div class="paint-hint-card" @click.stop>
          <button
            type="button"
            class="paint-hint-close"
            aria-label="關閉提示"
            @click="closePaintHint"
          >
            ×
          </button>

          <div class="paint-hint-illustration" aria-hidden="true">
            <div class="hint-grid">
              <div class="hint-cell"></div>
              <div class="hint-cell"></div>
              <div class="hint-cell is-active"></div>
              <div class="hint-cell"></div>
              <div class="hint-cell is-active"></div>
              <div class="hint-cell is-active"></div>
              <div class="hint-cell"></div>
              <div class="hint-cell"></div>
              <div class="hint-cell"></div>
            </div>
            <div class="hint-finger">
              <span class="hint-finger-dot"></span>
              <span class="hint-finger-line"></span>
            </div>
          </div>

          <div class="paint-hint-copy">
            <h3>小提示</h3>
            <p>棋盤也可以直接手動填色。</p>
            <p>按住格子拖動，就能快速補出你想測試的形狀。</p>
          </div>

          <button
            type="button"
            class="paint-hint-confirm"
            @click="closePaintHint"
          >
            知道了
          </button>
        </div>
      </div>
    </Teleport>

    <div class="header">
      <div class="score">{{ formattedDisplayedScore }}</div>
    </div>

    <Teleport to="body">
      <div
        v-if="settingsState.isOpen"
        class="settings-backdrop"
        @click="closeSettings"
      >
        <div class="settings-modal" @click.stop>
          <button
            type="button"
            class="settings-close"
            aria-label="關閉設定"
            @click="closeSettings"
          >
            ×
          </button>

          <div class="settings-header">
            <h3>主題設定</h3>
            <p>切換底部方塊與選擇視窗的配色風格。</p>
          </div>

          <div class="theme-grid">
            <button
              v-for="(theme, themeKey) in THEME_PRESETS"
              :key="themeKey"
              type="button"
              class="theme-card"
              :class="{ 'is-selected': activeTheme === themeKey }"
              @click="selectTheme(themeKey)"
            >
              <div class="theme-swatches">
                <span
                  v-for="(color, colorKey) in Object.values(theme.colors).slice(0, 6)"
                  :key="`${themeKey}-${colorKey}`"
                  class="theme-swatch"
                  :style="{ backgroundColor: color }"
                ></span>
              </div>
              <strong>{{ theme.label }}</strong>
              <span>{{ theme.description }}</span>
            </button>
          </div>
        </div>
      </div>
    </Teleport>

    <div class="content">
      <!-- Main Board -->
      <div 
        ref="boardRef"
        class="game-board"
        @contextmenu.prevent
      >
        <div 
          v-for="(cell, index) in grid" 
          :key="cell.id" 
          class="grid-cell"
          :class="{ 
            'is-filled': cell.filled, 
            'is-preview': cell.isPreview,
            'is-clearing': cell.isClearing 
          }"
          :data-index="index"
          @pointerdown="handlePointerDownBoard(index)"
        >
          <div
            class="cell-inner"
            :style="cell.clearingColor ? { '--clearing-color': cell.clearingColor } : {}"
          ></div>
        </div>
      </div>
      
      <!-- Draggable Pieces Section -->
      <div
        class="pieces-shelf"
        :class="{ 'is-dragging': isDraggingPiece }"
      >
        <div
          v-for="(piece, slotIndex) in availablePieces"
          :key="slotConfigs[slotIndex].slotId"
          class="piece-slot"
        >
          <div class="piece-slot-inner">
            <div
              class="piece-preview-area"
              :class="{ 'is-empty': !piece }"
              @pointerdown="piece && startDragPiece($event, piece)"
              @pointerup="stopEverything"
              @pointercancel="stopEverything"
              @lostpointercapture="stopEverything"
            >
              <div
                v-if="piece && draggedSourceId !== piece.id"
                class="piece-container"
                :style="getPiecePreviewStyle(piece)"
              >
                <div
                  v-for="(row, rIndex) in piece.cells"
                  :key="rIndex"
                  class="piece-row"
                >
                  <div
                    v-for="(cell, cIndex) in row"
                    :key="cIndex"
                    class="piece-cell"
                    :class="{ 'is-active': cell }"
                    :style="cell ? { backgroundColor: piece.color } : {}"
                  >
                    <div v-if="cell" class="cell-inner"></div>
                  </div>
                </div>
              </div>
              <div
                v-else
                class="piece-placeholder"
                :style="piece ? getPiecePreviewStyle(piece) : undefined"
                aria-hidden="true"
              ></div>
            </div>

            <button
              type="button"
              class="piece-config-btn"
              @click="openShapePicker(slotConfigs[slotIndex].slotId)"
            >
              {{ piece ? getSlotLabel(piece) : getSlotLabelFromConfig(slotConfigs[slotIndex]) }}
            </button>
          </div>
        </div>
      </div>

      <Teleport to="body">
        <div
          v-if="shapePickerState.isOpen"
          class="shape-picker-backdrop"
          @click="closeShapePicker"
        >
          <div class="shape-picker-modal" @click.stop>
            <button
              type="button"
              class="shape-picker-close-icon"
              aria-label="關閉"
              @click="closeShapePicker"
            >
              ×
            </button>

            <div class="shape-picker-scroll">
              <div class="shape-picker-header">
                <h3>選擇方塊</h3>
                <p>
                  目前模式：
                  {{ selectedSlotConfig?.mode === 'fixed' ? `固定 ${selectedSlotConfig?.fixedShapeName}` : '隨機' }}
                </p>
              </div>

              <div class="shape-picker-grid">
                <button
                  v-for="option in SHAPE_OPTIONS"
                  :key="option.key"
                  type="button"
                  class="shape-option"
                  :class="{
                    'is-selected':
                      (option.key === 'random' && selectedSlotConfig?.mode === 'random') ||
                      option.key === selectedSlotConfig?.fixedShapeName
                  }"
                  @click="selectShapeForSlot(option.key)"
                >
                  <div class="shape-option-preview">
                    <template v-if="option.key === 'random'">
                      <span class="shape-option-random">?</span>
                    </template>
                    <template v-else>
                      <div
                        v-for="(row, rIndex) in getShapeByName(option.key)?.cells || []"
                        :key="rIndex"
                        class="shape-option-row"
                      >
                        <div
                          v-for="(cell, cIndex) in row"
                          :key="cIndex"
                          class="shape-option-cell"
                          :class="{ 'is-active': cell }"
                          :style="cell ? { backgroundColor: getThemeColor(getShapeByName(option.key)) } : {}"
                        ></div>
                      </div>
                    </template>
                  </div>
                  <div class="shape-option-text">
                    <strong>{{ option.label }}</strong>
                    <span>{{ option.description }}</span>
                  </div>
                </button>
              </div>
            </div>
          </div>
        </div>
      </Teleport>

      <Teleport to="body">
        <!-- Dragging Overlay -->
        <div 
          v-if="isDraggingPiece && draggedPiece"
          class="dragged-overlay"
          :style="draggedPieceStyle"
        >
          <div 
            v-for="(row, rIndex) in (draggedPiece?.cells || [])" 
            :key="rIndex" 
            class="drag-overlay-row"
          >
            <div 
              v-for="(cell, cIndex) in row" 
              :key="cIndex"
              class="drag-overlay-cell"
              :class="{ 'is-active': cell, 'is-empty': !cell }"
              :style="cell ? { backgroundColor: draggedPiece.color } : {}"
            >
              <div v-if="cell" class="cell-inner"></div>
            </div>
          </div>
        </div>
      </Teleport>

      <div class="controls">
        <button
          class="clear-btn"
          :disabled="!canUndo"
          @click="undoLastMove"
          :aria-label="`恢復上一步，剩餘 ${undoStepsLeft} / ${maxUndoSteps}`"
          :title="`恢復上一步 ${undoStepsLeft}/${maxUndoSteps}`"
        >
          <span class="btn-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
              <path d="M9 14 4 9m0 0 5-5M4 9h9a7 7 0 1 1 0 14h-1" />
            </svg>
          </span>
          <span class="btn-badge">{{ undoStepsLeft }}</span>
        </button>
        <button class="clear-btn" @click="clearGrid" aria-label="清除畫板" title="清除畫板">
          <span class="btn-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
              <path d="m9.2 6.2 8.6 8.6a2 2 0 0 1 0 2.8l-.8.8a2 2 0 0 1-2.8 0l-8.6-8.6a2 2 0 0 1 0-2.8l.8-.8a2 2 0 0 1 2.8 0Z" />
              <path d="M13.4 18.2 18.8 12.8" />
              <path d="M4 20h8.5" />
            </svg>
          </span>
        </button>
        <button class="clear-btn" @click="openSettings" aria-label="開啟主題設定" title="主題設定">
          <span class="btn-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
              <path d="M10.325 4.317a1.724 1.724 0 0 1 3.35 0 1.724 1.724 0 0 0 2.573 1.066 1.724 1.724 0 0 1 2.898 1.675 1.724 1.724 0 0 0 .72 2.774 1.724 1.724 0 0 1 0 3.336 1.724 1.724 0 0 0-.72 2.774 1.724 1.724 0 0 1-2.898 1.675 1.724 1.724 0 0 0-2.573 1.066 1.724 1.724 0 0 1-3.35 0 1.724 1.724 0 0 0-2.573-1.066 1.724 1.724 0 0 1-2.898-1.675 1.724 1.724 0 0 0-.72-2.774 1.724 1.724 0 0 1 0-3.336 1.724 1.724 0 0 0 .72-2.774 1.724 1.724 0 0 1 2.898-1.675 1.724 1.724 0 0 0 2.573-1.066Z" />
              <path d="M12 15.25A3.25 3.25 0 1 0 12 8.75a3.25 3.25 0 0 0 0 6.5Z" />
            </svg>
          </span>
        </button>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --board-width: min(90vw, 400px);
  --cell-size: calc((var(--board-width) - 21px - 12px) / 8); /* (gap*7 + padding*2) / 8 */
  --preview-cell-size: calc(var(--cell-size) / 2.35);
}

/* Global styles */
body {
  margin: 0;
  padding: 0;
  background-color: #2e3d64;
  font-family: 'Outfit', 'Segoe UI', system-ui, -apple-system, sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100dvh; /* use dynamic viewport height for mobile */
  touch-action: none;
  user-select: none;
  -webkit-user-select: none;
  -webkit-touch-callout: none;
  overscroll-behavior: none;
  color: white;
  overflow: hidden;
  width: 100vw;
}

#app {
  width: 100%;
  display: flex;
  justify-content: center;
  touch-action: none;
  user-select: none;
  -webkit-user-select: none;
}

.app-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 100%;
  max-width: 500px;
  margin: 0 auto;
}

.paint-hint-backdrop {
  position: fixed;
  inset: 0;
  z-index: 13000;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
  background: rgba(7, 12, 24, 0.55);
  backdrop-filter: blur(12px);
}

.paint-hint-card {
  position: relative;
  width: min(92vw, 360px);
  padding: 24px;
  border-radius: 28px;
  background:
    linear-gradient(180deg, rgba(58, 74, 122, 0.98), rgba(39, 52, 92, 0.98));
  box-shadow:
    0 30px 70px rgba(0, 0, 0, 0.38),
    inset 0 1px 0 rgba(255, 255, 255, 0.12);
}

.paint-hint-close {
  position: absolute;
  top: 14px;
  right: 14px;
  width: 34px;
  height: 34px;
  border: 1px solid rgba(255, 255, 255, 0.14);
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.08);
  color: rgba(255, 255, 255, 0.88);
  font-size: 22px;
  line-height: 1;
  cursor: pointer;
}

.paint-hint-illustration {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 148px;
  margin-bottom: 18px;
  border-radius: 22px;
  background: rgba(255, 255, 255, 0.05);
}

.hint-grid {
  display: grid;
  grid-template-columns: repeat(3, 28px);
  gap: 6px;
  padding: 12px;
  border-radius: 18px;
  background: rgba(18, 28, 57, 0.72);
}

.hint-cell {
  width: 28px;
  height: 28px;
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.08);
}

.hint-cell.is-active {
  background: linear-gradient(180deg, #ffe29a, #ffb7e1);
  box-shadow:
    inset 0 -3px 0 rgba(0, 0, 0, 0.12),
    inset 0 1px 0 rgba(255, 255, 255, 0.5);
}

.hint-finger {
  position: absolute;
  right: 44px;
  bottom: 26px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
}

.hint-finger-dot {
  width: 18px;
  height: 18px;
  border-radius: 999px;
  background: #ffffff;
  box-shadow: 0 0 0 6px rgba(255, 255, 255, 0.18);
}

.hint-finger-line {
  width: 4px;
  height: 34px;
  border-radius: 999px;
  background: linear-gradient(180deg, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.1));
}

.paint-hint-copy h3 {
  margin: 0;
  font-size: 24px;
}

.paint-hint-copy p {
  margin: 8px 0 0;
  color: rgba(255, 255, 255, 0.8);
  line-height: 1.5;
}

.paint-hint-confirm {
  width: 100%;
  margin-top: 18px;
  border: 0;
  border-radius: 999px;
  padding: 12px 18px;
  background: rgba(255, 255, 255, 0.14);
  color: white;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
}

.header {
  margin-bottom: 10px;
  text-align: center;
}

.score {
  font-size: 42px;
  font-weight: 700;
  letter-spacing: 2px;
  opacity: 0.9;
  text-shadow: 0 0 20px rgba(255, 255, 255, 0.2);
  font-variant-numeric: tabular-nums;
  font-feature-settings: 'tnum';
  min-width: 7ch;
}

.settings-backdrop {
  position: fixed;
  inset: 0;
  z-index: 12500;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
  background: rgba(7, 12, 24, 0.58);
  backdrop-filter: blur(12px);
}

.settings-modal {
  position: relative;
  width: min(92vw, 520px);
  padding: 28px;
  border-radius: 28px;
  background: linear-gradient(180deg, rgba(45, 60, 98, 0.97), rgba(28, 38, 67, 0.98));
  box-shadow:
    0 30px 80px rgba(0, 0, 0, 0.42),
    inset 0 1px 0 rgba(255, 255, 255, 0.1);
}

.settings-close {
  position: absolute;
  top: 14px;
  right: 14px;
  width: 36px;
  height: 36px;
  border: 1px solid rgba(255, 255, 255, 0.14);
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.08);
  color: rgba(255, 255, 255, 0.88);
  font-size: 22px;
  line-height: 1;
  cursor: pointer;
}

.settings-header h3 {
  margin: 0;
  font-size: 28px;
}

.settings-header p {
  margin: 8px 0 0;
  color: rgba(255, 255, 255, 0.74);
  line-height: 1.5;
}

.theme-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 14px;
  margin-top: 22px;
}

.theme-card {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 12px;
  padding: 16px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 22px;
  background: rgba(255, 255, 255, 0.06);
  color: white;
  cursor: pointer;
  text-align: left;
}

.theme-card.is-selected {
  border-color: rgba(255, 255, 255, 0.42);
  background: rgba(255, 255, 255, 0.14);
  box-shadow: 0 0 0 1px rgba(255, 255, 255, 0.12);
}

.theme-card strong {
  font-size: 15px;
}

.theme-card span {
  color: rgba(255, 255, 255, 0.72);
  font-size: 12px;
  line-height: 1.45;
}

.theme-swatches {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

.theme-swatch {
  width: 18px;
  height: 18px;
  border-radius: 999px;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.45);
}

.content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  width: 100%;
  padding-bottom: 24px;
}

/* Board Styling */
.game-board {
  display: grid;
  grid-template-columns: repeat(8, 1fr);
  grid-template-rows: repeat(8, 1fr);
  gap: 3px;
  background-color: #1a2236;
  padding: 6px;
  border-radius: 8px;
  box-shadow: 
    0 25px 60px rgba(0, 0, 0, 0.6),
    0 0 0 1px rgba(255, 255, 255, 0.08);
  width: min(90vw, 400px);
  aspect-ratio: 1 / 1;
}

.grid-cell {
  position: relative;
  background-color: #242c44;
  border-radius: 4px;
  transition: background-color 0.14s ease, box-shadow 0.14s ease, transform 0.14s ease, opacity 0.14s ease;
  overflow: hidden;
}

.cell-inner {
  width: 100%;
  height: 100%;
  border-radius: inherit;
}

.grid-cell.is-filled {
  background-color: #ffffff;
  box-shadow: 
    inset 0 -4px 0 rgba(0, 0, 0, 0.15),
    inset 0 2px 0 rgba(255, 255, 255, 0.9),
    0 4px 8px rgba(0, 0, 0, 0.3);
  transform: translateY(-1px);
}

.grid-cell.is-preview {
  background-color: rgba(255, 255, 255, 0.15);
  box-shadow: inset 0 0 10px rgba(255, 255, 255, 0.1);
}

.grid-cell.is-clearing {
  background-color: #242c44;
  box-shadow: none;
  transform: none;
  z-index: 10;
  overflow: visible;
}

.grid-cell.is-clearing .cell-inner {
  background:
    linear-gradient(
      135deg,
      color-mix(in srgb, var(--clearing-color, #ffd7e5) 78%, white 22%) 0%,
      var(--clearing-color, #ffd7e5) 55%,
      color-mix(in srgb, var(--clearing-color, #ffd7e5) 74%, #ffffff 26%) 100%
    );
  background-size: 240% 240%;
  box-shadow:
    0 0 12px color-mix(in srgb, var(--clearing-color, #ffd7e5) 78%, white 22%),
    0 0 20px color-mix(in srgb, var(--clearing-color, #ffd7e5) 58%, white 42%),
    0 0 28px color-mix(in srgb, var(--clearing-color, #ffd7e5) 42%, white 58%);
  animation:
    clearing-charge 0.16s ease-out forwards,
    clearing-block 0.46s cubic-bezier(0.22, 1, 0.36, 1) forwards,
    clearing-rainbow 0.46s linear forwards;
  transform-origin: center;
}

.grid-cell.is-clearing::after {
  content: '';
  position: absolute;
  inset: -10px;
  border-radius: 16px;
  background:
    radial-gradient(circle, color-mix(in srgb, var(--clearing-color, #ffd7e5) 70%, white 30%) 0%, transparent 68%);
  opacity: 0;
  transform: scale(0.5);
  animation: clearing-burst 0.46s ease-out forwards;
  pointer-events: none;
}

@keyframes clearing-block {
  0% {
    opacity: 1;
    transform: scale(1);
    filter: saturate(1) brightness(1);
  }
  35% {
    opacity: 1;
    transform: scale(1.16) rotate(2deg);
    filter: saturate(1.28) brightness(1.1);
  }
  65% {
    opacity: 1;
    transform: scale(0.96) rotate(-2deg);
    filter: saturate(1.4) brightness(1.18);
  }
  100% {
    opacity: 0;
    transform: scale(1.35) rotate(8deg);
    filter: saturate(1.6) brightness(1.28);
  }
}

@keyframes clearing-charge {
  0% {
    box-shadow:
      0 0 0 color-mix(in srgb, var(--clearing-color, #ffd7e5) 0%, white 100%);
  }
  100% {
    box-shadow:
      0 0 14px color-mix(in srgb, var(--clearing-color, #ffd7e5) 88%, white 12%),
      0 0 26px color-mix(in srgb, var(--clearing-color, #ffd7e5) 62%, white 38%),
      0 0 38px color-mix(in srgb, var(--clearing-color, #ffd7e5) 40%, white 60%);
  }
}

@keyframes clearing-rainbow {
  0% {
    background-position: 0% 50%;
    border-radius: 4px;
  }
  35% {
    background-position: 50% 50%;
    border-radius: 10px;
  }
  70% {
    background-position: 100% 50%;
    border-radius: 14px;
  }
  100% {
    background-position: 100% 100%;
    border-radius: 16px;
  }
}

@keyframes clearing-burst {
  0% {
    opacity: 0;
    transform: scale(0.5);
  }
  38% {
    opacity: 0.72;
    transform: scale(1.1);
  }
  100% {
    opacity: 0;
    transform: scale(1.9);
  }
}

/* Piece Shelf Styling */
.pieces-shelf {
  display: flex;
  justify-content: center;
  align-items: flex-start;
  gap: 20px;
  width: 100%;
  min-height: calc(var(--preview-cell-size) * 5 + 55px);
  pointer-events: none;
}

.piece-slot {
  width: calc(var(--preview-cell-size) * 5 + 28px);
  min-height: calc(var(--preview-cell-size) * 5 + 55px);
  display: flex;
  justify-content: center;
  align-items: flex-start;
  contain: layout paint;
}

.piece-slot-inner {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
  width: 100%;
}

.piece-preview-area {
  width: 100%;
  height: calc(var(--preview-cell-size) * 5 + 12px);
  display: flex;
  align-items: center;
  justify-content: center;
  pointer-events: auto;
  cursor: grab;
}

.piece-container {
  display: flex;
  flex-direction: column;
  gap: 3px;
  cursor: grab;
  pointer-events: auto;
}

.piece-config-btn {
  pointer-events: auto;
  min-width: 72px;
  padding: 6px 10px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.12);
  border: 1px solid rgba(255, 255, 255, 0.14);
  color: rgba(255, 255, 255, 0.84);
  font-size: 11px;
  line-height: 1;
  white-space: nowrap;
  cursor: pointer;
  transition: background-color 0.18s ease, transform 0.18s ease, border-color 0.18s ease;
}

.piece-config-btn:hover {
  background: rgba(255, 255, 255, 0.18);
  border-color: rgba(255, 255, 255, 0.24);
  transform: translateY(-1px);
}

.pieces-shelf.is-dragging .piece-container {
  transition: none;
}

.piece-row {
  display: flex;
  gap: 3px;
}

.piece-placeholder {
  pointer-events: none;
}

.shape-picker-backdrop {
  position: fixed;
  inset: 0;
  z-index: 12000;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
  background: rgba(9, 14, 28, 0.55);
  backdrop-filter: blur(10px);
}

.shape-picker-modal {
  position: relative;
  width: min(92vw, 720px);
  max-height: min(82vh, 760px);
  padding: 30px;
  border-radius: 28px;
  background:
    linear-gradient(180deg, rgba(45, 60, 98, 0.96), rgba(28, 38, 67, 0.98));
  box-shadow:
    0 30px 80px rgba(0, 0, 0, 0.45),
    inset 0 1px 0 rgba(255, 255, 255, 0.1);
}

.shape-picker-scroll {
  max-height: calc(min(82vh, 760px) - 60px);
  overflow: auto;
  padding-right: 4px;
}

.shape-picker-close-icon {
  position: absolute;
  top: 16px;
  right: 16px;
  width: 38px;
  height: 38px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border: 1px solid rgba(255, 255, 255, 0.14);
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.08);
  color: rgba(255, 255, 255, 0.88);
  font-size: 24px;
  line-height: 1;
  cursor: pointer;
  transition: background-color 0.18s ease, border-color 0.18s ease, transform 0.18s ease;
}

.shape-picker-close-icon:hover {
  background: rgba(255, 255, 255, 0.14);
  border-color: rgba(255, 255, 255, 0.24);
  transform: scale(1.04);
}

.shape-picker-header h3 {
  margin: 0;
  font-size: 28px;
}

.shape-picker-header p {
  margin: 8px 0 0;
  color: rgba(255, 255, 255, 0.72);
  font-size: 14px;
}

.shape-picker-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(152px, 1fr));
  gap: 12px;
  margin-top: 20px;
}

.shape-option {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 14px;
  min-height: 148px;
  padding: 14px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.06);
  color: white;
  cursor: pointer;
  transition: transform 0.18s ease, border-color 0.18s ease, background-color 0.18s ease;
}

.shape-option:hover {
  transform: translateY(-2px);
  border-color: rgba(255, 255, 255, 0.24);
  background: rgba(255, 255, 255, 0.1);
}

.shape-option.is-selected {
  border-color: rgba(255, 255, 255, 0.46);
  background: rgba(255, 255, 255, 0.14);
  box-shadow: 0 0 0 1px rgba(255, 255, 255, 0.12);
}

.shape-option-preview {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  min-height: 56px;
  justify-content: center;
  width: 100%;
}

.shape-option-row {
  display: flex;
  gap: 4px;
}

.shape-option-cell {
  width: 16px;
  height: 16px;
  border-radius: 4px;
  background: rgba(255, 255, 255, 0.06);
}

.shape-option-cell.is-active {
  box-shadow:
    inset 0 -2px 0 rgba(0, 0, 0, 0.14),
    inset 0 1px 0 rgba(255, 255, 255, 0.5);
}

.shape-option-random {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 52px;
  height: 52px;
  border-radius: 16px;
  background: linear-gradient(135deg, #ffd7e5, #ffe6b8, #cdefff, #ddd7ff);
  color: #26304f;
  font-size: 32px;
  font-weight: 700;
}

.shape-option-text {
  display: flex;
  flex-direction: column;
  gap: 6px;
  text-align: left;
  margin-top: auto;
  width: 100%;
}

.shape-option-text strong {
  font-size: 14px;
  font-weight: 700;
}

.shape-option-text span {
  color: rgba(255, 255, 255, 0.72);
  font-size: 12px;
  line-height: 1.45;
}

@media (max-width: 640px) {
  .settings-modal {
    padding: 22px;
    border-radius: 24px;
  }

  .theme-grid {
    grid-template-columns: 1fr;
  }

  .paint-hint-backdrop {
    padding: 18px;
  }

  .paint-hint-card {
    padding: 20px;
    border-radius: 24px;
  }

  .paint-hint-illustration {
    min-height: 132px;
  }

  .shape-picker-backdrop {
    padding: 16px;
  }

  .shape-picker-modal {
    width: min(94vw, 560px);
    padding: 22px;
    border-radius: 22px;
  }

  .shape-picker-close-icon {
    top: 12px;
    right: 12px;
    width: 34px;
    height: 34px;
    font-size: 22px;
  }

  .shape-picker-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 10px;
  }

  .shape-option {
    min-height: 138px;
    padding: 12px;
  }
}

.piece-cell {
  width: var(--preview-cell-size);
  height: var(--preview-cell-size);
  border-radius: 4px;
}

.piece-cell.invisible {
  visibility: hidden;
}

.piece-cell.is-active {
  box-shadow: 
    inset 0 -3px 0 rgba(0, 0, 0, 0.15),
    inset 0 1.5px 0 rgba(255, 255, 255, 0.6);
}

/* Dragging Overlay */
.dragged-overlay {
  position: fixed;
  display: flex;
  flex-direction: column;
  gap: 3px;
  opacity: 1;
  visibility: visible;
  pointer-events: none;
  transition: none;
  transform-origin: top left;
  filter: drop-shadow(0 12px 24px rgba(0, 0, 0, 0.25));
}

.dragged-overlay:hover {
  transform: none;
}

.drag-overlay-row {
  display: flex;
  gap: 3px;
}

.drag-overlay-cell {
  width: var(--cell-size);
  height: var(--cell-size);
  border-radius: 4px;
}

.drag-overlay-cell.is-empty {
  visibility: hidden;
}

.drag-overlay-cell.is-active {
  box-shadow:
    inset 0 -3px 0 rgba(0, 0, 0, 0.15),
    inset 0 1.5px 0 rgba(255, 255, 255, 0.6);
}

/* Controls & Buttons */
.controls {
  margin-top: 0;
  display: flex;
  gap: 12px;
  width: 100%;
  justify-content: center;
}

.clear-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  position: relative;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
  width: 56px;
  height: 56px;
  padding: 0;
  border-radius: 18px;
  color: rgba(255, 255, 255, 0.6);
  cursor: pointer;
  backdrop-filter: blur(12px);
  transition: all 0.3s ease;
}

.clear-btn:hover {
  background: rgba(255, 255, 255, 0.1);
  color: white;
}

.clear-btn:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}

.btn-icon {
  width: 22px;
  height: 22px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  opacity: 0.9;
}

.btn-icon svg {
  width: 100%;
  height: 100%;
}

.btn-text {
  line-height: 1;
}

.btn-badge {
  position: absolute;
  right: -6px;
  top: -6px;
  min-width: 20px;
  height: 20px;
  padding: 0 5px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border-radius: 999px;
  background: linear-gradient(180deg, #ffd86b, #ffb86c);
  color: #26304f;
  font-size: 11px;
  font-weight: 700;
  line-height: 1;
  box-shadow: 0 6px 12px rgba(0, 0, 0, 0.2);
}

@media (max-width: 640px) {
  .controls {
    gap: 10px;
    padding: 0 28px;
  }

  .clear-btn {
    width: 52px;
    height: 52px;
  }

  .btn-icon {
    width: 20px;
    height: 20px;
  }

  .btn-badge {
    right: -4px;
    top: -4px;
  }
}
</style>
