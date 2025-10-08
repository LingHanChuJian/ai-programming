---
# try also 'default' to start simple
theme: seriph
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: https://cover.sli.dev
# some information about your slides (markdown enabled)
title: AI 智能编辑器 —— 让代码更懂你
info: |
  ## 一句话定义：「AI编辑器 = 会理解意图、生成代码、自动优化的智能IDE」
  输入需求，AI就能帮我写出整段代码。
# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# enable MDC Syntax: https://sli.dev/features/mdc
mdc: true
---

# AI 智能编辑器 —— 让代码更懂你

基于大语言模型的智能开发助手

---
transition: fade-out
---

# 🧩 市面主流 AI 编辑器概览

<div class="grid grid-cols-1 gap-4">

| 工具 | 类型 | 特点 | 适用场景 |
|------|------|------|----------|
| **GitHub Copilot** | 插件式补全 | 实时行内预测，适合小片段 | 日常辅助编程 |
| **Cursor** | 独立 AI IDE | 全局理解项目上下文，支持文件对话 | 智能重构、模块生成 |
| **Trae** | 类似 Cursor 的轻量版 | 快速生成和修改代码块 | Web IDE / 团队协作 |
| **Claude Tools / CLI** | 命令行 + AI | 通过指令调用模型进行代码生成 | DevOps / 脚本自动化 |
| **Replit Ghostwriter** | 云端 IDE | 一体化在线环境 | Web 端编程学习和实验 |

</div>

<div class="mt-5 p-4 bg-gradient-to-r from-blue-50 to-purple-50 rounded-lg border-l-4 border-blue-400">
  <h3 class="text-lg font-bold text-blue-800 mb-2">💡 总结一句话：</h3>
  <p class="text-blue-700 italic text-lg">
    "从插件到完整 IDE，从编辑器到命令行，AI 编辑正在覆盖整个开发链路。"
  </p>
</div>

---
transition: slide-up
---

# 🎯 Cursor 编辑器 —— AI IDE 代表

<div class="grid grid-cols-2 gap-8">

<div class="mt-5">

## ✨ 特点

<div class="space-y-3">
  <div class="flex items-center space-x-4 p-3 bg-gradient-to-r from-blue-50 to-blue-100 rounded-lg border-l-4 border-blue-500 hover:shadow-md transition-all duration-300">
    <div class="w-4 h-4 bg-gradient-to-r from-blue-400 to-blue-600 rounded-full shadow-sm"></div>
    <span class="text-gray-800 font-medium">内置 GPT-4 / Claude 模型</span>
  </div>
  <div class="flex items-center space-x-4 p-3 bg-gradient-to-r from-green-50 to-green-100 rounded-lg border-l-4 border-green-500 hover:shadow-md transition-all duration-300">
    <div class="w-4 h-4 bg-gradient-to-r from-green-400 to-green-600 rounded-full shadow-sm"></div>
    <span class="text-gray-800 font-medium">支持「代码对话」：可对整个文件或项目提问</span>
  </div>
  <div class="flex items-center space-x-4 p-3 bg-gradient-to-r from-purple-50 to-purple-100 rounded-lg border-l-4 border-purple-500 hover:shadow-md transition-all duration-300">
    <div class="w-4 h-4 bg-gradient-to-r from-purple-400 to-purple-600 rounded-full shadow-sm"></div>
    <span class="text-gray-800 font-medium">自动优化、生成注释、重构模块</span>
  </div>
  <div class="flex items-center space-x-4 p-3 bg-gradient-to-r from-orange-50 to-orange-100 rounded-lg border-l-4 border-orange-500 hover:shadow-md transition-all duration-300">
    <div class="w-4 h-4 bg-gradient-to-r from-orange-400 to-orange-600 rounded-full shadow-sm"></div>
    <span class="text-gray-800 font-medium">实时理解项目上下文（不是单文件）</span>
  </div>
</div>

</div> 

<div class="mt-5">

## 🔄 使用展示流程

<div class="p-2">
    <div class="flex items-center space-x-4 p-3 bg-white rounded-lg shadow-sm border border-blue-100 hover:shadow-md transition-all duration-300">
      <div class="w-10 h-10 bg-gradient-to-r from-blue-500 to-blue-600 text-white rounded-full flex items-center justify-center text-sm font-bold shadow-md">1</div>
      <span class="text-gray-800 font-medium">用户选中一段代码</span>
    </div>
    <div class="ml-5 flex justify-center">
      <div class="text-2xl text-blue-400">↓</div>
    </div>
    <div class="flex items-center space-x-4 p-3 bg-white rounded-lg shadow-sm border border-green-100 hover:shadow-md transition-all duration-300">
      <div class="w-10 h-10 bg-gradient-to-r from-green-500 to-green-600 text-white rounded-full flex items-center justify-center text-sm font-bold shadow-md">2</div>
      <span class="text-gray-800 font-medium">输入指令 "优化性能"</span>
    </div>
    <div class="ml-5 flex justify-center">
      <div class="text-2xl text-green-400">↓</div>
    </div>
    <div class="flex items-center space-x-4 p-3 bg-white rounded-lg shadow-sm border border-purple-100 hover:shadow-md transition-all duration-300">
      <div class="w-10 h-10 bg-gradient-to-r from-purple-500 to-purple-600 text-white rounded-full flex items-center justify-center text-sm font-bold shadow-md">3</div>
      <span class="text-gray-800 font-medium">AI 自动重构并展示差异（Diff）</span>
    </div>
    <div class="ml-5 flex justify-center">
      <div class="text-2xl text-purple-400">↓</div>
    </div>
    <div class="flex items-center space-x-4 p-3 bg-white rounded-lg shadow-sm border border-orange-100 hover:shadow-md transition-all duration-300">
      <div class="w-10 h-10 bg-gradient-to-r from-orange-500 to-orange-600 text-white rounded-full flex items-center justify-center text-sm font-bold shadow-md">4</div>
      <span class="text-gray-800 font-medium">用户点击 "Apply" → 一键替换</span>
    </div>
</div>

</div>

</div>

---
transition: slide-up
---

# 💻 Claude Tools / CLI —— 命令行式智能编辑

<div class="grid grid-cols-1 gap-6">

## 🎯 场景

<div class="bg-gradient-to-r from-gray-50 to-blue-50 p-4 rounded-lg border-l-4 border-blue-400">
  <p class="text-gray-700">开发者不想打开 IDE，只想快速生成代码或脚本</p>
  <p class="text-gray-700 mt-2">Claude Tools 支持在命令行中直接与模型交互</p>
</div>

## 📝 示例

<div class="bg-black text-green-400 p-4 rounded-lg font-mono text-sm">
  <div class="mb-2">$ claude "生成一个 FastAPI 用户注册接口"</div>
  <div class="text-gray-400">
    ➡️ 生成完整 Python 代码文件，自动创建文件结构<br/>
    ➡️ 可接入 GitHub Action / Shell 脚本，实现全自动开发流程
  </div>
</div>

</div>

---
transition: slide-up
---

# ⚖️ AI IDE vs 命令行式智能编辑 —— 优缺点对比

<div class="grid grid-cols-2 gap-4">

<!-- AI IDE 表格 -->
<div class="bg-gradient-to-br from-blue-50 to-indigo-50 p-2 rounded-lg border border-blue-200">
  <h2 class="text-lg font-bold text-blue-800 mb-2 flex items-center">
    🎯 AI IDE（如 Cursor）
  </h2>
  
  <div class="overflow-hidden rounded-lg border border-blue-300">
    <table class="w-full text-xs">
      <thead>
        <tr class="bg-blue-100">
          <th class="px-2 py-1 text-left font-semibold text-blue-800">类型</th>
          <th class="px-2 py-1 text-left font-semibold text-blue-800">特性</th>
          <th class="px-2 py-1 text-left font-semibold text-blue-800">说明</th>
        </tr>
      </thead>
      <tbody class="bg-white">
        <tr class="border-b border-blue-100">
          <td class="px-2 py-1 text-green-600 font-medium">✅ 优点</td>
          <td class="px-2 py-1 font-medium">可视化界面</td>
          <td class="px-2 py-1 text-gray-600">直观编辑预览</td>
        </tr>
        <tr class="border-b border-blue-100 bg-blue-25">
          <td class="px-2 py-1 text-green-600 font-medium">✅ 优点</td>
          <td class="px-2 py-1 font-medium">项目上下文</td>
          <td class="px-2 py-1 text-gray-600">全局代码分析</td>
        </tr>
        <tr class="border-b border-blue-100">
          <td class="px-2 py-1 text-green-600 font-medium">✅ 优点</td>
          <td class="px-2 py-1 font-medium">实时补全</td>
          <td class="px-2 py-1 text-gray-600">边写边提示</td>
        </tr>
        <tr class="border-b border-blue-100 bg-blue-25">
          <td class="px-2 py-1 text-green-600 font-medium">✅ 优点</td>
          <td class="px-2 py-1 font-medium">Diff 对比</td>
          <td class="px-2 py-1 text-gray-600">清晰展示变更</td>
        </tr>
        <tr class="border-b border-blue-100 bg-red-25">
          <td class="px-2 py-1 text-red-600 font-medium">❌ 缺点</td>
          <td class="px-2 py-1 font-medium">资源消耗大</td>
          <td class="px-2 py-1 text-gray-600">需要较多内存</td>
        </tr>
        <tr class="border-b border-blue-100">
          <td class="px-2 py-1 text-red-600 font-medium">❌ 缺点</td>
          <td class="px-2 py-1 font-medium">启动较慢</td>
          <td class="px-2 py-1 text-gray-600">加载完整环境</td>
        </tr>
        <tr class="bg-red-25">
          <td class="px-2 py-1 text-red-600 font-medium">❌ 缺点</td>
          <td class="px-2 py-1 font-medium">依赖图形界面</td>
          <td class="px-2 py-1 text-gray-600">无法命令行使用</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

<!-- 命令行工具表格 -->
<div class="bg-gradient-to-br from-green-50 to-emerald-50 p-2 rounded-lg border border-green-200">
  <h2 class="text-lg font-bold text-green-800 mb-2 flex items-center">
    💻 命令行（如 Claude CLI）
  </h2>
  
  <div class="overflow-hidden rounded-lg border border-green-300">
    <table class="w-full text-xs">
      <thead>
        <tr class="bg-green-100">
          <th class="px-2 py-1 text-left font-semibold text-green-800">类型</th>
          <th class="px-2 py-1 text-left font-semibold text-green-800">特性</th>
          <th class="px-2 py-1 text-left font-semibold text-green-800">说明</th>
        </tr>
      </thead>
      <tbody class="bg-white">
        <tr class="border-b border-green-100">
          <td class="px-2 py-1 text-green-600 font-medium">✅ 优点</td>
          <td class="px-2 py-1 font-medium">轻量快速</td>
          <td class="px-2 py-1 text-gray-600">启动迅速省资源</td>
        </tr>
        <tr class="border-b border-green-100 bg-green-25">
          <td class="px-2 py-1 text-green-600 font-medium">✅ 优点</td>
          <td class="px-2 py-1 font-medium">自动化友好</td>
          <td class="px-2 py-1 text-gray-600">易集成 CI/CD</td>
        </tr>
        <tr class="border-b border-green-100">
          <td class="px-2 py-1 text-green-600 font-medium">✅ 优点</td>
          <td class="px-2 py-1 font-medium">服务器兼容</td>
          <td class="px-2 py-1 text-gray-600">无图形界面运行</td>
        </tr>
        <tr class="border-b border-green-100 bg-green-25">
          <td class="px-2 py-1 text-green-600 font-medium">✅ 优点</td>
          <td class="px-2 py-1 font-medium">批量处理</td>
          <td class="px-2 py-1 text-gray-600">大规模代码生成</td>
        </tr>
        <tr class="border-b border-green-100 bg-red-25">
          <td class="px-2 py-1 text-red-600 font-medium">❌ 缺点</td>
          <td class="px-2 py-1 font-medium">缺乏可视化</td>
          <td class="px-2 py-1 text-gray-600">无法直观查看</td>
        </tr>
        <tr class="border-b border-green-100">
          <td class="px-2 py-1 text-red-600 font-medium">❌ 缺点</td>
          <td class="px-2 py-1 font-medium">上下文有限</td>
          <td class="px-2 py-1 text-gray-600">难理解复杂项目</td>
        </tr>
        <tr class="bg-red-25">
          <td class="px-2 py-1 text-red-600 font-medium">❌ 缺点</td>
          <td class="px-2 py-1 font-medium">学习成本</td>
          <td class="px-2 py-1 text-gray-600">需熟悉命令行</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

</div>
