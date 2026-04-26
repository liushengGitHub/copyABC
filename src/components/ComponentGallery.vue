<script setup lang="ts">
import { ref } from 'vue'

const inputValue = ref('')
const switchValue = ref(true)
const sliderValue = ref(50)
const rateValue = ref(4)
</script>

<template>
  <section class="py-20 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-16">
        <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 mb-4">组件库展示</h2>
        <p class="text-xl text-gray-600">浏览我们精心设计的UI组件</p>
      </div>
      
      <div class="grid grid-cols-1 lg:grid-cols-2 xl:grid-cols-3 gap-8">
        <!-- 按钮组件卡片 -->
        <div class="bg-gray-50 rounded-2xl p-8 border border-gray-100 hover:shadow-lg transition-shadow">
          <h3 class="text-lg font-semibold text-gray-900 mb-6">按钮 Buttons</h3>
          <div class="flex flex-wrap gap-3">
            <el-button type="primary">主要按钮</el-button>
            <el-button>默认按钮</el-button>
            <el-button type="success">成功</el-button>
            <el-button type="warning">警告</el-button>
            <el-button type="danger">危险</el-button>
            <el-button type="info">信息</el-button>
          </div>
        </div>
        
        <!-- 输入框组件卡片 -->
        <div class="bg-gray-50 rounded-2xl p-8 border border-gray-100 hover:shadow-lg transition-shadow">
          <h3 class="text-lg font-semibold text-gray-900 mb-6">输入框 Inputs</h3>
          <div class="space-y-4">
            <el-input v-model="inputValue" placeholder="请输入内容" />
            <el-input v-model="inputValue" placeholder="带前缀" prefix-icon="Search" />
            <el-input v-model="inputValue" type="textarea" placeholder="多行输入" />
          </div>
        </div>
        
        <!-- 选择器组件卡片 -->
        <div class="bg-gray-50 rounded-2xl p-8 border border-gray-100 hover:shadow-lg transition-shadow">
          <h3 class="text-lg font-semibold text-gray-900 mb-6">选择器 Selectors</h3>
          <div class="space-y-4">
            <el-select placeholder="请选择" class="w-full">
              <el-option label="选项一" value="1" />
              <el-option label="选项二" value="2" />
              <el-option label="选项三" value="3" />
            </el-select>
            <el-date-picker type="date" placeholder="选择日期" class="w-full" />
          </div>
        </div>
        
        <!-- 开关和滑块组件卡片 -->
        <div class="bg-gray-50 rounded-2xl p-8 border border-gray-100 hover:shadow-lg transition-shadow">
          <h3 class="text-lg font-semibold text-gray-900 mb-6">交互组件 Interactions</h3>
          <div class="space-y-6">
            <div class="flex items-center justify-between">
              <span class="text-gray-700">开关</span>
              <el-switch v-model="switchValue" />
            </div>
            <div>
              <div class="flex justify-between mb-2">
                <span class="text-gray-700">滑块</span>
                <span class="text-blue-600">{{ sliderValue }}%</span>
              </div>
              <el-slider v-model="sliderValue" />
            </div>
            <div class="flex items-center justify-between">
              <span class="text-gray-700">评分</span>
              <el-rate v-model="rateValue" />
            </div>
          </div>
        </div>
        
        <!-- 徽章和标签组件卡片 -->
        <div class="bg-gray-50 rounded-2xl p-8 border border-gray-100 hover:shadow-lg transition-shadow">
          <h3 class="text-lg font-semibold text-gray-900 mb-6">标签 Tags</h3>
          <div class="space-y-4">
            <div class="flex flex-wrap gap-2">
              <el-tag type="success">成功</el-tag>
              <el-tag type="warning">警告</el-tag>
              <el-tag type="danger">危险</el-tag>
              <el-tag type="info">信息</el-tag>
            </div>
            <div class="flex flex-wrap gap-2">
              <el-tag type="success" effect="dark">深色</el-tag>
              <el-tag type="warning" effect="dark">深色</el-tag>
              <el-tag type="danger" effect="dark">深色</el-tag>
            </div>
          </div>
        </div>
        
        <!-- 消息提示组件卡片 -->
        <div class="bg-gray-50 rounded-2xl p-8 border border-gray-100 hover:shadow-lg transition-shadow">
          <h3 class="text-lg font-semibold text-gray-900 mb-6">消息提示 Messages</h3>
          <div class="flex flex-wrap gap-3">
            <el-button @click="$message.success('操作成功！')">成功提示</el-button>
            <el-button @click="$message.warning('请注意！')">警告提示</el-button>
            <el-button @click="$message.error('出错了！')">错误提示</el-button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
</style>
