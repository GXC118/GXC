# 智能记账助手 (Smart Finance Tracker)

小蓝本包含两个独立客户端：一个可直接导入微信开发者工具的原生小程序，以及一个基于 React + TypeScript 的 Web 应用。两端目前各自使用本地存储，支持多账本管理、余额追踪和收支分析。

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![React](https://img.shields.io/badge/React-19.1.2-61dafb.svg)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8.3-3178c6.svg)

## ✨ 核心功能

- 📊 **多账本管理** - 创建不同用途的账本（生活、工作、旅游等）
- 💰 **账户余额追踪** - 实时跟踪银行卡、信用卡、现金等账户余额
- 📈 **收支统计** - 可视化图表展示收支趋势和分类占比
- 🔄 **账户转账** - 支持不同账户间的资金转移记录
- 📱 **响应式设计** - 完美适配桌面端和移动端
- 🌐 **多语言支持** - 支持中文和英文界面切换
- 🔒 **应用锁** - 可选的密码保护功能
- 💾 **数据导入导出** - 支持数据备份和恢复
- ✨ **AI 汇总分析** - 通过服务端代理生成建议，不向模型发送备注或收款方
- 🎙️ **语音记账** - 火山语音识别转写后由方舟大模型结构化，确认后再写入账本

## 微信小程序预览

项目根目录的 `project.config.json` 已将 `miniprogram/` 配置为小程序根目录。

1. 打开微信开发者工具，选择「导入项目」。
2. 项目目录选择本仓库根目录 `小蓝本beta`，不要单独选择 `out/`。
3. AppID 默认读取 `project.config.json` 中已有的 AppID；没有权限时可改用测试号。
4. 导入后点击「编译」即可预览，无需先执行 `npm run dev`。

小程序结构可在命令行检查：

```bash
npm run check:miniprogram
```

原生小程序代码位于 `miniprogram/`，包含明细、资产、报表和我的四个页面。首次打开会创建空白账本，数据通过微信小程序本地存储保存；「我的」页面可加载演示数据，也可复制或恢复完整 JSON 备份。

### 小程序语音记账

小程序会把用户主动录制的 MP3 发送到本项目的 Node 服务，由服务端依次调用火山语音识别和方舟大模型。使用前需完成以下配置：

1. 按下文说明创建 `.env.local` 并配置火山语音及方舟密钥，然后启动 `npm run dev`。
2. 开发者工具本地调试时，将 `miniprogram/config.js` 中的 `voiceApiBaseUrl` 指向本机 Node 服务；当前工作区使用 `http://127.0.0.1:3001`。使用本机地址时需在开发者工具中临时勾选「不校验合法域名、web-view（业务域名）、TLS 版本以及 HTTPS 证书」。
3. 真机预览和正式发布前，将 Node 服务部署到 HTTPS 域名，把该域名加入微信公众平台的 `request` 合法域名，并同步更新 `voiceApiBaseUrl`。
4. 在小程序后台的「账号设置 → 服务内容声明 → 用户隐私保护指引」中声明麦克风和录音数据的用途；提审时保证隐私指引与实际调用一致。

火山 API Key 只能保存在 Node 服务的环境变量中，不能写入 `miniprogram/`。

## Web 版快速开始

### 环境要求

- Node.js >= 20.19.0
- npm >= 9.0.0

### 安装步骤

1. **克隆项目**
```bash
git clone <repository-url>
cd 小蓝本beta
```

2. **安装依赖**
```bash
npm install
```

3. **配置可选的火山引擎服务**

复制 `.env.example` 为 `.env.local`，填写火山语音和方舟服务端密钥。未配置时普通记账和本地规则分析仍可使用，但语音按钮会提示服务尚未配置。

```bash
VOLC_ASR_API_KEY=replace-with-a-new-speech-api-key
VOLC_ASR_RESOURCE_ID=volc.bigasr.auc_turbo

VOLC_ARK_API_KEY=replace-with-a-new-ark-api-key
VOLC_ARK_BASE_URL=https://ark.cn-beijing.volces.com/api/v3
VOLC_ARK_MODEL=ep-replace-with-endpoint-id
```

开通与配置顺序：

1. 在[豆包语音控制台](https://console.volcengine.com/speech/service/8)开通大模型录音文件极速版，创建 API Key，并确认资源 ID 为 `volc.bigasr.auc_turbo`。
2. 在[火山方舟控制台](https://console.volcengine.com/ark/region:ark+cn-beijing/endpoint)创建模型推理接入点，记录 API Key 与 `ep-` 开头的接入点 ID。
3. 将上述值写入 `.env.local` 后重启 `npm run dev`。

语音流程为“浏览器录音 → 服务端语音识别 → 方舟结构化 → 用户核对 → 本地入账”。相对日期会基于浏览器传入的本地日期和时区解析。API Key 只由 `server/index.mjs` 读取，禁止放入 `VITE_*` 变量或前端源码。已在聊天、日志或截图中暴露过的 Key 应先在服务商控制台撤销并重新生成。

4. **启动开发服务器**
```bash
npm run dev
```

整合 Web 页面与语音接口的服务将在 `http://localhost:3001` 启动。仅运行 `npm run dev:vite` 时，Vite 前端使用 `http://localhost:3000`。

### 构建生产版本

```bash
npm run build
npm run preview
```

`npm run preview` 会通过同一个 Node 服务提供 `out/` 静态文件与 `/api/ai/analyze` 接口。

## 📁 项目结构

```
小蓝本beta/
├── src/
│   ├── components/     # 可复用组件
│   ├── contexts/       # React Context 状态管理
│   ├── hooks/          # 自定义 Hooks
│   ├── i18n/           # 国际化配置
│   ├── mocks/          # 模拟数据
│   ├── pages/          # 页面组件
│   │   ├── home/       # 首页
│   │   ├── bills/      # 账单列表
│   │   ├── reports/    # 统计报告
│   │   ├── accounts/   # 账户管理
│   │   └── profile/    # 个人设置
│   ├── router/         # 路由配置
│   ├── types/          # TypeScript 类型定义
│   └── utils/          # 工具函数
├── server/              # 同源静态服务与 AI 服务端代理
├── .github/workflows/   # 自动化质量检查
├── public/             # 静态资源
└── package.json
```

## 🛠️ 技术栈

- **框架**: React 19.1.2
- **语言**: TypeScript 5.8.3
- **构建工具**: Vite 8.0.1
- **样式**: Tailwind CSS 3.4.17
- **路由**: React Router DOM 7.6.3
- **图表**: Recharts 3.2.0
- **图标**: Lucide React 0.469.0
- **国际化**: i18next 25.3.2
- **状态管理**: React Context API
- **数据持久化**: localStorage（带版本校验、损坏数据恢复副本和完整备份）
- **测试**: Vitest

## 📝 使用说明

### 创建账本
1. 点击首页的"创建账本"按钮
2. 输入账本名称和描述
3. 选择账本图标和颜色

### 添加账单
1. 在首页点击"记一笔"按钮
2. 选择收入或支出
3. 填写金额、分类、账户等信息
4. 点击"添加账单"保存

### 管理账户
1. 进入"账户"页面
2. 可以添加银行卡、信用卡、现金等账户
3. 记录转账会自动更新账户余额

### 查看报告
1. 进入"报告"页面
2. 查看收支趋势、分类占比等统计数据
3. 切换不同时间范围（周/月/年）

## ⚙️ 配置说明

### 语言切换
在设置页面可以切换应用语言（中文/English）

### 应用锁
在设置页面可以启用密码保护功能，保护财务数据隐私

### 数据管理
- **导出数据**: 在设置页面点击"导出数据"备份所有财务记录
- **导入数据**: 通过"导入数据"功能恢复备份
- **清除数据**: 谨慎使用，会删除所有本地数据

## 🔐 数据安全

⚠️ **重要提示**：
- 财务记录默认保存在浏览器 localStorage，清除浏览器数据仍会导致本地记录丢失
- 应用锁密码使用带随机盐的 PBKDF2-SHA256 凭据存储，但 localStorage 中的账单正文仍不是静态加密数据库
- 建议定期使用“数据备份与恢复”下载完整 JSON 备份
- 只有用户主动点击“生成 AI 分析”时，应用才会上传当前币种的分类合计、预算、日期范围和笔数
- AI 请求不会包含单笔备注、付款对象、账户名称或原始账单列表
- 语音记账仅在用户主动录音时上传该段音频；转写文本会发送给方舟模型用于提取当前账单，并在用户确认前不写入账本
- 当前没有云端备份和多设备同步

## 🐛 已知问题

- [ ] localStorage 容量限制（约 5-10MB）
- [ ] 无跨设备数据同步
- [ ] AI 服务需要自行配置兼容接口，且尚未提供用户级配额管理
- [ ] 尚缺少浏览器端 E2E 自动化测试
- [ ] 大量账单时可能存在性能问题

## 🚧 开发计划

### 近期计划
- [ ] 添加完整的浏览器 E2E 测试
- [ ] 实现真实的云端数据同步
- [ ] 优化大数据量性能（虚拟滚动、分页）
- [ ] 添加 PWA 支持

### 长期计划
- [ ] 支持附件上传（收据照片）
- [ ] 添加预算预警功能
- [ ] 支持多人协作账本
- [ ] 数据可视化仪表板

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！

### 开发流程
1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

### 代码规范
- 遵循 ESLint 配置
- 使用 TypeScript 严格模式
- 组件使用函数式写法
- 提交前运行 `npm run lint` 和 `npm run type-check`

## 📄 开发命令

```bash
# 开发
npm run dev          # 启动开发服务器
npm run build        # 构建生产版本
npm run preview      # 预览生产构建

# 代码质量
npm run lint         # 运行 ESLint 检查
npm run type-check   # 运行 TypeScript 类型检查
npm test             # 运行单元测试
npm run test:coverage # 生成测试覆盖率
npm run check:miniprogram # 校验原生小程序结构
```

## 📜 许可证

MIT License - 详见 [LICENSE](LICENSE) 文件

## 📧 联系方式

如有问题或建议，请通过以下方式联系：
- 提交 Issue
- 发送邮件至: [your-email@example.com]

---

**Note**: 本项目仅供学习和个人使用，生产环境使用前请确保实现完整的安全措施和数据备份机制。
