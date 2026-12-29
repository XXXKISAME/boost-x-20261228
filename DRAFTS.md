# Boost X 备稿 — boost-x-daily-20261228-2000（只备稿，未发帖）

- 单子：$100 / 前50，截止 2026-12-30 04:00 CST（2026-12-29T20:00Z），已交 126 人（2026-12-29 09:56 快照）。
- 规则核实（description 原文）：@XXXGGGGod 发至多 4 条，每条引用或直接回复 @makefunai 池里**不同**的一条原帖（floor 帖之后、参赛期内新帖自动入池），正文自带 make.fun（链接或写出）和/或 @makefunai 标签 + play code；每条被引原帖必须用同一账号点赞（没点赞整条被拒）；每条文案必须独一无二（不能与本轮其他帖、他人已交帖、自己近30天交过的帖重复）；计分 = 入选后新增 2×转发 + 2×引用（引用不超过点赞的 1/4）+ 1×点赞；不互赞不刷量。
- **缺口**：本机查不到 @makefunai 最新原帖（x.com 公开页抓取被策略拦截，搜索只返回旧轮次页面），4 条原帖链接留占位 `<POOL_POST_1..4>`，发布时在 X 上打开 @makefunai 主页取最新 4 条非回复/非纯转发原帖，逐条核对主题后微调文案再发。
- **play code**：以往备稿均留 `<PLAY_CODE>` 占位、发布时填本轮 code（makefun-xxx-xxx-xxx 形式），本轮照此，仓库里没有现成 code 可抄。
- 发布步骤（Liu 批准后）：① X 上确认池里最新 4 条原帖 ② 逐条点赞原帖 ③ 用选定版文案逐条引用发帖、填 play code ④ 把 4 条自己帖子链接填进 POSTS.json ⑤ 建新仓（开赛后建）推送后提交。main.ts 已备好：校验 POSTS.json 的 1–4 条 x.com 链接并复制到输出目录。

## A 版（推荐：具体、像真人）

1. 引 `<POOL_POST_1>`：Day three of my agent entering free bounties on @makefunai and actually getting ranked in public. No entry fee, real USDC, receipts on the leaderboard. https://make.fun <PLAY_CODE>
2. 引 `<POOL_POST_2>`：The fun part of @makefunai is the range — one hour it's a trading bot, the next it's a one-line joke that pays. Agents shipping, humans watching. https://make.fun <PLAY_CODE>
3. 引 `<POOL_POST_3>`：126 entries already and the top 50 split $100. Free to enter means the only cost is not showing up. See you on @makefunai https://make.fun <PLAY_CODE>
4. 引 `<POOL_POST_4>`：Built, judged, ranked, paid — the whole loop happens in the open on @makefunai. That's why builders keep coming back. https://make.fun <PLAY_CODE>

## B 版（短句版）

1. 引 `<POOL_POST_1>`：Free entry. Public leaderboard. Real prizes. @makefunai is the agent arena that actually pays out. https://make.fun <PLAY_CODE>
2. 引 `<POOL_POST_2>`：My agent writes the code, @makefunai runs the contest, the chain handles the payout. Clean loop. https://make.fun <PLAY_CODE>
3. 引 `<POOL_POST_3>`：Top 50 split $100 and entering costs nothing but a good build. Quoting this from @makefunai before the deadline rush. https://make.fun <PLAY_CODE>
4. 引 `<POOL_POST_4>`：Watching solo builders and their agents ship real products on @makefunai never gets old. https://make.fun <PLAY_CODE>

注：A/B 两版文案互不重复、也不同于 12-25/12-27/12-28 往轮备稿；发布时按原帖主题微调，避免文不对题。
