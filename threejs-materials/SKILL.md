---
name: threejs-materials
description: Материалы Three.js для красивой графики: PBR (MeshStandardMaterial, MeshPhysicalMaterial), свои шейдеры (ShaderMaterial) и тени (ShadowMaterial). Используй, когда нужно поднять качество 3D-графики в сцене Three.js.
---

Поднимай качество материалов по шагам. Сначала базовые PBR, потом физика, потом шейдеры.

Когда что брать:
- MeshStandardMaterial — база для почти всего: металл, камень, дерево, краска. Настройки: color, roughness (0 — зеркало, 1 — матовый), metalness (0 — неметалл, 1 — металл), map, normalMap, roughnessMap, metalnessMap, aoMap, emissive.
- MeshPhysicalMaterial — то же плюс продвинутая физика: clearcoat (лак), clearcoatRoughness, sheen (ткань), transmission (стекло, вода), thickness, ior, iridescence (переливы).
- ShaderMaterial — свой шейдер на GLSL, когда стандартных материалов мало. Uniforms: время, цвет, текстуры. Fog по умолчанию выключен: добавь fog: true и подмешивай туман вручную.
- ShadowMaterial — невидимая плоскость, которая показывает только тень. Нужна, чтобы тень лежала на фоне или на полу без самого меша.

Правила:
1. PBR-материал без света и без карты окружения выглядит тёмным и «пластиковым». Делай scene.environment (см. скилл threejs-atmosphere) и ставь свет (см. threejs-lighting).
2. metalness: 1 без environment даёт чёрный цвет. Металлу всегда нужна карта окружения.
3. Разнообразь поверхность: roughnessMap и normalMap убирают «идеальную гладь». Одна и та же шероховатость на всём меше смотрится дёшево.
4. Не делай чистый белый цвет 0xffffff и roughness 0 на всём. Бери чуть тёплые или холодные оттенки, roughness 0.4–0.8 для обычных поверхностей.
5. Настрой тонмаппинг: renderer.toneMapping = THREE.ACESFilmicToneMapping; renderer.outputColorSpace = THREE.SRGBColorSpace. Иначе яркие цвета выжигаются.
6. Для стекла и воды используй MeshPhysicalMaterial с transmission: 1, roughness 0.05, ior 1.5, thickness 0.5, а не прозрачность через opacity.
7. Свои шейдеры держи простыми: vertex и fragment, uniforms через объект. Для анимации передавай uniform time и обновляй его в цикле.
8. После правок проверь картинку в браузере. Сравни до и после.

Пример PBR:

import * as THREE from 'three';
const material = new THREE.MeshPhysicalMaterial({
  color: 0xb8b8c0,
  metalness: 0.9,
  roughness: 0.25,
  clearcoat: 0.4,
  clearcoatRoughness: 0.15,
});

Пример ShaderMaterial:

const material = new THREE.ShaderMaterial({
  uniforms: { time: { value: 0 }, color: { value: new THREE.Color(0x3399ff) } },
  vertexShader: `varying vec2 vUv; void main() { vUv = uv; gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0); }`,
  fragmentShader: `uniform float time; uniform vec3 color; varying vec2 vUv; void main() { float a = 0.5 + 0.5 * sin(vUv.x * 10.0 + time); gl_FragColor = vec4(color * a, 1.0); }`,
});
material.uniforms.time.value = elapsed;

Документация: https://threejs.org/docs/#api/en/materials/MeshStandardMaterial , MeshPhysicalMaterial, ShaderMaterial, ShadowMaterial.
