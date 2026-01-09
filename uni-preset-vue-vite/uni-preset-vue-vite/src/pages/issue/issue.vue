<template>
  <view class="issue-container">
    <!-- 顶部标签页 -->
    <view class="tabs-section">
      <view 
        class="tab-item" 
        :class="{ active: activeTab === 'hot' }"
        @click="switchTab('hot')"
      >
        <text class="tab-text">当前热卖</text>
      </view>
      <view 
        class="tab-item" 
        :class="{ active: activeTab === 'plan' }"
        @click="switchTab('plan')"
      >
        <text class="tab-text">发售计划</text>
      </view>
    </view>

    <!-- 商品列表 -->
    <scroll-view class="product-list" scroll-y>
      <view class="product-item" v-for="(item, index) in productList" :key="index" @click="handleProductClick(item)">
        <!-- 商品图片区域 -->
        <view class="product-image-wrapper">
          <view class="product-image-placeholder" v-if="!item.image">
            <text class="placeholder-icon">🖼️</text>
            <text class="placeholder-text">{{ item.title }}</text>
          </view>
          <image 
            v-else
            class="product-image" 
            :src="item.image" 
            mode="aspectFill"
          />
          <!-- 已售罄横幅 -->
          <view class="sold-out-banner" v-if="item.status === 'soldout'">
            <text class="sold-out-text">已售罄</text>
          </view>
          <!-- 证书印章 -->
          <view class="certificate-stamp" v-if="item.certificate">
            <text class="certificate-text">CERTIFICATE</text>
          </view>
          <!-- 状态标签 -->
          <view class="status-badge" v-if="item.status === 'soldout'">
            <text class="status-icon">🕐</text>
            <text class="status-text">已售罄</text>
          </view>
        </view>

        <!-- 商品信息 -->
        <view class="product-info">
          <view class="product-header">
            <text class="product-title">{{ item.title }}</text>
            <view class="product-icon">🎨</view>
          </view>
          
          <view class="product-tags">
            <text class="tag creator-tag">{{ item.creator }}</text>
            <text class="tag quantity-tag">数量 {{ item.quantity }}份</text>
            <text class="tag type-tag" v-if="item.type">{{ item.type }}</text>
          </view>

          <view class="product-footer">
            <view class="brand-info">
              <view class="brand-logo">🐵</view>
              <text class="brand-name">{{ item.brand }}</text>
            </view>
            <text class="product-price">¥{{ item.price }}</text>
          </view>
        </view>
      </view>
    </scroll-view>

    <!-- 底部导航栏 -->
    <view class="bottom-nav">
      <view class="nav-item" @click="handleNavClick('home')">
        <text class="nav-icon">🏠</text>
        <text class="nav-text">首页</text>
      </view>
      <view class="nav-item active" @click="handleNavClick('issue')">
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

const activeTab = ref('hot')

const switchTab = (tab) => {
  activeTab.value = tab
  // TODO: 根据tab切换数据
}

const productList = ref([
  {
    id: 1,
    title: '圣诞甜梦',
    creator: '狸奴画影',
    quantity: 2025,
    type: '衍生',
    price: 68.0,
    brand: '有料猴',
    status: 'soldout',
    certificate: true,
    image: '' // 使用占位图
  },
  {
    id: 2,
    title: '春日物语',
    creator: '花间集',
    quantity: 1500,
    type: '原创',
    price: 88.0,
    brand: '有料猴',
    status: 'selling',
    certificate: true,
    image: '/static/product2.jpg'
  },
  {
    id: 3,
    title: '星空幻想',
    creator: '星辰绘',
    quantity: 3000,
    type: '衍生',
    price: 128.0,
    brand: '有料猴',
    status: 'selling',
    certificate: false,
    image: '/static/product3.jpg'
  },
  {
    id: 4,
    title: '海洋之歌',
    creator: '蓝海艺术',
    quantity: 2500,
    type: '原创',
    price: 98.0,
    brand: '有料猴',
    status: 'soldout',
    certificate: true,
    image: '/static/product4.jpg'
  }
])

const handleProductClick = (item) => {
  uni.showToast({
    title: `查看${item.title}详情`,
    icon: 'none'
  })
  // TODO: 跳转到商品详情页
}

const handleNavClick = (type) => {
  if (type === 'home') {
    uni.reLaunch({
      url: '/pages/index/index'
    })
  } else if (type === 'issue') {
    return
  } else {
    uni.showToast({
      title: `跳转到${type === 'market' ? '市场' : '我的'}`,
      icon: 'none'
    })
  }
}
</script>

<style lang="scss" scoped>
.issue-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding-bottom: 120rpx;
}

/* 顶部标签页 */
.tabs-section {
  display: flex;
  background: rgba(40, 40, 50, 0.6);
  padding: 0 30rpx;
  border-bottom: 2rpx solid rgba(255, 255, 255, 0.1);
}

.tab-item {
  flex: 1;
  text-align: center;
  padding: 30rpx 0;
  position: relative;
  
  &.active {
    .tab-text {
      color: #FF4444;
      font-weight: 600;
    }
    
    &::after {
      content: '';
      position: absolute;
      bottom: 0;
      left: 50%;
      transform: translateX(-50%);
      width: 60rpx;
      height: 4rpx;
      background: #FF4444;
      border-radius: 2rpx;
    }
  }
}

.tab-text {
  color: rgba(255, 255, 255, 0.7);
  font-size: 30rpx;
}

/* 商品列表 */
.product-list {
  height: calc(100vh - 200rpx);
  padding: 20rpx;
}

.product-item {
  background: rgba(40, 40, 50, 0.6);
  border-radius: 20rpx;
  margin-bottom: 30rpx;
  overflow: hidden;
}

/* 商品图片区域 */
.product-image-wrapper {
  position: relative;
  width: 100%;
  padding-top: 100%; /* 1:1 比例 */
  background: rgba(60, 60, 70, 0.8);
}

.product-image {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
}

.product-image-placeholder {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, rgba(102, 126, 234, 0.3) 0%, rgba(118, 75, 162, 0.3) 100%);
}

.placeholder-icon {
  font-size: 80rpx;
  margin-bottom: 20rpx;
}

.placeholder-text {
  color: rgba(255, 255, 255, 0.7);
  font-size: 28rpx;
}

.sold-out-banner {
  position: absolute;
  top: 20rpx;
  left: -40rpx;
  width: 200rpx;
  height: 60rpx;
  background: rgba(0, 0, 0, 0.8);
  transform: rotate(-45deg);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 3;
}

.sold-out-text {
  color: white;
  font-size: 24rpx;
  font-weight: 600;
  transform: rotate(45deg);
}

.certificate-stamp {
  position: absolute;
  top: 20rpx;
  left: 20rpx;
  width: 120rpx;
  height: 120rpx;
  border: 4rpx solid rgba(76, 175, 80, 0.8);
  border-radius: 50%;
  background: rgba(76, 175, 80, 0.2);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2;
}

.certificate-text {
  color: rgba(76, 175, 80, 0.9);
  font-size: 18rpx;
  font-weight: 600;
  transform: rotate(-15deg);
}

.status-badge {
  position: absolute;
  top: 20rpx;
  right: 20rpx;
  background: rgba(0, 0, 0, 0.6);
  padding: 10rpx 20rpx;
  border-radius: 20rpx;
  display: flex;
  align-items: center;
  gap: 8rpx;
  z-index: 2;
}

.status-icon {
  font-size: 24rpx;
}

.status-text {
  color: white;
  font-size: 24rpx;
}

/* 商品信息 */
.product-info {
  padding: 30rpx;
}

.product-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 20rpx;
}

.product-title {
  color: white;
  font-size: 32rpx;
  font-weight: 600;
}

.product-icon {
  font-size: 36rpx;
}

.product-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 15rpx;
  margin-bottom: 25rpx;
}

.tag {
  padding: 8rpx 20rpx;
  border-radius: 20rpx;
  font-size: 24rpx;
  color: white;
  
  &.creator-tag {
    background: rgba(102, 126, 234, 0.6);
  }
  
  &.quantity-tag {
    background: rgba(102, 126, 234, 0.6);
  }
  
  &.type-tag {
    background: #FF9800;
    color: white;
  }
}

.product-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.brand-info {
  display: flex;
  align-items: center;
  gap: 10rpx;
}

.brand-logo {
  width: 50rpx;
  height: 50rpx;
  background: rgba(156, 39, 176, 0.8);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 30rpx;
}

.brand-name {
  color: rgba(255, 255, 255, 0.8);
  font-size: 26rpx;
}

.product-price {
  color: #FF4444;
  font-size: 36rpx;
  font-weight: 600;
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
