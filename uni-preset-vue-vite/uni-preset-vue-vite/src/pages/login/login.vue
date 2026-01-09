<template>
  <view class="login-container">
    <view class="login-content">
      <!-- Logo区域 -->
      <view class="logo-section">
        <view class="logo">
          <text class="logo-icon">🎨</text>
        </view>
        <text class="app-name">真假文创</text>
      </view>

      <!-- 表单区域 -->
      <view class="form-section">
        <!-- 手机号输入框 -->
        <view class="input-group">
          <view class="input-wrapper">
            <text class="country-code">+86</text>
            <view class="code-separator"></view>
            <input
              class="form-input phone-input"
              type="text"
              v-model="phone"
              placeholder="请输入手机号"
              placeholder-style="color: rgba(255, 255, 255, 0.5)"
            />
          </view>
        </view>

        <!-- 密码输入框 -->
        <view class="input-group">
          <view class="input-wrapper">
            <input
              class="form-input password-input"
              :type="showPassword ? 'text' : 'password'"
              v-model="password"
              placeholder="请输入密码"
              placeholder-style="color: rgba(255, 255, 255, 0.5)"
            />
            <view class="password-toggle" @click="togglePassword">
              <text>{{ showPassword ? '🙈' : '👁️' }}</text>
            </view>
          </view>
        </view>

        <!-- 忘记密码 -->
        <view class="forgot-password">
          <text class="forgot-link" @click="handleForgotPassword">忘记密码？</text>
        </view>

        <!-- 登录按钮 -->
        <button class="login-button" @click="handleLogin">登录</button>

        <!-- 分隔线 -->
        <view class="divider">
          <view class="divider-line"></view>
          <text class="divider-text">或</text>
          <view class="divider-line"></view>
        </view>

        <!-- 注册按钮 -->
        <button class="register-button" @click="handleRegister">注册账号</button>
      </view>
    </view>
  </view>
</template>

<script setup>
import { ref } from 'vue'

const phone = ref('')
const password = ref('')
const showPassword = ref(false)

const togglePassword = () => {
  showPassword.value = !showPassword.value
}

const handleLogin = () => {
  if (!phone.value) {
    uni.showToast({
      title: '请输入手机号',
      icon: 'none'
    })
    return
  }
  if (!password.value) {
    uni.showToast({
      title: '请输入密码',
      icon: 'none'
    })
    return
  }
  
  // TODO: 调用登录接口
  console.log('登录', { phone: phone.value, password: password.value })
  
  uni.showToast({
    title: '登录成功',
    icon: 'success',
    duration: 1500
  })
  
  // 登录成功后跳转到首页
  setTimeout(() => {
    uni.reLaunch({
      url: '/pages/index/index'
    })
  }, 1500)
}

const handleRegister = () => {
  uni.navigateTo({
    url: '/pages/register/register'
  })
}

const handleForgotPassword = () => {
  // TODO: 跳转到忘记密码页面
  uni.showToast({
    title: '跳转到忘记密码页面',
    icon: 'none'
  })
}
</script>

<style lang="scss" scoped>
.login-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0 60rpx;
}

.login-content {
  width: 100%;
  max-width: 600rpx;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.logo-section {
  text-align: center;
  margin-bottom: 100rpx;
}

.logo {
  width: 140rpx;
  height: 140rpx;
  background: white;
  border-radius: 36rpx;
  margin: 0 auto 30rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 20rpx 60rpx rgba(0, 0, 0, 0.2);
}

.logo-icon {
  font-size: 80rpx;
}

.app-name {
  color: white;
  font-size: 48rpx;
  font-weight: 600;
  display: block;
}

.form-section {
  width: 100%;
}

.input-group {
  margin-bottom: 40rpx;
}

.input-wrapper {
  position: relative;
  display: flex;
  align-items: center;
}

.country-code {
  position: absolute;
  left: 30rpx;
  color: #ffffff;
  font-size: 30rpx;
  font-weight: 500;
  z-index: 2;
}

.code-separator {
  position: absolute;
  left: 100rpx;
  width: 2rpx;
  height: 40rpx;
  background: rgba(255, 255, 255, 0.3);
  z-index: 2;
}

.form-input {
  width: 100%;
  height: 100rpx;
  padding: 0 30rpx;
  background: rgba(255, 255, 255, 0.2);
  border: 2rpx solid rgba(102, 126, 234, 0.6);
  border-radius: 24rpx;
  color: white;
  font-size: 30rpx;
  transition: all 0.3s ease;
}

.form-input.phone-input {
  padding-left: 140rpx;
}

.form-input.password-input {
  padding-right: 100rpx;
}

.form-input:focus {
  outline: none;
  border-color: rgba(102, 126, 234, 0.8);
  background: rgba(255, 255, 255, 0.25);
  box-shadow: 0 0 20rpx rgba(102, 126, 234, 0.3);
}

.password-toggle {
  position: absolute;
  right: 30rpx;
  color: rgba(255, 255, 255, 0.7);
  font-size: 40rpx;
  z-index: 2;
  padding: 10rpx;
}

.forgot-password {
  text-align: right;
  margin-bottom: 40rpx;
}

.forgot-link {
  color: rgba(255, 255, 255, 0.9);
  font-size: 28rpx;
}

.login-button {
  width: 100%;
  height: 96rpx;
  background: white;
  color: #667eea;
  border: none;
  border-radius: 24rpx;
  font-size: 34rpx;
  font-weight: 600;
  margin-bottom: 40rpx;
  box-shadow: 0 10rpx 40rpx rgba(0, 0, 0, 0.2);
}

.login-button:active {
  opacity: 0.9;
}

.divider {
  display: flex;
  align-items: center;
  margin: 40rpx 0;
}

.divider-line {
  flex: 1;
  height: 2rpx;
  background: rgba(255, 255, 255, 0.3);
}

.divider-text {
  margin: 0 20rpx;
  color: rgba(255, 255, 255, 0.7);
  font-size: 28rpx;
}

.register-button {
  width: 100%;
  height: 96rpx;
  background: rgba(255, 255, 255, 0.2);
  color: white;
  border: 4rpx solid rgba(102, 126, 234, 0.6);
  border-radius: 24rpx;
  font-size: 34rpx;
  font-weight: 600;
}

.register-button:active {
  opacity: 0.9;
}
</style>
