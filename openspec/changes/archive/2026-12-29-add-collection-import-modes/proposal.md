## Why

导入一套学习材料后需手工逐张编排，容易遗漏或打乱阅读顺序。

## What Changes

在“我的”批量导入中提供仅卡片、追加至已有合集、按文件新建完整合集三种模式。扩展 v1 可选字段和公开示例，保留旧文件和默认调用。不改导出范围与单卡入口。

## Capabilities

### New Capabilities

- `collection-import`：预检并原子写入卡片和有序合集成员。

### Modified Capabilities

无。

## Impact

卡片交换 API、前端、文档及测试。复用现有数据库和生命周期规则。
