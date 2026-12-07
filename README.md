# XHQ 基金预测

A股公募基金短线预测，部署在 GitHub Pages。

## 结构

```
index.html      页面骨架
src/style.css   样式
src/data.js     内置基金快照（715只，秒显用）
src/app.js      全部逻辑
```

## 部署

推到 GitHub 仓库 hank0408-07/fund-predict 即自动发布 Pages。

## 常用命令

```bash
# 本地看效果（手机上用）
# cd backtest && python3 backtest_sprint.py --weeks 16  （改算法前先回测）
python3 -m http.server 8080 --directory /root/workspace/fund-app

# 语法检查
node --check src/app.js
```
