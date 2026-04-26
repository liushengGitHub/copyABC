<script setup lang="ts">
</script>

<template>
  <section class="pt-32 pb-20 bg-gradient-to-br from-blue-50 via-white to-indigo-50">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center">
        <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-gray-900 tracking-tight">
          团队设计系统
          <span class="block text-transparent bg-clip-text bg-gradient-to-r from-blue-600 to-indigo-600">
            提升协作效率
          </span>
        </h1>
        <p class="mt-6 max-w-2xl mx-auto text-xl text-gray-600">
          统一的设计规范和组件库，让设计师和开发者协同工作更高效
        </p>
        <div class="mt-10 flex flex-col sm:flex-row gap-4 justify-center">
          <el-button type="primary" size="large" class="h-14 px-8 text-lg">
            浏览组件库
          </el-button>
          <el-button size="large" class="h-14 px-8 text-lg">
            查看文档
          </el-button>
        </div>
      </div>
      
      <div class="mt-20 grid grid-cols-1 md:grid-cols-3 gap-8">
        <div class="bg-white p-8 rounded-2xl shadow-lg hover:shadow-xl transition-shadow border border-gray-100">
          <div class="w-14 h-14 bg-blue-100 rounded-xl flex items-center justify-center mb-6">
            <span class="text-2xl">🎨</span>
          </div>
          <h3 class="text-xl font-semibold text-gray-900 mb-3">统一设计</h3>
          <p class="text-gray-600">标准化的设计规范，确保产品视觉一致性</p>
        </div>
        <div class="bg-white p-8 rounded-2xl shadow-lg hover:shadow-xl transition-shadow border border-gray-100">
          <div class="w-14 h-14 bg-indigo-100 rounded-xl flex items-center justify-center mb-6">
            <span class="text-2xl">⚡</span>
          </div>
          <h3 class="text-xl font-semibold text-gray-900 mb-3">快速开发</h3>
          <p class="text-gray-600">开箱即用的组件，加速开发迭代</p>
        </div>
        <div class="bg-white p-8 rounded-2xl shadow-lg hover:shadow-xl transition-shadow border border-gray-100">
          <div class="w-14 h-14 bg-purple-100 rounded-xl flex items-center justify-center mb-6">
            <span class="text-2xl">🤝</span>
          </div>
          <h3 class="text-xl font-semibold text-gray-900 mb-3">团队协作</h3>
          <p class="text-gray-600">设计与开发的桥梁，提升协作效率</p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
</style>
