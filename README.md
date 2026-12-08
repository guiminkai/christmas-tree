# Christmas Tree v18 · 3D 粒子圣诞树

纯 HTML + Canvas 单文件页面，无任何第三方依赖、不加载 CDN，双击即可打开。

在线预览：https://guiminkai.github.io/christmas-tree/
2D 极光版（v17.7）：https://guiminkai.github.io/christmas-tree/2d.html

## 这一版的做法

不用 Three.js，全部在 Canvas 2D 上自建一套 3D：

- 树叶、彩灯、雪花都是真实 3D 坐标（圆锥体 + 圆柱坐标系），每帧绕 Y 轴自转
- `project()` 做 Y 轴旋转 → X 轴俯仰 → 透视除法，远处的粒子更小、更暗、更偏青
- 树叶用极小方点绘制，靠 1/4 降采样 bloom 把硬边柔化成颗粒感
- 彩灯沿螺旋线均匀分布，贴图光斑 + `lighter` 叠加，看起来像缠绕的灯带
- 支持拖拽旋转、点击在鼠标位置迸发星光

## 自定义

打开 `index.html`，找到 `const CONFIG = {`：

```js
const CONFIG = {
  name: "……",      // 左上角署名
  greeting: "……",  // 祝福语
  particles: 5000, // 树叶粒子数
  turns: 6,        // 灯带缠绕圈数
  spin: 0.12,      // 自转速度
};
```

## 性能

粒子数按屏幕面积自动缩放（上限 5200）。低端设备可把 `particles` 调到 2500 左右；`ctx.filter` 不可用的浏览器会自动跳过 bloom。