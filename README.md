# FlowReel Demo

Static browser demo for FlowReel. Source code: https://github.com/eoiec/flowreel

Online: https://eoiec.github.io/flowreel-demo/

Demo login: demo@flowreel.local / Demo@2026

## 无限画布 + AI 助手（静态演示站）

- 无限画布：多画板、节点、连线（文本/图片参考图/生成/视频节点）在浏览器内可用，画板数据存本机浏览器 localStorage，可导出/导入画板 JSON 备份迁移。
- AI 助手：浏览器直连 OpenAI 兼容接口（`POST {baseURL}/chat/completions`）。在画布「AI 助手 → 配置」或「AI 助手」页填 baseURL / model / Key；配置与 Key 只存本机浏览器 localStorage，不上传任何服务器。预设含 DeepSeek 与 Muse 本地（`http://127.0.0.1:18610/v1`，需本机先跑 muse2api；https 页面直连本机 http 接口可能被浏览器拦截，届时请用本地版）。
- 生成/合成视频：演示站是静态站、无后端，不假装生成——画布里点「生成视频/合成视频」会明确提示需本地版 FlowReel（本地后端 + 账号池调度）。
