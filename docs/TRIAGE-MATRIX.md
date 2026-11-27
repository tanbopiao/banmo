# Triage Matrix v1.0 — MetaGPT 复活分诊矩阵

> 快照基准：上游 FoundationAgents/MetaGPT，2026-11-28，154 open PR / 13 open issues。主分支最后提交 2026-01-21，此后零合并。
> 纪律：只增不覆盖；每个 PR 必有处置；同题簇取最优实现，其余标注重复不丢弃；拒绝仅限垃圾/推广/空壳。

## 处置总览

| 处置 | 数量 | 说明 |
| --- | --- | --- |
| 吸收-安全（最高优先） | 8 | 命令注入/RCE/SSRF/eval 等真实漏洞修复 |
| 吸收-修复 | 59 | 真实缺陷修复 |
| 吸收-簇 | 23 | 同题多改 7 簇，各取最优实现 |
| 吸收-功能 | 31 | 提供方接入、工具、本地化等 |
| 吸收-文档 | 7 | 文档修正 |
| 吸收-重构 | 5 | 重构与增强 |
| 吸收-测试 | 1 | 测试补充 |
| 观察 | 14 | 描述模糊或大型提案，二期深读 |
| 拒绝 | 6 | 垃圾/推广/空壳 |
| 合计 | 154 | 全量处置，无遗漏 |

## 同题簇（合并评估）

| 簇 | PR | 处置原则 |
| --- | --- | --- |
| JSON 转义/引号修复 | #2168 #2167 #2171 #2175 #2178 #2185 #2188 | 同题 7 改，深读取最优实现，其余标重复并致谢 |
| 终端结束标记 | #2142 #2158 #2160 | 同题 3 改，取最优 |
| 流式 usage 统计 | #2164 #2172 | 同题 2 改，取最优 |
| MiniMax 提供方 | #1964 #2120 | 两笔取优 |
| 团队 leader 机制 | #1889 #1890 #1907 #1908 #2155 | 相关改动合并评估 |
| 容错 JSON 解析 | #1615 #1616 | 同作者合并评估 |
| Ollama 增强 | #1860 #1861 | 同作者合并评估 |

## 全量分诊（新→旧）

| PR | 日期 | 作者 | 标题 | 处置 | 备注 |
| --- | --- | --- | --- | --- | --- |
| #2225 | 2026-11-25 | @jianyx1 | fix(memory): avoid re-archiving duplicate RoleZero messages | 吸收-修复 |  |
| #2224 | 2026-11-24 | @jianyx1 | fix: reload the dependency index after a workspace rename | 吸收-修复 |  |
| #2223 | 2026-11-24 | @Shanmukh-l33t | fix(examples): keep the Chainlit UI message per role run, not per process | 吸收-修复 |  |
| #2222 | 2026-11-24 | @jianyx1 | fix: preserve existing workspaces on project name collision | 吸收-修复 |  |
| #2221 | 2026-11-23 | @DZH166 | fix(utils): keep a # inside a string with an escaped quote in remove_comments | 吸收-修复 |  |
| #2220 | 2026-11-23 | @DZH166 | fix(utils): count text-free and multi-part content in count_message_tokens | 吸收-修复 |  |
| #2217 | 2026-11-21 | @DZH166 | fix(tools): keep *args and kwargs in AST tool signatures | 吸收-修复 |  |
| #2216 | 2026-11-21 | @DZH166 | fix(utils): keep non-string instruct fields in Message JSON | 吸收-修复 |  |
| #2214 | 2026-11-19 | @Mattbusel | fix: don't retry LLM calls the provider rejected (400/401/403/404/422) | 吸收-修复 |  |
| #2213 | 2026-11-19 | @Mattbusel | fix: price models missing from TOKEN_COSTS instead of adding $0 (max_budget neve | 吸收-修复 |  |
| #2212 | 2026-11-19 | @Luckyou-d | fix(report): stop the LLM stream task when the reporter context is cancelled | 吸收-修复 |  |
| #2210 | 2026-11-18 | @DZH166 | fix(common): create the parent directory in download_model instead of the target | 吸收-修复 |  |
| #2209 | 2026-11-18 | @DZH166 | fix(git_repository): open repositories that have no .gitignore file | 吸收-修复 |  |
| #2208 | 2026-11-17 | @lkuko | fix(memory): apply the default config and read the configured redis key | 吸收-修复 |  |
| #2207 | 2026-11-15 | @xiong-wei1 | fix(config): make ModelsConfig.get() match models by api_type | 吸收-修复 |  |
| #2205 | 2026-11-14 | @DZH166 | fix(tools): run shell_execute's subprocess off the event loop | 吸收-修复 |  |
| #2204 | 2026-11-14 | @DZH166 | fix(utils): stop mangling JSON escapes when loading the dependency file | 吸收-修复 |  |
| #2202 | 2026-11-12 | @pei711 | fix(utils): avoid dangling bullet item for empty JSON lists in json_to_markdown | 吸收-修复 |  |
| #2200 | 2026-11-10 | @DZH166 | fix(utils): split the Google docstring Args section on its last marker | 吸收-修复 |  |
| #2199 | 2026-11-10 | @DZH166 | fix(utils): preserve line breaks in HumanInteraction.multilines_input | 吸收-修复 |  |
| #2198 | 2026-11-10 | @DZH166 | fix(strategy/tot): read max_steps from ThoughtSolverConfig in DFSSolver._dfs | 吸收-修复 |  |
| #2197 | 2026-11-09 | @AashishMLtech | fix(parse_html): preserve protocol-relative links without a path in WebPage.get_ | 吸收-修复 |  |
| #2196 | 2026-11-08 | @DZH166 | fix(provider): truncate to empty when compress_messages has zero remaining token | 吸收-修复 |  |
| #2195 | 2026-11-06 | @DZH166 | fix(utils): read the optional union_bound field in parse_accessibility_tree | 吸收-修复 |  |
| #2194 | 2026-11-06 | @DZH166 | fix(actions): pass the node context to code_fill/single_fill in ActionNode.fill | 吸收-修复 |  |
| #2193 | 2026-11-05 | @jianyx1 | fix(utils): stop chunking when content cannot fit the token budget | 吸收-修复 |  |
| #2192 | 2026-11-05 | @jianyx1 | fix(utils): retain protocol-relative host links | 吸收-修复 |  |
| #2190 | 2026-11-05 | @Cmz9111 | fix(utils): replace bare raise Exception with descriptive ValueError and preserv | 吸收-修复 |  |
| #2189 | 2026-11-04 | @DZH166 | fix(utils): read .src_workspace marker as UTF-8 in get_project_srcs_path | 吸收-修复 |  |
| #2188 | 2026-11-04 | @Luckyou-d | fix(utils): accept single-quoted keys after a comma in CustomDecoder | 吸收-簇 | JSON 转义/引号修复簇（同题多改，取最优实现） |
| #2186 | 2026-11-03 | @pei711 | test(utils): fix parametrize parameter name mismatch in test_text.py | 吸收-测试 |  |
| #2185 | 2026-11-02 | @pei711 | fix(utils): accept escaped apostrophes in single-quoted strings in CustomDecoder | 吸收-簇 | JSON 转义/引号修复簇（同题多改，取最优实现） |
| #2183 | 2026-11-01 | @DZH166 | fix: treat empty YAML configuration files as empty mappings | 吸收-修复 |  |
| #2180 | 2026-10-31 | @TINGyu123644 | feat(tools): add Webz.io News Search as a search-engine provider | 吸收-功能 |  |
| #2179 | 2026-10-31 | @Chkhikvadze | Add Desearch web search provider | 吸收-功能 |  |
| #2178 | 2026-10-31 | @DZH166 | fix: accept single-quoted object keys after commas | 吸收-簇 | JSON 转义/引号修复簇（同题多改，取最优实现） |
| #2176 | 2026-10-26 | @staccFoxx | feat(security): add Bartholomew deterministic AST invariant security … | 吸收-安全（最高优先） | 确定性 AST 安全检查 |
| #2175 | 2026-10-25 | @xuilen | fix(utils): handle escaped quotes in repair_json_format comment stripping | 吸收-簇 | JSON 转义/引号修复簇（同题多改，取最优实现） |
| #2174 | 2026-10-25 | @Avicennasis | fix: correct typos in prompts and docstrings, restore truncated system prompt | 吸收-修复 |  |
| #2173 | 2026-10-18 | @alvinlaw | fix: prevent command-parse and terminal hangs; add DeepSeek V4 | 吸收-修复 |  |
| #2172 | 2026-10-09 | @SuparvaCode | fix(openai): preserve streaming usage from chunks with empty choices | 吸收-簇 | 流式 usage 统计簇（同题多改，取最优实现） |
| #2171 | 2026-10-09 | @SuparvaCode | fix(utils): handle escaped quotes in repair_json_format to prevent truncating UR | 吸收-簇 | JSON 转义/引号修复簇（同题多改，取最优实现） |
| #2170 | 2026-10-09 | @duongluu91 | feat(provider): shared LLM resilience stack ported from MEO-AI | 吸收-功能 |  |
| #2168 | 2026-09-29 | @dingzhencoding | fix: keep escaped quotes intact when stripping JSON comments | 吸收-簇 | JSON 转义/引号修复簇（同题多改，取最优实现） |
| #2167 | 2026-09-29 | @dingzhencoding | fix: preserve JSON escapes when normalizing DependencyFile paths | 吸收-簇 | JSON 转义/引号修复簇（同题多改，取最优实现） |
| #2164 | 2026-09-28 | @cenab | fix: preserve usage-only OpenAI streaming chunks | 吸收-簇 | 流式 usage 统计簇（同题多改，取最优实现） |
| #2162 | 2026-09-27 | @zh-hanlabs | docs: update self-referencing repo links after move to FoundationAgents | 吸收-文档 |  |
| #2160 | 2026-09-24 | @xxstar-01 | Fix terminal command completion marker handling | 吸收-簇 | 终端结束标记处理簇（同题多改，取最优实现） |
| #2159 | 2026-09-23 | @snow884 | feat(examples): add Adam Network agent communication example | 吸收-功能 |  |
| #2158 | 2026-09-23 | @CyberSeppi | fix(terminal): yield newline-terminated end marker so run_command returns (#2110 | 吸收-簇 | 终端结束标记处理簇（同题多改，取最优实现） |
| #2157 | 2026-09-22 | @hugoaimlapi | 50/50 RevShare Integration: MetaGPT & AIML API | 拒绝 | 拒绝（商业推广，非代码贡献） |
| #2155 | 2026-09-20 | @haoran3160-afk | fix: preserve pending role messages across team recovery | 吸收-簇 | 团队 leader 机制簇（相关改动合并评估） |
| #2152 | 2026-09-15 | @xizhuomengcontin | docs: callback_url's env var and Unix-socket scheme are undocumented | 吸收-文档 |  |
| #2142 | 2026-08-27 | @ump45nose | fix(terminal): process newline-terminated markers | 吸收-簇 | 终端结束标记处理簇（同题多改，取最优实现） |
| #2136 | 2026-08-22 | @Xayar145 | fix(token_counter): clamp max completion tokens to non-negative and normalize mo | 吸收-修复 |  |
| #2133 | 2026-08-15 | @MarkHe1222 | docs: fix grammar in README | 吸收-文档 |  |
| #2130 | 2026-08-12 | @hiphi730 | fix: honor send_to in Team.run_project | 吸收-修复 |  |
| #2120 | 2026-07-29 | @octo-patch | feat(provider): add MiniMax with Flash defaults and preserved tool history | 吸收-簇 | MiniMax 提供方接入簇（两笔取优） |
| #2119 | 2026-07-28 | @KXHXK | docs: document Minecraft code execution boundary | 吸收-文档 |  |
| #2115 | 2026-07-23 | @mjpt1 | feat: add Persian (Farsi) runtime and CLI localization | 吸收-功能 |  |
| #2114 | 2026-07-23 | @mjpt1 | docs: add Persian (Farsi) README and install guide | 吸收-文档 |  |
| #2108 | 2026-07-16 | @Osamaali313 | fix(bedrock): make llama2 BOS a string, not a 1-tuple | 吸收-修复 |  |
| #2107 | 2026-07-16 | @AUTHENSOR | fix: confine Editor paths to workspace (prevent path traversal via model-control | 吸收-修复 |  |
| #2101 | 2026-07-10 | @MVS-source | feat(provider): add Eden AI as an OpenAI-compatible provider | 吸收-功能 |  |
| #2096 | 2026-07-08 | @teionarr | Add Tavily search engine support | 吸收-功能 |  |
| #2093 | 2026-07-08 | @alib8b8 | Add llm-box integration documentation | 吸收-功能 |  |
| #2090 | 2026-07-07 | @shadril238 | fix: signal dropped environment messages | 吸收-修复 |  |
| #2081 | 2026-06-24 | @Osamaali313 | fix: extract multi-digit state indices in extract_state_value_from_output | 吸收-修复 |  |
| #2069 | 2026-06-17 | @Jiangrong-W | fix(strategy/tot): use ast.literal_eval for model-generated thoughts | 吸收-修复 |  |
| #2067 | 2026-06-14 | @GouravSingal-code | Security: Fix command injection via mermaid.path config (#2037) | 吸收-安全（最高优先） | mermaid.path 命令注入 |
| #2063 | 2026-06-12 | @daric93 | feat: add Valkey as RAG vector store backend | 吸收-功能 |  |
| #2056 | 2026-06-01 | @Zhao73 | docs: fix roadmap typo | 吸收-文档 |  |
| #2027 | 2026-05-04 | @rootxharsh-hacktron | test: add pytest_configure hook | 观察 | pytest 钩子，轻量待深读 |
| #2026 | 2026-05-04 | @andesyteoss | fix: prevent shell injection in AndroidExtEnv.execute_adb_with_cmd (CWE-78) | 吸收-安全（最高优先） | AndroidExtEnv shell 注入 |
| #2022 | 2026-04-28 | @ShuangJinl | Add optional paper-research routing to Team workflow with fallback and robustnes | 吸收-功能 |  |
| #2020 | 2026-04-22 | @ucloudnb666 | feat: Add Astraflow LLM provider support (global & China endpoints) | 吸收-功能 |  |
| #2019 | 2026-04-21 | @zilvya | .3493622109966576:caa482823bb0b649c23b3df733375a52_69e7816fcfb5760a55e45913.69e7 | 拒绝 | 垃圾（乱码标题） |
| #2018 | 2026-04-21 | @zilvya | .3493622109966576:a7a225c3307a15dbc9afad884be5bafa_69e7816fcfb5760a55e45913.69e7 | 拒绝 | 垃圾（乱码标题） |
| #2016 | 2026-04-21 | @RheagalFire | feat: add [ LiteLLM as AI gateway ] provider | 吸收-功能 |  |
| #2012 | 2026-04-17 | @octo-patch | fix: initialize srcs path before get_codes in incremental mode | 吸收-修复 |  |
| #2011 | 2026-04-17 | @ztexydt-cqh | fix: initialize src path in WriteCode.run for incremental mode | 吸收-修复 |  |
| #1997 | 2026-04-03 | @fabio-rovai | Your 89,734 lines in 11 verified instructions (Tardygrada) | 拒绝 | 垃圾（推广引流） |
| #1989 | 2026-03-26 | @dagecko | fix: extract 2 unsafe expression(s) to env vars | 吸收-修复 |  |
| #1986 | 2026-03-26 | @dqj1998 | fix(CodeParser): strip LLM-injected filename headers from extracted c… | 吸收-修复 |  |
| #1984 | 2026-03-25 | @Krishnachaitanyakc | Fix nested triple-backtick parsing in code block extractors | 吸收-修复 |  |
| #1983 | 2026-03-25 | @Krishnachaitanyakc | Fix command injection in get_mime_type() via shell=True | 吸收-安全（最高优先） | get_mime_type 命令注入 |
| #1982 | 2026-03-24 | @mo2g | fix: make optional dependencies safe and enforce on-disk workspace outputs in DI | 吸收-修复 |  |
| #1980 | 2026-03-24 | @mo2g | fix: guard optional SparkLLM dependency to prevent pytest collection failure | 吸收-修复 |  |
| #1974 | 2026-03-21 | @minhquoctran2604 | fix: improve feature for MGX | 吸收-修复 |  |
| #1964 | 2026-03-13 | @octo-patch | feat: add MiniMax LLM provider support (M3 default) | 吸收-簇 | MiniMax 提供方接入簇（两笔取优） |
| #1959 | 2026-03-08 | @jnMetaCode | Fix Context.deserialize() discarding deserialized cost_manager | 吸收-修复 |  |
| #1953 | 2026-03-01 | @adhikjoshi | feat: Add ModelsLab text-to-image tool | 吸收-功能 |  |
| #1951 | 2026-02-27 | @avianion | feat: add Avian as an LLM provider | 吸收-功能 |  |
| #1950 | 2026-02-25 | @haosenwang1018 | fix: replace 15 bare except clauses with except Exception | 吸收-修复 |  |
| #1949 | 2026-02-23 | @noelquadras | docs: update News section with MGX to Atoms rebranding | 吸收-文档 |  |
| #1946 | 2026-02-20 | @paipeline | Security Fix: Replace eval() with json.loads() in Tree-of-Thought solver | 吸收-安全（最高优先） | eval() 替换 |
| #1943 | 2026-02-14 | @paipeline | [Security] Fix Critical RCE Vulnerabilities in Benchmark Evaluation (Issue #1942 | 吸收-安全（最高优先） | Benchmark RCE 漏洞 |
| #1941 | 2026-02-11 | @paipeline | Security Fix: Prevent SSRF vulnerability in decode_image() function - Fixes #193 | 吸收-安全（最高优先） | SSRF 漏洞 |
| #1940 | 2026-02-11 | @paipeline | Security fix: Prevent command injection in Bash tool (Issue #1931) | 吸收-安全（最高优先） | Bash 工具命令注入 |
| #1938 | 2026-02-07 | @thecaptain789 | fix: correct typos 'date_occured' and 'occurence' | 吸收-修复 |  |
| #1927 | 2026-02-03 | @SunZhiC | fix tests | 吸收-修复 |  |
| #1925 | 2026-02-02 | @weijintaocode | add bocha search tool | 吸收-功能 |  |
| #1921 | 2026-01-31 | @rayysidd | fix(editor): allow create_file tool to accept content argument | 吸收-修复 |  |
| #1918 | 2026-01-22 | @pgoslatara | chore: Update outdated GitHub Actions versions | 吸收-重构 |  |
| #1916 | 2026-01-04 | @khhikjggh-afk | 2ثCreate ث32 | 拒绝 | 垃圾（乱码标题） |
| #1915 | 2026-01-04 | @SaRsOsa | feat: implement image token counting for cost estimation | 吸收-功能 |  |
| #1914 | 2026-01-04 | @SaRsOsa | fix: upgrade typer dependency to resolve CLI crash | 吸收-修复 |  |
| #1908 | 2025-12-20 | @BJeff17 | Add team_leader_name to environment initialization | 吸收-簇 | 团队 leader 机制簇（相关改动合并评估） |
| #1907 | 2025-12-20 | @BJeff17 | Refactor team leader name handling in MGX environment | 吸收-簇 | 团队 leader 机制簇（相关改动合并评估） |
| #1904 | 2025-12-18 | @xzm7358 | feat: introduce Meta-Org Agent system for dynamic team evolution, adding signal  | 吸收-功能 |  |
| #1901 | 2025-11-30 | @Kiraprint | Added integration tests | 观察 | 集成测试，待深读 |
| #1891 | 2025-09-28 | @Islamhassana3 | Copilot/fix 78e44e8b 0d9b 4548 93fd b49b77e5b97d | 拒绝 | 拒绝（Copilot 自动生成空壳） |
| #1890 | 2025-09-27 | @aldian | Allow a team without leader | 吸收-簇 | 团队 leader 机制簇（相关改动合并评估） |
| #1889 | 2025-09-27 | @aldian | Add team leader so the example won't crash | 吸收-簇 | 团队 leader 机制簇（相关改动合并评估） |
| #1883 | 2025-09-13 | @dickymoore | Add GPT-5 support | 吸收-功能 |  |
| #1866 | 2025-08-12 | @karboom | Add callback for llm stream response | 吸收-功能 |  |
| #1861 | 2025-07-18 | @18300676767 | Feature/ollama integration enhancement | 吸收-簇 | Ollama 集成增强簇（同作者两笔） |
| #1860 | 2025-07-17 | @18300676767 | Release/ollama optimization | 吸收-簇 | Ollama 集成增强簇（同作者两笔） |
| #1854 | 2025-06-27 | @aflyqi | Add API services that support task queues. | 吸收-功能 |  |
| #1846 | 2025-06-09 | @QuentinLowe | Fix the return parameters of the _parse_commands method | 吸收-修复 |  |
| #1845 | 2025-06-04 | @MrCoolGh | Update startup.py | 观察 | 类型待深读 |
| #1830 | 2025-05-15 | @Rubbisheep | add PPTMaker | 吸收-功能 |  |
| #1782 | 2025-03-21 | @Terrdi | Support Rate Limit | 吸收-功能 |  |
| #1774 | 2025-03-20 | @WannaTen | refact: extract the core logic into core subfolder | 吸收-重构 |  |
| #1712 | 2025-02-21 | @ElvisClaros | fix(provider): ensure base_url is always included in params | 吸收-修复 |  |
| #1710 | 2025-02-21 | @iorisa | fixbug: #1703 & #1709 & #1721 & replace #1735 | 吸收-修复 |  |
| #1704 | 2025-02-19 | @Terrdi | Support response format&llmstudio | 吸收-功能 |  |
| #1688 | 2025-02-11 | @Terrdi | The serializer error occurs when the example of werewolf exits error | 观察 | 类型待深读 |
| #1678 | 2025-01-22 | @shaymolcho | Added missing colons (:) in two places | 吸收-功能 |  |
| #1676 | 2025-01-22 | @iorisa | fixbug: #1675 | 吸收-修复 |  |
| #1659 | 2025-01-08 | @moyueheng | Enhanced customization of API parameters for better control over the behavior of | 观察 | 类型待深读 |
| #1649 | 2024-12-24 | @miningMr | mgx ZTEai adaptor | 吸收-功能 |  |
| #1647 | 2024-12-19 | @HuiDBK | Feat rag graph | 吸收-功能 |  |
| #1640 | 2024-12-16 | @amanagarwal042 | [Feat]: Add OpenLIT as an option for collecting Telemetry | 吸收-功能 |  |
| #1638 | 2024-12-11 | @davidleon | enhancement:improve startup time and minor improvement. | 吸收-重构 |  |
| #1637 | 2024-12-10 | @orange-crow | Python variable reloading | 观察 | 描述模糊，待深读 |
| #1621 | 2024-12-03 | @Trustccc | SELA end2end | 观察 | SELA 端到端，待深读 |
| #1616 | 2024-11-28 | @davidleon | fault tolerant json. (isolated) | 吸收-簇 | 容错 JSON 解析簇（同作者多笔，合并评估） |
| #1615 | 2024-11-28 | @davidleon | Davidfork/fault tolerant json | 吸收-簇 | 容错 JSON 解析簇（同作者多笔，合并评估） |
| #1613 | 2024-11-25 | @zkhin | Create CODE_OF_CONDUCT.md | 观察 | 类型待深读 |
| #1608 | 2024-11-16 | @Appointat | fix: update README of SELA ext for correct dataset script paths | 吸收-修复 |  |
| #1606 | 2024-11-15 | @iorisa | refactor: remove obsolete codes related to summarizing code | 吸收-重构 |  |
| #1580 | 2024-11-06 | @davidleon | chainlit ui example supporting incremental features. | 吸收-功能 |  |
| #1579 | 2024-11-06 | @davidleon | postpone the import of external different providers | 吸收-功能 |  |
| #1563 | 2024-10-31 | @Ranjana761 | chore: Added back to top , contributors section and star history graph | 吸收-重构 |  |
| #1522 | 2024-10-20 | @vignesh1507 | Enhanced few code files in the main branch. | 观察 | 改动描述模糊，待深读 |
| #1505 | 2024-10-14 | @nababuddin | Fix: Unable to Navigate Back to Main README from README_CN or README_JA #1502 | 吸收-修复 |  |
| #1485 | 2024-09-25 | @vignesh1507 | Updated team.py code file. | 观察 | 改动描述模糊，待深读 |
| #1473 | 2024-09-04 | @RahulVadisetty91 | AI-Enhanced Testing Framework: New Features for Test Case Generation, Code Revie | 观察 | 大型测试框架提案，待深读 |
| #1446 | 2024-08-12 | @paras55 | Adding Unify AI Support | 吸收-功能 |  |
| #1434 | 2024-08-04 | @yingfeng2016 | 新增流式输出的例子，使用fast api和sse，将大模型的输出实时推送到客户端（浏览器） | 观察 | 类型待深读 |
| #1413 | 2024-07-26 | @lanlanguai | Added support for the HyDE method in quey analysis for RAG plates | 吸收-功能 |  |
| #1337 | 2024-06-12 | @zhugeyicixin | Allow input of image properties | 观察 | 类型待深读 |
| #947 | 2024-02-29 | @wubinhao | update math expert | 观察 | 类型待深读 |

## Open issues（13，随 PR 一并处置）

| Issue | 日期 | 作者 | 标题 |
| --- | --- | --- | --- |
| #2219 | 2026-11-23 | @ljblob | Software company runs: a run deletes an existing project with the same name, and |
| #2218 | 2026-11-23 | @ljblob | `examples/ui_with_chainlit`: two users chatting at the same time see each other' |
| #2215 | 2026-11-21 | @cursor[bot] | Screwtape.ai agent_fleet_compliance for MetaGPT multi-agent spend audit |
| #2211 | 2026-11-19 | @QiuYucheng2003 | ResourceReporter leaves the LLM stream task running on cancellation |
| #2206 | 2026-11-15 | @xiong-wei1 | ModelsConfig.get() can never match by api_type (LLMType enum compared with str), |
| #2203 | 2026-11-12 | @PHM-Audit | Tool library idea: physics-consistency tool for validating agent-planned actions |
| #2191 | 2026-11-05 | @jianyx1 | WebPage.get_links drops protocol-relative links without a path |
| #2187 | 2026-11-03 | @k39139215-gif | fix(utils): allow single-quoted keys in CustomDecoder JSONObject for multi-key o |
| #2184 | 2026-11-01 | @rezerpaul-crypto | Question: free opt-in LLMSafe compatibility pilot for MetaGPT Python agent actio |
| #2182 | 2026-11-01 | @DZH166 | Empty or comment-only YAML configuration files cause model loading to fail |
| #2181 | 2026-10-31 | @Akaliup | CustomDecoder rejects escaped apostrophes in single-quoted strings |
| #2177 | 2026-10-31 | @DZH166 | CustomDecoder rejects single-quoted object keys after a comma |
| #2163 | 2026-09-28 | @cenab | OpenAILLM ignores usage-only streaming chunks with empty choices |
