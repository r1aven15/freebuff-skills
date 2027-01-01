---
name: threejs-lighting
description: Свет и тени в Three.js: DirectionalLight, HemisphereLight, PointLight, SpotLight, настройка теней. Используй, когда сцена плоская, тёмная или нужно добавить объём и атмосферу.
---

Ставь свет по назначению. Хорошая сцена обычно использует 2–3 источника, а не один.

Когда что брать:
- DirectionalLight — солнце или луна. Лучи параллельны, тень ровная. Двигать свет далеко, от места не зависит.
- HemisphereLight — заливка: цвет неба сверху, цвет земли снизу. Убирает чёрные провалы в тенях. Тени не даёт.
- PointLight — лампа или искра: светит во все стороны, есть distance и decay.
- SpotLight — прожектор: angle (ширина конуса), penumbra (мягкость края 0–1), decay, distance. Годится для акцента на герое.
- Тени: castShadow у света, castShadow у объектов, receiveShadow у пола и стен. Тени дорогие: включай их только у главного света.

Правила:
1. Схема для сцены: ключевой DirectionalLight (солнце) + HemisphereLight (заливка) + один акцентный PointLight или SpotLight. Этого достаточно.
2. Цвет: солнце тёплое (0xfff2d0), небо голубое (0x88bbff), земля тёмная (0x334455). Не ставь белый свет с яркостью 10 — лучше несколько источников.
3. В новых версиях Three (r155+) свет использует физические единицы. Если PointLight почти не виден, увеличь intensity (например 20–100) или уменьши decay до 1.
4. Тени направленного света: задай границы shadow.camera (left, right, top, bottom) под размер сцены, иначе тень либо мыльная, либо обрезана. shadow.mapSize = 1024 или 2048.
5. Артефакты теней: shadow.bias = -0.0005, normalBias = 0.02. Полосы на поверхности — уменьши mapSize или сдвинь границы.
6. Включи renderer.shadowMap.enabled = true; renderer.shadowMap.type = THREE.PCFSoftShadowMap (мягкие тени).
7. Для тёплой картинки добавь тонмаппинг ACESFilmicToneMapping.
8. Проверь кадр в браузере: нет ли чёрных провалов, пересвета, шума теней.

Пример:

const sun = new THREE.DirectionalLight(0xfff2d0, 2.5);
sun.position.set(6, 10, 4);
sun.castShadow = true;
sun.shadow.mapSize.set(2048, 2048);
sun.shadow.camera.left = -15; sun.shadow.camera.right = 15;
sun.shadow.camera.top = 15; sun.shadow.camera.bottom = -15;
sun.shadow.bias = -0.0005;
scene.add(sun);

const sky = new THREE.HemisphereLight(0x88bbff, 0x334455, 0.8);
scene.add(sky);

Документация: https://threejs.org/docs/#api/en/lights/DirectionalLight , HemisphereLight, PointLight, SpotLight, https://threejs.org/docs/#api/en/lights/shadows/LightShadow
