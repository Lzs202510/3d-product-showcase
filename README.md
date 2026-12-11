# AURA ONE · 3D 互动产品展示站

WebGL（Three.js）3D 产品展示官网演示，双击 `index.html` 运行，需联网加载 Three.js 库（国内 CDN）。

## 功能清单

- **Hero 3D 首屏**：纯代码建模的头戴耳机（非贴图模型），支持拖拽 360° 旋转、滚轮缩放、闲置自动旋转、呼吸浮动动效
- **粒子星尘背景**：350 粒子 THREE.Points 缓慢流转，双色调 rim light 打光（青绿 + 星紫）
- **滚动叙事**：滚动时 3D 模型随页面下移自动换角度旋转，各区块 IntersectionObserver 逐个浮现
- **配色实验室**：点击色卡，Hero 与实验室两处 3D 模型实时重建换色（四款年度配色），实验室模型支持独立拖拽
- **特性卡片 / 规格表 / CTA**：悬停浮起、渐变描边等微交互，完整营销页叙事结构

## 技术要点

- Three.js r128：Torus/Cylinder/Sphere 图元组合建模，MeshStandardMaterial 金属度/粗糙度调质感
- 手写拖拽旋转 + 缓动插值（lerp），无 OrbitControls 外部依赖
- 双场景双渲染器复用同一建模函数

## 适用场景

3C 数码 / 美妆 / 家居 / 潮玩等需要高端官网与产品 3D 展示的品牌客户，换模型即可复用整套交互框架。

> 备注：耳机为代码建模的示意形态，接入客户的真实 glTF 模型只需替换 `buildHeadphone()` 为 GLTFLoader 加载。
