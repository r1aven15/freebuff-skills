---
name: threejs-atmosphere
description: Атмосфера Three.js: туман (Fog, FogExp2), фон и окружение сцены (Scene.background, Scene.environment). Используй, когда сцена выглядит плоско и без глубины.
---

Туман и окружение дают глубину за одну строку кода.

Что есть:
- scene.background — цвет (Color), текстура (Texture), кубическая карта (CubeTexture) или цвет с альфой. Задаёт небо и пустоту за сценой.
- scene.environment — карта окружения для PBR-материалов: блики, отражения, мягкий свет. Делай через PMREMGenerator из процедурной сцены или из HDR/EXR (RGBELoader).
- Fog — линейный туман: new THREE.Fog(color, near, far). Объекты растворяются в цвете фона между near и far.
- FogExp2 — плотный туман: new THREE.FogExp2(color, density), density 0.01–0.05. Хорош для дыма, ночи, подводной глубины.

Правила:
1. Цвет тумана совпадай с фоном или с цветом неба у горизонта. Иначе дальние объекты станут грязным пятном.
2. Туман работает только у материалов с fog: true (по умолчанию включён). У ShaderMaterial он выключен — включай fog: true и подмешивай туман в шейдере вручную, либо собирай шейдер из встроенных чанков fog_pars и fog_fragment.
3. Не делай туман слишком густым: он не должен съедать игровые объекты. Подбирай near/far или density на глаз в браузере.
4. Для бликов на металлах и стекле обязательно scene.environment. Простой рецепт без файлов: сделай RoomEnvironment из three/addons/environments/RoomEnvironment.js и прогони через PMREMGenerator.
5. После смены окружения материалы, созданные до этого, иногда нужно обновить: material.needsUpdate = true.
6. Небо из примера: Sky.js из three/addons/objects/Sky.js — готовое физическое небо с солнцем.
7. Постобработка (свечение, виньетка) — по желанию: EffectComposer + UnrealBloomPass, но следи за FPS.

Пример:

scene.background = new THREE.Color(0x0a1020);
scene.fog = new THREE.FogExp2(0x0a1020, 0.02);

import { RoomEnvironment } from 'three/addons/environments/RoomEnvironment.js';
const pmrem = new THREE.PMREMGenerator(renderer);
scene.environment = pmrem.fromScene(new RoomEnvironment(), 0.04).texture;

Документация: https://threejs.org/docs/#api/en/scenes/Fog , FogExp2, Scene, https://threejs.org/docs/#api/en/extras/PMREMGenerator
