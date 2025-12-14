<template>
  <view class="container">
    <text class="title">今天先给鸟准备好食物</text>
    <text class="content">
      鸟刚到家的第一天，需要吃东西，但不用慌张。
      先给它准备清水和适量的饲料，让它慢慢适应新环境，你在旁边观察即可。
    </text>
    <button class="btn" @click="goNext">我知道了</button>
  </view>
</template>

<script>
export default {
  methods: {
    goNext() {
      uni.navigateTo({ url: '/pages/day1/day1' });
    }
  }
}
</script>

<style>
.container { padding: 16px; }
.title { font-size: 18px; font-weight: bold; margin-bottom: 12px; }
.content { font-size: 16px; line-height: 1.6; margin-bottom: 20px; }
.btn { background-color: #42b983; color: white; padding: 10px; border-radius: 6px; }
</style>
