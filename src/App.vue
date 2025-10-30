<template>
  <div class="app-container">
    <!-- Header -->
    <header class="app-header">
      <div class="header-left">
        <div class="logo">
          <i class="fas fa-flag"></i>
          <span>锦旗设计工具</span>
        </div>
      </div>
      <div class="header-center">
        <button class="header-btn" @click="undo" :disabled="!canUndo">
          <i class="fas fa-undo"></i>
        </button>
        <button class="header-btn" @click="redo" :disabled="!canRedo">
          <i class="fas fa-redo"></i>
        </button>
      </div>
      <div class="header-right">
        <button class="btn-primary" @click="saveAsImage">
          <i class="fas fa-download"></i>
          下载
        </button>
      </div>
    </header>

    <!-- Main Content -->
    <div class="main-content">
      <!-- Left Sidebar - Templates -->
      <aside class="left-sidebar">
        <div class="sidebar-tabs">
          <div 
            class="tab-item" 
            :class="{ active: activeTab === 'templates' }"
            @click="activeTab = 'templates'"
          >
            <i class="fas fa-th-large"></i>
            <span>产品</span>
          </div>
          <div 
            class="tab-item" 
            :class="{ active: activeTab === 'add' }"
            @click="activeTab = 'add'"
          >
            <i class="fas fa-plus"></i>
            <span>添加</span>
          </div>
        </div>

        <div class="sidebar-content">
          <!-- Templates Tab -->
          <div v-if="activeTab === 'templates'" class="templates-panel">
            <div class="search-box">
              <input type="text" placeholder="搜索模板..." v-model="searchQuery">
              <i class="fas fa-search"></i>
            </div>
            <div class="templates-grid">
              <div 
                v-for="template in filteredTemplates" 
                :key="template.id"
                class="template-item"
                @click="loadTemplate(template)"
              >
                <div class="template-preview" :style="{ backgroundColor: template.color }">
                  <!-- Simple banner preview -->
                  <div class="preview-simple">
                    <div class="preview-text-simple">赠<br>锦旗<br>敬赠</div>
                  </div>
                  <div class="template-name">{{ template.name }}</div>
                </div>
              </div>
            </div>
          </div>

          <!-- Add Tab -->
          <div v-if="activeTab === 'add'" class="add-panel">
            <button class="add-btn" @click="addText">
              <i class="fas fa-font"></i>
              添加文字
            </button>
            <button class="add-btn" @click="addImage">
              <i class="fas fa-image"></i>
              添加图片
            </button>
            <button class="add-btn" @click="addRect">
              <i class="fas fa-square"></i>
              添加矩形
            </button>
            <button class="add-btn" @click="addCircle">
              <i class="fas fa-circle"></i>
              添加圆形
            </button>
          </div>
        </div>
      </aside>

      <!-- Canvas Area -->
      <div class="canvas-container">
        <div class="canvas-wrapper">
          <canvas id="canvas"></canvas>
        </div>
      </div>

      <!-- Right Sidebar - Properties -->
      <aside class="right-sidebar">
        <div class="properties-panel">
          <h3 class="panel-title">设置</h3>

          <!-- Canvas Size -->
          <div class="property-section">
            <h4 class="section-title">画布尺寸</h4>
            <div class="size-inputs">
              <div class="input-group">
                <label>宽度</label>
                <input 
                  type="number" 
                  v-model.number="canvasWidth" 
                  @change="updateCanvasSize"
                  min="100"
                >
              </div>
              <div class="input-group">
                <label>高度</label>
                <input 
                  type="number" 
                  v-model.number="canvasHeight" 
                  @change="updateCanvasSize"
                  min="100"
                >
              </div>
            </div>
          </div>

          <!-- Background Color -->
          <div class="property-section">
            <h4 class="section-title">背景颜色</h4>
            <div class="color-picker">
              <input 
                type="color" 
                v-model="backgroundColor" 
                @change="updateBackgroundColor"
              >
              <span>{{ backgroundColor }}</span>
            </div>
          </div>

          <!-- Decoration Style -->
          <div class="property-section">
            <h4 class="section-title">产品款式</h4>
            <div class="style-options">
              <label class="radio-option">
                <input 
                  type="radio" 
                  value="simple" 
                  v-model="decorationStyle"
                  @change="reloadDecorations"
                >
                <span>单层三面龙须款</span>
              </label>
              <label class="radio-option">
                <input 
                  type="radio" 
                  value="double" 
                  v-model="decorationStyle"
                  @change="reloadDecorations"
                >
                <span>双层三面龙须款</span>
              </label>
              <label class="radio-option">
                <input 
                  type="radio" 
                  value="luxury" 
                  v-model="decorationStyle"
                  @change="reloadDecorations"
                >
                <span>豪华四面龙须款</span>
              </label>
            </div>
            <div class="checkbox-option">
              <label>
                <input 
                  type="checkbox" 
                  v-model="showDecorations"
                  @change="reloadDecorations"
                >
                <span>显示装饰元素</span>
              </label>
            </div>
          </div>

          <!-- Banner Content -->
          <div class="property-section">
            <h4 class="section-title">抬头设置</h4>
            <textarea 
              v-model="headerText" 
              @input="updateHeaderText"
              placeholder="赠:刘老师"
              rows="2"
            ></textarea>
          </div>

          <div class="property-section">
            <h4 class="section-title">赠言赠语设置</h4>
            <textarea 
              v-model="messageText" 
              @input="updateMessageText"
              placeholder="创千秋基业 站三尺讲台"
              rows="3"
            ></textarea>
          </div>

          <div class="property-section">
            <h4 class="section-title">落款单位设置</h4>
            <textarea 
              v-model="footerText" 
              @input="updateFooterText"
              placeholder="学生李明敬赠"
              rows="2"
            ></textarea>
          </div>

          <div class="property-section">
            <h4 class="section-title">落款日期</h4>
            <input 
              type="date" 
              v-model="dateText" 
              @change="updateDateText"
            >
          </div>

          <!-- Object Properties (when object is selected) -->
          <div v-if="selectedObject" class="property-section">
            <h4 class="section-title">对象属性</h4>
            
            <div class="input-group" v-if="selectedObject.type === 'textbox' || selectedObject.type === 'i-text'">
              <label>字体大小</label>
              <input 
                type="number" 
                :value="selectedObject.fontSize" 
                @input="updateObjectProperty('fontSize', $event.target.value)"
                min="8"
                max="200"
              >
            </div>

            <div class="input-group" v-if="selectedObject.type === 'textbox' || selectedObject.type === 'i-text'">
              <label>字体颜色</label>
              <input 
                type="color" 
                :value="selectedObject.fill" 
                @input="updateObjectProperty('fill', $event.target.value)"
              >
            </div>

            <div class="input-group">
              <label>透明度</label>
              <input 
                type="range" 
                :value="selectedObject.opacity" 
                @input="updateObjectProperty('opacity', $event.target.value)"
                min="0"
                max="1"
                step="0.1"
              >
            </div>

            <button class="delete-btn" @click="deleteSelected">
              <i class="fas fa-trash"></i>
              删除对象
            </button>
          </div>
        </div>
      </aside>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed, watch } from 'vue'
import { fabric } from 'fabric'

// Canvas and Fabric.js instance
let canvas = null
const canvasWidth = ref(600)
const canvasHeight = ref(800)
const backgroundColor = ref('#dc143c')

// UI State
const activeTab = ref('templates')
const searchQuery = ref('')
const selectedObject = ref(null)

// History for undo/redo
const history = ref([])
const historyStep = ref(0)

// Banner content
const headerText = ref('赠:刘老师')
const messageText = ref('创千秋基业\n站三尺讲台')
const footerText = ref('学生李明敬赠')
const dateText = ref(new Date().toISOString().split('T')[0])

// Decoration options
const showDecorations = ref(true)
const decorationStyle = ref('luxury') // 'simple', 'double', 'luxury'

// Templates
const templates = ref([
  { id: 1, name: '超大号锦旗（90X150）-豪华四面龙须款', width: 600, height: 1000, color: '#dc143c', style: 'luxury' },
  { id: 2, name: '大号锦旗（80X120）-豪华四面龙须款', width: 600, height: 900, color: '#dc143c', style: 'luxury' },
  { id: 3, name: '中号锦旗（70X110）-豪华四面龙须款', width: 560, height: 880, color: '#dc143c', style: 'luxury' },
  { id: 4, name: '中小号锦旗（60x90）-豪华四面龙须款', width: 480, height: 720, color: '#dc143c', style: 'luxury' },
  { id: 5, name: '小号锦旗（40X60）-豪华四面龙须款', width: 400, height: 600, color: '#dc143c', style: 'luxury' },
  { id: 6, name: '大号锦旗（80X120）-双层三面龙须款', width: 600, height: 900, color: '#dc143c', style: 'double' },
  { id: 7, name: '大号锦旗（80X120）-单层三面龙须款', width: 600, height: 900, color: '#dc143c', style: 'simple' },
  { id: 8, name: '暗红色锦旗', width: 600, height: 800, color: '#8b0000', style: 'luxury' },
])

const filteredTemplates = computed(() => {
  if (!searchQuery.value) return templates.value
  return templates.value.filter(t => 
    t.name.toLowerCase().includes(searchQuery.value.toLowerCase())
  )
})

const canUndo = computed(() => historyStep.value > 0)
const canRedo = computed(() => historyStep.value < history.value.length - 1)

// Initialize canvas
onMounted(() => {
  canvas = new fabric.Canvas('canvas', {
    width: canvasWidth.value,
    height: canvasHeight.value,
    backgroundColor: backgroundColor.value,
  })

  // Add selection event listeners
  canvas.on('selection:created', handleSelection)
  canvas.on('selection:updated', handleSelection)
  canvas.on('selection:cleared', () => {
    selectedObject.value = null
  })

  // Track changes for undo/redo
  canvas.on('object:modified', saveState)
  canvas.on('object:added', saveState)
  canvas.on('object:removed', saveState)

  // Initialize with default banner
  initializeDefaultBanner()
  saveState()
})

function initializeDefaultBanner() {
  // Add decorations if enabled
  if (showDecorations.value) {
    addBannerDecorations()
  }

  // Calculate positions based on canvas size
  const topMargin = canvasHeight.value * 0.15
  const bottomMargin = canvasHeight.value * 0.15
  
  // Add header text
  const header = new fabric.Textbox(headerText.value, {
    left: canvasWidth.value / 2,
    top: topMargin,
    fontSize: Math.min(40, canvasWidth.value * 0.06),
    fill: '#ffd700',
    fontWeight: 'bold',
    textAlign: 'center',
    originX: 'center',
    originY: 'top',
  })
  canvas.add(header)

  // Add message text
  const message = new fabric.Textbox(messageText.value, {
    left: canvasWidth.value / 2,
    top: canvasHeight.value / 2,
    fontSize: Math.min(60, canvasWidth.value * 0.09),
    fill: '#ffd700',
    fontWeight: 'bold',
    textAlign: 'center',
    originX: 'center',
    originY: 'center',
    width: canvasWidth.value * 0.8,
  })
  canvas.add(message)

  // Add footer text
  const footer = new fabric.Textbox(footerText.value, {
    left: canvasWidth.value / 2,
    top: canvasHeight.value - bottomMargin - 80,
    fontSize: Math.min(35, canvasWidth.value * 0.055),
    fill: '#ffd700',
    fontWeight: 'bold',
    textAlign: 'center',
    originX: 'center',
    originY: 'top',
  })
  canvas.add(footer)

  // Add date text
  const date = new fabric.Textbox(formatDate(dateText.value), {
    left: canvasWidth.value / 2,
    top: canvasHeight.value - bottomMargin - 30,
    fontSize: Math.min(30, canvasWidth.value * 0.048),
    fill: '#ffd700',
    fontWeight: 'bold',
    textAlign: 'center',
    originX: 'center',
    originY: 'top',
  })
  canvas.add(date)

  canvas.renderAll()
}

function addBannerDecorations() {
  const style = decorationStyle.value
  
  // Add top decoration
  fabric.Image.fromURL('/decorations/banner-top-decoration.png', (img) => {
    const scale = canvasWidth.value / img.width
    img.set({
      left: canvasWidth.value / 2,
      top: 0,
      originX: 'center',
      originY: 'top',
      scaleX: scale,
      scaleY: scale,
      selectable: false,
      evented: false,
    })
    canvas.add(img)
    canvas.sendToBack(img)
  })

  // Add bottom decoration
  fabric.Image.fromURL('/decorations/banner-bottom-decoration.png', (img) => {
    const scale = canvasWidth.value / img.width
    img.set({
      left: canvasWidth.value / 2,
      top: canvasHeight.value,
      originX: 'center',
      originY: 'bottom',
      scaleX: scale,
      scaleY: scale,
      selectable: false,
      evented: false,
    })
    canvas.add(img)
    canvas.sendToBack(img)
  })

  // Add left and right tassels for luxury style
  if (style === 'luxury') {
    // Left tassel
    fabric.Image.fromURL('/decorations/tassel-left.png', (img) => {
      const scale = (canvasHeight.value * 0.6) / img.height
      img.set({
        left: 0,
        top: canvasHeight.value / 2,
        originX: 'left',
        originY: 'center',
        scaleX: scale,
        scaleY: scale,
        selectable: false,
        evented: false,
      })
      canvas.add(img)
      canvas.sendToBack(img)
    })

    // Right tassel
    fabric.Image.fromURL('/decorations/tassel-right.png', (img) => {
      const scale = (canvasHeight.value * 0.6) / img.height
      img.set({
        left: canvasWidth.value,
        top: canvasHeight.value / 2,
        originX: 'right',
        originY: 'center',
        scaleX: scale,
        scaleY: scale,
        selectable: false,
        evented: false,
      })
      canvas.add(img)
      canvas.sendToBack(img)
    })
  }
}

function formatDate(dateStr) {
  const date = new Date(dateStr)
  const year = date.getFullYear()
  const month = String(date.getMonth() + 1).padStart(2, '0')
  const day = String(date.getDate()).padStart(2, '0')
  return `${year}年${month}月${day}日`
}

function handleSelection(e) {
  selectedObject.value = e.selected[0]
}

function updateCanvasSize() {
  canvas.setWidth(canvasWidth.value)
  canvas.setHeight(canvasHeight.value)
  canvas.renderAll()
  saveState()
}

function updateBackgroundColor() {
  canvas.setBackgroundColor(backgroundColor.value, canvas.renderAll.bind(canvas))
  saveState()
}

function reloadDecorations() {
  // Remove all decoration images (non-selectable objects)
  const objects = canvas.getObjects()
  const decorations = objects.filter(obj => obj.selectable === false && obj.evented === false)
  decorations.forEach(obj => canvas.remove(obj))
  
  // Re-add decorations if enabled
  if (showDecorations.value) {
    addBannerDecorations()
  }
  
  canvas.renderAll()
  saveState()
}

function updateHeaderText() {
  const objects = canvas.getObjects()
  if (objects.length > 0 && objects[0].type === 'textbox') {
    objects[0].set('text', headerText.value)
    canvas.renderAll()
  }
}

function updateMessageText() {
  const objects = canvas.getObjects()
  if (objects.length > 1 && objects[1].type === 'textbox') {
    objects[1].set('text', messageText.value)
    canvas.renderAll()
  }
}

function updateFooterText() {
  const objects = canvas.getObjects()
  if (objects.length > 2 && objects[2].type === 'textbox') {
    objects[2].set('text', footerText.value)
    canvas.renderAll()
  }
}

function updateDateText() {
  const objects = canvas.getObjects()
  if (objects.length > 3 && objects[3].type === 'textbox') {
    objects[3].set('text', formatDate(dateText.value))
    canvas.renderAll()
  }
}

function loadTemplate(template) {
  canvasWidth.value = template.width
  canvasHeight.value = template.height
  backgroundColor.value = template.color
  decorationStyle.value = template.style || 'luxury'
  
  canvas.clear()
  canvas.setWidth(template.width)
  canvas.setHeight(template.height)
  canvas.setBackgroundColor(template.color, canvas.renderAll.bind(canvas))
  
  initializeDefaultBanner()
  saveState()
}

function addText() {
  const text = new fabric.Textbox('双击编辑文字', {
    left: canvasWidth.value / 2,
    top: canvasHeight.value / 2,
    fontSize: 40,
    fill: '#ffd700',
    fontWeight: 'bold',
    textAlign: 'center',
    originX: 'center',
    originY: 'center',
  })
  canvas.add(text)
  canvas.setActiveObject(text)
  canvas.renderAll()
}

function addImage() {
  const input = document.createElement('input')
  input.type = 'file'
  input.accept = 'image/*'
  input.onchange = (e) => {
    const file = e.target.files[0]
    const reader = new FileReader()
    reader.onload = (event) => {
      fabric.Image.fromURL(event.target.result, (img) => {
        img.scaleToWidth(200)
        img.set({
          left: canvasWidth.value / 2,
          top: canvasHeight.value / 2,
          originX: 'center',
          originY: 'center',
        })
        canvas.add(img)
        canvas.setActiveObject(img)
        canvas.renderAll()
      })
    }
    reader.readAsDataURL(file)
  }
  input.click()
}

function addRect() {
  const rect = new fabric.Rect({
    left: canvasWidth.value / 2,
    top: canvasHeight.value / 2,
    width: 200,
    height: 100,
    fill: '#ffd700',
    originX: 'center',
    originY: 'center',
  })
  canvas.add(rect)
  canvas.setActiveObject(rect)
  canvas.renderAll()
}

function addCircle() {
  const circle = new fabric.Circle({
    left: canvasWidth.value / 2,
    top: canvasHeight.value / 2,
    radius: 50,
    fill: '#ffd700',
    originX: 'center',
    originY: 'center',
  })
  canvas.add(circle)
  canvas.setActiveObject(circle)
  canvas.renderAll()
}

function updateObjectProperty(property, value) {
  if (selectedObject.value) {
    const numValue = property === 'opacity' ? parseFloat(value) : 
                     property === 'fontSize' ? parseInt(value) : value
    selectedObject.value.set(property, numValue)
    canvas.renderAll()
    saveState()
  }
}

function deleteSelected() {
  if (selectedObject.value) {
    canvas.remove(selectedObject.value)
    selectedObject.value = null
    canvas.renderAll()
  }
}

function saveState() {
  const json = JSON.stringify(canvas.toJSON())
  
  // Remove future states if we're not at the end
  if (historyStep.value < history.value.length - 1) {
    history.value = history.value.slice(0, historyStep.value + 1)
  }
  
  history.value.push(json)
  historyStep.value = history.value.length - 1
  
  // Limit history to 50 states
  if (history.value.length > 50) {
    history.value.shift()
    historyStep.value--
  }
}

function undo() {
  if (canUndo.value) {
    historyStep.value--
    loadState(history.value[historyStep.value])
  }
}

function redo() {
  if (canRedo.value) {
    historyStep.value++
    loadState(history.value[historyStep.value])
  }
}

function loadState(state) {
  canvas.loadFromJSON(state, () => {
    canvas.renderAll()
    selectedObject.value = null
  })
}

function saveAsImage() {
  const dataURL = canvas.toDataURL({
    format: 'png',
    quality: 1,
    multiplier: 2, // Higher resolution
  })
  
  const link = document.createElement('a')
  link.download = `banner-${Date.now()}.png`
  link.href = dataURL
  link.click()
}
</script>

<style scoped>
.app-container {
  width: 100%;
  height: 100vh;
  display: flex;
  flex-direction: column;
  background-color: #f5f5f5;
}

/* Header */
.app-header {
  height: 60px;
  background-color: #fff;
  border-bottom: 1px solid #e0e0e0;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 20px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.header-left, .header-center, .header-right {
  display: flex;
  align-items: center;
  gap: 10px;
}

.logo {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 20px;
  font-weight: bold;
  color: #333;
}

.logo i {
  color: #dc143c;
  font-size: 24px;
}

.header-btn {
  width: 40px;
  height: 40px;
  border-radius: 4px;
  background-color: #f5f5f5;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s;
}

.header-btn:hover:not(:disabled) {
  background-color: #e0e0e0;
}

.header-btn:disabled {
  color: #ccc;
}

.btn-primary {
  padding: 10px 20px;
  background-color: #1890ff;
  color: white;
  border-radius: 4px;
  font-size: 14px;
  font-weight: 500;
  display: flex;
  align-items: center;
  gap: 8px;
  transition: all 0.3s;
}

.btn-primary:hover {
  background-color: #40a9ff;
}

/* Main Content */
.main-content {
  flex: 1;
  display: flex;
  overflow: hidden;
}

/* Left Sidebar */
.left-sidebar {
  width: 280px;
  background-color: #fff;
  border-right: 1px solid #e0e0e0;
  display: flex;
  flex-direction: column;
}

.sidebar-tabs {
  display: flex;
  border-bottom: 1px solid #e0e0e0;
}

.tab-item {
  flex: 1;
  padding: 15px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 5px;
  cursor: pointer;
  transition: all 0.3s;
  border-bottom: 2px solid transparent;
}

.tab-item:hover {
  background-color: #f5f5f5;
}

.tab-item.active {
  color: #1890ff;
  border-bottom-color: #1890ff;
}

.tab-item i {
  font-size: 20px;
}

.tab-item span {
  font-size: 12px;
}

.sidebar-content {
  flex: 1;
  overflow-y: auto;
  padding: 15px;
}

/* Templates Panel */
.search-box {
  position: relative;
  margin-bottom: 15px;
}

.search-box input {
  width: 100%;
  padding: 10px 35px 10px 10px;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  font-size: 14px;
}

.search-box i {
  position: absolute;
  right: 10px;
  top: 50%;
  transform: translateY(-50%);
  color: #999;
}

.templates-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 10px;
}

.template-item {
  cursor: pointer;
  border-radius: 4px;
  overflow: hidden;
  transition: all 0.3s;
  border: 2px solid transparent;
}

.template-item:hover {
  border-color: #1890ff;
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.template-preview {
  aspect-ratio: 3/4;
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 8px;
  overflow: hidden;
}

.preview-simple {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
}

.preview-text-simple {
  color: #ffd700;
  font-size: 14px;
  font-weight: bold;
  text-align: center;
  line-height: 1.6;
  text-shadow: 0 1px 3px rgba(0, 0, 0, 0.5);
}

.template-name {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  background: rgba(0, 0, 0, 0.75);
  color: white;
  font-size: 9px;
  text-align: center;
  padding: 6px 3px;
  font-weight: 500;
  line-height: 1.2;
}

/* Add Panel */
.add-panel {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.add-btn {
  padding: 15px;
  background-color: #f5f5f5;
  border-radius: 4px;
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 14px;
  transition: all 0.3s;
}

.add-btn:hover {
  background-color: #e0e0e0;
}

.add-btn i {
  font-size: 18px;
  color: #1890ff;
}

/* Canvas Container */
.canvas-container {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  overflow: auto;
  background-color: #f5f5f5;
  background-image: 
    linear-gradient(45deg, #e0e0e0 25%, transparent 25%),
    linear-gradient(-45deg, #e0e0e0 25%, transparent 25%),
    linear-gradient(45deg, transparent 75%, #e0e0e0 75%),
    linear-gradient(-45deg, transparent 75%, #e0e0e0 75%);
  background-size: 20px 20px;
  background-position: 0 0, 0 10px, 10px -10px, -10px 0px;
  min-height: 0;
}

.canvas-wrapper {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  background-color: white;
  max-width: 100%;
  max-height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.canvas-wrapper canvas {
  max-width: 100%;
  max-height: calc(100vh - 140px);
  width: auto !important;
  height: auto !important;
}

/* Right Sidebar */
.right-sidebar {
  width: 320px;
  background-color: #fff;
  border-left: 1px solid #e0e0e0;
  overflow-y: auto;
}

.properties-panel {
  padding: 20px;
}

.panel-title {
  font-size: 18px;
  font-weight: bold;
  margin-bottom: 20px;
  color: #333;
}

.property-section {
  margin-bottom: 25px;
  padding-bottom: 20px;
  border-bottom: 1px solid #f0f0f0;
}

.property-section:last-child {
  border-bottom: none;
}

.section-title {
  font-size: 14px;
  font-weight: 600;
  margin-bottom: 12px;
  color: #666;
}

.size-inputs {
  display: flex;
  gap: 10px;
}

.input-group {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.input-group label {
  font-size: 12px;
  color: #999;
}

.input-group input {
  padding: 8px;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  font-size: 14px;
}

.color-picker {
  display: flex;
  align-items: center;
  gap: 10px;
}

.color-picker input[type="color"] {
  width: 50px;
  height: 35px;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  cursor: pointer;
}

.color-picker span {
  font-size: 14px;
  color: #666;
  font-family: monospace;
}

textarea {
  width: 100%;
  padding: 10px;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  font-size: 14px;
  resize: vertical;
  min-height: 60px;
}

input[type="date"] {
  width: 100%;
  padding: 8px;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  font-size: 14px;
}

input[type="range"] {
  width: 100%;
}

.delete-btn {
  width: 100%;
  padding: 10px;
  background-color: #ff4d4f;
  color: white;
  border-radius: 4px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  font-size: 14px;
  margin-top: 10px;
  transition: all 0.3s;
}

.delete-btn:hover {
  background-color: #ff7875;
}

/* Style Options */
.style-options {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-bottom: 15px;
}

.radio-option {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.3s;
}

.radio-option:hover {
  background-color: #f5f5f5;
  border-color: #1890ff;
}

.radio-option input[type="radio"] {
  cursor: pointer;
}

.radio-option span {
  font-size: 14px;
  color: #333;
}

.checkbox-option {
  margin-top: 10px;
}

.checkbox-option label {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
}

.checkbox-option input[type="checkbox"] {
  cursor: pointer;
  width: 16px;
  height: 16px;
}

.checkbox-option span {
  font-size: 14px;
  color: #666;
}
</style>
