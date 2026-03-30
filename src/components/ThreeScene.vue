<template>
  <div class="scene-wrapper">
    <div ref="containerRef" class="three-container"></div>
    <ControlPanel
      :geometries="geometries"
      :animation-speed="animationSpeed"
      :layout-mode="layoutMode"
      :selected-geometry="selectedGeometry"
      :geometry-scale="geometryScale"
      :current-material="currentMaterial"
      @toggle-geometry="toggleGeometry"
      @update-speed="updateSpeed"
      @change-layout="changeLayout"
      @export-json="exportJSON"
      @export-png="exportPNG"
      @update-color="updateGeometryColor"
      @update-scale="updateGeometryScale"
      @update-material="updateMaterial"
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
 torusKnot: { visible: true, object: null as THREE.Mesh | null },
 cylinder: { visible: true, object: null as THREE.Mesh | null },
 cone: { visible: true, object: null as THREE.Mesh | null }
});

const selectedGeometry = ref<string | null>(null);
const geometryScale = ref(1);
const currentMaterial = ref('metal');
const animationSpeed = ref(1);
const layoutMode = ref('symmetric');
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

 const cylinderGeometry = new THREE.CylinderGeometry(0.8, 0.8, 2, 32);
 const cylinderMaterial = new THREE.MeshStandardMaterial({
 color: 0x4caf50,
 metalness: 0.7,
 roughness: 0.3,
 envMapIntensity: 1.5
 });
 const cylinder = new THREE.Mesh(cylinderGeometry, cylinderMaterial);
 cylinder.castShadow = true;
 cylinder.receiveShadow = true;
 cylinder.name = 'cylinder';
 geometries.cylinder.object = cylinder;
 group.add(cylinder);

 const coneGeometry = new THREE.ConeGeometry(1, 2, 32);
 const coneMaterial = new THREE.MeshStandardMaterial({
 color: 0xf44336,
 metalness: 0.7,
 roughness: 0.3,
 envMapIntensity: 1.5
 });
 const cone = new THREE.Mesh(coneGeometry, coneMaterial);
 cone.castShadow = true;
 cone.receiveShadow = true;
 cone.name = 'cone';
 geometries.cone.object = cone;
 group.add(cone);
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
 const cylinder = geometries.cylinder.object;
 const cone = geometries.cone.object;
 if (!cube || !sphere || !torusKnot || !cylinder || !cone)
 return;
 cube.rotation.set(0, 0, 0);
 sphere.rotation.set(0, 0, 0);
 torusKnot.rotation.set(0, 0, 0);
 cylinder.rotation.set(0, 0, 0);
 cone.rotation.set(0, 0, 0);
 switch (mode) {
 case 'symmetric':
 cube.position.set(-4, 0, 0);
 sphere.position.set(-1.5, 0, 0);
 torusKnot.position.set(1.5, 0, 0);
 cylinder.position.set(4, 0, 0);
 cone.position.set(0, 0, -3);
 break;
 case 'linear':
 cube.position.set(-6, 0, 0);
 sphere.position.set(-3, 0, 0);
 torusKnot.position.set(0, 0, 0);
 cylinder.position.set(3, 0, 0);
 cone.position.set(6, 0, 0);
 break;
 case 'random':
 cube.position.set((Math.random() - 0.5) * 8, (Math.random() - 0.5) * 4, (Math.random() - 0.5) * 6);
 sphere.position.set((Math.random() - 0.5) * 8, (Math.random() - 0.5) * 4, (Math.random() - 0.5) * 6);
 torusKnot.position.set((Math.random() - 0.5) * 8, (Math.random() - 0.5) * 4, (Math.random() - 0.5) * 6);
 cylinder.position.set((Math.random() - 0.5) * 8, (Math.random() - 0.5) * 4, (Math.random() - 0.5) * 6);
 cone.position.set((Math.random() - 0.5) * 8, (Math.random() - 0.5) * 4, (Math.random() - 0.5) * 6);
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
 const meshes = [geometries.cube.object, geometries.sphere.object, geometries.torusKnot.object, geometries.cylinder.object, geometries.cone.object].filter(Boolean) as THREE.Mesh[];
 const intersects = raycaster.intersectObjects(meshes);
 if (selectedObject) {
 (selectedObject.material as THREE.MeshStandardMaterial).emissive.setHex(0x000000);
 }
 if (intersects.length > 0) {
 selectedObject = intersects[0].object as THREE.Mesh;
 (selectedObject.material as THREE.MeshStandardMaterial).emissive.setHex(0x333333);
 selectedGeometry.value = selectedObject.name;
 }
 else {
 selectedObject = null;
 selectedGeometry.value = null;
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

const updateGeometryColor = (color: string) => {
 if (!selectedObject) return;
 const colorValue = new THREE.Color(color);
 (selectedObject.material as THREE.MeshStandardMaterial).color.copy(colorValue);
};

const updateGeometryScale = (scale: number) => {
 geometryScale.value = scale;
 if (!selectedObject) return;
 selectedObject.scale.set(scale, scale, scale);
};

const updateMaterial = (materialType: string) => {
 currentMaterial.value = materialType;
 if (!selectedObject) return;
 const currentColor = (selectedObject.material as THREE.MeshStandardMaterial).color.getHex();
 let newMaterial: THREE.MeshStandardMaterial | THREE.MeshPhysicalMaterial;
 switch (materialType) {
 case 'metal':
 newMaterial = new THREE.MeshStandardMaterial({
 color: currentColor,
 metalness: 0.9,
 roughness: 0.15,
 envMapIntensity: 1.5
 });
 break;
 case 'rough':
 newMaterial = new THREE.MeshStandardMaterial({
 color: currentColor,
 metalness: 0.1,
 roughness: 0.9,
 envMapIntensity: 0.5
 });
 break;
 case 'glow':
 newMaterial = new THREE.MeshStandardMaterial({
 color: currentColor,
 metalness: 0.5,
 roughness: 0.3,
 emissive: currentColor,
 emissiveIntensity: 0.5,
 envMapIntensity: 1.5
 });
 break;
 case 'transparent':
 newMaterial = new THREE.MeshPhysicalMaterial({
 color: currentColor,
 metalness: 0.1,
 roughness: 0.1,
 transmission: 0.9,
 thickness: 0.5,
 transparent: true,
 opacity: 0.7,
 envMapIntensity: 1.5
 });
 break;
 default:
 return;
 }
 newMaterial.emissive.setHex(0x333333);
 const oldMaterial = selectedObject.material;
 if (Array.isArray(oldMaterial)) {
 oldMaterial.forEach(m => m.dispose());
 } else {
 oldMaterial.dispose();
 }
 selectedObject.material = newMaterial;
};
const exportJSON = () => {
 const config = {
 layout: layoutMode.value,
 animationSpeed: animationSpeed.value,
 geometries: {
 cube: { visible: geometries.cube.visible, position: geometries.cube.object?.position },
 sphere: { visible: geometries.sphere.visible, position: geometries.sphere.object?.position },
 torusKnot: { visible: geometries.torusKnot.visible, position: geometries.torusKnot.object?.position },
 cylinder: { visible: geometries.cylinder.visible, position: geometries.cylinder.object?.position },
 cone: { visible: geometries.cone.visible, position: geometries.cone.object?.position }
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
 if (geometries.cylinder.object && geometries.cylinder.visible) {
 geometries.cylinder.object.rotation.y += 0.007 * speed;
 }
 if (geometries.cone.object && geometries.cone.visible) {
 geometries.cone.object.rotation.y += 0.009 * speed;
 geometries.cone.object.rotation.x += 0.004 * speed;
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
