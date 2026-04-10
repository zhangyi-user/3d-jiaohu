<template>
  <div class="control-panel">
    <div class="panel-header">
      <h2>🎨 3D几何艺术展示</h2>
      <p class="subtitle">交互式立体几何图形操控工具</p>
    </div>

    <div class="panel-section">
      <h3>🎨 主题配色</h3>
      <div class="theme-buttons">
        <button 
          v-for="theme in themes" 
          :key="theme.value"
          class="theme-btn"
          :class="{ active: currentTheme === theme.value }"
          :style="{ '--theme-gradient': theme.color }"
          @click="changeTheme(theme.value)"
        >
          <span class="theme-dot"></span>
          <span class="theme-text">{{ theme.label }}</span>
        </button>
      </div>
    </div>

    <div class="panel-section">
      <h3>📦 几何体控制</h3>
      <div class="geometry-toggles">
        <div 
          v-for="(geo, key) in geometries" 
          :key="key"
          class="toggle-item"
          :class="{ active: geo.visible }"
        >
          <span class="icon">{{ getGeometryIcon(key) }}</span>
          <span class="label">{{ getGeometryName(key) }}</span>
          <div class="geometry-controls">
            <button class="scale-btn" @click="updateGeometryScale(key, -0.1)" :disabled="geo.scale <= 0.5">−</button>
            <span class="scale-value">{{ geo.scale.toFixed(1) }}</span>
            <button class="scale-btn" @click="updateGeometryScale(key, 0.1)" :disabled="geo.scale >= 2">+</button>
          </div>
          <div class="toggle-switch" :class="{ on: geo.visible }" @click.stop="toggleGeometry(key)">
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
      
      <div class="slider-control" style="margin-top: 12px;">
        <div class="slider-header">
          <span class="slider-label">全局缩放</span>
          <span class="slider-value">{{ globalScale.toFixed(1) }}x</span>
        </div>
        <input 
          type="range" 
          min="0.5" 
          max="2" 
          step="0.1" 
          :value="globalScale"
          @input="updateGlobalScale($event)"
          class="speed-slider"
        />
        <div class="slider-marks">
          <span>0.5x</span>
          <span>1.25x</span>
          <span>2x</span>
        </div>
      </div>
    </div>

    <div class="panel-section">
      <h3>🔄 布局与视角</h3>
      <h4 style="margin: 12px 0 8px 0; font-size: 13px; color: rgba(255,255,255,0.7);">布局模式</h4>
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
      
      <h4 style="margin: 16px 0 8px 0; font-size: 13px; color: rgba(255,255,255,0.7);">🎯 视角快捷</h4>
      <div class="view-buttons">
        <button 
          v-for="view in cameraViews" 
          :key="view.value"
          class="view-btn"
          @click="changeCameraView(view.value)"
        >
          <span class="btn-icon">{{ view.icon }}</span>
          <span class="btn-text">{{ view.label }}</span>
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

const props = defineProps<{
  geometries: {
    cube: { visible: boolean; scale: number };
    sphere: { visible: boolean; scale: number };
    torusKnot: { visible: boolean; scale: number };
  };
  animationSpeed: number;
  layoutMode: string;
  currentTheme: string;
  globalScale: number;
}>();

const emit = defineEmits<{
  toggleGeometry: [type: string];
  updateSpeed: [speed: number];
  changeLayout: [mode: string];
  exportJSON: [];
  exportPNG: [];
  changeTheme: [theme: string];
  updateGlobalScale: [scale: number];
  updateGeometryScale: [type: string, scale: number];
  changeCameraView: [view: string];
}>();

const layoutModes = computed(() => [
  { value: 'symmetric', label: '中心对称', icon: '⭕' },
  { value: 'linear', label: '线性排列', icon: '➡️' },
  { value: 'random', label: '随机散落', icon: '🎲' }
]);

const themes = computed(() => [
  { value: 'neon', label: '霓虹炫彩', icon: '🌈', color: 'linear-gradient(135deg, #ff6b35, #4fc3f7, #9c27b0)' },
  { value: 'minimal', label: '极简黑白', icon: '⚫', color: 'linear-gradient(135deg, #333, #666, #999)' },
  { value: 'cyber', label: '科技蓝紫', icon: '💜', color: 'linear-gradient(135deg, #00ffff, #4d4dff, #ff00ff)' },
  { value: 'sunset', label: '日落暖橙', icon: '🌅', color: 'linear-gradient(135deg, #ffa500, #ff6347, #ff4500)' }
]);

const cameraViews = computed(() => [
  { value: 'front', label: '正视图', icon: '⬅️' },
  { value: 'side', label: '侧视图', icon: '➡️' },
  { value: 'top', label: '俯视图', icon: '⬆️' },
  { value: 'birdseye', label: '鸟瞰全景', icon: '🦅' }
]);

const getGeometryIcon = (key: string) => {
  const icons: Record<string, string> = {
    cube: '🟧',
    sphere: '🔵',
    torusKnot: '🟣'
  };
  return icons[key] || '📦';
};

const getGeometryName = (key: string) => {
  const names: Record<string, string> = {
    cube: '立方体',
    sphere: '球体',
    torusKnot: '环面结'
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

const changeTheme = (theme: string) => {
  emit('changeTheme', theme);
};

const updateGlobalScale = (event: Event) => {
  const value = parseFloat((event.target as HTMLInputElement).value);
  emit('updateGlobalScale', value);
};

const updateGeometryScale = (type: string, delta: number) => {
  const currentScale = props.geometries[type as keyof typeof props.geometries].scale;
  const newScale = Math.max(0.5, Math.min(2, currentScale + delta));
  emit('updateGeometryScale', type, newScale);
};

const changeCameraView = (view: string) => {
  emit('changeCameraView', view);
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

.theme-buttons {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 10px;
}

.theme-btn {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 16px;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 10px;
  color: white;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
}

.theme-btn::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: var(--theme-gradient);
  opacity: 0;
  transition: opacity 0.3s ease;
}

.theme-btn:hover::before {
  opacity: 0.2;
}

.theme-btn.active {
  border-color: rgba(255, 255, 255, 0.4);
  background: rgba(255, 255, 255, 0.1);
}

.theme-btn.active::before {
  opacity: 0.3;
}

.theme-dot {
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: var(--theme-gradient);
  position: relative;
  z-index: 1;
  box-shadow: 0 0 10px rgba(255, 255, 255, 0.3);
}

.theme-text {
  font-size: 13px;
  font-weight: 500;
  position: relative;
  z-index: 1;
}

.geometry-controls {
  display: flex;
  align-items: center;
  gap: 6px;
  margin-right: 10px;
}

.scale-btn {
  width: 24px;
  height: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(79, 195, 247, 0.2);
  border: 1px solid rgba(79, 195, 247, 0.4);
  border-radius: 6px;
  color: #4fc3f7;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
  padding: 0;
}

.scale-btn:hover:not(:disabled) {
  background: rgba(79, 195, 247, 0.4);
  transform: scale(1.1);
}

.scale-btn:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.scale-value {
  font-size: 12px;
  font-weight: 600;
  color: #4fc3f7;
  min-width: 30px;
  text-align: center;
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

.view-buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 8px;
}

.view-btn {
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

.view-btn:hover {
  background: rgba(79, 195, 247, 0.15);
  border-color: rgba(79, 195, 247, 0.4);
  transform: translateY(-2px);
}

.view-btn .btn-icon {
  font-size: 18px;
}

.view-btn .btn-text {
  font-size: 10px;
  font-weight: 500;
}
</style>
