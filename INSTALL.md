# 中国省级行政区地图组件 - 安装指南

## 🏗️ 开发环境

- **框架**: Vue 3 + Vite
- **包管理**: pnpm
- **地图库**: Leaflet 1.9.4
- **数据源**: 阿里云 DataV 国标34省区 GeoJSON

## 📦 安装依赖

```bash
# 进入项目目录
cd F:\GIS工程与开发\代码\vue3-project

# 安装依赖（包含 leaflet）
pnpm install
```

## 🚀 启动开发服务器

```bash
# 启动开发服务器
pnpm dev

# 或使用指定端口
pnpm dev --host 0.0.0.0 --port 5174
```

## 🌐 访问地址

开发服务器启动后，访问: http://localhost:5174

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
├── package.json                     # 项目配置
└── vite.config.js                   # Vite 配置
```

## ✨ 组件功能

### 1. 地图渲染
- 使用高德地图瓦片服务
- 加载阿里云 DataV GeoJSON 边界数据
- 支持34个省级行政区（含港澳台）

### 2. 着色指标切换
- 🔹 面积：按省份面积大小渐变
- 🔹 人口：按人口数量渐变
- 🔹 GDP：按GDP数值渐变
- 🔹 拼音首字母：按拼音排序渐变

### 3. 交互功能
- ✅ 鼠标悬浮高亮 + Tooltip弹窗
- ✅ 单击省份弹出详情 Popup
- ✅ 控制台打印省份信息
- ✅ 滚轮缩放、鼠标拖拽平移

### 4. 标注功能
- 省会城市 Marker 标记
- 各省行政区名称文字标注
- 右下角南海诸岛附图

## 🎨 样式说明

- 颜色渐变：从浅橙色到深红色
- 省份边界：白色描边
- 右侧渐变色阶图例
- Scoped 样式隔离

## 📝 使用示例

```vue
<template>
  <div class="map-container">
    <ChinaProvinceMap />
  </div>
</template>

<script setup>
import ChinaProvinceMap from './components/ChinaProvinceMap.vue';
</script>

<style>
.map-container {
  width: 100%;
  height: 600px;
}
</style>
```

## 🔧 命令汇总

```bash
# 安装依赖
pnpm install

# 启动开发服务器
pnpm dev

# 构建生产版本
pnpm build

# 预览生产版本
pnpm preview
```

## 📄 数据源说明

GeoJSON 数据来源：`https://geo.datav.aliyun.com/areas_v3/bound/100000_full.json`

包含字段：
- `name`: 省份名称
- `adcode`: 行政区划代码
- `geometry`: 行政区几何边界

## 📋 技术栈版本

| 依赖 | 版本 |
|------|------|
| Vue | 3.x |
| Vite | 6.x |
| Leaflet | 1.9.4 |
| pnpm | 8.x+ |
