# twinDemo-前端源码 工程结构文档

## 1. 工程概览

- 项目名称：`twin-scene`
- 技术栈：`Vue 3`、`Vite 6`、`TypeScript`、`Pinia`、`Vue Router`、`Element Plus`
- 核心能力：二维 `GeoMaplibre` 与三维 `GeoTwin` 场景联动、业务模块面板、工具链面板、配置驱动式数字孪生场景加载
- 代码规模：`src/` 下约 `207` 个 `vue/ts/js` 源文件，`public/config/` 下 `14` 个运行时配置文件

## 2. 根目录结构

```text
twinDemo-前端源码/
├── docs/                         # 工程文档目录
├── mock/                         # Mock 目录，当前仅保留占位入口
├── public/                       # 静态资源、运行时配置、第三方 GIS/孪生库
├── src/                          # 前端主源码
├── index.html                    # HTML 入口，预加载 GeoTwin / GeoGlobe / GMB
├── package.json                  # 依赖、脚本、工程元数据
├── vite.config.ts                # Vite 构建配置
├── copy-images-plugin.ts         # 构建时复制 src 图片到 dist/src 的自定义插件
├── tsconfig*.json                # TypeScript 配置
├── eslint.config.ts              # ESLint 配置
├── babel.config.js               # Babel 配置
└── README.md                     # 原始说明文档，部分结构描述已落后于当前源码
```

## 3. 运行时资源层

### 3.1 `public/`

```text
public/
├── config/                       # 运行时业务配置
│   ├── app.js                    # 应用总配置：标题、地图加载、工具样式、开关项
│   ├── map-view.js               # 2D/3D 场景、图层树、相机、环境配置
│   ├── menu.js                   # 左侧菜单配置
│   ├── video-monitoring.js       # 视频监控配置与数据
│   ├── scheme-comparison.js      # 方案对比配置
│   ├── smart-assistant.js        # 智能助手配置
│   ├── poi-style.js              # POI 图标样式配置
│   ├── pick-query.js             # 拾取查询和属性查询配置
│   ├── person-interaction.js     # 人称交互配置
│   ├── uav-simulation.js         # 无人机仿真配置
│   ├── cadastral-management.js   # 地籍管理配置
│   ├── bim-view.js               # BIM 配置
│   ├── place-name-setting.js     # 地名配置
│   └── dictionary/               # 字典类配置
├── html/                         # 嵌入式 HTML 片段
├── images/                       # 公共图片资源
└── lib/                          # 本地第三方库
    ├── geo-maplibre/             # 二维地图库
    ├── geo-twin/                 # 三维云渲染库
    ├── gmb/                      # GMB 地图加载桥接库
    └── turf/                     # Turf 几何分析库
```

### 3.2 `index.html`

- 预加载 GIS/孪生运行时依赖：
  - `cloud-3d-1.0.0.min.js`
  - `maplibre-gl.js`
  - `GeoGlobeJS.min.js`
  - `gmb.min.js`
- 应用启动入口为 `src/main.ts`
- 该项目明显依赖浏览器全局对象，如 `window.GMB`、`window.GeoGlobe`

## 4. 源码目录结构

### 4.1 `src/` 总览

```text
src/
├── App.vue                       # 根组件，初始化主题和 app.js 配置
├── main.ts                       # Vue 启动入口，注册 Pinia / Router / Element Plus
├── assets/                       # 字体、图标、图片、全局样式
├── components/                   # 通用基础组件
├── composables/                  # 组合式逻辑复用
├── layouts/                      # 页面固定布局位
├── router/                       # 路由配置
├── stores/                       # Pinia 全局状态
├── utils/                        # 通用工具、地图工具、查询工具
└── views/                        # 视图、业务模块、工具面板、菜单、地图容器
```

### 4.2 `src/assets/`

- `fonts/`：项目定制字体，包含 `DIN`、`Azonix`、`DouyinSans` 等
- `icons/`：通用图标资源
- `images/`：业务图片资源
- `styles/`：
  - `theme.less`：主题变量
  - `main.css`：全局样式
  - `marker.less`：地图标记样式
  - `fonts.css`、`base.css`：基础样式

### 4.3 `src/components/`

```text
components/
├── card-list/                    # 卡片列表渲染能力
├── switch-panel/                 # 可切换面板容器
├── tool-panel/                   # 工具面板基类，业务面板广泛复用
└── video-player/                 # 视频播放器封装
```

### 4.4 `src/composables/`

- `useDataQuery.ts`：图层查询、视频设备查询、管线查询
- `useMapView.ts`：地图视图相关组合逻辑
- `usePanelClose.ts`：关闭面板时的副作用清理
- `useSensingLayer.ts`：感知图层逻辑

### 4.5 `src/layouts/`

布局目录按屏幕方位划分，构成主页面固定挂载位：

```text
layouts/
├── left-top/
├── center-top/
├── right-top/
├── left-center/
├── right-center/
├── left-bottom/
├── right-bottom/
└── center-bottom/
```

对应能力示例：

- `left-top`：Logo 与标题
- `center-top`：顶部二级区域
- `right-top`：图层、时间、状态
- `left-center`：左侧菜单
- `right-center`：停靠标签
- `left-bottom`：指北针、驾驶状态相关
- `right-bottom`：智能助手与工具入口
- `center-bottom`：中底部信息区

### 4.6 `src/router/`

- `router/index.ts` 使用 `createWebHashHistory`
- 当前主路由全部挂在 `src/views/index.vue` 下
- 已配置的主要业务路由：
  - `/video-monitoring`
  - `/scheme-comparison`
  - `/underground-space/underground-pipeline`
  - `/underground-space/geological-structure`
  - `/underground-space/underground-market`

### 4.7 `src/stores/`

```text
stores/
├── app.ts                        # 全局交互状态、工具激活、指令执行上下文
├── map-view.ts                   # 2D/3D 地图实例、相机、漫游、分屏状态
├── menu.ts                       # 左侧菜单状态
├── side-tab.ts                   # 停靠标签状态
├── mitt.ts                       # 事件总线
├── theme.ts                      # 主题状态
├── modules/                      # 业务模块状态
│   ├── boundless.ts
│   ├── cadastral-management.ts
│   ├── poi-style.ts
│   ├── scheme-comparison.ts
│   └── video-data.ts
├── tools/                        # 工具状态
│   ├── layer-manage.ts
│   └── measure.ts
└── widgets/                      # 小组件状态
    ├── environment.ts
    └── smart-assistant.ts
```

### 4.8 `src/utils/`

工具层是该工程的重要基础设施，主要分为几类：

- 通用工具：
  - `utils.ts`
  - `tree-util.ts`
  - `query-util.ts`
  - `handle-function-format.ts`
- GIS/孪生适配：
  - `geo-maplibre-util.ts`
  - `geo-twin-util.ts`
  - `geo-maplibre-move-util.ts`
  - `map-calc-util.ts`
- 服务与数据处理：
  - `wfs-service.ts`
  - `modules/data-converter-utils.ts`
- 多媒体与交互：
  - `hls-stream-controller.ts`
  - `drag-move.ts`
  - `mouse-msg.ts`

补充说明：

- `request.ts` 当前为空文件，尚未形成统一 HTTP 请求层

### 4.9 `src/views/`

```text
views/
├── index.vue                     # 页面总装配入口
├── map-view/                     # 地图视图与 2D/3D 容器
├── menu/                         # 左侧菜单、顶部菜单、固定菜单
├── side-tabs/                    # 侧边停靠标签
├── toolbar/                      # 工具栏
├── logo/                         # Logo 展示
├── components/                   # 业务复用组件
├── modules/                      # 业务模块
├── tools/                        # 地图工具
└── widgets/                      # 轻量业务小组件
```

#### 4.9.1 `views/map-view/`

- `MapView.vue`：地图总控组件
- `GeoMaplibreView.vue`：二维视图容器
- `GeoTwinView.vue`：三维视图容器
- `map-view-loading/`：地图加载过程 UI

#### 4.9.2 `views/modules/`

当前模块文件约 `41` 个，核心业务包括：

- `video-monitoring/`：视频监控、摄像头、无人机巡检
- `scheme-comparison/`：方案比选与分屏对比
- `cadastral-management/`：地籍管理
- `bim-view/`：BIM 视图
- `person-interaction/`：人称交互
- `uav-simulation/`：无人机仿真
- `underground-pipeline/`：地下管线
- `underground-market/`：地下商场
- `geological-structure/`：地质结构

模块目录通常由以下角色文件组成：

- `*.vue`：面板或视图组件
- `config.ts`：模块内部配置常量
- `geo-maplibre-*.ts` / `geo-twin-*.ts`：2D/3D 引擎适配逻辑
- `utils.ts`：模块专属算法与转换逻辑

#### 4.9.3 `views/tools/`

当前工具文件约 `63` 个，主要包括：

- `layer-manage/`：图层管理
- `measure/`：距离/面积量算
- `fly-point/`：绕点飞行
- `path-roam/`：路径漫游
- `pick-query/`：拾取查询
- `snapshot/`：快照
- `compass/`：指北针
- `system-setting/`：系统设置
- `analysis/`：分析工具
- `vehicle-status/`、`person-status/`、`roam-mode/`

#### 4.9.4 `views/widgets/`

- 智能助手
- 环境设置
- 其他轻量面板型功能

## 5. 启动与装配链路

```text
index.html
  -> src/main.ts
  -> App.vue
  -> router/index.ts
  -> views/index.vue
  -> MapView.vue
  -> GMB.loadMap()
  -> Pinia stores 持有 geo2D / geo3D / layerTree
  -> 各 layouts / modules / tools 按状态与路由挂载
```

关键说明：

- `App.vue` 负责读取 `/public/config/app.js`
- `MapView.vue` 负责读取 `/public/config/map-view.js`
- 菜单、视频、智能助手等模块继续从 `public/config/*.js` 读取运行时配置

## 6. 当前结构特征

- 明显采用“运行时配置驱动”模式，`public/config` 是系统的业务装配中心
- `views/modules` 与 `views/tools` 分离较清晰：前者偏业务域，后者偏通用场景工具
- 2D 与 3D 适配代码并存，很多功能采用“双实现”结构
- `ToolPanel`、`SideTab`、`Pinia Store` 共同构成业务面板框架

## 7. 当前发现的问题

- `README.md` 中的目录结构与当前真实源码已有偏差，不能直接作为最新结构说明
- `request.ts`、`mock/index.ts` 当前为空，占位性质较强
- 部分代码仍依赖 `window` 全局对象和外部脚本，类型边界较弱
- 路由配置与 `public/config/menu.js` 的菜单项并未完全覆盖全部业务模块，实际可见功能受配置控制

## 8. 建议的后续文档

若后续继续完善文档，建议补充以下专题：

- 模块接入规范文档
- `public/config` 字段说明文档
- 2D/3D 场景联动机制文档
- 地图工具开发规范文档
