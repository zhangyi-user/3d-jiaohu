<template>
  <div class="control-panel">
    <div class="panel-header">
      <h2>🎨 3D几何艺术展示</h2>
      <p class="subtitle">交互式立体几何图形操控工具</p>
    </div>

    <div class="panel-section">
      <h3>📦 几何体控制</h3>
      <div class="geometry-toggles">
        <div 
          v-for="(geo, key) in geometries" 
          :key="key"
          class="toggle-item"
          :class="{ active: geo.visible }"
          @click="toggleGeometry(key)"
        >
          <span class="icon">{{ getGeometryIcon(key) }}</span>
          <span class="label">{{ getGeometryName(key) }}</span>
          <div class="toggle-switch" :class="{ on: geo.visible }">
            <div class="switch-thumb"></div>
          </div>
        </div>
      </div>
    </div>

    <div class="panel-section">
      <h3>⚡ 动画控制</h3>
      <div class="slider-control">
        <div class="slider-header">
          <span class="slider-label">旋转速度</span>
          <span class="slider-value">{{ animationSpeed.toFixed(1) }}x</span>
        </div>
        <input 
          type="range" 
          min="0" 
          max="3" 
          step="0.1" 
          :value="animationSpeed"
          @input="updateSpeed($event)"
          class="speed-slider"
        />
        <div class="slider-marks">
          <span>0</span>
          <span>1.5</span>
          <span>3</span>
        </div>
      </div>
    </div>

    <div class="panel-section">
      <h3>🔄 布局模式</h3>
      <div class="layout-buttons">
        <button 
          v-for="mode in layoutModes" 
          :key="mode.value"
          class="layout-btn"
          :class="{ active: layoutMode === mode.value }"
          @click="changeLayout(mode.value)"
        >
          <span class="btn-icon">{{ mode.icon }}</span>
          <span class="btn-text">{{ mode.label }}</span>
        </button>
      </div>
    </div>

    <div class="panel-section">
      <h3>💾 导出功能</h3>
      <div class="export-buttons">
        <button class="export-btn json" @click="exportJSON">
          <span class="btn-icon">📋</span>
          <span>导出配置 (JSON)</span>
        </button>
        <button class="export-btn png" @click="exportPNG">
          <span class="btn-icon">🖼️</span>
          <span>导出截图 (PNG)</span>
        </button>
      </div>
    </div>

    <div class="panel-section" v-if="selectedObject">
      <h3>🎨 选中几何体控制</h3>
      <div class="selected-object-info">
        <p class="selected-name">{{ getGeometryName(selectedObject.name) }}</p>
      </div>
      
      <div class="control-group">
        <label class="control-label">颜色</label>
        <div class="color-picker-wrapper">
          <input 
            type="color" 
            :value="selectedObjectColor"
            @input="updateSelectedColor($event)"
            class="color-picker"
          />
          <span class="color-value">{{ selectedObjectColor }}</span>
        </div>
      </div>
      
      <div class="control-group">
        <div class="slider-header">
          <label class="control-label">缩放大小</label>
          <span class="slider-value">{{ selectedObjectScale.toFixed(2) }}x</span>
        </div>
        <input 
          type="range" 
          min="0.5" 
          max="3" 
          step="0.1" 
          :value="selectedObjectScale"
          @input="updateSelectedScale($event)"
          class="speed-slider"
        />
        <div class="slider-marks">
          <span>0.5</span>
          <span>1.0</span>
          <span>3.0</span>
        </div>
      </div>
      
      <div class="control-group">
        <label class="control-label">材质类型</label>
        <div class="material-buttons">
          <button 
            v-for="mat in materialTypes" 
            :key="mat.value"
            class="material-btn"
            :class="{ active: selectedObjectMaterialType === mat.value }"
            @click="updateSelectedMaterial(mat.value)"
          >
            <span class="btn-icon">{{ mat.icon }}</span>
            <span class="btn-text">{{ mat.label }}</span>
          </button>
        </div>
      </div>
    </div>

    <div class="panel-section tips">
      <h3>💡 使用提示</h3>
      <ul>
        <li>🖱️ 左键拖动：旋转视角</li>
        <li>🔍 滚轮滚动：缩放视图</li>
        <li>👆 点击几何体：选中高亮</li>
        <li>🔄 右键拖动：平移画面</li>
      </ul>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue';
import * as THREE from 'three';

const props = defineProps<{
  geometries: {
    cube: { visible: boolean };
    sphere: { visible: boolean };
    torusKnot: { visible: boolean };
    cylinder: { visible: boolean };
    cone: { visible: boolean };
  };
  animationSpeed: number;
  layoutMode: string;
  selectedObject: THREE.Mesh | null;
  selectedObjectScale: number;
  selectedObjectColor: string;
  selectedObjectMaterialType: string;
}>();

const emit = defineEmits<{
  toggleGeometry: [type: string];
  updateSpeed: [speed: number];
  changeLayout: [mode: string];
  exportJSON: [];
  exportPNG: [];
  updateSelectedColor: [color: string];
  updateSelectedScale: [scale: number];
  updateSelectedMaterial: [type: string];
}>();

const layoutModes = computed(() => [
  { value: 'symmetric', label: '中心对称', icon: '⭕' },
  { value: 'linear', label: '线性排列', icon: '➡️' },
  { value: 'random', label: '随机散落', icon: '🎲' }
]);

const materialTypes = computed(() => [
  { value: 'standard', label: '标准', icon: '⚪' },
  { value: 'metal', label: '金属', icon: '🔘' },
  { value: 'rough', label: '粗糙', icon: '🪨' },
  { value: 'glow', label: '发光', icon: '✨' },
  { value: 'transparent', label: '半透明', icon: '💎' }
]);

const getGeometryIcon = (key: string) => {
  const icons: Record<string, string> = {
    cube: '🟧',
    sphere: '🔵',
    torusKnot: '🟣',
    cylinder: '🟩',
    cone: '🔺'
  };
  return icons[key] || '📦';
};

const getGeometryName = (key: string) => {
  const names: Record<string, string> = {
    cube: '立方体',
    sphere: '球体',
    torusKnot: '环面结',
    cylinder: '圆柱体',
    cone: '圆锥体'
  };
  return names[key] || key;
};

const toggleGeometry = (type: string) => {
  emit('toggleGeometry', type);
};

const updateSpeed = (event: Event) => {
  const value = parseFloat((event.target as HTMLInputElement).value);
  emit('updateSpeed', value);
};

const changeLayout = (mode: string) => {
  emit('changeLayout', mode);
};

const exportJSON = () => {
  emit('exportJSON');
};

const exportPNG = () => {
  emit('exportPNG');
};

const updateSelectedColor = (event: Event) => {
  const value = (event.target as HTMLInputElement).value;
  emit('updateSelectedColor', value);
};

const updateSelectedScale = (event: Event) => {
  const value = parseFloat((event.target as HTMLInputElement).value);
  emit('updateSelectedScale', value);
};

const updateSelectedMaterial = (type: string) => {
  emit('updateSelectedMaterial', type);
};
</script>

<style scoped>
.control-panel {
  position: absolute;
  top: 20px;
  right: 20px;
  width: 300px;
  background: rgba(15, 23, 42, 0.95);
  backdrop-filter: blur(10px);
  border-radius: 16px;
  padding: 24px;
  color: white;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
  border: 1px solid rgba(255, 255, 255, 0.1);
  max-height: calc(100vh - 40px);
  overflow-y: auto;
  z-index: 100;
}

.control-panel::-webkit-scrollbar {
  width: 6px;
}

.control-panel::-webkit-scrollbar-track {
  background: rgba(255, 255, 255, 0.05);
  border-radius: 3px;
}

.control-panel::-webkit-scrollbar-thumb {
  background: rgba(255, 255, 255, 0.2);
  border-radius: 3px;
}

.panel-header {
  text-align: center;
  margin-bottom: 24px;
  padding-bottom: 16px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.panel-header h2 {
  margin: 0 0 8px 0;
  font-size: 20px;
  font-weight: 600;
  background: linear-gradient(135deg, #ff6b35, #4fc3f7);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.subtitle {
  margin: 0;
  font-size: 12px;
  color: rgba(255, 255, 255, 0.6);
}

.panel-section {
  margin-bottom: 24px;
}

.panel-section h3 {
  margin: 0 0 12px 0;
  font-size: 14px;
  font-weight: 600;
  color: rgba(255, 255, 255, 0.9);
  display: flex;
  align-items: center;
  gap: 8px;
}

.geometry-toggles {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.toggle-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 16px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.3s ease;
  border: 1px solid transparent;
}

.toggle-item:hover {
  background: rgba(255, 255, 255, 0.1);
  transform: translateX(-2px);
}

.toggle-item.active {
  background: rgba(79, 195, 247, 0.15);
  border-color: rgba(79, 195, 247, 0.4);
}

.toggle-item .icon {
  font-size: 20px;
}

.toggle-item .label {
  flex: 1;
  margin-left: 12px;
  font-size: 14px;
  font-weight: 500;
}

.toggle-switch {
  width: 44px;
  height: 24px;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 12px;
  position: relative;
  transition: background 0.3s ease;
}

.toggle-switch.on {
  background: linear-gradient(135deg, #ff6b35, #f7931e);
}

.switch-thumb {
  width: 18px;
  height: 18px;
  background: white;
  border-radius: 50%;
  position: absolute;
  top: 3px;
  left: 3px;
  transition: transform 0.3s ease;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
}

.toggle-switch.on .switch-thumb {
  transform: translateX(20px);
}

.slider-control {
  background: rgba(255, 255, 255, 0.05);
  padding: 16px;
  border-radius: 10px;
}

.slider-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.slider-label {
  font-size: 14px;
  color: rgba(255, 255, 255, 0.8);
}

.slider-value {
  font-size: 14px;
  font-weight: 600;
  color: #4fc3f7;
  background: rgba(79, 195, 247, 0.1);
  padding: 2px 8px;
  border-radius: 4px;
}

.speed-slider {
  width: 100%;
  height: 6px;
  -webkit-appearance: none;
  appearance: none;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 3px;
  outline: none;
  cursor: pointer;
}

.speed-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 20px;
  height: 20px;
  background: linear-gradient(135deg, #ff6b35, #f7931e);
  border-radius: 50%;
  cursor: pointer;
  box-shadow: 0 2px 8px rgba(255, 107, 53, 0.4);
  transition: transform 0.2s ease;
}

.speed-slider::-webkit-slider-thumb:hover {
  transform: scale(1.1);
}

.slider-marks {
  display: flex;
  justify-content: space-between;
  margin-top: 8px;
  font-size: 11px;
  color: rgba(255, 255, 255, 0.4);
}

.layout-buttons {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 8px;
}

.layout-btn {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  padding: 12px 8px;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 10px;
  color: white;
  cursor: pointer;
  transition: all 0.3s ease;
}

.layout-btn:hover {
  background: rgba(255, 255, 255, 0.1);
  transform: translateY(-2px);
}

.layout-btn.active {
  background: linear-gradient(135deg, rgba(255, 107, 53, 0.2), rgba(79, 195, 247, 0.2));
  border-color: rgba(79, 195, 247, 0.5);
  box-shadow: 0 0 20px rgba(79, 195, 247, 0.2);
}

.layout-btn .btn-icon {
  font-size: 20px;
}

.layout-btn .btn-text {
  font-size: 11px;
  font-weight: 500;
}

.export-buttons {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.export-btn {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 14px 16px;
  border: none;
  border-radius: 10px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
  color: white;
}

.export-btn.json {
  background: linear-gradient(135deg, #667eea, #764ba2);
}

.export-btn.png {
  background: linear-gradient(135deg, #f093fb, #f5576c);
}

.export-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
}

.export-btn .btn-icon {
  font-size: 18px;
}

.tips {
  background: rgba(79, 195, 247, 0.05);
  padding: 16px;
  border-radius: 10px;
  border: 1px solid rgba(79, 195, 247, 0.2);
}

.tips ul {
  margin: 0;
  padding-left: 20px;
  font-size: 12px;
  color: rgba(255, 255, 255, 0.7);
  line-height: 2;
}

.tips li {
  margin-bottom: 4px;
}

.tips li:last-child {
  margin-bottom: 0;
}

.selected-object-info {
  background: rgba(79, 195, 247, 0.1);
  padding: 12px 16px;
  border-radius: 10px;
  margin-bottom: 16px;
  border: 1px solid rgba(79, 195, 247, 0.3);
}

.selected-name {
  margin: 0;
  font-size: 16px;
  font-weight: 600;
  color: #4fc3f7;
  text-align: center;
}

.control-group {
  margin-bottom: 16px;
}

.control-group:last-child {
  margin-bottom: 0;
}

.control-label {
  display: block;
  font-size: 14px;
  color: rgba(255, 255, 255, 0.8);
  margin-bottom: 8px;
}

.color-picker-wrapper {
  display: flex;
  align-items: center;
  gap: 12px;
  background: rgba(255, 255, 255, 0.05);
  padding: 12px;
  border-radius: 10px;
}

.color-picker {
  width: 50px;
  height: 40px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  background: transparent;
}

.color-picker::-webkit-color-swatch-wrapper {
  padding: 0;
}

.color-picker::-webkit-color-swatch {
  border: 2px solid rgba(255, 255, 255, 0.3);
  border-radius: 6px;
}

.color-value {
  font-size: 14px;
  color: rgba(255, 255, 255, 0.7);
  font-family: monospace;
}

.material-buttons {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 8px;
}

.material-btn {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  padding: 10px 6px;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 8px;
  color: white;
  cursor: pointer;
  transition: all 0.3s ease;
}

.material-btn:hover {
  background: rgba(255, 255, 255, 0.1);
  transform: translateY(-2px);
}

.material-btn.active {
  background: linear-gradient(135deg, rgba(255, 107, 53, 0.3), rgba(79, 195, 247, 0.3));
  border-color: rgba(79, 195, 247, 0.6);
  box-shadow: 0 0 15px rgba(79, 195, 247, 0.2);
}

.material-btn .btn-icon {
  font-size: 18px;
}

.material-btn .btn-text {
  font-size: 10px;
  font-weight: 500;
}
</style>
