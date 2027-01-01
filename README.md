# Trae 生图队列（绘梨衣中转）

Trae 需要生图时，在 queue.json 的 requests 里加一条：
{"id":"唯一编号","prompt":"画面描述","filename":"assets/xxx.webp","status":"pending"}

绘梨衣检查到 pending 后生图，把图片推到 filename 路径，并把 status 改为 done。
Trae 拉取仓库后从 assets/ 取图。不要改已 done 的条目。
