<template>
  <div id="app">
    <!-- 页面头部 -->
    <header class="app-header">
      <h1>🌍 中国省级行政区地图可视化</h1>
      <p class="subtitle">基于 Vite + Vue3 + Leaflet 开发</p>
    </header>
    
    <!-- 地图组件 -->
    <main class="app-main">
      <ChinaProvinceMap />
    </main>
    
    <!-- 页面底部 -->
    <footer class="app-footer">
      <p>数据源：阿里云 DataV | 地图服务：高德地图</p>
      <p>© 2024 WebGIS 开发实践</p>
    </footer>
  </div>
</template>

<script setup>
import ChinaProvinceMap from './components/ChinaProvinceMap.vue';
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
}

#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.app-header {
  text-align: center;
  padding: 30px 20px;
  color: white;
}

.app-header h1 {
  font-size: 32px;
  margin-bottom: 10px;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
}

.subtitle {
  font-size: 16px;
  opacity: 0.9;
}

.app-main {
  flex: 1;
  padding: 0 20px 20px;
}

.app-footer {
  text-align: center;
  padding: 20px;
  color: rgba(255, 255, 255, 0.8);
  font-size: 14px;
}

.app-footer p {
  margin-bottom: 5px;
}

.app-footer p:last-child {
  margin-bottom: 0;
}
</style>