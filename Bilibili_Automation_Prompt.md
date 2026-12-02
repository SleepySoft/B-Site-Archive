# 需求文档：B站合集自动下载与跳转脚本（油猴版）

## 1. 项目概述

开发一个 Tampermonkey（油猴）脚本，用于自动化操作 Bilibili 网页版合集页面。
**核心目标**：配合浏览器插件 "Bilibili Helper"（哔哩哔哩助手），实现“自动点击合并下载 -> 等待完成 -> 随机延时 -> 跳转下一集”的无人值守循环。

## 2. 运行环境与依赖

* **目标网站**：`https://www.bilibili.com/video/*`
* **依赖插件**：页面必须加载 "Bilibili Helper" 扩展（该扩展会在页面底部生成下载面板）。
* **脚本管理器**：Tampermonkey。

## 3. 功能需求

### 3.1 用户界面 (UI)

* 在页面右上角（避开顶部导航栏，如 `top: 80px`）生成一个**悬浮控制面板**。
* **包含控件**：
* **标题**：显示版本号。
* **开始/停止按钮**：默认暂停，点击开始后执行自动化逻辑，再次点击停止。
* **日志窗口**：滚动显示操作日志（如“找到按钮”、“下载完成”、“正在跳转”等）。
* **拖动和折叠**：拖动标题栏可移动面板，面板限制在视口内。点击“折叠”收起日志和开始/停止按钮，自动化仍继续运行；点击“展开”恢复控件。



### 3.2 核心逻辑流程

1. **启动检查**：用户点击“开始”后，脚本开始轮询。
2. **定位下载按钮**：
* 目标在 "Bilibili Helper" 的 DOM 中。
* **难点**：该插件使用了 **Shadow DOM**，必须穿透 ShadowRoot 才能获取元素。
* **选择器**：`a[merge="on"]`（且不能包含 `disabled` 类）。


3. **执行下载**：切集后先等页面和插件更新，再点击可用的按钮。点击后约 10 秒仍未观察到进度变化时，若按钮可用则最多重试一次；仍无进度时记录提示并继续监控，也可以手动点击后交由脚本等待完成。
4. **状态监控**：
* 持续监控插件面板内的进度条（同样在 Shadow DOM 中）。
* **完成标准**：点击前记录 `ul.progress` 的进度，点击后只将新出现或更新的“已完成”记录视为本 P 完成，不使用上一 P 残留的完成记录。


5. **随机缓冲**：下载完成后，等待 `3秒 + (0~3秒随机抖动)`，模拟人类操作。
6. **跳转下一集**：
* 定位页面右侧播放列表 (`.video-pod__list`)。
* 将 `.simple-base-item:not(.head)` 条目按顺序展开，找到当前高亮项（`.active`）的下一项。
* 点击下一集的标题，并等待高亮项切换。超时则暂停并提示手动切集。
* **边界处理**：如果是列表最后一集，停止脚本并弹窗提示。



### 3.3 SPA (单页应用) 适配

* **问题**：B站切集时页面不刷新，URL 改变但脚本变量状态会残留。
* **解决方案**：轮询视频路径、`p` 参数和列表高亮项索引；任一发生变化就重置本 P 的进度状态。忽略跟踪参数和 URL 锚点变化。

## 4. 技术细节与 DOM 参考

### 4.1 Shadow DOM 穿透工具函数

必须实现类似以下的辅助函数来获取插件内部元素：

```javascript
function getPluginElement(selector) {
    const host = document.getElementById('bilibili-helper-host'); // 宿主
    if (!host || !host.shadowRoot) return null;
    return host.shadowRoot.querySelector(selector);
}

```

### 4.2 关键 DOM 结构参考

**A. 页面播放列表（主 DOM）：**

```html
<div class="video-pod__list">
    <div class="pod-item">
        <div class="simple-base-item active">...</div> 
    </div>
    <div class="pod-item">
        <a class="title">下一集标题</a>
    </div>
</div>

```

**B. 下载插件（Shadow DOM 内部）：**

```html
<bilibili-helper-host id="bilibili-helper-host">
    #shadow-root (open)
        <a mode="advanced" merge="on">合并下载</a>
        <ul class="progress">已完成...</ul>
</bilibili-helper-host>

```

## 5. 交付代码要求

* 代码结构清晰，包含配置区域（Config）。
* 使用 `setInterval` 进行状态轮询。
* 具有鲁棒性：找不到元素时不要报错崩溃，而是输出日志并重试。
* **必须处理好 SPA 跳转后的状态重置问题**。