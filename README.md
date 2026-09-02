## 引用（v3.8.3-patch.14-24-g3b940ad0）

- `@openim/wasm-client-sdk`: `git+http://qdtg.com:43000/FeiZhou/openim-sdk-js-wasm.git#main`  
  版本：`3.8.3-patch.14-24-g3b940ad0`
  说明：sendMessage/sendMessageNotOss 未传 offlinePushInfo 时不再注入英文兜底文案，改为不推送离线通知（等价 notOfflinePush: true，对齐 App 语义）；显式 notOfflinePush 参数保留。消息照常落库并计未读。
