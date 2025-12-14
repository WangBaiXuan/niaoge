<template>
  <view class="container">
    <text class="title">今天继续观察饮食习惯</text>
    <text class="content">
      给鸟准备清水和鸟粮，保持干净整洁。观察它是否主动进食，适应环境。
    </text>
    <button class="btn" @click="goNext">明白了</button>
  </view>
</template>

<script>
export default {
  methods: {
    goNext() {
      uni.navigateTo({ url: '/pages/day2/day2' });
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
