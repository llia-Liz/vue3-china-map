# 中国省级行政区地图可视化

基于 Vue3 + Vite + Leaflet 开发的交互式中国省级地图组件。

## ✨ 功能特性

- 🗺️ **省级边界渲染**：支持34个省级行政区（含港澳台）
- 🎨 **多指标着色**：面积、人口、GDP、拼音首字母
- 📍 **省会标记**：所有省会城市点位标注
- 💬 **交互功能**：悬浮Tooltip、点击Popup详情
- 📊 **颜色图例**：右侧渐变色阶colorbar
- 🌊 **南海诸岛附图**：右下角独立附图
- 🔄 **指标切换**：支持面积/人口/GDP/拼音首字母四种着色方式

## 🛠️ 技术栈

- **框架**: Vue 3 (Composition API)
- **构建工具**: Vite 6
- **地图库**: Leaflet 1.9.4
- **包管理**: pnpm
- **数据源**: 阿里云 DataV GeoJSON

## 📦 安装依赖

```bash
# 使用pnpm安装依赖
pnpm install
```

## 🚀 启动开发服务器

```bash
# 启动开发服务器
pnpm dev

# 或指定端口
pnpm dev --host 0.0.0.0 --port 5174
```

## 📁 项目结构

```
vue3-project/
├── src/
│   ├── components/
│   │   └── ChinaProvinceMap.vue    # 核心地图组件
│   ├── App.vue                      # 主应用组件
│   ├── main.js                      # 入口文件
│   └── style.css                    # 全局样式
├── public/                          # 静态资源
├── .gitignore                       # Git忽略配置
├── package.json                     # 项目配置
├── vite.config.js                   # Vite配置
└── README.md                        # 项目说明
```

## 📖 使用说明

1. **启动开发服务器**：`pnpm dev`
2. **访问地址**：http://localhost:5174
3. **切换指标**：点击右侧控制面板的下拉框选择着色指标
4. **交互操作**：
   - 鼠标悬浮：查看省份信息Tooltip
   - 单击省份：弹出详细信息Popup
   - 滚轮缩放：调整地图缩放级别
   - 拖拽平移：移动地图视角

## 📄 数据源

GeoJSON数据来源：阿里云DataV  
URL: `https://geo.datav.aliyun.com/areas_v3/bound/100000_full.json`

## 📝 开发规范

- 提交信息遵循 Conventional Commits
- 使用 `<script setup>` 语法
- 样式使用 scoped 隔离
- 代码注释清晰

## 📄 许可证

MIT License

## 📧 联系方式

如有问题或建议，请提交 Issue 或发送邮件。

## 📈 版本历史

- v1.0.0: 初始版本，包含中国省级地图可视化功能