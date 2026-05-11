---
theme: default
layout: cover
background: https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?q=80&w=2564&auto=format&fit=crop
class: text-center
---

<div class="p-10 rounded-2xl shadow-2xl backdrop-blur-md bg-white/10 border border-white/20 inline-block mt-20 relative z-10">
  <h1 class="text-6xl font-extrabold bg-clip-text text-transparent bg-gradient-to-r from-cyan-400 to-blue-600 mb-4">
    Clash Verge Rev
  </h1>
  <p class="text-2xl text-gray-200 font-light tracking-wide mt-4">
    跨平台的高颜值代理客户端使用指南
  </p>
  
  <div class="flex justify-center gap-4 mt-8">
    <span class="px-4 py-1.5 bg-blue-500/20 border border-blue-400/30 rounded-full text-blue-300 shadow-[0_0_15px_rgba(59,130,246,0.3)]"><carbon-laptop class="inline-block mr-1"/> Windows</span>
    <span class="px-4 py-1.5 bg-gray-500/20 border border-gray-400/30 rounded-full text-gray-200 shadow-[0_0_15px_rgba(156,163,175,0.3)]"><carbon-screen class="inline-block mr-1 grayscale brightness-200"/> macOS</span>
    <span class="px-4 py-1.5 bg-yellow-500/20 border border-yellow-400/30 rounded-full text-yellow-300 shadow-[0_0_15px_rgba(234,179,8,0.3)]"><carbon-terminal class="inline-block mr-1 grayscale brightness-200"/> Linux</span>
  </div>
</div>

---
layout: default
---

# 什么是 Clash Verge Rev？

<div class="text-gray-400 mb-8 text-lg">
目前最受欢迎的基于 Tauri 的 Clash GUI 客户端之一，是对原版 Clash Verge 的延续，核心采用了 Meta (Mihomo) 内核。
</div>

<div class="grid grid-cols-2 gap-8 mt-4">

<div class="space-y-6">

<div v-click class="flex items-start gap-4 p-4 rounded-xl bg-gradient-to-br from-gray-800/50 to-gray-900/50 border border-gray-700/50 hover:border-blue-500/50 transition-all duration-300 hover:-translate-y-1">
  <div class="text-3xl bg-blue-500/20 p-3 rounded-lg text-blue-400"><carbon-rocket /></div>
  <div>
    <h3 class="!mt-0 text-xl font-bold text-gray-200">性能优异</h3>
    <p class="text-sm text-gray-400 !mb-0 mt-1">基于 Tauri 和 Rust 开发，极低的内存占用与流畅的运行体验。</p>
  </div>
</div>

<div v-click class="flex items-start gap-4 p-4 rounded-xl bg-gradient-to-br from-gray-800/50 to-gray-900/50 border border-gray-700/50 hover:border-purple-500/50 transition-all duration-300 hover:-translate-y-1">
  <div class="text-3xl bg-purple-500/20 p-3 rounded-lg text-purple-400"><carbon-color-palette /></div>
  <div>
    <h3 class="!mt-0 text-xl font-bold text-gray-200">高颜值 UI</h3>
    <p class="text-sm text-gray-400 !mb-0 mt-1">现代化设计语言，支持暗黑模式与高度自定义的沉浸式主题。</p>
  </div>
</div>

<div v-click class="flex items-start gap-4 p-4 rounded-xl bg-gradient-to-br from-gray-800/50 to-gray-900/50 border border-gray-700/50 hover:border-green-500/50 transition-all duration-300 hover:-translate-y-1">
  <div class="text-3xl bg-green-500/20 p-3 rounded-lg text-green-400"><carbon-settings-adjust /></div>
  <div>
    <h3 class="!mt-0 text-xl font-bold text-gray-200">内核与功能增强</h3>
    <p class="text-sm text-gray-400 !mb-0 mt-1">内置最新 Mihomo 内核，支持 TUN 模式、脚本控制与配置覆写。</p>
  </div>
</div>

</div>

<div class="relative group">
  <div class="absolute -inset-1 bg-gradient-to-r from-blue-600 to-purple-600 rounded-xl blur opacity-25 group-hover:opacity-50 transition duration-1000 group-hover:duration-200"></div>
  <img src="https://cdn.jsdelivr.net/gh/clash-verge-rev/clash-verge-rev@main/docs/preview_dark.png" class="relative rounded-xl shadow-2xl border border-gray-700/50 object-cover h-full" />
</div>

</div>

---
layout: default
---

# 📦 下载安装

<div class="text-gray-400 mb-8">请根据您的操作系统选择合适的版本下载安装。建议收藏官方 GitHub 获取最新更新。</div>

<div class="grid grid-cols-3 gap-6">

<!-- macOS -->
<div class="relative group p-1 rounded-2xl bg-gradient-to-b from-gray-700/50 to-gray-800/50 hover:from-blue-500/50 hover:to-purple-500/50 transition-all duration-500">
  <div class="h-full bg-gray-900 rounded-xl p-6 flex flex-col">
    <div class="flex items-center gap-3 mb-6">
      <carbon-screen class="text-4xl grayscale brightness-200" />
      <h2 class="!my-0 text-2xl font-bold">macOS</h2>
    </div>
    <div class="flex-grow space-y-4 text-sm text-gray-300">
      <div class="bg-gray-800/50 p-3 rounded-lg border border-gray-700/50">
        <div class="text-blue-400 font-semibold mb-1">Apple Silicon (M1/M2/M3)</div>
        <code class="text-xs bg-black/50 px-2 py-1 rounded">aarch64.dmg</code>
      </div>
      <div class="bg-gray-800/50 p-3 rounded-lg border border-gray-700/50">
        <div class="text-gray-400 font-semibold mb-1">Intel 芯片</div>
        <code class="text-xs bg-black/50 px-2 py-1 rounded">x64.dmg</code>
      </div>
    </div>
    <a href="https://github.com/clash-verge-rev/clash-verge-rev/releases/latest" target="_blank" class="mt-6 block text-center py-2.5 bg-gray-800 hover:bg-blue-600 border border-gray-700 hover:border-blue-500 rounded-lg text-white text-sm font-medium transition-all shadow-[0_0_15px_rgba(0,0,0,0.5)] hover:shadow-[0_0_20px_rgba(37,99,235,0.4)]">
      前往下载 macOS 版
    </a>
  </div>
</div>

<!-- Windows -->
<div class="relative group p-1 rounded-2xl bg-gradient-to-b from-blue-600/50 to-cyan-600/50 hover:from-blue-400 hover:to-cyan-400 transition-all duration-500 transform hover:-translate-y-2">
  <div class="absolute -top-3 -right-3 bg-blue-500 text-white text-xs font-bold px-3 py-1 rounded-full shadow-lg z-10 animate-bounce">
    Most Popular
  </div>
  <div class="h-full bg-gray-900 rounded-xl p-6 flex flex-col">
    <div class="flex items-center gap-3 mb-6">
      <carbon-laptop class="text-4xl text-blue-400" />
      <h2 class="!my-0 text-2xl font-bold">Windows</h2>
    </div>
    <div class="flex-grow space-y-4 text-sm text-gray-300">
      <div class="bg-blue-900/20 p-3 rounded-lg border border-blue-500/30">
        <div class="text-blue-400 font-semibold mb-1">安装版 (推荐使用)</div>
        <code class="text-xs bg-black/50 px-2 py-1 rounded text-blue-300">x64-setup.exe</code>
      </div>
      <div class="bg-gray-800/50 p-3 rounded-lg border border-gray-700/50">
        <div class="text-gray-400 font-semibold mb-1">便携版 (免安装)</div>
        <code class="text-xs bg-black/50 px-2 py-1 rounded">x64_portable.zip</code>
      </div>
    </div>
    <a href="https://github.com/clash-verge-rev/clash-verge-rev/releases/latest" target="_blank" class="mt-6 block text-center py-2.5 bg-blue-600 hover:bg-blue-500 rounded-lg text-white text-sm font-medium transition-all shadow-[0_0_20px_rgba(37,99,235,0.3)] hover:shadow-[0_0_25px_rgba(59,130,246,0.6)]">
      前往下载 Windows 版
    </a>
  </div>
</div>

<!-- Linux -->
<div class="relative group p-1 rounded-2xl bg-gradient-to-b from-gray-700/50 to-gray-800/50 hover:from-yellow-500/50 hover:to-orange-500/50 transition-all duration-500">
  <div class="h-full bg-gray-900 rounded-xl p-6 flex flex-col">
    <div class="flex items-center gap-3 mb-6">
      <carbon-terminal class="text-4xl grayscale brightness-200" />
      <h2 class="!my-0 text-2xl font-bold">Linux</h2>
    </div>
    <div class="flex-grow space-y-4 text-sm text-gray-300">
      <div class="bg-gray-800/50 p-3 rounded-lg border border-gray-700/50">
        <div class="text-yellow-500 font-semibold mb-1">Debian / Ubuntu</div>
        <code class="text-xs bg-black/50 px-2 py-1 rounded">amd64.deb</code>
      </div>
      <div class="bg-gray-800/50 p-3 rounded-lg border border-gray-700/50">
        <div class="text-gray-400 font-semibold mb-1">通用应用格式</div>
        <code class="text-xs bg-black/50 px-2 py-1 rounded">x86_64.AppImage</code>
      </div>
    </div>
    <a href="https://github.com/clash-verge-rev/clash-verge-rev/releases/latest" target="_blank" class="mt-6 block text-center py-2.5 bg-gray-800 hover:bg-yellow-600 border border-gray-700 hover:border-yellow-500 rounded-lg text-white text-sm font-medium transition-all shadow-[0_0_15px_rgba(0,0,0,0.5)] hover:shadow-[0_0_20px_rgba(202,138,4,0.4)]">
      前往下载 Linux 版
    </a>
  </div>
</div>

</div>

---
layout: default
---

# 🚀 基础图文教程 (1/4) - 前往配置

<div class="grid grid-cols-2 gap-10 mt-12 items-center">
  <div class="space-y-6">
    <div class="w-16 h-16 rounded-full bg-blue-500/20 text-blue-400 flex items-center justify-center text-3xl font-black border border-blue-500/30 shadow-[0_0_15px_rgba(59,130,246,0.4)]">1</div>
    <h3 class="text-3xl font-bold text-white">输入订阅链接</h3>
    <p class="text-lg text-gray-300 leading-relaxed">
      在软件左侧导航栏中点击 <strong>"配置" (Profiles)</strong>，然后在界面顶部的输入框中，粘贴您从服务商获取的 <strong>订阅链接</strong>。
    </p>
  </div>
  <div class="relative group">
    <div class="absolute -inset-1 bg-gradient-to-r from-blue-600 to-cyan-600 rounded-xl blur opacity-25 group-hover:opacity-50 transition duration-1000"></div>
    <img src="https://i0.hdslb.com/bfs/openplatform/718eaaaed5f7fd0ac0c1050ca9a89febeef45fc8.png" referrerpolicy="no-referrer" class="relative rounded-xl shadow-2xl border border-gray-700/50 object-cover w-full" />
  </div>
</div>

---
layout: default
---

# 🚀 基础图文教程 (2/4) - 确认导入

<div class="grid grid-cols-2 gap-10 mt-12 items-center">
  <div class="space-y-6">
    <div class="w-16 h-16 rounded-full bg-purple-500/20 text-purple-400 flex items-center justify-center text-3xl font-black border border-purple-500/30 shadow-[0_0_15px_rgba(168,85,247,0.4)]">2</div>
    <h3 class="text-3xl font-bold text-white">点击导入并选中</h3>
    <p class="text-lg text-gray-300 leading-relaxed">
      粘贴完成后，点击右侧的 <strong>"导入" (Import)</strong> 按钮。<br/><br/>
      <span class="text-yellow-400">⚠️ 关键步骤：</span>导入成功后，下方会出现一张订阅卡片，<strong>务必点击该卡片</strong>使其变成高亮状态（带有蓝色边框），表示已启用该配置。
    </p>
  </div>
  <div class="relative group">
    <div class="absolute -inset-1 bg-gradient-to-r from-purple-600 to-pink-600 rounded-xl blur opacity-25 group-hover:opacity-50 transition duration-1000"></div>
    <img src="https://i0.hdslb.com/bfs/openplatform/34c9b9dfb7ee9db2297befb7d5e54ab0ff502b5c.png" referrerpolicy="no-referrer" class="relative rounded-xl shadow-2xl border border-gray-700/50 object-cover w-full" />
  </div>
</div>

---
layout: default
---

# 🚀 基础图文教程 (3/4) - 选择节点

<div class="grid grid-cols-2 gap-10 mt-12 items-center">
  <div class="space-y-6">
    <div class="w-16 h-16 rounded-full bg-pink-500/20 text-pink-400 flex items-center justify-center text-3xl font-black border border-pink-500/30 shadow-[0_0_15px_rgba(236,72,153,0.4)]">3</div>
    <h3 class="text-3xl font-bold text-white">测速与节点选择</h3>
    <p class="text-lg text-gray-300 leading-relaxed">
      切换到左侧的 <strong>"代理" (Proxies)</strong> 页面，展开节点策略组。<br/><br/>
      您可以点击右上角的闪电图标进行 <strong>批量测速</strong>，随后选择一个延迟较低、呈现绿色的节点。
    </p>
  </div>
  <div class="relative group">
    <div class="absolute -inset-1 bg-gradient-to-r from-pink-600 to-orange-600 rounded-xl blur opacity-25 group-hover:opacity-50 transition duration-1000"></div>
    <img src="https://i0.hdslb.com/bfs/openplatform/2e6ae4cd12e899248e2959710d7165995c7e93fa.png" referrerpolicy="no-referrer" class="relative rounded-xl shadow-2xl border border-gray-700/50 object-cover w-full" />
  </div>
</div>

---
layout: default
---

# 🚀 基础图文教程 (4/4) - 开启代理

<div class="grid grid-cols-2 gap-10 mt-12 items-center">
  <div class="space-y-6">
    <div class="w-16 h-16 rounded-full bg-green-500/20 text-green-400 flex items-center justify-center text-3xl font-black border border-green-500/30 shadow-[0_0_15px_rgba(34,197,94,0.4)]">4</div>
    <h3 class="text-3xl font-bold text-white">开启系统代理</h3>
    <p class="text-lg text-gray-300 leading-relaxed">
      最后一步，前往左侧的 <strong>"设置" (Settings)</strong> 页面，找到 <strong>"系统代理" (System Proxy)</strong> 选项并将其右侧的开关打开。<br/><br/>
      🎉 大功告成！您现在已经可以自由地访问网络了！
    </p>
  </div>
  <div class="relative group">
    <div class="absolute -inset-1 bg-gradient-to-r from-green-600 to-emerald-600 rounded-xl blur opacity-25 group-hover:opacity-50 transition duration-1000"></div>
    <img src="https://i0.hdslb.com/bfs/openplatform/0094cac36fe3dc3f2ab404c3ff5431712f9f721f.png" referrerpolicy="no-referrer" class="relative rounded-xl shadow-2xl border border-gray-700/50 object-cover w-full" />
  </div>
</div>

---
layout: default
---

# ⚙️ 代理模式与进阶提示

<div class="mb-6 text-gray-400">在 "代理" (Proxies) 页面顶部，您可以随时无缝切换网络分流模式：</div>

<div class="grid grid-cols-3 gap-6 text-center">

<div class="p-6 rounded-xl bg-gradient-to-b from-green-900/30 to-gray-900 border border-green-500/30 shadow-[0_4px_20px_rgba(34,197,94,0.1)] hover:-translate-y-1 transition-transform">
  <div class="inline-flex p-3 rounded-full bg-green-500/20 text-green-400 mb-3"><carbon-branch class="text-2xl" /></div>
  <div class="text-2xl font-bold text-green-400 mb-2">规则 (Rule)</div>
  <div class="text-sm text-gray-300 leading-relaxed">基于配置文件中的规则列表自动进行智能分流。<br/><span class="text-gray-400">国内网站直连，海外走代理。</span></div>
  <div class="mt-4 pt-4 border-t border-green-500/20 text-xs font-semibold text-green-300">🌟 强烈推荐日常使用</div>
</div>

<div class="p-6 rounded-xl bg-gradient-to-b from-blue-900/30 to-gray-900 border border-blue-500/30 shadow-[0_4px_20px_rgba(59,130,246,0.1)] hover:-translate-y-1 transition-transform">
  <div class="inline-flex p-3 rounded-full bg-blue-500/20 text-blue-400 mb-3"><carbon-earth-europe-africa class="text-2xl" /></div>
  <div class="text-2xl font-bold text-blue-400 mb-2">全局 (Global)</div>
  <div class="text-sm text-gray-300 leading-relaxed">所有的网络请求流量都将被强制拦截，并通过您所选定的全局代理节点进行转发。</div>
  <div class="mt-4 pt-4 border-t border-blue-500/20 text-xs font-semibold text-blue-300">🔍 适合排查特定网络故障</div>
</div>

<div class="p-6 rounded-xl bg-gradient-to-b from-yellow-900/30 to-gray-900 border border-yellow-500/30 shadow-[0_4px_20px_rgba(234,179,8,0.1)] hover:-translate-y-1 transition-transform">
  <div class="inline-flex p-3 rounded-full bg-yellow-500/20 text-yellow-400 mb-3"><carbon-direct-link class="text-2xl" /></div>
  <div class="text-2xl font-bold text-yellow-400 mb-2">直连 (Direct)</div>
  <div class="text-sm text-gray-300 leading-relaxed">所有的网络流量都不会经过代理客户端，您的设备将直接与目标服务器进行通信。</div>
  <div class="mt-4 pt-4 border-t border-yellow-500/20 text-xs font-semibold text-yellow-300">🛑 相当于临时关闭代理</div>
</div>

</div>

<div class="mt-10 p-5 rounded-xl bg-blue-900/20 border border-blue-500/30 flex items-center gap-4 hover:bg-blue-900/30 transition-colors">
  <div class="text-4xl text-blue-400"><carbon-idea /></div>
  <div>
    <h4 class="text-blue-300 font-bold mb-1">💡 进阶使用技巧</h4>
    <p class="text-sm text-gray-300 m-0">在 <strong>"设置" -> "界面"</strong> 可以设置亚克力/毛玻璃效果。为了保持节点的有效性，请定期在 <strong>"配置"</strong> 页面右键订阅卡片并选择 <strong>"更新" (Update)</strong>。</p>
  </div>
</div>

<style>
/* 全局允许垂直滚动，适配过长内容 */
.slidev-layout {
  overflow-y: auto !important;
}

/* 沉浸式全局背景：深邃蓝紫渐变，提升整体和谐度与高级感 */
.slidev-layout.default {
  background: radial-gradient(circle at top left, #1e1b4b 0%, #0f172a 60%, #020617 100%) !important;
  color: #e2e8f0;
}

/* 封面增加深色渐变蒙版，压暗背景图以突出高亮标题 */
.slidev-layout.cover::after {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(2,6,23,0.85) 0%, rgba(30,27,75,0.7) 100%);
  z-index: 1;
  pointer-events: none;
}

/* 美化全局 Webkit 滚动条，与科技感 UI 匹配 */
::-webkit-scrollbar {
  width: 6px;
  height: 6px;
}
::-webkit-scrollbar-track {
  background: rgba(15, 23, 42, 0.5);
  border-radius: 4px;
}
::-webkit-scrollbar-thumb {
  background: rgba(59, 130, 246, 0.4);
  border-radius: 4px;
}
::-webkit-scrollbar-thumb:hover {
  background: rgba(59, 130, 246, 0.8);
}
</style>
