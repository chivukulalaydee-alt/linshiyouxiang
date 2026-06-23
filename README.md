# 临时邮箱工具

基于 Maildrop API 的临时邮箱 Electron 桌面应用。

## 安装运行

```bash
npm install
npm start
```

## 功能

- 一键生成随机临时邮箱
- 自定义用户名
- 一键复制邮箱地址
- 自动从邮件中提取验证码并复制到剪贴板
- 等待验证码（轮询60秒）
- 自动刷新（每10秒）
- 查看/删除邮件
- 清空收件箱

## 打包

```bash
npm run build
```
