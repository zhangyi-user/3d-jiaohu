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
      @change-theme="applyTheme"
      @update-global-scale="updateGlobalScale"
      @update-geometry-scale="updateGeometryScale"
      @change-camera-view="changeCameraView"
      @export-json="exportJSON"
      @export-png="exportPNG"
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
 cube: { visible: true, object: null as THREE.Mesh | null, scale: 1 },
 sphere: { visible: true, object: null as THREE.Mesh | null, scale: 1 },
 torusKnot: { visible: true, object: null as THREE.Mesh | null, scale: 1 }
});
const animationSpeed = ref(1);
const layoutMode = ref('symmetric');
const currentTheme = ref('neon');
const globalScale = ref(1);
let warmLight: THREE.PointLight;
let coolLight: THREE.PointLight;
let ambientLight: THREE.AmbientLight;

const themes = {
 neon: {
  name: '霓虹炫彩',
  background: ['#1a1a2e', '#16213e', '#0f3460'],
  cubeColor: 0xff00ff,
  sphereColor: 0x00ffff,
  torusKnotColor: 0xff00aa,
  warmLight: 0xff00ff,
  coolLight: 0x00ffff,
  ambientIntensity: 0.3
 },
 minimal: {
  name: '极简黑白',
  background: ['#0a0a0a', '#141414', '#1e1e1e'],
  cubeColor: 0xffffff,
  sphereColor: 0xcccccc,
  torusKnotColor: 0x999999,
  warmLight: 0xffffff,
  coolLight: 0xaaaaaa,
  ambientIntensity: 0.5
 },
 tech: {
  name: '科技蓝紫',
  background: ['#0a192f', '#112240', '#1d3557'],
  cubeColor: 0x64ffda,
  sphereColor: 0x7c4dff,
  torusKnotColor: 0x536dfe,
  warmLight: 0x7c4dff,
  coolLight: 0x64ffda,
  ambientIntensity: 0.35
 },
 sunset: {
  name: '日落暖橙',
  background: ['#2d1b2e', '#432330', '#5a2c33'],
  cubeColor: 0xff6b35,
  sphereColor: 0xffd93d,
  torusKnotColor: 0xff8c42,
  warmLight: 0xff6b35,
  coolLight: 0xffd93d,
  ambientIntensity: 0.4
 }
};

const cameraViews = {
 front: { position: { x: 0, y: 0, z: 15 }, target: { x: 0, y: 0, z: 0 } },
 side: { position: { x: 15, y: 0, z: 0 }, target: { x: 0, y: 0, z: 0 } },
 top: { position: { x: 0, y: 15, z: 0.01 }, target: { x: 0, y: 0, z: 0 } },
 panoramic: { position: { x: 8, y: 12, z: 12 }, target: { x: 0, y: -1, z: 0 } }
};
let particleSystem: THREE.Points;
let starField: THREE.Points;
let groundMirror: THREE.Mesh;
let group: THREE.Group;
let selectedObject: THREE.Mesh | null = null;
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
 const ambientLight = new THREE.AmbientLight(0xffffff, 0.4);
 scene.add(ambientLight);
 // 暖色点光源
 const warmLight = new THREE.PointLight(0xff6b35, 2, 50);
 warmLight.position.set(8, 8, 8);
 warmLight.castShadow = true;
 warmLight.shadow.mapSize.width = 2048;
 warmLight.shadow.mapSize.height = 2048;
 scene.add(warmLight);
 // 冷色点光源
 const coolLight = new THREE.PointLight(0x4fc3f7, 2, 50);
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
const applyTheme = (themeKey: string) => {
 const theme = themes[themeKey as keyof typeof themes];
 if (!theme)
 return;
 currentTheme.value = themeKey;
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
 if (geometries.cube.object) {
  (geometries.cube.object.material as THREE.MeshStandardMaterial).color.setHex(theme.cubeColor);
 }
 if (geometries.sphere.object) {
  (geometries.sphere.object.material as THREE.MeshStandardMaterial).color.setHex(theme.sphereColor);
 }
 if (geometries.torusKnot.object) {
  (geometries.torusKnot.object.material as THREE.MeshStandardMaterial).color.setHex(theme.torusKnotColor);
 }
 if (warmLight)
 warmLight.color.setHex(theme.warmLight);
 if (coolLight)
 coolLight.color.setHex(theme.coolLight);
 if (ambientLight)
 ambientLight.intensity = theme.ambientIntensity;
};
const updateGlobalScale = (scale: number) => {
 globalScale.value = scale;
 Object.keys(geometries).forEach((key) => {
  const geo = geometries[key as keyof typeof geometries];
  if (geo.object) {
   geo.object.scale.setScalar(scale * geo.scale);
  }
 });
};
const updateGeometryScale = (type: string, scale: number) => {
 const geo = geometries[type as keyof typeof geometries];
 if (geo && geo.object) {
  geo.scale = scale;
  geo.object.scale.setScalar(globalScale.value * scale);
 }
};
let isAnimatingCamera = false;
let cameraAnimationProgress = 0;
let cameraStartPos = { x: 0, y: 0, z: 0 };
let cameraEndPos = { x: 0, y: 0, z: 0 };
let targetStartPos = { x: 0, y: 0, z: 0 };
let targetEndPos = { x: 0, y: 0, z: 0 };

const changeCameraView = (viewKey: string) => {
 const view = cameraViews[viewKey as keyof typeof cameraViews];
 if (!view || isAnimatingCamera)
 return;

 isAnimatingCamera = true;
 cameraAnimationProgress = 0;

 cameraStartPos = {
  x: camera.position.x,
  y: camera.position.y,
  z: camera.position.z
 };
 cameraEndPos = { ...view.position };

 targetStartPos = {
  x: controls.target.x,
  y: controls.target.y,
  z: controls.target.z
 };
 targetEndPos = { ...view.target };
};

const updateCameraAnimation = () => {
 if (!isAnimatingCamera)
 return;

 cameraAnimationProgress += 0.02;

 if (cameraAnimationProgress >= 1) {
  camera.position.set(cameraEndPos.x, cameraEndPos.y, cameraEndPos.z);
  controls.target.set(targetEndPos.x, targetEndPos.y, targetEndPos.z);
  isAnimatingCamera = false;
  return;
 }

 const t = cameraAnimationProgress;
 const easeT = t < 0.5 ? 2 * t * t : 1 - Math.pow(-2 * t + 2, 2) / 2;

 camera.position.set(
  cameraStartPos.x + (cameraEndPos.x - cameraStartPos.x) * easeT,
  cameraStartPos.y + (cameraEndPos.y - cameraStartPos.y) * easeT,
  cameraStartPos.z + (cameraEndPos.z - cameraStartPos.z) * easeT
 );

 controls.target.set(
  targetStartPos.x + (targetEndPos.x - targetStartPos.x) * easeT,
  targetStartPos.y + (targetEndPos.y - targetStartPos.y) * easeT,
  targetStartPos.z + (targetEndPos.z - targetStartPos.z) * easeT
 );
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
 updateCameraAnimation();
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
