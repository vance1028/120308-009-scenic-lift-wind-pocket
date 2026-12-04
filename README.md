# 山顶观景步道的风口感测与步行回接

## 现场口径

sites 冻结设备测区及高度。wind 的 peak 为合成单位。gates 的 effective 来自实地确认；path 的 exits 明确可达接口。visits 的 entered 和 taken 从两岗分别产生。

readings 的 at 以回接站共同演练时标记。exitLimits 给每个独立回接点的可持有人数，已接走者凭实接回执释放。

## 本地终端

使用 Node.js 24 及 npm，现场资料为合成数据。启动时输出本地端口 port。每个终端可使用单独的 JSON 资料文件。第二个参数可指定本机端口。

    node tools/local-site.mjs inputs.json
    npm test

GET /observations 按 stream 指定资料中顶层数组，cursor 为已读取条数，size 为页长（1 至 100）。响应包含原 records、下一游标 next 与 complete。游标仅反映传输位置，同一游标重复读取不会推进任何设备动作。

POST /receipt 接收含 id、payload 的 JSON，先把收到的对象输出到终端，再以 HTTP 202 回同 id 的 received。该回执仅证明字节已收到，真实现场与业务进度分别由各端资料给出。

## 交付场景来件

handover-scenario.json 单独用来联调。prefix 按数组顺序到达，branches 中的两组后续只分别发生。共享回接点容量按实际滞留及已生效预约核对。改用独立点会占其仍在窗口中的名额，保持原点等待会让下一位游客直到实际接走才可办。离线时不可以计划离开提前释放。
