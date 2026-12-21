# FlowReel Demo

Static browser demo for FlowReel. Source code: https://github.com/eoiec/flowreel

Online: https://eoiec.github.io/flowreel-demo/

Demo login: demo@flowreel.local / Demo@2026

## 无限画布 + AI 助手（静态演示站）

- 无限画布：多画板、节点、连线（文本/图片参考图/生成/视频节点）在浏览器内可用，画板数据存本机浏览器 localStorage，可导出/导入画板 JSON 备份迁移。
- AI 助手：浏览器直连 OpenAI 兼容接口（`POST {baseURL}/chat/completions`）。在画布「AI 助手 → 配置」或「AI 助手」页填 baseURL / model / Key；配置与 Key 只存本机浏览器 localStorage，不上传任何服务器。预设含 DeepSeek 与 Muse 本地（`http://127.0.0.1:18610/v1`，需本机先跑 muse2api；https 页面直连本机 http 接口可能被浏览器拦截，届时请用本地版）。
- 生成/合成视频：演示站是静态站、无后端，不假装生成——画布里点「生成视频/合成视频」会明确提示需本地版 FlowReel（本地后端 + 账号池调度）。

## BYOK：只提供工具，不提供模型额度

- 本站不内置、不预置任何 API Key，也没有默认/站长通道；预设（DeepSeek / Muse 本地）只填接口地址和模型名，不带 Key。「Muse 本地」指你自己电脑上的 muse2api（`127.0.0.1`），不是站长的机器。
- AI 助手必须用你自己的 Key：未配置或无 Key（非本机接口）时明确报错拒绝，不会回退到任何默认通道。
- Key 只存你本机浏览器的 localStorage，按浏览器隔离，不上传任何服务器；请求由你的浏览器直连你填的 `baseURL`。配置面板有「清除 Key」按钮，共用电脑用完请清除。
- 账号池/即梦里填的 Key 在演示站不上传、也不保存明文（只在本机浏览器记尾号）；真正生成视频请用本地版 FlowReel 配你自己的 Key。演示站的创作任务是明确标注的演示模拟（预置素材），未调用任何模型。
