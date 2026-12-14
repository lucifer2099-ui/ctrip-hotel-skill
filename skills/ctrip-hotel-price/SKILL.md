---
name: ctrip-hotel-price
description: 通过 Playwright MCP 操控浏览器，在携程搜索酒店并提取双床房价格及酒店开业日期（含装修时间）。
---

# 携程酒店查价与开业日期查询

通过 Playwright MCP 操控浏览器，在携程搜索酒店并提取双床房价格、酒店开业日期及装修时间。

## 前置条件

### 1. 安装 Playwright MCP

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp", "--cdp-endpoint", "http://127.0.0.1:9222"]
    }
  }
}
```

### 2. 启动浏览器调试模式

调试 Edge 使用独立配置目录，与日常 Edge 互不干扰。**必须设置 1920×1080 窗口大小**。

**无感模式**（日常使用）：

```bash
powershell -Command "Stop-Process -Name msedge -Force -ErrorAction SilentlyContinue"
powershell -Command "Start-Process 'C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe' -ArgumentList '--remote-debugging-port=9222','--user-data-dir=C:\temp\edge-debug','--disable-background-mode','--no-first-run','--window-size=1920,1080','--window-position=-2000,0','https://www.ctrip.com'"
```

**普通模式**（首次登录/录屏）：

```bash
powershell -Command "Stop-Process -Name msedge -Force -ErrorAction SilentlyContinue"
powershell -Command "Start-Process 'C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe' -ArgumentList '--remote-debugging-port=9222','--user-data-dir=C:\temp\edge-debug','--disable-background-mode','--no-first-run','--window-size=1920,1080','https://www.ctrip.com'"
```

### 3. 确认端口就绪

```bash
curl http://127.0.0.1:9222/json/version
```

## 查价与开业日期查询流程

### Step 1：导航 → 搜索

```
mcp__playwright__browser_resize → 1920×1080
mcp__playwright__browser_type → target="#hotels-destination" → text="目的地或酒店名称"
mcp__playwright__browser_click → target="getByText('搜索', { exact: true })"
```

> 景区周边可直接输入景区名（如「太白山」），携程自动解析为 District；若要查询指定酒店的开业日期，也可直接输入酒店全称搜索。

### Step 2：筛选（舒适及以上 + 双床房 + 可选新开业）

```
mcp__playwright__browser_click → target="text=3钻/星"
mcp__playwright__browser_click → target="text=4钻/星"
mcp__playwright__browser_click → target="text=5钻/星"
mcp__playwright__browser_click → target="getByRole('radio', { name: '双床房' })"
```

> 如用户要求只看近年新开业的酒店，可在筛选栏中查找并点击「新开业」标签（或进入详情页后按实际开业年份过滤）。

### Step 3（可选）：位置筛选 — 只看景区最近区域

携程「位置」筛选项下有「更多」按钮，点击弹出浮窗，显示各子区域酒店占比（如「太白山唐镇 54.8%」「太白山国家森林公园 15.2%」），选占比最高且离登山入口最近的即可。

操作：
1. 先用 `browser_evaluate` 定位「位置」区域的「更多」按钮并 JS 点击
2. 弹窗出现后，选中目标位置的 radio（如「太白山国家森林公园」）
3. 点「显示结果」

> 注意：弹窗打开后可能遮挡页面，需先关闭其他已打开的筛选弹窗（ESC 或点 ✕）。

### Step 4：查看详情 — 提取房型价格与开业日期

点击目标酒店进入详情页（新标签页），提取双床房价格与开业/装修时间：

```
mcp__playwright__browser_click → target="text=酒店名称"
mcp__playwright__browser_tabs → action="select", index=1
```

#### 4.1 提取开业日期（精确到月份）与装修时间

- **PC 详情页（仅年份）**：PC 端详情页（`hotels.ctrip.com/hotels/detail/?...&hotelId=...`）的「酒店简介」通常只展示年份（如 `开业：2024`）。
- **H5「设施政策」页（精确到月份）**：如需精确到**年+月**的开业时间（如 `2024年4月`），从详情页 URL 提取 `hotelId` 后：
  1. 导航至 `https://m.ctrip.com/webapp/hotel/hoteldetail/{hotelId}.html`，点击 `getByText('设施政策').first()`；或直接访问 `https://m.ctrip.com/webapp/hotels/xtaro/sellingpoint?hotelId={hotelId}`。
  2. 在打开的「亮点/设施」页顶部即可看到 `开业时间`（如 `2024年4月`）、`房间数量`、`酒店电话` 等完整字段。

使用 `browser_evaluate` 基于文本正则提取（同时兼容 PC 端单行与 H5「设施政策」页跨行格式）：

```javascript
() => {
  const text = document.body.innerText || '';
  const openMatches = text.match(/(?:开业(?:时间|日期)?[：:\s]*)?\d{4}年(?:\d{1,2}月(?:\d{1,2}日)?)?\s*开业|开业(?:时间|日期)?[：:\s\n]*\d{4}(?:[-/.年]\d{1,2}(?:[-/.月]\d{1,2}日?)?)?月?/g) || [];
  const renovMatches = text.match(/(?:装修(?:时间)?[：:\s]*)?\d{4}年(?:\d{1,2}月)?\s*装修|装修(?:时间)?[：:\s\n]*\d{4}(?:[-/.年]\d{1,2})?月?/g) || [];
  const lines = text.split(/\n+/).map(s => s.trim()).filter(Boolean);
  const contextLines = [];
  for (let i = 0; i < lines.length; i++) {
    if (/开业|装修/.test(lines[i]) && lines[i].length < 120) {
      contextLines.push(lines[i]);
      if (/^(?:开业|装修)(?:时间|日期)?[：:]?$/.test(lines[i]) && lines[i + 1]) {
        contextLines.push(lines[i + 1]);
      }
    }
  }
  return {
    openingDate: [...new Set(openMatches.map(s => s.replace(/\s+/g, ' ').trim()))],
    renovationDate: [...new Set(renovMatches.map(s => s.replace(/\s+/g, ' ').trim()))],
    contextLines: [...new Set(contextLines)].slice(0, 12)
  };
}
```

> **兜底策略**：若在 PC 端首屏未提取到具体月份，优先按上述方式进入 H5「设施政策」页（`sellingpoint?hotelId={hotelId}`）提取；若仍缺失，可点击「酒店简介 / 展开全部 / 政策」后重试。

#### 4.2 提取双床房价格与概览文本

```
mcp__playwright__browser_evaluate → function="() => document.body.innerText.substring(0, 5000)"
```

从返回文本中整理：
- **酒店名称** / **星级** / **评分**
- **开业日期**（如 `2023年开业`）与 **装修时间**（如 `2025年装修`，若有）
- **双床房型名称与实时价格**（如 `高级双床房 ¥388`）
- **位置距离**（如距目标景区/地标距离）

## 注意事项

- `#hotels-destination` 是携程酒店搜索框唯一 ID
- 端口启动前必须杀死所有 Edge 进程
- `--user-data-dir=C:\temp\edge-debug` 隔离调试/日常配置
- `--window-size=1920,1080` 必须设置，否则筛选栏 `aria-hidden` 导致点击超时
- 位置弹窗的「更多」按钮需用 JS 方式点击（React 事件穿透）
- 每个筛选弹窗是独立浮层，操作完需关闭再开下一个
- 携程前端 CSS 类名会混淆变动，提取开业日期与装修时间时优先使用文本正则匹配，避免写死 class 选择器
