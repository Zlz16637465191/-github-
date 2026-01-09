<template>
  <view class="register-container">
    <view class="register-content">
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

        <!-- 确认密码输入框 -->
        <view class="input-group">
          <view class="input-wrapper">
            <input
              class="form-input password-input"
              :type="showConfirmPassword ? 'text' : 'password'"
              v-model="confirmPassword"
              placeholder="请再次输入密码"
              placeholder-style="color: rgba(255, 255, 255, 0.5)"
            />
            <view class="password-toggle" @click="toggleConfirmPassword">
              <text>{{ showConfirmPassword ? '🙈' : '👁️' }}</text>
            </view>
          </view>
        </view>

        <!-- 用户协议复选框 -->
        <view class="agreement-section">
          <view class="agreement-label" @click="toggleAgreement">
            <checkbox-group @change="handleAgreementChange">
              <checkbox :checked="agreeToTerms" value="agree" color="#667eea" />
            </checkbox-group>
            <text class="agreement-text">
              我已阅读并同意
              <text class="agreement-link" @click.stop="handleUserAgreement">用户协议</text>
              和
              <text class="agreement-link" @click.stop="handlePrivacyPolicy">隐私政策</text>
            </text>
          </view>
        </view>

        <!-- 注册按钮 -->
        <button class="register-button" @click="handleRegister">注册</button>

        <!-- 分隔线 -->
        <view class="divider">
          <view class="divider-line"></view>
          <text class="divider-text">或</text>
          <view class="divider-line"></view>
        </view>

        <!-- 返回登录按钮 -->
        <button class="login-button" @click="handleBackToLogin">已有账号，去登录</button>
      </view>
    </view>
  </view>
</template>

<script setup>
import { ref } from 'vue'

const phone = ref('')
const password = ref('')
const confirmPassword = ref('')
const showPassword = ref(false)
const showConfirmPassword = ref(false)
const agreeToTerms = ref(false)

const togglePassword = () => {
  showPassword.value = !showPassword.value
}

const toggleConfirmPassword = () => {
  showConfirmPassword.value = !showConfirmPassword.value
}

const toggleAgreement = () => {
  agreeToTerms.value = !agreeToTerms.value
}

const handleAgreementChange = (e) => {
  agreeToTerms.value = e.detail.value.includes('agree')
}

const handleUserAgreement = () => {
  // TODO: 跳转到用户协议页面
  uni.showToast({
    title: '跳转到用户协议',
    icon: 'none'
  })
}

const handlePrivacyPolicy = () => {
  // TODO: 跳转到隐私政策页面
  uni.showToast({
    title: '跳转到隐私政策',
    icon: 'none'
  })
}

const handleRegister = () => {
  if (!phone.value) {
    uni.showToast({
      title: '请输入手机号',
      icon: 'none'
    })
    return
  }
  
  // 简单的手机号验证
  const phoneReg = /^1[3-9]\d{9}$/
  if (!phoneReg.test(phone.value)) {
    uni.showToast({
      title: '请输入正确的手机号',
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
  
  if (password.value.length < 6) {
    uni.showToast({
      title: '密码长度至少6位',
      icon: 'none'
    })
    return
  }
  
  if (!confirmPassword.value) {
    uni.showToast({
      title: '请再次输入密码',
      icon: 'none'
    })
    return
  }
  
  if (password.value !== confirmPassword.value) {
    uni.showToast({
      title: '两次密码输入不一致',
      icon: 'none'
    })
    return
  }
  
  if (!agreeToTerms.value) {
    uni.showToast({
      title: '请先同意用户协议和隐私政策',
      icon: 'none'
    })
    return
  }
  
  // TODO: 调用注册接口
  console.log('注册', { phone: phone.value, password: password.value })
  uni.showToast({
    title: '注册成功',
    icon: 'success'
  })
  
  // 注册成功后跳转到登录页
  setTimeout(() => {
    uni.navigateTo({
      url: '/pages/login/login'
    })
  }, 1500)
}

const handleBackToLogin = () => {
  uni.navigateBack()
}
</script>

<style lang="scss" scoped>
.register-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0 60rpx;
}

.register-content {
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

.agreement-section {
  margin-bottom: 40rpx;
  padding: 20rpx 30rpx;
  background: rgba(255, 255, 255, 0.15);
  border-left: 4rpx solid rgba(102, 126, 234, 0.8);
  border-radius: 12rpx;
}

.agreement-label {
  display: flex;
  align-items: center;
  font-size: 26rpx;
}

.agreement-label checkbox {
  transform: scale(0.7);
  transform-origin: left center;
}

.agreement-text {
  margin-left: 20rpx;
  color: rgba(255, 255, 255, 0.8);
  line-height: 1.6;
}

.agreement-link {
  color: #4A90E2;
  text-decoration: underline;
}

.register-button {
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

.register-button:active {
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

.login-button {
  width: 100%;
  height: 96rpx;
  background: rgba(255, 255, 255, 0.2);
  color: white;
  border: 4rpx solid rgba(102, 126, 234, 0.6);
  border-radius: 24rpx;
  font-size: 34rpx;
  font-weight: 600;
}

.login-button:active {
  opacity: 0.9;
}
</style>
