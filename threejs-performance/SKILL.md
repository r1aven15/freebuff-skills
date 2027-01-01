---
name: threejs-performance
description: Геометрия и производительность Three.js: BufferGeometry, InstancedMesh, WebGLRenderer, оптимизация кадра. Используй, когда 3D-сцена тормозит или нужно много объектов.
---

Сначала измерь, потом оптимизируй. Открой DevTools, посмотри FPS и число draw calls (renderer.info.render.calls).

Что есть:
- BufferGeometry — геометрия из массивов вершин, нормалей и UV. Создавай один раз и переиспользуй. Удаляй старые dispose(), когда объект больше не нужен.
- InstancedMesh — много одинаковых объектов за один вызов отрисовки: деревья, камни, пули, искры. Матрицы через setMatrixAt(index, matrix), цвета через setColorAt. После правок ставь instanceMatrix.needsUpdate = true.
- WebGLRenderer — настройки: antialias (для 3D обычно true), powerPreference: 'high-performance', pixelRatio = Math.min(window.devicePixelRatio, 2), shadowMap.enabled и нужный тип.

Правила:
1. Держи число draw calls меньше 100 на сцену. Много одинаковых мешей — InstancedMesh. Много статичных разных — слей геометрию в одну.
2. В цикле анимации не создавай новые Vector3, Matrix4, Color, материалы и геометрии. Заведи их один раз снаружи и меняй значение (set, copy).
3. pixelRatio ограничивай двойкой. На телефонах это главный выигрыш FPS.
4. Текстуры и геометрии, которые ушли из сцены, освобождай через dispose() и удаляй из сцены.
5. Анимация через renderer.setAnimationLoop(fn) — так работает и обычный экран, и VR, и остановка через setAnimationLoop(null).
6. При изменении размера окна: camera.aspect = width / height; camera.updateProjectionMatrix(); renderer.setSize(width, height).
7. Для отладки: renderer.info.render.calls, triangles, wireframe, Stats.js. Не гадай — смотри число.
8. Сначала замер FPS до, потом после. Без замера не говори, что стало быстрее.

Пример InstancedMesh:

const count = 500;
const mesh = new THREE.InstancedMesh(new THREE.BoxGeometry(1, 1, 1), new THREE.MeshStandardMaterial({ color: 0x88aaee }), count);
const dummy = new THREE.Object3D();
for (let i = 0; i < count; i++) {
  dummy.position.set((Math.random() - 0.5) * 60, 0.5, (Math.random() - 0.5) * 60);
  dummy.rotation.y = Math.random() * Math.PI;
  dummy.updateMatrix();
  mesh.setMatrixAt(i, dummy.matrix);
}
mesh.instanceMatrix.needsUpdate = true;
scene.add(mesh);

Документация: https://threejs.org/docs/#api/en/core/BufferGeometry , InstancedMesh, WebGLRenderer
