# AI 学习地图

一个无需构建工具的中文 AI 学习平台，覆盖从基础概念到 AI 工程实践的分级课程。

## 学习内容

- 18 节课程：模型、训练、推理、上下文工程、RAG、API、MCP、Agent、Harness、评估与部署
- 每课小测与即时解释，进度和学习积分保存在本机
- 跨设备实时 PK 房间：最多 6 人，房间码邀请，8 题同步对战
- AI 词典和离线课程

## 本地查看

打开 `outputs/index.html`。首次缓存后，课程和测验可离线使用。实时 PK 需要联网；每场房间榜会同步，但本机 PK 榜只保存在当前浏览器，不是跨设备的全站排行榜。

## GitHub Pages

本地网页源文件在 `outputs/`。当前公开 Pages 站点将 `index.html`、`styles.css`、`app.js`、`sw.js` 和 `manifest.json` 放在仓库根目录发布。站点地址：[https://chinniechan.github.io/ai-study/](https://chinniechan.github.io/ai-study/)。

跨设备房间使用 PeerJS Cloud 做连接协商，答题数据在参与者浏览器间点对点传输。网络或防火墙限制可能导致连接失败；课程学习不依赖联机服务。
