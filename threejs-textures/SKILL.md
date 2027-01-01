---
name: threejs-textures
description: Текстуры в Three.js: Texture, TextureLoader, CubeTexture, цветовые пространства, повторы и фильтры. Используй, когда нужно добавить детализацию поверхностям или фон-небо.
---

Текстурой улучшай поверхность: цвет, рельеф, шероховатость, нормы.

Что есть:
- Texture — сама текстура: картинки с диска, canvas или data-URL. Настройки: colorSpace, wrapS/wrapT, repeat, offset, anisotropy, minFilter/magFilter.
- TextureLoader — загрузка PNG/JPG/WebP по URL. loadAsync возвращает promise. Загружай заранее и переиспользуй одну текстуру на несколько материалов.
- CubeTexture — набор из 6 картинок (куб): небо, скайбокс, отражения. Делай через CubeTextureLoader или из эквиректангулярной картинки через PMREMGenerator.

Правила:
1. Цветовые карты (albedo, map, emissiveMap) помечай texture.colorSpace = THREE.SRGBColorSpace. Карты данных (normalMap, roughnessMap, metalnessMap, aoMap, displacementMap) оставляй линейными. Не перепутай — иначе цвета и блеск врут.
2. Размеры бери степенью двойки (256, 512, 1024). Так работают мипмапы и тайлинг.
3. Повтор: texture.wrapS = texture.wrapT = THREE.RepeatWrapping; texture.repeat.set(4, 4). Для пола и стен с большими площадями это обязательно.
4. Резкость под углом: texture.anisotropy = renderer.capabilities.getMaxAnisotropy().
5. Не грузи огромные картинки ради мелких деталей. Лучше 512 с хорошим рельефом, чем 4096 без него.
6. Мелкие детали (царапины, шум, звёзды) делай процедурно через canvas: рисуешь 2D-контекстом и создаёшь new THREE.CanvasTexture(canvas). Без внешних файлов.
7. Нормальные карты усиливай через normalScale (например 1.5), но не доводи до пластики.
8. Скайбокс: scene.background = cubeTexture, а для отражений — scene.environment = pmremTexture (см. threejs-atmosphere).

Пример:

const loader = new THREE.TextureLoader();
const map = await loader.loadAsync('/tex/wood_color.jpg');
map.colorSpace = THREE.SRGBColorSpace;
map.wrapS = map.wrapT = THREE.RepeatWrapping;
map.repeat.set(3, 3);
map.anisotropy = renderer.capabilities.getMaxAnisotropy();

const normal = await loader.loadAsync('/tex/wood_normal.jpg');
normal.colorSpace = THREE.NoColorSpace;

const material = new THREE.MeshStandardMaterial({ map, normalMap: normal, roughness: 0.7 });

Документация: https://threejs.org/docs/#api/en/textures/Texture , TextureLoader, CubeTexture
