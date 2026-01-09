<template>
  <view class="home-container">
    <!-- 顶部轮播图 -->
    <swiper 
      class="banner-swiper" 
      :indicator-dots="true" 
      :autoplay="true" 
      :interval="3000" 
      :duration="500"
      indicator-color="rgba(255, 255, 255, 0.3)"
      indicator-active-color="#FF4444"
      :circular="true"
    >
      <swiper-item v-for="(item, index) in bannerList" :key="index">
        <view class="banner-section">
          <view class="banner-content">
            <view class="banner-text">
              <text class="banner-title">{{ item.title }}</text>
              <text class="banner-subtitle">{{ item.subtitle }}</text>
            </view>
            <button class="learn-more-btn" @click="handleLearnMore">了解更多</button>
          </view>
          <view class="banner-illustration">
            <view class="anime-character">
              <view v-if="index === 0">
                <svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg" class="character-svg">
                  <ellipse cx="100" cy="130" rx="40" ry="50" fill="#FFB6C1"/>
                  <circle cx="100" cy="70" r="45" fill="#FFE4E1"/>
                  <circle cx="85" cy="65" r="6" fill="#000"/>
                  <circle cx="115" cy="65" r="6" fill="#000"/>
                  <circle cx="87" cy="63" r="2" fill="#fff"/>
                  <circle cx="117" cy="63" r="2" fill="#fff"/>
                  <path d="M 90 80 Q 100 90, 110 80" stroke="#000" stroke-width="2" fill="none" stroke-linecap="round"/>
                  <path d="M 60 50 Q 70 30, 80 50 Q 90 20, 100 50 Q 110 20, 120 50 Q 130 30, 140 50" stroke="#8B4513" stroke-width="8" fill="none" stroke-linecap="round"/>
                  <circle cx="100" cy="50" r="8" fill="#FFD700"/>
                </svg>
              </view>
              <view v-else-if="index === 1">
                <svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg" class="character-svg">
                  <ellipse cx="100" cy="130" rx="40" ry="50" fill="#87CEEB"/>
                  <circle cx="100" cy="70" r="45" fill="#E0F6FF"/>
                  <circle cx="85" cy="65" r="6" fill="#000"/>
                  <circle cx="115" cy="65" r="6" fill="#000"/>
                  <circle cx="87" cy="63" r="2" fill="#fff"/>
                  <circle cx="117" cy="63" r="2" fill="#fff"/>
                  <path d="M 90 80 Q 100 85, 110 80" stroke="#000" stroke-width="2" fill="none" stroke-linecap="round"/>
                  <path d="M 55 60 Q 65 40, 75 60 Q 85 35, 95 60 Q 105 35, 115 60 Q 125 40, 145 60" stroke="#4169E1" stroke-width="8" fill="none" stroke-linecap="round"/>
                  <path d="M 100 40 L 102 46 L 108 46 L 103 50 L 105 56 L 100 52 L 95 56 L 97 50 L 92 46 L 98 46 Z" fill="#FFD700"/>
                </svg>
              </view>
              <view v-else-if="index === 2">
                <svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg" class="character-svg">
                  <ellipse cx="100" cy="130" rx="40" ry="50" fill="#98FB98"/>
                  <circle cx="100" cy="70" r="45" fill="#F0FFF0"/>
                  <circle cx="85" cy="65" r="6" fill="#000"/>
                  <circle cx="115" cy="65" r="6" fill="#000"/>
                  <circle cx="87" cy="63" r="2" fill="#fff"/>
                  <circle cx="117" cy="63" r="2" fill="#fff"/>
                  <path d="M 90 80 Q 100 90, 110 80" stroke="#000" stroke-width="2" fill="none" stroke-linecap="round"/>
                  <path d="M 65 55 Q 75 35, 85 55 Q 95 30, 105 55 Q 115 30, 125 55 Q 135 35, 135 55" stroke="#228B22" stroke-width="8" fill="none" stroke-linecap="round"/>
                  <circle cx="100" cy="45" r="10" fill="#FF69B4"/>
                  <circle cx="95" cy="42" r="6" fill="#FFB6C1"/>
                  <circle cx="105" cy="42" r="6" fill="#FFB6C1"/>
                  <circle cx="95" cy="48" r="6" fill="#FFB6C1"/>
                  <circle cx="105" cy="48" r="6" fill="#FFB6C1"/>
                </svg>
              </view>
              <view v-else>
                <svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg" class="character-svg">
                  <ellipse cx="100" cy="130" rx="40" ry="50" fill="#DDA0DD"/>
                  <circle cx="100" cy="70" r="45" fill="#F5E6FF"/>
                  <circle cx="85" cy="65" r="6" fill="#000"/>
                  <circle cx="115" cy="65" r="6" fill="#000"/>
                  <circle cx="87" cy="63" r="2" fill="#fff"/>
                  <circle cx="117" cy="63" r="2" fill="#fff"/>
                  <path d="M 90 80 Q 100 90, 110 80" stroke="#000" stroke-width="2" fill="none" stroke-linecap="round"/>
                  <path d="M 55 55 Q 65 35, 75 55 Q 85 30, 95 55 Q 105 30, 115 55 Q 125 35, 145 55" stroke="#9370DB" stroke-width="8" fill="none" stroke-linecap="round"/>
                  <path d="M 90 50 L 100 45 L 110 50 L 105 55 L 95 55 Z" fill="#FF1493"/>
                  <circle cx="100" cy="50" r="5" fill="#FF69B4"/>
                </svg>
              </view>
            </view>
          </view>
        </view>
      </swiper-item>
    </swiper>

    <!-- 功能卡片网格 -->
    <view class="cards-section">
      <view class="cards-grid">
        <view class="card-item" @click="handleViewAccount">
          <view class="card-icon-wrapper green">
            <text class="card-icon-text">📄</text>
          </view>
          <text class="card-title">查看账户</text>
          <view class="card-arrow green-arrow">→</view>
        </view>
        
        <view class="card-item" @click="handleAssetOverseas">
          <view class="card-icon-wrapper blue">
            <text class="card-icon-text">🌐</text>
          </view>
          <text class="card-title">资产出海</text>
          <view class="card-arrow blue-arrow">→</view>
        </view>
        
        <view class="card-item" @click="handleHotAssets">
          <view class="card-icon-wrapper red">
            <text class="card-icon-text">🔥</text>
          </view>
          <text class="card-title">热门资产</text>
          <view class="card-arrow orange-arrow">→</view>
        </view>
        
        <view class="card-item" @click="handleEquityExchange">
          <view class="card-icon-wrapper gold">
            <text class="card-icon-text">⭐</text>
          </view>
          <text class="card-title">权益兑换</text>
          <view class="card-arrow orange-arrow">→</view>
        </view>
      </view>
    </view>

    <!-- 热门资讯 -->
    <view class="news-section">
      <view class="news-header">
        <view class="news-title-wrapper">
          <text class="news-title">热门资讯</text>
          <text class="hot-badge">HOT</text>
        </view>
        <text class="more-link" @click="handleMoreNews">更多></text>
      </view>
      
      <view class="news-item" @click="handleNewsDetail">
        <view class="news-content">
          <text class="news-main-title">两项国标正式发布 浙江 文交所助力行业迈入标准 引领时代</text>
          <text class="news-snippet">近日,《资产管理 文化数字 资产价值评估指南》(GB...</text>
          <text class="news-time">2025-12-29 14:25:13</text>
        </view>
        <view class="news-image">
          <view class="news-image-placeholder">📄</view>
        </view>
      </view>
    </view>

    <!-- 底部导航栏 -->
    <view class="bottom-nav">
      <view class="nav-item active" @click="handleNavClick('home')">
        <text class="nav-icon">🏠</text>
        <text class="nav-text">首页</text>
      </view>
      <view class="nav-item" @click="handleNavClick('issue')">
        <text class="nav-icon">📋</text>
        <text class="nav-text">发售</text>
      </view>
      <view class="nav-item" @click="handleNavClick('market')">
        <text class="nav-icon">🛒</text>
        <text class="nav-text">市场</text>
      </view>
      <view class="nav-item" @click="handleNavClick('profile')">
        <text class="nav-icon">👤</text>
        <text class="nav-text">我的</text>
      </view>
    </view>
  </view>
</template>

<script setup>
import { ref } from 'vue'

// 轮播图数据
const bannerList = ref([
  {
    title: '全国首家',
    subtitle: '文化数字资产持牌交易机构'
  },
  {
    title: '安全可靠',
    subtitle: '专业数字资产交易平台'
  },
  {
    title: '全球领先',
    subtitle: '文化数字资产价值评估'
  },
  {
    title: '创新服务',
    subtitle: '助力文化产业发展'
  }
])

const handleLearnMore = () => {
  uni.showToast({
    title: '了解更多',
    icon: 'none'
  })
}

const handleViewAccount = () => {
  uni.showToast({
    title: '查看账户',
    icon: 'none'
  })
}

const handleAssetOverseas = () => {
  uni.showToast({
    title: '资产出海',
    icon: 'none'
  })
}

const handleHotAssets = () => {
  uni.showToast({
    title: '热门资产',
    icon: 'none'
  })
}

const handleEquityExchange = () => {
  uni.showToast({
    title: '权益兑换',
    icon: 'none'
  })
}

const handleMoreNews = () => {
  uni.showToast({
    title: '更多资讯',
    icon: 'none'
  })
}

const handleNewsDetail = () => {
  uni.showToast({
    title: '查看详情',
    icon: 'none'
  })
}

const handleNavClick = (type) => {
  if (type === 'home') {
    return
  } else if (type === 'issue') {
    uni.navigateTo({
      url: '/pages/issue/issue'
    })
  } else {
    uni.showToast({
      title: `跳转到${type === 'market' ? '市场' : '我的'}`,
      icon: 'none'
    })
  }
}
</script>

<style lang="scss" scoped>
.home-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding-bottom: 120rpx;
}

/* 顶部轮播图 */
.banner-swiper {
  height: 300rpx;
  margin: 20rpx;
  border-radius: 24rpx;
  overflow: hidden;
}

.banner-section {
  background: rgba(30, 50, 80, 0.6);
  padding: 40rpx 30rpx;
  height: 100%;
  border-radius: 24rpx;
  position: relative;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.banner-section::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 100rpx;
  background: linear-gradient(180deg, rgba(102, 126, 234, 0.3) 0%, transparent 100%);
  border-radius: 24rpx 24rpx 0 0;
}

.banner-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  position: relative;
  z-index: 1;
  flex: 1;
}

.banner-text {
  flex: 1;
}

.banner-title {
  display: block;
  color: white;
  font-size: 36rpx;
  font-weight: 600;
  margin-bottom: 10rpx;
}

.banner-subtitle {
  display: block;
  color: rgba(255, 255, 255, 0.9);
  font-size: 28rpx;
}

.learn-more-btn {
  background: #FF4444;
  color: white;
  border: none;
  border-radius: 12rpx;
  padding: 16rpx 32rpx;
  font-size: 26rpx;
  font-weight: 500;
}

.banner-illustration {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  position: relative;
  z-index: 1;
  height: 150rpx;
}

.anime-character {
  width: 150rpx;
  height: 150rpx;
  display: flex;
  align-items: center;
  justify-content: center;
}

.character-svg {
  width: 100%;
  height: 100%;
}

/* 功能卡片 */
.cards-section {
  padding: 0 30rpx;
  margin-top: 30rpx;
}

.cards-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20rpx;
}

.card-item {
  background: rgba(40, 40, 50, 0.6);
  border-radius: 20rpx;
  padding: 30rpx;
  position: relative;
  min-height: 180rpx;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.card-icon-wrapper {
  width: 80rpx;
  height: 80rpx;
  border-radius: 16rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 20rpx;
  
  &.green {
    background: rgba(76, 175, 80, 0.3);
  }
  
  &.blue {
    background: rgba(33, 150, 243, 0.3);
  }
  
  &.red {
    background: rgba(244, 67, 54, 0.3);
  }
  
  &.gold {
    background: rgba(255, 193, 7, 0.3);
  }
}

.card-icon-text {
  font-size: 50rpx;
}

.card-title {
  color: white;
  font-size: 28rpx;
  font-weight: 500;
}

.card-arrow {
  position: absolute;
  bottom: 20rpx;
  right: 20rpx;
  font-size: 36rpx;
  font-weight: bold;
  
  &.green-arrow {
    color: #4CAF50;
  }
  
  &.blue-arrow {
    color: #2196F3;
  }
  
  &.orange-arrow {
    color: #FF9800;
  }
}

/* 热门资讯 */
.news-section {
  margin: 30rpx;
  background: rgba(40, 40, 50, 0.6);
  border-radius: 20rpx;
  padding: 30rpx;
}

.news-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30rpx;
}

.news-title-wrapper {
  display: flex;
  align-items: center;
  gap: 15rpx;
}

.news-title {
  color: white;
  font-size: 32rpx;
  font-weight: 600;
}

.hot-badge {
  background: #FF4444;
  color: white;
  font-size: 20rpx;
  padding: 4rpx 12rpx;
  border-radius: 8rpx;
  font-weight: 600;
}

.more-link {
  color: white;
  font-size: 26rpx;
}

.news-item {
  display: flex;
  gap: 20rpx;
}

.news-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 15rpx;
}

.news-main-title {
  color: white;
  font-size: 28rpx;
  font-weight: 500;
  line-height: 1.5;
}

.news-snippet {
  color: rgba(255, 255, 255, 0.7);
  font-size: 24rpx;
  line-height: 1.6;
}

.news-time {
  color: rgba(255, 255, 255, 0.5);
  font-size: 22rpx;
}

.news-image {
  width: 200rpx;
  height: 150rpx;
  background: rgba(102, 126, 234, 0.3);
  border-radius: 12rpx;
  display: flex;
  align-items: center;
  justify-content: center;
}

.news-image-placeholder {
  font-size: 60rpx;
  color: rgba(255, 255, 255, 0.5);
}

/* 底部导航栏 */
.bottom-nav {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  background: rgba(30, 30, 40, 0.95);
  backdrop-filter: blur(10px);
  display: flex;
  justify-content: space-around;
  padding: 20rpx 0;
  padding-bottom: calc(20rpx + env(safe-area-inset-bottom));
  border-top: 1rpx solid rgba(255, 255, 255, 0.1);
}

.nav-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8rpx;
  
  &.active {
    .nav-icon {
      color: #FF4444;
    }
    .nav-text {
      color: #FF4444;
    }
  }
}

.nav-icon {
  font-size: 44rpx;
  color: rgba(255, 255, 255, 0.6);
}

.nav-text {
  font-size: 22rpx;
  color: rgba(255, 255, 255, 0.6);
}
</style>