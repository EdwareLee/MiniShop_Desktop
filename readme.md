## 六、desktop 模块 README.md
```markdown
# desktop - MiniShop 桌面端（B 端商家）

`desktop` 是 MiniShop 项目的桌面端应用，基于 Electron 25+ + Vite 构建，面向 B 端小商家，提供 **新订单通知**、**订单打印**、**商品管理**、**本地数据导出** 等功能，支持 Mac 系统（可扩展 Windows/Linux）。

```

## 📌 核心功能
1. **商家登录**：专属商家账号登录（与 C 端用户账号区分）、权限校验；
2. **订单管理**：新订单弹窗通知、订单状态修改（待发货→已发货）、订单详情打印；
3. **商品管理**：商品上架/下架、库存修改、价格调整（简化版，对接后端接口）；
4. **数据导出**：本地导出订单数据（Excel 格式）、销售统计报表（基础版）；
5. **本地存储**：保存商家配置（如默认打印机、自动打印开关）。

## 📁 目录结构
```plaintext
desktop/
├── src/
│   ├── main/          # 主进程（Electron 核心能力，处理本地逻辑）
│   │   ├── index.ts   # 主进程入口（窗口创建、IPC 通信、通知）
│   │   ├── print.ts   # 打印功能（封装 electron-print）
│   │   ├── storage.ts # 本地存储（electron-store，保存商家配置）
│   │   └── assets/    # 主进程资源（应用图标、打印模板）
│   ├── renderer/      # 渲染进程（React 前端，复用 Web 端组件）
│   │   ├── components/ # 组件（复用 Web 端 + 商家专属组件）
│   │   │   ├── Order/ # 订单组件（OrderNotify、OrderPrint 等）
│   │   │   └── Goods/ # 商品组件（GoodsManage、StockEdit 等）
│   │   ├── screens/   # 页面
│   │   │   ├── Login/ # 商家登录页
│   │   │   ├── Dashboard/ # 商家仪表盘（订单统计 + 待处理订单）
│   │   │   ├── OrderManage/ # 订单管理页（列表 + 详情 + 打印）
│   │   │   └── GoodsManage/ # 商品管理页（上架/下架/库存修改）
│   │   ├── store/     # 状态管理（Zustand，商家状态 + 订单状态）
│   │   ├── utils/     # 渲染进程工具函数（IPC 通信封装）
│   │   └── main.tsx   # 渲染进程入口（挂载 React 组件）
│   └── shared-web/    # 软链接：指向 Web 端 components 目录（复用组件）
├── dist/              # 打包输出目录（主进程 + 渲染进程）
├── package.json       # 依赖配置
├── vite.config.ts     # Vite 构建配置
└── README.md          # 当前文档
```

## 🚀 快速启动
* 前置环境
* Node.js ≥ 16
* Xcode 命令行工具（Mac，用于编译 Electron 原生模块）
* 已启动 backend 服务（需确保商家账号接口正常）
```
cd desktop
# 使用国内镜像安装 Electron 相关依赖（避免下载慢）
ELECTRON_MIRROR="https://npmmirror.com/mirrors/electron/" ELECTRON_BUILDER_BINARIES_MIRROR="https://npmmirror.com/mirrors/electron-builder-binaries/" npm install
# 关联 shared 公共包（开发环境）
npm link shared
# 创建软链接：复用 Web 端 components 目录
ln -s ../../web/src/components src/shared-web/components
```
## 步骤 2：配置商家接口地址
修改 shared 包的 src/api/request.ts，确保后端服务地址正确（商家接口与 C 端接口路径区分，如 /api/merchant/xxx）。

## 步骤 3：启动开发环境
```bash
# 同时启动 Vite 渲染进程和 Electron 主进程
npm run dev
启动后会自动弹出 Electron 窗口，默认显示商家登录页。
```

## 🔧 核心功能实现说明
1. 新订单弹窗通知
基于 Electron Notification + IPC 通信实现：
```javascript
// src/main/index.ts（主进程）
import { Notification, ipcMain } from 'electron';

// 监听渲染进程的“新订单”事件
ipcMain.on('new-order', (event, order) => {
  // 显示系统通知
  new Notification({
    title: '新订单提醒',
    body: `订单号：${order.orderId}，金额：¥${order.amount}`,
    icon: path.join(__dirname, 'assets/icon.png') // 通知图标
  }).show();

  // 可选：自动弹出订单详情窗口
  createOrderDetailWindow(order);
});

// src/renderer/utils/ipc.ts（渲染进程）
import { ipcRenderer } from 'electron';

// 订单接口轮询，获取新订单后通知主进程
export const pollNewOrders = async () => {
  setInterval(async () => {
    const res = await getMerchantNewOrders(); // shared 包接口
    if (res.data.length > 0) {
      res.data.forEach(order => ipcRenderer.send('new-order', order));
    }
  }, 5000); // 每 5 秒轮询一次
};
```
2. 订单打印
基于 electron-print 实现：
```javascript
// src/main/print.ts（主进程）
import { print } from 'electron-print';
import { store } from './storage'; // electron-store 实例

export const printOrder = async (order) => {
  // 获取商家配置的默认打印机
  const defaultPrinter = store.get('defaultPrinter', '');
  
  // 构建打印 HTML 模板（含订单详情）
  const printHtml = `
    <!DOCTYPE html>
    <html>
      <body>
        <h1>MiniShop 订单详情</h1>
        <p>订单号：${order.orderId}</p>
        <p>客户：${order.userName}（${order.userPhone}）</p>
        <p>地址：${order.address}</p>
        <h3>商品列表</h3>
        <ul>
          ${order.items.map(item => `<li>${item.goodsName} × ${item.quantity} - ¥${item.price}</li>`).join('')}
        </ul>
        <p>总金额：¥${order.amount}</p>
      </body>
    </html>
  `;

  // 执行打印
  await print({
    html: printHtml,
    deviceName: defaultPrinter,
    silent: store.get('autoPrint', false) // 是否静默打印（不弹出打印预览）
  });
};
```
## 📦 打包指南（Mac 为例）

```
# 1. 编译并打包（生成 dmg 安装包）
npm run build

# 2. 打包完成后，安装包路径：
# dist/MiniShop 商家端-{版本号}-darwin-x64/MiniShop 商家端.app
# 或 dist/MiniShop 商家端-{版本号}.dmg（可直接分发给商家）
```

打包配置说明
* package.json 中的 build 字段配置：
```
"build": {
  "appId": "com.minishop.desktop",
  "productName": "MiniShop 商家端",
  "mac": {
    "target": "dmg",
    "icon": "src/main/assets/icon.icns" // 应用图标（需自行添加）
  },
  "files": ["dist/**/*", "node_modules/**/*"]
}
```

## 🔧 开发规范
1. 主进程与渲染进程分离：主进程仅处理本地能力（打印、通知、文件操作），渲染进程仅处理 UI 与接口请求，通过 IPC 通信（避免直接操作 Node API 导致安全问题）；
2. 组件复用：通过软链接复用 Web 端组件（如 OrderList），商家专属功能（如 OrderPrint）放在 src/renderer/components；
3. 本地存储：商家配置（如打印机、自动打印）通过 electron-store 存储，避免硬编码；
4. 错误处理：主进程错误需通过 ipcMain 通知渲染进程显示，避免应用崩溃无提示。