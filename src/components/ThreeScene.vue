<template>
  <div class="scene-wrapper">
    <div ref="containerRef" class="three-container"></div>
    <ControlPanel
      :geometries="geometries"
      :animation-speed="animationSpeed"
      :layout-mode="layoutMode"
      :current-theme="currentTheme"
      :global-scale="globalScale"
      @toggle-geometry="toggleGeometry"
      @update-speed="updateSpeed"
      @change-layout="changeLayout"
      @export-json="exportJSON"
      @export-png="exportPNG"
      @change-theme="changeTheme"
      @update-global-scale="updateGlobalScale"
      @update-geometry-scale="updateGeometryScale"
      @change-view="changeView"
    />
  </div>
</template>

<script setup lang="ts">import { ref, onMounted, onUnmounted, reactive } from 'vue';
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
import { UnrealBloomPass } from 'three/addons/postprocessing/UnrealBloomPass.js';
import ControlPanel from './ControlPanel.vue';
const containerRef = ref<HTMLDivElement | null>(null);
let scene: THREE.Scene;
let camera: THREE.PerspectiveCamera;
let renderer: THREE.WebGLRenderer;
let controls: OrbitControls;
let animationId: number;
let composer: EffectComposer;
let raycaster: THREE.Raycaster;
let mouse: THREE.Vector2;
const geometries = reactive({
 cube: { visible: true, object: null as THREE.Mesh | null },
 sphere: { visible: true, object: null as THREE.Mesh | null },
 torusKnot: { visible: true, object: null as THREE.Mesh | null }
});
const animationSpeed = ref(1);
const layoutMode = ref('symmetric');
const currentTheme = ref('neon');
const globalScale = ref(1);
const geometryScales = reactive({
  cube: 1,
  sphere: 1,
  torusKnot: 1
});
let particleSystem: THREE.Points;
let starField: THREE.Points;
let groundMirror: THREE.Mesh;
let group: THREE.Group;
let selectedObject: THREE.Mesh | null = null;
let warmLight: THREE.PointLight;
let coolLight: THREE.PointLight;
let ambientLight: THREE.AmbientLight;

const themes = {
  neon: {
    name: '霓虹炫彩',
    background: ['#1a1a2e', '#16213e', '#0f3460'],
    cubeColor: 0xff8c00,
    sphereColor: 0x2196f3,
    torusKnotColor: 0x9c27b0,
    warmLightColor: 0xff6b35,
    coolLightColor: 0x4fc3f7,
    ambientColor: 0xffffff,
    ambientIntensity: 0.4,
    groundColor: 0x111122
  },
  minimal: {
    name: '极简黑白',
    background: ['#0a0a0a', '#1a1a1a', '#2a2a2a'],
    cubeColor: 0x333333,
    sphereColor: 0x666666,
    torusKnotColor: 0x999999,
    warmLightColor: 0xffffff,
    coolLightColor: 0xcccccc,
    ambientColor: 0xffffff,
    ambientIntensity: 0.6,
    groundColor: 0x1a1a1a
  },
  tech: {
    name: '科技蓝紫',
    background: ['#0d1b2a', '#1b263b', '#415a77'],
    cubeColor: 0x00d4ff,
    sphereColor: 0x7b2cbf,
    torusKnotColor: 0x5a189a,
    warmLightColor: 0x00d4ff,
    coolLightColor: 0x7b2cbf,
    ambientColor: 0x4cc9f0,
    ambientIntensity: 0.5,
    groundColor: 0x0d1b2a
  },
  sunset: {
    name: '日落暖橙',
    background: ['#2d1b2e', '#4a2c4a', '#7b4f7b'],
    cubeColor: 0xff6b35,
    sphereColor: 0xf7931e,
    torusKnotColor: 0xffb627,
    warmLightColor: 0xff6b35,
    coolLightColor: 0xffb627,
    ambientColor: 0xffe4d6,
    ambientIntensity: 0.5,
    groundColor: 0x2d1b2e
  }
};
const initScene = () => {
 if (!containerRef.value)
 return;
 // 创建场景
 scene = new THREE.Scene();
 // 渐变背景
 const canvas = document.createElement('canvas');
 canvas.width = 2;
 canvas.height = 512;
 const ctx = canvas.getContext('2d')!;
 const gradient = ctx.createLinearGradient(0, 0, 0, 512);
 gradient.addColorStop(0, '#1a1a2e');
 gradient.addColorStop(0.5, '#16213e');
 gradient.addColorStop(1, '#0f3460');
 ctx.fillStyle = gradient;
 ctx.fillRect(0, 0, 2, 512);
 const texture = new THREE.CanvasTexture(canvas);
 texture.needsUpdate = true;
 scene.background = texture;
 // 创建相机
 camera = new THREE.PerspectiveCamera(60, containerRef.value.clientWidth / containerRef.value.clientHeight, 0.1, 1000);
 camera.position.set(0, 3, 10);
 // 创建渲染器
 renderer = new THREE.WebGLRenderer({ antialias: true, preserveDrawingBuffer: true });
 renderer.setSize(containerRef.value.clientWidth, containerRef.value.clientHeight);
 renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
 renderer.shadowMap.enabled = true;
 renderer.shadowMap.type = THREE.PCFSoftShadowMap;
 renderer.toneMapping = THREE.ACESFilmicToneMapping;
 renderer.toneMappingExposure = 1.2;
 containerRef.value.appendChild(renderer.domElement);
 // 添加轨道控制器
 controls = new OrbitControls(camera, renderer.domElement);
 controls.enableDamping = true;
 controls.dampingFactor = 0.05;
 controls.minDistance = 5;
 controls.maxDistance = 30;
 controls.maxPolarAngle = Math.PI / 2 + 0.3;
 // 光源设置
 ambientLight = new THREE.AmbientLight(0xffffff, 0.4);
 scene.add(ambientLight);
 // 暖色点光源
 warmLight = new THREE.PointLight(0xff6b35, 2, 50);
 warmLight.position.set(8, 8, 8);
 warmLight.castShadow = true;
 warmLight.shadow.mapSize.width = 2048;
 warmLight.shadow.mapSize.height = 2048;
 scene.add(warmLight);
 // 冷色点光源
 coolLight = new THREE.PointLight(0x4fc3f7, 2, 50);
 coolLight.position.set(-8, 5, -8);
 coolLight.castShadow = true;
 scene.add(coolLight);
 // 光源辅助可视化
 const warmHelper = new THREE.PointLightHelper(warmLight, 0.3);
 const coolHelper = new THREE.PointLightHelper(coolLight, 0.3);
 scene.add(warmHelper);
 scene.add(coolHelper);
 // 创建组
 group = new THREE.Group();
 scene.add(group);
 // 创建立方体 - 橙色金属质感
 const cubeGeometry = new THREE.BoxGeometry(1.8, 1.8, 1.8);
 const cubeMaterial = new THREE.MeshStandardMaterial({
 color: 0xff8c00,
 metalness: 0.9,
 roughness: 0.15,
 envMapIntensity: 1.5
 });
 const cube = new THREE.Mesh(cubeGeometry, cubeMaterial);
 cube.castShadow = true;
 cube.receiveShadow = true;
 cube.name = 'cube';
 geometries.cube.object = cube;
 group.add(cube);
 // 创建球体 - 蓝色光泽质感
 const sphereGeometry = new THREE.SphereGeometry(1.2, 64, 64);
 const sphereMaterial = new THREE.MeshPhysicalMaterial({
 color: 0x2196f3,
 metalness: 0.1,
 roughness: 0.1,
 clearcoat: 1,
 clearcoatRoughness: 0.1,
 envMapIntensity: 1.5
 });
 const sphere = new THREE.Mesh(sphereGeometry, sphereMaterial);
 sphere.castShadow = true;
 sphere.receiveShadow = true;
 sphere.name = 'sphere';
 geometries.sphere.object = sphere;
 group.add(sphere);
 // 创建环面结 - 紫色渐变质感
 const torusKnotGeometry = new THREE.TorusKnotGeometry(0.9, 0.3, 128, 32);
 const torusKnotMaterial = new THREE.MeshStandardMaterial({
 color: 0x9c27b0,
 metalness: 0.8,
 roughness: 0.2,
 envMapIntensity: 1.5
 });
 const torusKnot = new THREE.Mesh(torusKnotGeometry, torusKnotMaterial);
 torusKnot.castShadow = true;
 torusKnot.receiveShadow = true;
 torusKnot.name = 'torusKnot';
 geometries.torusKnot.object = torusKnot;
 group.add(torusKnot);
 // 应用初始布局
 applyLayout('symmetric');
 // 创建粒子环绕效果
 createParticleRing();
 // 创建星空背景
 createStarField();
 // 创建地面反射
 createGroundReflection();
 // 后期处理 - 光晕效果
 composer = new EffectComposer(renderer);
 const renderPass = new RenderPass(scene, camera);
 composer.addPass(renderPass);
 const bloomPass = new UnrealBloomPass(new THREE.Vector2(containerRef.value.clientWidth, containerRef.value.clientHeight), 0.5, 0.4, 0.85);
 composer.addPass(bloomPass);
 // 射线检测用于点击选择
 raycaster = new THREE.Raycaster();
 mouse = new THREE.Vector2();
 // 添加点击事件
 renderer.domElement.addEventListener('click', onMouseClick);
 // 窗口大小调整
 const handleResize = () => {
 if (!containerRef.value)
 return;
 camera.aspect = containerRef.value.clientWidth / containerRef.value.clientHeight;
 camera.updateProjectionMatrix();
 renderer.setSize(containerRef.value.clientWidth, containerRef.value.clientHeight);
 composer.setSize(containerRef.value.clientWidth, containerRef.value.clientHeight);
 };
 window.addEventListener('resize', handleResize);
};
const createParticleRing = () => {
 const particleCount = 200;
 const positions = new Float32Array(particleCount * 3);
 const colors = new Float32Array(particleCount * 3);
 for (let i = 0; i < particleCount; i++) {
 const angle = (i / particleCount) * Math.PI * 2;
 const radius = 4 + Math.random() * 2;
 const height = (Math.random() - 0.5) * 3;
 positions[i * 3] = Math.cos(angle) * radius;
 positions[i * 3 + 1] = height;
 positions[i * 3 + 2] = Math.sin(angle) * radius;
 // 彩色粒子
 const color = new THREE.Color();
 color.setHSL(Math.random(), 0.8, 0.6);
 colors[i * 3] = color.r;
 colors[i * 3 + 1] = color.g;
 colors[i * 3 + 2] = color.b;
 }
 const geometry = new THREE.BufferGeometry();
 geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
 geometry.setAttribute('color', new THREE.BufferAttribute(colors, 3));
 const material = new THREE.PointsMaterial({
 size: 0.08,
 vertexColors: true,
 transparent: true,
 opacity: 0.8,
 blending: THREE.AdditiveBlending
 });
 particleSystem = new THREE.Points(geometry, material);
 scene.add(particleSystem);
};
const createStarField = () => {
 const starCount = 1000;
 const positions = new Float32Array(starCount * 3);
 for (let i = 0; i < starCount; i++) {
 positions[i * 3] = (Math.random() - 0.5) * 200;
 positions[i * 3 + 1] = Math.random() * 100;
 positions[i * 3 + 2] = (Math.random() - 0.5) * 200;
 }
 const geometry = new THREE.BufferGeometry();
 geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
 const material = new THREE.PointsMaterial({
 color: 0xffffff,
 size: 0.15,
 transparent: true,
 opacity: 0.6
 });
 starField = new THREE.Points(geometry, material);
 scene.add(starField);
};
const createGroundReflection = () => {
 const geometry = new THREE.PlaneGeometry(50, 50);
 const material = new THREE.MeshStandardMaterial({
 color: 0x111122,
 metalness: 0.9,
 roughness: 0.1,
 transparent: true,
 opacity: 0.5
 });
 groundMirror = new THREE.Mesh(geometry, material);
 groundMirror.rotation.x = -Math.PI / 2;
 groundMirror.position.y = -3;
 groundMirror.receiveShadow = true;
 scene.add(groundMirror);
 // 添加网格线
 const gridHelper = new THREE.GridHelper(30, 30, 0x444466, 0x222244);
 gridHelper.position.y = -2.99;
 scene.add(gridHelper);
};
const applyLayout = (mode: string) => {
 const cube = geometries.cube.object;
 const sphere = geometries.sphere.object;
 const torusKnot = geometries.torusKnot.object;
 if (!cube || !sphere || !torusKnot)
 return;
 // 重置旋转
 cube.rotation.set(0, 0, 0);
 sphere.rotation.set(0, 0, 0);
 torusKnot.rotation.set(0, 0, 0);
 switch (mode) {
 case 'symmetric':
 // 中心对称布局
 cube.position.set(-3, 0, 0);
 sphere.position.set(0, 0, 0);
 torusKnot.position.set(3, 0, 0);
 break;
 case 'linear':
 // 线性排列
 cube.position.set(-4, 0, 0);
 sphere.position.set(0, 0, 0);
 torusKnot.position.set(4, 0, 0);
 break;
 case 'random':
 // 随机散落
 cube.position.set((Math.random() - 0.5) * 6, (Math.random() - 0.5) * 4, (Math.random() - 0.5) * 6);
 sphere.position.set((Math.random() - 0.5) * 6, (Math.random() - 0.5) * 4, (Math.random() - 0.5) * 6);
 torusKnot.position.set((Math.random() - 0.5) * 6, (Math.random() - 0.5) * 4, (Math.random() - 0.5) * 6);
 break;
 }
};
const onMouseClick = (event: MouseEvent) => {
 if (!containerRef.value)
 return;
 const rect = containerRef.value.getBoundingClientRect();
 mouse.x = ((event.clientX - rect.left) / rect.width) * 2 - 1;
 mouse.y = -((event.clientY - rect.top) / rect.height) * 2 + 1;
 raycaster.setFromCamera(mouse, camera);
 const meshes = [geometries.cube.object, geometries.sphere.object, geometries.torusKnot.object].filter(Boolean) as THREE.Mesh[];
 const intersects = raycaster.intersectObjects(meshes);
 // 清除之前的选中效果
 if (selectedObject) {
 (selectedObject.material as THREE.MeshStandardMaterial).emissive.setHex(0x000000);
 }
 if (intersects.length > 0) {
 selectedObject = intersects[0].object as THREE.Mesh;
 (selectedObject.material as THREE.MeshStandardMaterial).emissive.setHex(0x333333);
 }
 else {
 selectedObject = null;
 }
};
const toggleGeometry = (type: string) => {
 const geo = geometries[type as keyof typeof geometries];
 if (geo.object) {
 geo.visible = !geo.visible;
 geo.object.visible = geo.visible;
 }
};
const updateSpeed = (speed: number) => {
 animationSpeed.value = speed;
};
const changeLayout = (mode: string) => {
 layoutMode.value = mode;
 applyLayout(mode);
};
const changeTheme = (themeKey: string) => {
 currentTheme.value = themeKey;
 const theme = themes[themeKey as keyof typeof themes];
 if (!theme) return;

 // 更新背景
 const canvas = document.createElement('canvas');
 canvas.width = 2;
 canvas.height = 512;
 const ctx = canvas.getContext('2d')!;
 const gradient = ctx.createLinearGradient(0, 0, 0, 512);
 gradient.addColorStop(0, theme.background[0]);
 gradient.addColorStop(0.5, theme.background[1]);
 gradient.addColorStop(1, theme.background[2]);
 ctx.fillStyle = gradient;
 ctx.fillRect(0, 0, 2, 512);
 const texture = new THREE.CanvasTexture(canvas);
 texture.needsUpdate = true;
 scene.background = texture;

 // 更新光源颜色
 warmLight.color.setHex(theme.warmLightColor);
 coolLight.color.setHex(theme.coolLightColor);
 ambientLight.color.setHex(theme.ambientColor);
 ambientLight.intensity = theme.ambientIntensity;

 // 更新几何体材质颜色
 if (geometries.cube.object) {
 (geometries.cube.object.material as THREE.MeshStandardMaterial).color.setHex(theme.cubeColor);
 }
 if (geometries.sphere.object) {
 (geometries.sphere.object.material as THREE.MeshPhysicalMaterial).color.setHex(theme.sphereColor);
 }
 if (geometries.torusKnot.object) {
 (geometries.torusKnot.object.material as THREE.MeshStandardMaterial).color.setHex(theme.torusKnotColor);
 }

 // 更新地面颜色
 if (groundMirror) {
 (groundMirror.material as THREE.MeshStandardMaterial).color.setHex(theme.groundColor);
 }
};
const updateGlobalScale = (scale: number) => {
 globalScale.value = scale;
 applyScales();
};
const updateGeometryScale = (type: string, scale: number) => {
 geometryScales[type as keyof typeof geometryScales] = scale;
 applyScales();
};
const applyScales = () => {
 const totalScale = globalScale.value;
 if (geometries.cube.object) {
 geometries.cube.object.scale.setScalar(totalScale * geometryScales.cube);
 }
 if (geometries.sphere.object) {
 geometries.sphere.object.scale.setScalar(totalScale * geometryScales.sphere);
 }
 if (geometries.torusKnot.object) {
 geometries.torusKnot.object.scale.setScalar(totalScale * geometryScales.torusKnot);
 }
};
const changeView = (viewType: string) => {
 const duration = 1000;
 const startPosition = camera.position.clone();
 const startTarget = controls.target.clone();
 let endPosition: THREE.Vector3;
 let endTarget = new THREE.Vector3(0, 0, 0);

 switch (viewType) {
   case 'front':
     endPosition = new THREE.Vector3(0, 0, 10);
     break;
   case 'side':
     endPosition = new THREE.Vector3(10, 0, 0);
     break;
   case 'top':
     endPosition = new THREE.Vector3(0, 10, 0);
     break;
   case 'bird':
     endPosition = new THREE.Vector3(8, 12, 8);
     break;
   default:
     return;
 }

 const startTime = Date.now();
 const animateCamera = () => {
   const elapsed = Date.now() - startTime;
   const progress = Math.min(elapsed / duration, 1);
   const easeProgress = 1 - Math.pow(1 - progress, 3);

   camera.position.lerpVectors(startPosition, endPosition, easeProgress);
   controls.target.lerpVectors(startTarget, endTarget, easeProgress);
   controls.update();

   if (progress < 1) {
     requestAnimationFrame(animateCamera);
   }
 };
 animateCamera();
};
const exportJSON = () => {
 const config = {
 layout: layoutMode.value,
 animationSpeed: animationSpeed.value,
 geometries: {
 cube: { visible: geometries.cube.visible, position: geometries.cube.object?.position },
 sphere: { visible: geometries.sphere.visible, position: geometries.sphere.object?.position },
 torusKnot: { visible: geometries.torusKnot.visible, position: geometries.torusKnot.object?.position }
 }
 };
 const blob = new Blob([JSON.stringify(config, null, 2)], { type: 'application/json' });
 const url = URL.createObjectURL(blob);
 const a = document.createElement('a');
 a.href = url;
 a.download = 'scene-config.json';
 a.click();
 URL.revokeObjectURL(url);
};
const exportPNG = () => {
 renderer.render(scene, camera);
 const dataURL = renderer.domElement.toDataURL('image/png');
 const a = document.createElement('a');
 a.href = dataURL;
 a.download = 'scene-screenshot.png';
 a.click();
};
const animateScene = () => {
 animationId = requestAnimationFrame(animateScene);
 const speed = animationSpeed.value;
 // 几何体自转
 if (geometries.cube.object && geometries.cube.visible) {
 geometries.cube.object.rotation.x += 0.005 * speed;
 geometries.cube.object.rotation.y += 0.01 * speed;
 }
 if (geometries.sphere.object && geometries.sphere.visible) {
 geometries.sphere.object.rotation.y += 0.008 * speed;
 }
 if (geometries.torusKnot.object && geometries.torusKnot.visible) {
 geometries.torusKnot.object.rotation.x += 0.003 * speed;
 geometries.torusKnot.object.rotation.y += 0.012 * speed;
 }
 // 粒子环绕动画
 if (particleSystem) {
 particleSystem.rotation.y += 0.001 * speed;
 particleSystem.rotation.x += 0.0005 * speed;
 }
 // 星空缓慢飘动
 if (starField) {
 starField.rotation.y += 0.0001 * speed;
 }
 // 整体公转
 group.rotation.y += 0.002 * speed;
 controls.update();
 composer.render();
};
onMounted(() => {
 initScene();
 animateScene();
});
onUnmounted(() => {
 cancelAnimationFrame(animationId);
 if (renderer) {
 renderer.dispose();
 renderer.domElement.removeEventListener('click', onMouseClick);
 }
});
</script>

<style scoped>
.scene-wrapper {
  position: relative;
  width: 100%;
  height: 100vh;
  overflow: hidden;
}

.three-container {
  width: 100%;
  height: 100%;
}
</style>
