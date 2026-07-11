# Realtime Voice API Cost Calculator 中文实施计划

日期：2026-07-11
状态：设计已批准，等待开始实施
对应设计：

    docs/superpowers/specs/2026-07-11-realtime-voice-api-cost-calculator-design.md

目标是在一个工作日内完成并验证单页 SEO Smoke Test。计划不包含
Hermes、支持页、联盟变现、数据库或运行时厂商 API。

## 1. 完成定义

实施完成必须同时满足：

- 根路径提供英语计算器页面；
- 默认结果在静态 HTML 中可见；
- 四个输入可以重新计算三个 SKU；
- OpenAI 上下限与 Gemini 单点公式通过固定测试；
- 页面公开公式、排除项、官方来源和核验日期；
- 无效输入、过期数据和分析服务失败均有明确降级；
- title、canonical、robots、sitemap 和 WebApplication JSON-LD 正确；
- Umami 只发送批准的匿名事件名；
- lint、typecheck、test 和 production build 全部通过；
- 若外部权限齐备，生产域名、Search Console 和 Umami 完成验收。

## 2. 实施前保护

开始前执行：

    git status --short
    git log --oneline --decorate -5

保护规则：

- 不修改或提交现有未跟踪的 PRD.md；
- 不把 memory 目录意外加入产品代码提交；
- 不覆盖已提交的设计与计划；
- 脚手架完成后再次检查上述文件仍存在且内容未变；
- 每个提交只包含当前阶段文件。

外部前置项：

- 确认 gptlive.us DNS 控制权；
- 确认目标 Git 远程仓库；
- 确认 Vercel Hobby 账户和项目权限；
- 创建 Umami Cloud 网站并取得 website ID；
- 确认 Google Search Console 可以验证 gptlive.us；
- 重新核验三个 SKU 的价格、可用性、接入方式、工具调用和会话限制。

外部前置项缺失时，继续完成本地构建和测试，但不得把项目标记为已经
启动 SEO Smoke Test。

## 3. 预计文件结构

    package.json
    pnpm-lock.yaml
    next.config.ts
    tsconfig.json
    vitest.config.ts
    src/
      app/
        globals.css
        layout.tsx
        page.tsx
        robots.ts
        sitemap.ts
      components/
        cost-calculator.tsx
        workload-fields.tsx
        provider-results.tsx
        structured-data.tsx
      data/
        realtime-pricing.json
      lib/
        analytics/
          events.ts
          events.test.ts
        costs/
          calculate.ts
          format.ts
          gemini.ts
          gemini.test.ts
          openai.ts
          openai.test.ts
          types.ts
        pricing/
          load-pricing.ts
          schema.ts
          schema.test.ts

避免增加：

- API Route；
- Server Action；
- 数据库客户端；
- CMS；
- 通用厂商规则引擎；
- 不参与首版功能的组件库。

## 4. 阶段一：建立安全的 Next.js 基线

预计时间：45 分钟

### 4.1 创建脚手架

仓库不是空目录，按 Next.js 规则使用非交互模式和 force：

    pnpm dlx create-next-app@latest . \
      --yes \
      --force \
      --typescript \
      --tailwind \
      --eslint \
      --app \
      --src-dir \
      --import-alias "@/*" \
      --turbopack \
      --use-pnpm

立即确认：

- Next.js 使用当前最新安全稳定版；
- React 和 React DOM 至少为 19.2.4；
- Node.js 要求至少 20.9；
- PRD.md、docs 和 memory 未被覆盖；
- 默认开发服务器和 production build 可以启动。

### 4.2 建立命令

package.json 必须提供：

    pnpm lint
    pnpm typecheck
    pnpm test
    pnpm build

安装最小测试与校验依赖：

    pnpm add zod
    pnpm add -D vitest jsdom @testing-library/react @testing-library/user-event

不安装 shadcn、状态管理库、图表库或数据请求库。首版使用语义化 HTML、
Tailwind 和少量聚焦组件，避免组件库初始化消耗时间。

### 4.3 基线提交

建议提交：

    chore: scaffold calculator app

提交前只暂存脚手架和配置文件。

## 5. 阶段二：先完成价格 schema 与计算引擎

预计时间：1 小时 45 分钟

这一阶段遵循先测试、后实现。页面 UI 不得先于公式测试。

### 5.1 定义共享类型

在 costs/types.ts 定义：

- WorkloadInput；
- NormalizedCostResult；
- CostBreakdown；
- CostRange；
- OpenAI token 策略；
- Gemini minute 策略。

只允许两种明确策略：

    openai_contextual_audio_tokens
    per_audio_minute

不创建可配置表达式、动态公式或插件系统。

### 5.2 编写 OpenAI 失败测试

openai.test.ts 至少覆盖：

- 默认输入得到 218.76–816.00；
- Mini 得到 71.67–255.00；
- T 等于 1 时上下限相同；
- 用户音频为零；
- AI 音频为零；
- 上下限顺序；
- 内部精度不提前舍入；
- 极限合法输入仍是有限数字。

先运行并确认测试失败：

    pnpm test -- openai

### 5.3 实现 OpenAI 纯函数

openai.ts 只负责：

- 用户音频分钟转 600 tokens/minute；
- AI 音频分钟转 1,200 tokens/minute；
- 平均分布轮次假设；
- 已缓存上下文下限；
- 全部未缓存上限；
- 输入、上下文和输出成本分项。

不得访问 JSON、浏览器、日期或分析服务。

### 5.4 编写并实现 Gemini 测试

gemini.test.ts 至少覆盖：

- 默认输入得到 51.00；
- 用户和 AI 分项；
- 轮次数变化不改变结果；
- 用户或 AI 音频为零；
- 合法极限输入保持有限。

gemini.ts 只实现官方输入/输出分钟公式。

### 5.5 定义并测试价格 schema

realtime-pricing.json 包含：

- schemaVersion；
- provider；
- sku；
- pricingStrategy；
- rates 和单位；
- sourceUrls；
- verifiedAt；
- browserConnection；
- toolCalling；
- sessionLimit；
- displayName。

schema.ts 校验：

- 三个 allowlist SKU；
- SKU 唯一；
- 正数和已知单位；
- 缓存价不高于标准输入价；
- 官方 HTTPS host allowlist；
- 日期有效且不在未来；
- 所有兼容性字段存在。

schema.test.ts 覆盖：

- 当前数据成功；
- 未知 SKU 失败；
- 非官方来源失败；
- 负数和 Infinity 失败；
- 缓存价过高失败；
- 未知单位失败；
- 未来日期失败；
- 超过 14 天返回 stale 状态而非 schema 失败。

load-pricing.ts 在构建时读取 JSON、执行校验，并接受可注入的当前日期以
保证测试确定性。

### 5.6 本阶段门槛

    pnpm typecheck
    pnpm test

建议提交：

    feat: add verified realtime pricing engine

## 6. 阶段三：实现静态页面与客户端计算器

预计时间：2 小时 15 分钟

### 6.1 服务端页面

page.tsx 保持为 Server Component：

- 构建时加载经过校验的价格；
- 调用纯函数生成默认结果；
- 输出品牌、声明、标题、计算器、公式、排除项、兼容性事实、问答和来源；
- 把已校验数据与默认结果传给客户端计算器；
- 不在运行时 fetch。

layout.tsx：

- html lang 为 en-US；
- 使用 next/font 的 Geist；
- 定义 title、description、canonical、Open Graph 基础字段；
- 不加载不必要的第三方脚本。

### 6.2 客户端边界

cost-calculator.tsx 是主要 Client Component，负责：

- 四个输入状态；
- 字段级验证；
- 调用纯计算入口；
- 结果更新；
- 明细展开状态；
- 有效计算行为链。

workload-fields.tsx 只负责输入与错误关联。

provider-results.tsx 只负责：

- 三个结果；
- 按 lower bound 排序；
- 范围和分项；
- SKU、兼容性警告；
- 明细和官方来源控制。

不要把整个 page.tsx 标记为 use client。

### 6.3 输入行为

- 会话数和轮数只接受整数；
- 分钟允许小数；
- 不合法时显示具体错误；
- 不合法时保持最后一次有效结果，但明确标记结果未更新；
- 用户和 AI 分钟同时为零时阻止计算；
- 只有成功计算后才更新结果；
- 结果变化使用不抢焦点的 aria-live polite 状态。

### 6.4 页面内容

英语正文控制在约 800–1,200 个有效单词，必须包含：

- 工具边界；
- 轮次与缓存说明；
- 公式；
- 排除项；
- 四个批准的问题与答案；
- 非官方声明；
- 官方来源。

不得写：

- 最快、最好、最智能；
- 最终账单；
- 保证节省；
- 未经测量的延迟或质量结论。

### 6.5 样式

- 采用清晰、克制的技术工具界面；
- 移动端单列，宽屏允许输入网格和结果表；
- 表格在窄屏转换为可读结果卡或允许受控滚动；
- 数字使用等宽字体；
- 错误、过期和区间不能只依赖颜色；
- 保持足够对比度、焦点样式和触控尺寸。

### 6.6 组件测试

使用 Testing Library 覆盖：

- 默认结果可见；
- 修改输入后结果更新；
- 无效输入不更新结果；
- 展开明细；
- 完整行为链触发一次 valid_calculation；
- 重复展开不重复触发。

建议提交：

    feat: build accessible cost calculator page

## 7. 阶段四：SEO 与匿名分析

预计时间：1 小时

### 7.1 SEO 文件

robots.ts：

- 允许公开抓取；
- 指向 sitemap。

sitemap.ts：

- 只包含 https://gptlive.us/。

structured-data.tsx：

- 输出 WebApplication；
- applicationCategory 为 DeveloperApplication；
- 不输出评分、评论、虚构下载量或优惠；
- JSON 必须安全序列化。

page.tsx 必须在 HTML 中提供：

- title 对应内容；
- H1；
- 默认结果；
- 公式；
- 官方来源；
- Last verified；
- stale 警告。

参数输入保存在组件状态，不生成可索引查询参数 URL。

### 7.2 Umami

通过 next/script 加载 Umami Cloud。website ID 来自：

    NEXT_PUBLIC_UMAMI_WEBSITE_ID

若变量缺失：

- 本地和 preview 仍可构建；
- 分析适配层为 no-op；
- 生产 SEO Smoke Test 不得标记为已启动。

events.ts 只允许：

    calculator_input_changed
    breakdown_opened
    official_source_opened
    valid_calculation

不得给事件附加输入、金额、身份或自由文本属性。

events.test.ts 覆盖：

- 未改输入不算有效；
- 只改输入不算有效；
- 修改并成功计算但未展开不算有效；
- 展开明细或来源后算有效；
- 每次页面访问最多发送一次；
- window.umami 不存在时不抛错。

建议提交：

    feat: add SEO metadata and anonymous usage events

## 8. 阶段五：错误、无障碍与静态降级验收

预计时间：1 小时

验证：

- 禁用 JavaScript 后默认结果、公式、来源和排除项仍存在；
- noscript 内容解释重新计算需要 JavaScript；
- 分析脚本被拦截时功能不受影响；
- invalid、NaN、Infinity 和负结果不会显示为 0；
- stale 数据显示日期和警告；
- 超过 SKU 会话限制时显示续接提示；
- 单个 SKU 数据错误会使 build 失败；
- 键盘可以完成输入、展开和打开来源；
- 屏幕阅读器能关联标签、错误和结果状态；
- 200% 缩放和常见移动宽度无关键内容丢失。

运行：

    pnpm lint
    pnpm typecheck
    pnpm test
    pnpm build

构建后检查返回 HTML，而不是只检查浏览器渲染结果。

建议提交：

    test: verify calculator release gates

## 9. 阶段六：生产部署与 SEO 启动

预计时间：1 小时 15 分钟

只有外部权限齐备才执行。

### 9.1 部署

- 将 Git 仓库连接到 Vercel；
- 配置 NEXT_PUBLIC_UMAMI_WEBSITE_ID；
- 创建 preview deployment；
- 验证后部署 production；
- 绑定 gptlive.us；
- 确认 HTTPS 和 www/非 www 规范跳转；
- 确认 canonical 最终指向 https://gptlive.us/。

### 9.2 生产验证

- 查看页面源代码确认默认结果；
- 实测桌面和移动布局；
- 修改输入并核对三个结果；
- 验证有效计算只发送一次；
- 验证事件不包含输入或金额；
- 打开全部官方来源；
- 验证 robots、sitemap 和 JSON-LD；
- 运行 Lighthouse：
  - SEO 100；
  - Performance 至少 90；
  - Accessibility 至少 95；
- 检查 Vercel 生产错误日志。

### 9.3 Search Console

- 验证 gptlive.us；
- 提交 sitemap；
- 使用 URL Inspection 检查根 URL；
- 请求首页收录；
- 记录上线日期作为第 2、3、6 月门槛的起点。

生产验证通过后建议提交或打标记：

    chore: record production launch baseline

## 10. 一个工作日时间盒

| 时间 | 工作 |
| --- | --- |
| 00:00–00:45 | 保护工作区、脚手架与基础命令 |
| 00:45–02:30 | schema、价格数据、公式与单元测试 |
| 02:30–04:45 | 静态页面、交互计算器和英语正文 |
| 04:45–05:45 | SEO、结构化数据和 Umami |
| 05:45–06:45 | 错误、无障碍、组件测试和 production build |
| 06:45–08:00 | preview、生产验收、域名与 Search Console |

若外部账户或 DNS 阻塞，最后 75 分钟用于完成本地验证和整理明确的部署
清单；不得通过删除公式测试、来源核验或数据校验来伪造“一天上线”。

## 11. 明确延后

以下工作不得混入首日：

- Hermes 定时任务和 Git 写入；
- 第三家厂商；
- 支持内容页；
- 关键词排名自动监控；
- 联盟链接；
- 分享 URL、保存方案和账户；
- 自建 Benchmark；
- 数据库或后台；
- 电话和完整 TCO。

它们只能由上线后的真实 Search Console 与有效计算数据触发。

## 12. 最终交付清单

- 可运行的 Next.js 项目；
- 版本化价格 JSON；
- 经过测试的 OpenAI/Gemini 计算模块；
- 可访问的英语单页计算器；
- SEO 和 JSON-LD；
- Umami 匿名事件；
- 公式、数据和组件测试；
- 本地四项命令通过记录；
- 若权限齐备，Vercel 生产 URL、gptlive.us、sitemap 和 Search Console
  提交记录；
- 未修改的旧 PRD 和未混入提交的研究文件。
