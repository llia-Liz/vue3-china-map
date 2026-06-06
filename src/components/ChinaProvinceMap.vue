<template>
  <div class="china-map-container">
    <!-- 地图主体 -->
    <div ref="mapRef" class="map-wrapper"></div>
    
    <!-- 右侧控制面板 -->
    <div class="control-panel">
      <!-- 标题 -->
      <h3 class="panel-title">🗺️ 中国省级行政区地图</h3>
      
      <!-- 指标切换 -->
      <div class="indicator-switch">
        <span class="switch-label">着色指标：</span>
        <select v-model="currentIndicator" class="switch-select">
          <option value="area">面积</option>
          <option value="population">人口</option>
          <option value="gdp">GDP</option>
          <option value="pinyin">拼音首字母</option>
        </select>
      </div>
      
      <!-- 颜色图例 -->
      <div class="colorbar-section">
        <span class="colorbar-label">{{ indicatorLabels[currentIndicator] }}</span>
        <div class="colorbar">
          <div 
            v-for="(color, index) in colorScale" 
            :key="index" 
            class="colorbar-block"
            :style="{ backgroundColor: color }"
          ></div>
        </div>
        <div class="colorbar-labels">
          <span>低</span>
          <span>高</span>
        </div>
      </div>
      
      <!-- 统计信息 -->
      <div class="stats-section">
        <div class="stat-item">
          <span class="stat-label">省级行政区</span>
          <span class="stat-value">34</span>
        </div>
        <div class="stat-item">
          <span class="stat-label">总人口</span>
          <span class="stat-value">{{ totalPopulation.toLocaleString() }}万</span>
        </div>
        <div class="stat-item">
          <span class="stat-label">总面积</span>
          <span class="stat-value">{{ totalArea.toLocaleString() }}万km²</span>
        </div>
      </div>
      
      <!-- 操作提示 -->
      <div class="tips-section">
        <h4>💡 操作提示</h4>
        <ul>
          <li>🖱️ 鼠标悬浮查看详情</li>
          <li>👆 单击查看详细信息</li>
          <li>🔍 滚轮缩放地图</li>
          <li>🤚 拖拽平移地图</li>
        </ul>
      </div>
    </div>
    
    <!-- 南海诸岛附图 -->
    <div class="south-china-sea-map">
      <div class="map-title">南海诸岛</div>
      <div ref="southChinaSeaRef" class="map-mini"></div>
    </div>
    
    <!-- 悬浮Tooltip -->
    <div 
      v-if="tooltipVisible" 
      class="custom-tooltip"
      :style="{ left: tooltipX + 'px', top: tooltipY + 'px' }"
    >
      <div class="tooltip-name">{{ tooltipData.name }}</div>
      <div class="tooltip-data">
        <span>{{ indicatorLabels[currentIndicator] }}：{{ tooltipData.value }}</span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue';
import L from 'leaflet';
import 'leaflet/dist/leaflet.css';

// ========================================
// 响应式状态
// ========================================
const mapRef = ref(null);
const southChinaSeaRef = ref(null);
const map = ref(null);
const southChinaSeaMap = ref(null);
const geoJsonLayer = ref(null);
const currentIndicator = ref('area');
const tooltipVisible = ref(false);
const tooltipX = ref(0);
const tooltipY = ref(0);
const tooltipData = ref({ name: '', value: '' });

// ========================================
// 指标标签映射
// ========================================
const indicatorLabels = {
  area: '面积 (km²)',
  population: '人口 (万)',
  gdp: 'GDP (亿元)',
  pinyin: '拼音首字母'
};

// ========================================
// 颜色渐变配置
// ========================================
const colorScale = [
  '#fff5eb',
  '#fddfb3',
  '#fdcdac',
  '#fdbb84',
  '#fc8d62',
  '#ef5350',
  '#e74c3c',
  '#c0392b',
  '#990000'
];

// ========================================
// 中国省级行政区数据（含港澳台）
// ========================================
const provinceStats = {
  '北京市': { area: 16411, population: 2184, gdp: 4376, pinyin: 'B', capital: [39.9042, 116.4074] },
  '天津市': { area: 11966, population: 1363, gdp: 1631, pinyin: 'T', capital: [39.0842, 117.2009] },
  '河北省': { area: 188800, population: 7420, gdp: 4237, pinyin: 'H', capital: [38.0428, 114.5149] },
  '山西省': { area: 156700, population: 3481, gdp: 2564, pinyin: 'S', capital: [37.8706, 112.5489] },
  '内蒙古自治区': { area: 1183000, population: 2401, gdp: 2316, pinyin: 'N', capital: [40.8414, 111.7519] },
  '辽宁省': { area: 145900, population: 4191, gdp: 3199, pinyin: 'L', capital: [41.8057, 123.4315] },
  '吉林省': { area: 187400, population: 2347, gdp: 1307, pinyin: 'J', capital: [43.8171, 125.3235] },
  '黑龙江省': { area: 473000, population: 3099, gdp: 1890, pinyin: 'H', capital: [45.8038, 126.5350] },
  '上海市': { area: 6340, population: 2487, gdp: 4722, pinyin: 'S', capital: [31.2304, 121.4737] },
  '江苏省': { area: 107200, population: 8515, gdp: 12298, pinyin: 'J', capital: [32.0603, 118.7969] },
  '浙江省': { area: 105500, population: 6577, gdp: 8864, pinyin: 'Z', capital: [30.2741, 120.1551] },
  '安徽省': { area: 140100, population: 6127, gdp: 4505, pinyin: 'A', capital: [31.8206, 117.2272] },
  '福建省': { area: 121400, population: 4188, gdp: 5311, pinyin: 'F', capital: [26.0745, 119.2965] },
  '江西省': { area: 166900, population: 4528, gdp: 3207, pinyin: 'J', capital: [28.6820, 115.8579] },
  '山东省': { area: 157100, population: 10162, gdp: 9207, pinyin: 'S', capital: [36.6512, 117.1201] },
  '河南省': { area: 167000, population: 9872, gdp: 6134, pinyin: 'H', capital: [34.7466, 113.6253] },
  '湖北省': { area: 185900, population: 5844, gdp: 5373, pinyin: 'H', capital: [30.5928, 114.3055] },
  '湖南省': { area: 211800, population: 6604, gdp: 4867, pinyin: 'H', capital: [28.2282, 112.9388] },
  '广东省': { area: 179800, population: 12656, gdp: 13457, pinyin: 'G', capital: [23.1291, 113.2644] },
  '广西壮族自治区': { area: 236700, population: 5047, gdp: 2630, pinyin: 'G', capital: [22.8170, 108.3665] },
  '海南省': { area: 35400, population: 1020, gdp: 681, pinyin: 'H', capital: [20.0174, 110.3492] },
  '重庆市': { area: 82400, population: 3213, gdp: 3370, pinyin: 'C', capital: [29.5630, 106.5516] },
  '四川省': { area: 486000, population: 8372, gdp: 5674, pinyin: 'S', capital: [30.5728, 104.0668] },
  '贵州省': { area: 176200, population: 3856, gdp: 2016, pinyin: 'G', capital: [26.6470, 106.6302] },
  '云南省': { area: 394100, population: 4693, gdp: 3240, pinyin: 'Y', capital: [25.0389, 102.7183] },
  '西藏自治区': { area: 1230000, population: 366, gdp: 239, pinyin: 'X', capital: [29.6500, 91.1000] },
  '陕西省': { area: 205800, population: 3956, gdp: 3318, pinyin: 'S', capital: [34.3416, 108.9398] },
  '甘肃省': { area: 454400, population: 2490, gdp: 1120, pinyin: 'G', capital: [36.0611, 103.8343] },
  '青海省': { area: 722300, population: 594, gdp: 361, pinyin: 'Q', capital: [36.6171, 101.7782] },
  '宁夏回族自治区': { area: 66400, population: 725, gdp: 562, pinyin: 'N', capital: [38.4872, 106.2309] },
  '新疆维吾尔自治区': { area: 1660000, population: 2587, gdp: 1774, pinyin: 'X', capital: [43.8256, 87.6168] },
  '香港特别行政区': { area: 1106, population: 741, gdp: 3681, pinyin: 'X', capital: [22.3193, 114.1694] },
  '澳门特别行政区': { area: 32.9, population: 68, gdp: 261, pinyin: 'A', capital: [22.1987, 113.5439] },
  '台湾省': { area: 36000, population: 2356, gdp: 6130, pinyin: 'T', capital: [25.0330, 121.5654] }
};

// ========================================
// 计算属性
// ========================================
const totalPopulation = computed(() => {
  return Object.values(provinceStats).reduce((sum, p) => sum + p.population, 0);
});

const totalArea = computed(() => {
  return Math.round(Object.values(provinceStats).reduce((sum, p) => sum + p.area, 0) / 10000);
});

// ========================================
// 获取颜色值
// ========================================
function getColor(name, indicator) {
  const province = provinceStats[name];
  if (!province) return colorScale[0];
  
  let value;
  if (indicator === 'pinyin') {
    // 拼音首字母按字母顺序排序
    const letters = 'ABCDEFGHJKLMNOPQRSTWXYZ';
    value = letters.indexOf(province.pinyin) / letters.length;
  } else {
    const values = Object.values(provinceStats).map(p => p[indicator]);
    const min = Math.min(...values);
    const max = Math.max(...values);
    value = (province[indicator] - min) / (max - min);
  }
  
  const index = Math.min(Math.floor(value * colorScale.length), colorScale.length - 1);
  return colorScale[index];
}

// ========================================
// 获取显示值
// ========================================
function getDisplayValue(name, indicator) {
  const province = provinceStats[name];
  if (!province) return '';
  
  const value = province[indicator];
  if (indicator === 'area') return `${value.toLocaleString()} km²`;
  if (indicator === 'population') return `${value.toLocaleString()} 万`;
  if (indicator === 'gdp') return `${value.toLocaleString()} 亿`;
  if (indicator === 'pinyin') return province.pinyin;
  return value;
}

// ========================================
// 加载GeoJSON数据
// ========================================
async function loadGeoJSON() {
  try {
    // 使用阿里云DataV的GeoJSON数据（通过GitHub获取）
    const response = await fetch('https://geo.datav.aliyun.com/areas_v3/bound/100000_full.json');
    const data = await response.json();
    return data;
  } catch (error) {
    console.error('加载GeoJSON失败:', error);
    return null;
  }
}

// ========================================
// 初始化主地图
// ========================================
async function initMainMap() {
  if (!mapRef.value) return;
  
  // 创建地图实例
  map.value = L.map(mapRef.value, {
    center: [35.0, 105.0],
    zoom: 5,
    minZoom: 4,
    maxZoom: 12,
    zoomControl: false
  });
  
  // 添加缩放控件
  L.control.zoom({ position: 'topright' }).addTo(map.value);
  
  // 添加高德地图瓦片
  L.tileLayer('https://webrd0{s}.is.autonavi.com/appmaptile?lang=zh_cn&size=1&scale=1&style=7&x={x}&y={y}&z={z}', {
    subdomains: ['1', '2', '3', '4'],
    maxZoom: 18,
    attribution: '© 高德地图 | © DataV'
  }).addTo(map.value);
  
  // 加载GeoJSON数据
  const geoJsonData = await loadGeoJSON();
  if (geoJsonData) {
    renderGeoJSON(geoJsonData);
  }
}

// ========================================
// 渲染GeoJSON图层
// ========================================
function renderGeoJSON(data) {
  // 移除旧图层
  if (geoJsonLayer.value) {
    map.value.removeLayer(geoJsonLayer.value);
  }
  
  // 创建GeoJSON图层
  geoJsonLayer.value = L.geoJSON(data, {
    style: function(feature) {
      const name = feature.properties.name;
      return {
        fillColor: getColor(name, currentIndicator.value),
        weight: 1,
        opacity: 1,
        color: '#ffffff',
        fillOpacity: 0.75
      };
    },
    onEachFeature: function(feature, layer) {
      const name = feature.properties.name;
      
      // 添加文字标注
      const center = getCenter(feature.geometry);
      if (center) {
        L.marker(center, {
          icon: L.divIcon({
            className: 'province-label',
            html: `<span>${name}</span>`,
            iconSize: [80, 20],
            iconAnchor: [40, 10]
          })
        }).addTo(map.value);
      }
      
      // 事件监听
      layer.on({
        mouseover: function(e) {
          handleMouseOver(e, name);
        },
        mouseout: function(e) {
          handleMouseOut(e);
        },
        click: function(e) {
          handleClick(e, name);
        }
      });
    }
  }).addTo(map.value);
  
  // 添加省会标记
  addCapitalMarkers();
}

// ========================================
// 获取几何中心点
// ========================================
function getCenter(geometry) {
  if (!geometry) return null;
  
  let coords = [];
  if (geometry.type === 'Polygon') {
    coords = geometry.coordinates[0];
  } else if (geometry.type === 'MultiPolygon') {
    coords = geometry.coordinates[0][0];
  } else {
    return null;
  }
  
  const lats = coords.map(c => c[1]);
  const lngs = coords.map(c => c[0]);
  const centerLat = (Math.min(...lats) + Math.max(...lats)) / 2;
  const centerLng = (Math.min(...lngs) + Math.max(...lngs)) / 2;
  
  return [centerLat, centerLng];
}

// ========================================
// 添加省会标记
// ========================================
function addCapitalMarkers() {
  Object.entries(provinceStats).forEach(([name, data]) => {
    L.marker(data.capital, {
      icon: L.divIcon({
        className: 'capital-marker',
        html: '<div class="marker-dot"></div>',
        iconSize: [16, 16],
        iconAnchor: [8, 8]
      })
    }).addTo(map.value)
    .bindPopup(`<strong>${name}</strong><br>${data.capital[0].toFixed(4)}°N, ${data.capital[1].toFixed(4)}°E`);
  });
}

// ========================================
// 鼠标悬浮事件
// ========================================
function handleMouseOver(e, name) {
  const layer = e.target;
  
  // 高亮边框
  layer.setStyle({
    weight: 3,
    color: '#667eea',
    fillOpacity: 0.9
  });
  layer.bringToFront();
  
  // 更新Tooltip
  const stats = provinceStats[name];
  tooltipData.value = {
    name: name,
    value: getDisplayValue(name, currentIndicator.value)
  };
  
  // 更新Tooltip位置
  const container = map.value.getContainer();
  tooltipX.value = e.originalEvent.clientX - container.getBoundingClientRect().left + 15;
  tooltipY.value = e.originalEvent.clientY - container.getBoundingClientRect().top - 50;
  tooltipVisible.value = true;
}

// ========================================
// 鼠标离开事件
// ========================================
function handleMouseOut(e) {
  tooltipVisible.value = false;
  
  // 重置样式
  if (geoJsonLayer.value) {
    geoJsonLayer.value.resetStyle(e.target);
  }
}

// ========================================
// 点击事件
// ========================================
function handleClick(e, name) {
  const stats = provinceStats[name];
  
  // 聚焦到省份
  map.value.fitBounds(e.target.getBounds(), { padding: [50, 50] });
  
  // 弹出详情
  const popupContent = `
    <div class="popup-content">
      <h3>${name}</h3>
      <div class="popup-row">
        <span class="popup-label">省会/首府：</span>
        <span class="popup-value">${stats?.capital ? '已标记' : '未知'}</span>
      </div>
      <div class="popup-row">
        <span class="popup-label">面积：</span>
        <span class="popup-value">${stats?.area?.toLocaleString() || '-'} km²</span>
      </div>
      <div class="popup-row">
        <span class="popup-label">人口：</span>
        <span class="popup-value">${stats?.population?.toLocaleString() || '-'} 万</span>
      </div>
      <div class="popup-row">
        <span class="popup-label">GDP：</span>
        <span class="popup-value">${stats?.gdp?.toLocaleString() || '-'} 亿元</span>
      </div>
    </div>
  `;
  
  L.popup({ maxWidth: 300 })
    .setLatLng(e.latlng)
    .setContent(popupContent)
    .openOn(map.value);
  
  // 控制台打印信息
  console.log(`📍 ${name} 详细信息:`);
  console.log(`   面积: ${stats?.area?.toLocaleString() || '-'} km²`);
  console.log(`   人口: ${stats?.population?.toLocaleString() || '-'} 万`);
  console.log(`   GDP: ${stats?.gdp?.toLocaleString() || '-'} 亿元`);
  console.log(`   坐标: ${stats?.capital?.[0]?.toFixed(4) || '-'}°N, ${stats?.capital?.[1]?.toFixed(4) || '-'}°E`);
}

// ========================================
// 初始化南海诸岛附图
// ========================================
function initSouthChinaSeaMap() {
  if (!southChinaSeaRef.value) return;
  
  southChinaSeaMap.value = L.map(southChinaSeaRef.value, {
    center: [15.5, 114.5],
    zoom: 8,
    minZoom: 6,
    maxZoom: 10,
    zoomControl: false,
    dragging: false
  });
  
  // 添加高德地图瓦片
  L.tileLayer('https://webrd0{s}.is.autonavi.com/appmaptile?lang=zh_cn&size=1&scale=1&style=7&x={x}&y={y}&z={z}', {
    subdomains: ['1', '2', '3', '4'],
    maxZoom: 18,
    attribution: ''
  }).addTo(southChinaSeaMap.value);
  
  // 添加南沙群岛标记
  L.marker([15.8, 114.2], {
    icon: L.divIcon({
      className: 'island-marker',
      html: '<div>●</div>',
      iconSize: [10, 10],
      iconAnchor: [5, 5]
    })
  }).addTo(southChinaSeaMap.value)
  .bindPopup('南沙群岛');
}

// ========================================
// 监听指标切换
// ========================================
watch(currentIndicator, (newVal) => {
  if (geoJsonLayer.value) {
    geoJsonLayer.value.eachLayer(layer => {
      const name = layer.feature?.properties?.name;
      layer.setStyle({
        fillColor: getColor(name, newVal)
      });
    });
  }
});

// ========================================
// 生命周期钩子
// ========================================
onMounted(() => {
  initMainMap();
  initSouthChinaSeaMap();
});

onUnmounted(() => {
  if (map.value) {
    map.value.remove();
  }
  if (southChinaSeaMap.value) {
    southChinaSeaMap.value.remove();
  }
});
</script>

<style scoped>
.china-map-container {
  position: relative;
  width: 100%;
  height: 600px;
  display: flex;
  gap: 20px;
}

.map-wrapper {
  flex: 1;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
}

.control-panel {
  width: 280px;
  background: white;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.panel-title {
  font-size: 18px;
  color: #333;
  margin: 0;
  padding-bottom: 15px;
  border-bottom: 2px solid #667eea;
}

.indicator-switch {
  display: flex;
  align-items: center;
  gap: 10px;
}

.switch-label {
  font-size: 14px;
  color: #666;
}

.switch-select {
  flex: 1;
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 14px;
  background: white;
  cursor: pointer;
}

.colorbar-section {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.colorbar-label {
  font-size: 13px;
  color: #666;
}

.colorbar {
  display: flex;
  height: 20px;
  border-radius: 4px;
  overflow: hidden;
}

.colorbar-block {
  flex: 1;
}

.colorbar-labels {
  display: flex;
  justify-content: space-between;
  font-size: 12px;
  color: #999;
}

.stats-section {
  background: #f8f9fa;
  border-radius: 8px;
  padding: 15px;
}

.stat-item {
  display: flex;
  justify-content: space-between;
  margin-bottom: 10px;
}

.stat-item:last-child {
  margin-bottom: 0;
}

.stat-label {
  font-size: 13px;
  color: #666;
}

.stat-value {
  font-size: 13px;
  font-weight: bold;
  color: #333;
}

.tips-section {
  background: #fff5eb;
  border-radius: 8px;
  padding: 15px;
}

.tips-section h4 {
  margin: 0 0 10px 0;
  font-size: 14px;
  color: #333;
}

.tips-section ul {
  margin: 0;
  padding-left: 20px;
}

.tips-section li {
  font-size: 13px;
  color: #666;
  margin-bottom: 5px;
}

.south-china-sea-map {
  position: absolute;
  bottom: 20px;
  right: 320px;
  width: 180px;
  background: white;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.map-title {
  text-align: center;
  font-size: 12px;
  color: #666;
  padding: 5px;
  background: #f8f9fa;
  border-bottom: 1px solid #eee;
}

.map-mini {
  height: 100px;
}

.custom-tooltip {
  position: absolute;
  background: rgba(0, 0, 0, 0.85);
  color: white;
  padding: 10px 15px;
  border-radius: 6px;
  pointer-events: none;
  z-index: 1000;
  min-width: 120px;
}

.tooltip-name {
  font-weight: bold;
  font-size: 14px;
  margin-bottom: 5px;
}

.tooltip-data {
  font-size: 12px;
  opacity: 0.9;
}

/* 自定义标记样式 */
.province-label span {
  font-size: 12px;
  color: #333;
  font-weight: 500;
  white-space: nowrap;
  background: rgba(255, 255, 255, 0.9);
  padding: 2px 6px;
  border-radius: 3px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.capital-marker .marker-dot {
  width: 12px;
  height: 12px;
  background: #e74c3c;
  border-radius: 50%;
  border: 3px solid white;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
}

.island-marker div {
  font-size: 8px;
  color: #e74c3c;
}

/* Popup样式 */
.popup-content h3 {
  margin: 0 0 12px 0;
  color: #667eea;
  font-size: 16px;
}

.popup-row {
  display: flex;
  justify-content: space-between;
  margin-bottom: 8px;
  font-size: 13px;
}

.popup-label {
  color: #666;
}

.popup-value {
  color: #333;
  font-weight: 500;
}
</style>