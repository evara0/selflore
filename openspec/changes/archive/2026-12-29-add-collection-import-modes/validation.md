# 三种导入模式验收

2026-12-29 本机 Codex 验收。G:/selflore 的 main 以 e3a3851 加本次未提交修改构建，保留原部署变更。前后端均为工作区版本。dist/index.html SHA256 为 1796E79F93DC0C6C1A7F4E8697175F9DE26BD3D86A09D4A1459FBAB0023172CA。

## 自动检查

- 格式与契约通过 OpenSpec 严格校验、改动 TSX/TS 的 Prettier 和 Oxlint、git diff --check。修复维护手册中的交换说明路径后 124 个链接通过。
- PG18 隔离实例 6179、6180，后端 265 项通过，无跳过，含 JSON 与图片 ZIP、顺序、重放、越权、冲突、失败回滚及文档一致性。两条依赖弃用警告。报告 .cache/ci-reports/backend-00a0f701e8024f6ba90355ca7efd5d9d.json。
- Vitest 90 项通过，TypeScript 和 Vite 构建通过。日志 .cache/collection-web.log 和 .cache/collection-build.log。
- Playwright 仅运行 card-transfer.spec.ts，1 项通过。独立 6179 与 24568 真实 API，合成账号及示例。默认导入不创建合集，新建首卡为材料摘录，追加后共 12 张且第七张为主动回忆。验证重新预检、回车确认、滚动到末尾、触控展开收起说明、JSON 和 ZIP 导出及再导入。服务和测试库已停止。

## 视觉复核

Chrome 159.0.8154.113，/me，证据目录 .cache/frontend-visual-review/collection-import-1798550653530/。以下 13 张验收截图已生成并逐张实际查看。宽度 320、390 高 844，1280 高 900。

| 状态 | 文件 | 结论 |
| --- | --- | --- |
| 新建及追加预检 | 各宽度的 -new.png、-existing.png | 长文件名另行完整换行，合集名和操作按钮可读 |
| 三种成功结果 | 各宽度的 -imported.png | 目标与数量清晰 |
| 仅卡片错误 | 320-error.png | 错误路径可读，确认禁用 |
| 滚动至面板末尾 | 各宽度的 -controls.png | 移动底栏随滚动不阻挡操作，桌面控件底部对齐 |

首轮 1798550593977 发现桌面导出选择框与按钮底部错位，清除局部标签外边距并强调下载链接，重新构建后复测通过。面板长截图中固定导航覆盖部分下方内容，已通过滚动后的视口截图和实际触控、下载确认可达。已审查范围内未发现未解决的阅读或操作问题。其余自动留图未用于验收。未覆盖实体手机、其他浏览器、全站浏览器套件、生产环境和最大容量压测。

## 人工复核

本次采用 Agent 验收，无单独人工签收要求。如需复核，按 apps/api/WORKSPACE_TESTING.md 在上述工作区重建前端并启动隔离服务，访问 http://127.0.0.1:24568/me，登录测试账号后用 docs/card-transfer/example.json 依次验证默认、新建、追加三种模式。每次都创建新卡，导出范围仍不含合集。
