# Emoji 对对碰

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

一局最多 60 秒的网页版连连看。棋盘有 8 × 8 个格子，每格随机出现 16 种 Emoji 中的一种。找出相同的两格，让它们用最多转两次弯的路径连起来。

## 开始游戏

安装 Node.js 和 npm，在仓库根目录运行以下命令。

```sh
npm ci
npm run web
```

打开终端显示的本地地址，通常是 [localhost:8080](http://localhost:8080)，点击「开始游戏」。[public/index.html](./public/index.html) 是 webpack 使用的模板，直接双击文件不会加载编译后的游戏。

## 哪些格子可以连？

先点一个表情，再点另一个相同表情。连线只能横向或纵向经过空格，不能穿过其他表情。再次点击原来的格子会取消选择。

| 路径 | 示例 |
| --- | --- |
| 直线 | 同一行的两只青蛙，中间没有其他表情 |
| 一次转弯 | 先向右再向下，拐角是空格 |
| 两次转弯 | 先向上绕开阻挡，再向右，最后向下 |

每消除一对得 **10 分**。格子清空后可以用来连线。倒计时结束，或消除后检测到没有可连接的组合时，本局结束。点击「再来一局」会重新随机生成棋盘。

## 构建与部署

```sh
npm run build
```

构建完成后，将 `dist/` 中的 HTML 和脚本一起部署到静态服务器，保留文件之间的相对路径。

## 参与开发

- [EmojiGame.js](./src/EmojiGame.js) 管理棋盘、路径判断、倒计时和得分。
- [App.js](./src/App.js) 用 React Native Web 组件绘制棋盘、连线和结算弹窗。
- [index.web.js](./src/index.web.js) 将应用挂载到页面，[webpack.config.js](./webpack.config.js) 配置 Web 构建。

反馈连线问题时，请附棋盘截图并标出两端格子和预期路径。修改判定逻辑时建议同时验证相邻、转角、被阻挡和无解的棋盘。

## 开源协议

本项目代码采用 [MIT 许可证](./LICENSE)。
