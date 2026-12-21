# 模型分類

本章提供一份截至 **2026 年 6 月** 的完整模型生態指南，涵蓋模型家族、能力，以及生產系統的選型準則。

> **最後驗證：2026 年 12 月 21 日。** 模型生態變動快速。請務必對照各供應商的價格頁面與發布說明再做交叉查核。
>
> **2026 年 12 月下旬更新（查核於 2026 年 12 月 21 日）：** Mistral 於 2026 年 12 月 17 日發布了全新 **Mistral 5** 家族的前兩款模型，**Mistral 5 Flash** 與 **Mistral 5 Nano**，以開放權重預覽版形式發布，由 Nvidia 共同開發。兩者皆為 Mixture-of-Experts 模型，具備 1M token 情境窗（Flash：總參數 422B／啟用參數 24B；Nano：總參數 95B，啟用參數各家媒體回報不一，介於 6.7B 至 7B 之間）。多個追蹤站回報定價為 Flash 每 1M token $0.21／$0.60（快取輸入 $0.025），Nano 每 1M token $0.105／$0.30（快取輸入 $0.0125），採用新的 Mistral Ecosystem Open-Weight 5 授權條款，限制大規模商業託管（各來源對門檻說法不一，有的說是年營收達 $1B 的固定門檻，有的則說未明確標示）。Artificial Analysis 的 Intelligence Index 回報 Flash 得分 40，是該指標上中國以外最高分的開放權重模型，相較之下 Mistral 自家的 Large 4（見下方條目）僅 26 分。另外，DeepSeek 發布了 **DeepSeek-V4.1-Flash-1214**（2026 年 12 月 14 日），是下方所述 10 月版 V4.1-Flash-1017 的訓後更新版，以 `deepseek-flash` 提供服務，定價與 API 存取方式皆未變動；第三方報導指出此版本由 Nvidia GPU 與華為 Ascend 950DT 晶片聯合訓練，新增平行工具呼叫與更強的長時程電腦操作能力，在 DeepSeek 內部一項代理型基準測試上得分 48.1%（較前一版的 41.5% 提升，為 DeepSeek 自家數字）。各來源對此次更新是否同步開源權重說法不一，故此細節應視為未確認，有待本次查核環境無法直接連上的 Hugging Face 頁面佐證。來源：[TechCrunch: Mistral takes aim at China's open AI dominance with two new models](https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/)、[SiliconANGLE: Mistral announces Nano and Flash, the first two Mistral 5 AI family models](https://siliconangle.com/2026/12/17/mistral-announces-nano-and-flash-the-first-two-mistral-5-ai-family-models/)、[Crypto Briefing: Mistral 5 Flash tops open models outside China](https://cryptobriefing.com/mistral-5-flash-tops-open-models-outside-china/)、[TestingCatalog: DeepSeek releases V4.1-Flash-1214 with better computer use](https://www.testingcatalog.com/deepseek-releases-v4-1-flash-1214-with-better-computer-use/)、[TechNode: DeepSeek updates V4.1-Flash, trained jointly on Nvidia and Huawei Ascend chips](https://technode.com/2026/12/15/deepseek-updates-v4-1-flash-trained-jointly-on-nvidia-and-huawei-ascend-chips)。
>
> **訂正（查核於 2026 年 12 月 21 日）：Gemini 4 其實早在 10 月初就已經上線，並非本頁 11 月 9 日至 12 月 14 日各條目所述的「尚未發布」。** 本週以更廣泛的方式重新查核後，找到了 Google 自家的部落格文章，以及多個獨立媒體一致的報導內容，這些都是先前查核環境較嚴格的搜尋範圍所遺漏的：**Gemini 4 Argon** 於 2026 年 9 月 30 日宣布，先開放給 Fairwind Program 的網路安全防禦夥伴，並於 2026 年 10 月 13 日在付費版 Gemini API 上正式推出（優惠期定價每 1M token $2.00／$10.00，已依原訂計畫於 12 月 1 日調漲一倍至 $4.00／$20.00）。**Gemini 4 Carbon**（最高難度任務層級）接續推出，10 月 28 日宣布先限定網路安全防禦客戶使用，約在 11 月 10 日前後擴大開放付費 API 存取。**Gemini 4 Neon**（Google 定位於 Carbon 與更快速的 Hydrogen 層級之間的中階模型）則於 2026 年 11 月 18 日推出（1M 情境窗，每 1M token $3.00／$15.00，官方宣稱在預設努力等級下每項任務成本比 Carbon 低 32%），目前已在 Gemini App 的模型選單中取代 Argon。先前每一次查核此議題的週期（詳見下方 11 月 9 日至 12 月 14 日各條目）都受限於本次查核環境的網路白名單無法連上 Google 自家網域，只能接觸到零星的單一媒體說法，因而判定為未獲佐證；而本週以更廣的範圍重新查核後，同樣的事實已獲多個獨立追蹤站佐證，因此上述條目中「Gemini 4 仍未發布」的說法應視為已被本次訂正取代。依本頁對既有條目「不改寫」的慣例，下方條目仍維持原文不變；讀者應將 Gemini 4（Carbon／Argon／Neon／Hydrogen）視為 Google 目前的前沿模型線，而非本章節後方 2026 年 6 月發布當時表格中所列的 Gemini 3.1 Pro。本週同時查核了其他實驗室（Anthropic、OpenAI、Meta、Moonshot、Alibaba／Qwen、xAI、Z.ai、Cohere）：過去 7 到 10 天內沒有其他消息達到查證門檻；Anthropic 本週的消息屬於政策與產品面，並非新模型（12 月 15 日揭露的 Claude／Codex／Meta 聯合打擊詐騙網路行動、雪梨資料中心長期租約，以及在日本與韓國啟動的 Claude Partner Network 經銷夥伴計畫）。本次查核環境的網路白名單再次阻擋了對 mistral.ai、huggingface.co、blog.google、artificialanalysis.ai，以及上下文所引用其他追蹤站網域的直接存取，僅 anthropic.com 與 platform.claude.com 可連通，因此本次更新中的數字皆根據多個獨立第三方媒體的一致報導整理而成，並非直接讀取第一方來源。來源：[Google: Introducing Gemini 4 Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)、[Digital Trends: Google says Gemini 4 Neon can hang with Claude Opus 5.5 and GPT-6.2 Sol for less](https://www.digitaltrends.com/computing/google-says-gemini-4-neon-can-hang-with-claude-opus-5-5-and-gpt-6-2-sol-for-less/)、[Let's Data Science: Google DeepMind launches Gemini 4 Neon with lower cost per task](https://letsdatascience.com/news/google-deepmind-launches-gemini-4-neon-with-lower-cost-per-t-00b19126)、[apidog: Gemini 4 Carbon release date and API access](https://apidog.com/blog/gemini-4-carbon-release-date/)、[Propakistani: Gemini 4 Argon beats GPT-6 Astra at 40% the cost](https://propakistani.pk/2026/10/01/gemini-4-argon-beats-gpt-6-astra-at-40-the-cost/)。
>
> **2026 年 12 月中更新（查核於 2026 年 12 月 14 日）：** OpenAI 於 2026 年 12 月 11 日發布了 **GPT-6.3 Astra**（`gpt-6.3-astra`），接替下方所述的 GPT-6.2 Astra／Sol 組合；執行長 Sam Altman 公開承認 GPT-6.2 的市場反應不如預期（同日發文 X 稱「請原諒我們上一款模型」）。定價與 GPT-6.2 Astra 相同，皆為每 1M token $8.00／$40.00（快取輸入 $0.40；部分追蹤站回報超過 272K 輸入 token 的長情境分層定價為輸入 $16.00／輸出 $60.00），且 OpenAI 將 Plus、Pro 與 Business／Enterprise 方案中包含的 Astra 用量，相較 GPT-6.2 Astra 層級提高約三倍，不另外收費。依第三方媒體轉述 OpenAI 自家 Preparedness Framework 的說法（此次查核環境未能獨立重新驗證），此模型延續了 GPT-6.2 Astra 在網路安全能力上的「Critical」評級。Artificial Analysis 的 Intelligence Index 給出 63 分；本週查核的來源中未見 SWE-bench 或 FrontierCode 的數字。另外，本週查核也補上了下方 12 月 7 日查核時漏掉的一則發布：**Z.ai 的 GLM-5.4 按量計費 Model API 已於 2026 年 12 月 2 日上線**，解答了該條目中「仍待內部安全評估」的懸念；多個第三方追蹤站回報定價與 GLM-5.3 相同，為每 1M token $1.40／$4.40（快取輸入每 1M token $0.26），惟本次查核環境無法連上 Z.ai 官方定價頁面，故應視為第三方來源。本週另外補上的項目：**Cohere 於 2026 年 12 月 7 日發布了 Transcribe 2（20 億參數）與 Transcribe 2 Nano（4.5 億參數）**，兩款皆為開放權重（Apache 2.0）的語音辨識模型，新增逐字時間戳記、自動語言偵測，以及逐字稿或整理後文字稿的輸出選項，語言涵蓋數與 2026 年 3 月的原始版本同為 14 種；各媒體回報的英文詞錯誤率不一（4.39% 對 4.97%，似乎是在不同基準測試集上量測），兩個數字皆為 Cohere 自行回報，尚待獨立重現驗證。本週同時查核了其他實驗室（Anthropic、Google／DeepMind、Meta、DeepSeek、Moonshot、Alibaba／Qwen、Mistral、xAI）：過去 7 到 10 天內沒有其他消息達到查證門檻。Anthropic 自家新聞室顯示 12 月 7 日至 14 日之間沒有任何新模型消息（僅有 12 月 10 日針對 8 月風險報告的更新，以及與 OpenAI 於 12 月 2 日、4 日、5 日共同發布的後量子加密聲明）；依下方條目所記錄 Google DeepMind 領導層最新的公開說法，Gemini 4 仍未發布，本週亦未見任何有佐證的新發布說法。本次查核環境的網路白名單再次阻擋了對 openai.com、x.ai、mistral.ai、ai.meta.com、qwen.ai、huggingface.co、artificialanalysis.ai，以及 Fortune／CNBC／TechCrunch／Z.ai 相關追蹤站網域的直接存取，僅 anthropic.com 與 platform.claude.com 可連通，因此以上數字是根據多個獨立第三方媒體的一致報導整理而成，並非直接讀取第一方來源。來源：[Fortune: OpenAI launches a new flagship model, GPT-6.3 Astra](https://fortune.com/2026/12/11/openai-launches-new-frontier-model-gpt-6-3-ceo-sam-altman-says-it-is-not/)、[CNBC: OpenAI announces GPT-6.3 Astra after lukewarm reception to its previous model](https://www.cnbc.com/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html)、[Artificial Analysis: GPT-6.3 Astra](https://artificialanalysis.ai/models/gpt-6-3-astra)、[apidog: How Much Does GLM-5.4 Cost?](https://apidog.com/blog/glm-5-4-pricing/)、[TechCrunch: Cohere updates its open-source transcription model, launches a Nano version](https://techcrunch.com/2026/12/07/cohere-updates-its-open-source-transcription-model-launches-a-nano-version/)。
>
> **2026 年 12 月初更新（查核於 2026 年 12 月 7 日）：** Alibaba 於 2026 年 12 月 4 日在 Hugging Face 以 Apache 2.0 授權開源了 **Qwen4-35B-A3B**，是繼下方所述的閉權重 Qwen4-Max 之後，Qwen4 家族首個開放權重的版本。這是一個多模態（文字、圖片、影片）的 Mixture-of-Experts 模型，具備原生 1M token 情境窗；參數量因來源而異，Alibaba 自家數字為總參數 35B／啟用參數 3B，而 Artificial Analysis 的供應商資料則計入 embedding 與 multi-token-prediction 模組，算出總參數約 57B，啟用參數則接近 3.8B。權重檔以 BF16、FP8、GGUF 格式發布，並有 vLLM、SGLang、llama.cpp 的第一天支援。Artificial Analysis 的 Intelligence Index 分數（Xhigh 努力等級）為 25 分，遠高於 40B 至 150B 區間其他開放權重模型約 9 分的中位數，每項評測任務成本約 $0.55（相較於 Alibaba 自家 Qwen4-Max 的 $3.27）；同一基準也指出此模型「吃 token」，平均每項任務輸出約 205K token（其中約 160K 為推理 token），幾乎是同量級開放模型中位數的兩倍。另外，本週查核也補上了上週（11 月 23 日）查核時漏掉的一則發布：**Z.ai 同樣在 11 月 23 日發布了 GLM-5.4**，第三方報導稱其為該公司首個「Loop Transformer」架構，部分層會執行兩次以逼近更大模型的容量。發布當時僅開放 Coding Plan 存取（GLM Coding Plan、ZCode、Z.ai Chat）；按量計費的 Model API 截至本次查核仍待內部安全評估，開放權重亦尚無確認時程。Z.ai 自家的發布文並未公開旗艦級的基準測試分數、API 定價或參數量，第三方流傳的 2T 至 3T 參數規模說法目前無法驗證，因此 GLM-5.4 應視為來源薄弱、存取受限的發布，待 Z.ai 公布自家數字後再補充。本週查核後明確排除的項目：單一 AI 產業電子報聲稱 Google 於 12 月 1 日將 Gemini 4 Carbon／Argon 的牌價提高一倍，至每 1M token $4.00／$20.00，此說法隱含 Gemini 4 已經發布；但這直接牴觸 Google DeepMind 領導層先前（詳見下方條目）的公開說法，即截至前兩次查核，Gemini 4 仍無確認的公開發布時程，且本週查核未找到任何佐證此發布或此次調價的來源，故暫不納入，待有官方來源再補上。Anthropic 自家新聞室顯示 11 月 24 日至 12 月 7 日之間沒有任何新模型消息（僅有 11 月 18 日與 20 日的 IPO 完成公告，以及與 OpenAI 於 12 月 2 日、5 日共同發布的後量子加密聲明）。本次查核環境的網路白名單再次阻擋了對 huggingface.co、artificialanalysis.ai、openai.com、x.ai、mistral.ai、ai.meta.com 與 qwen.ai 的直接存取，僅 anthropic.com 可連通，因此以上 Qwen4-35B-A3B 與 GLM-5.4 的數字是根據多個獨立第三方媒體的一致報導整理而成，並非直接讀取第一方來源；本週同時查核了其他實驗室（OpenAI、Meta、DeepSeek、Moonshot、Mistral、xAI、Cohere）：過去 7 到 10 天內沒有其他消息達到查證門檻。來源：[fourweekmba: Alibaba Releases Qwen4-35B-A3B, an Open Model With 3B Active](https://fourweekmba.com/ai-alibaba-releases-qwen4-35b-a3b-an-open-model-with-3b-active/)、[Let's Data Science: Alibaba Qwen releases open-weight Qwen4-35B-A3B under Apache-2.0](https://letsdatascience.com/news/alibaba-qwen-releases-open-weight-qwen4-35b-a3b-under-apache-dfa38350)、[Artificial Analysis: Qwen4 35B A3B](https://artificialanalysis.ai/models/qwen4-35b-a3b)、[Let's Data Science: Z.ai Launches GLM-5.4, Its First Loop Transformer Flagship](https://letsdatascience.com/news/zai-launches-glm-54-its-first-loop-transformer-flagship-7b50e4c7)。
>
> **2026 年 11 月月底更新（查核於 2026 年 11 月 23 日）：** Alibaba 接續下方所述的 Qwen4-Max-Preview，於 2026 年 11 月 16 日正式全面推出 **Qwen4-Max**：一個 2.4T 參數、原生多模態（文字、圖片、影片）的 Mixture-of-Experts 模型，情境窗約 1M token（Artificial Analysis 在自家測試環境中量測到的實際數值為 984K）。依 Alibaba Cloud 的新聞資料，標準定價為每 1M token $1.50/$4.50，不過部分追蹤站與區域端點回報的數字略低（低至 $1.41 至 $1.43／$4.24 至 $4.28），因此編列預算前請以 Alibaba Cloud 官方價格頁面為準。Artificial Analysis 的 Intelligence Index 給出 43 分（目前 Alibaba Cloud 是其列出的唯一 API 供應商），每項任務成本約 $3.27，略高於 Kimi K3.1 Pro 的每項任務 $3.68，但低於該指標上多款前沿模型。與 Qwen 一貫的開放權重慣例不同，Qwen4-Max 本身在發布時為閉權重；Alibaba 表示 Qwen4 家族中較小型的模型日後將開放權重，但尚未公布確切時程。另一方面，OpenAI 於 2026 年 11 月 17 日發布了 **GPT-6.2 Astra** 與 **GPT-6.2 Sol**，接替下方條目所述的 GPT-6 Sol/Luna 正式版（多個第三方媒體報導 Astra 原訂 10 月以「GPT-6.1 Astra」名稱推出，但因據報未通過 OpenAI 內部的安全與對齊測試而延後，此次查核環境無法獨立驗證此說法）。定價方面：Astra 每 1M token 為 $8.00/$40.00（多個追蹤站估算較前一代 Astra 價格降低約 20%），Sol 則維持每 1M token $2.00/$10.00 不變。本週流傳的基準測試數字在各第三方追蹤站之間互相矛盾（在 Cognition 的 FrontierCode 2.0 上，一家追蹤站給出 Sol 43.8%、Astra 44.2%，差距不到一個百分點；Artificial Analysis 的 Intelligence Index 則給 Astra 62 分、Sol 57 分），且本次查核環境無法直接存取 openai.com 核對 OpenAI 自家數字，因此以上數字皆應視為第三方來源，有待確認。另有單一媒體聲稱 11 月 18 日發布了「Gemini 4 Neon」，本週查核未獲 Google、DeepMind 或其他任何媒體佐證；Google DeepMind 領導層本週的公開說法僅提及有限度的發布前合作夥伴存取（包括依美國自願性發布前審查框架提供給網路安全審查方），Gemini 4 仍無確認的公開發布時程。本週同時查核了其他實驗室（Meta、DeepSeek、Moonshot、Mistral、xAI、Z.ai、Cohere）：過去 7 到 10 天內沒有其他消息達到查證門檻；本次查核環境的網路白名單再次阻擋了對 technode.com、alibabacloud.com、artificialanalysis.ai 以及 OpenAI 相關報導追蹤站的直接存取，僅 anthropic.com 可連通，因此以上數字是根據多個獨立第三方媒體的一致報導整理而成，並非直接讀取第一方來源。來源：[Alibaba Cloud: Alibaba Unveils Qwen4-Max](https://www.alibabacloud.com/en/press-room/alibaba-unveils-qwen4-max)、[TechNode: Alibaba launches Qwen4-Max with lower API prices and a million-token context window](https://technode.com/2026/11/16/alibaba-launches-qwen4-max-with-lower-api-prices-and-a-million-token-context-window/)、[Artificial Analysis: Qwen4-Max provider benchmarks](https://artificialanalysis.ai/models/qwen4-max/providers)、[officechai: OpenAI Releases GPT-6.2 Astra & GPT-6.2 Sol](https://officechai.com/ai/gpt-6-2-sol-gpt-6-2-astra-benchmarks/)。
>
> **2026 年 11 月下旬更新（查核於 2026 年 11 月 16 日）：** Anthropic 發布了 **Claude Fable 5.2** 與 **Claude Mythos 5.2**（2026 年 11 月 9 日，`claude-fable-5-2`），兩者是同一套底層模型以兩種方式發行：Fable 加上了網路安全與生物安全防護機制，於所有平台（Claude API、AWS、Google Cloud、Microsoft Azure）全面開放；Mythos 則移除了這些特定防護機制，僅限於 Anthropic 的 Cyber Verification Program 與 Life Sciences Verification Program 審核通過的組織使用。定價為標準每 1M token $8.00/$40.00，另有選用的快速模式（token 產出速度最高可達 2.5 倍）每 1M token $16.00/$80.00，兩者皆較 Fable 5 於 6 月上市時的價格（$10/$50）便宜約 20%；輸出速度較 5.1 世代最高快 30%。Anthropic 自家公布的基準測試（廠商自報、防護機制開啟、採最高努力等級）顯示兩款模型皆優於 Claude Opus 5.5 一個層級：FrontierSWE v2 達 69.9%（Opus 5.5 為 62.3%）、Humanity's Last Exam（含工具使用）達 74.2%（Opus 5.5 為 67.7%）、OSWorld 2.1 達 89.3%（Opus 5.5 為 87.2%），以及 FrontierCode 2.0 在 Xhigh 努力等級下達 49.1%，為 Anthropic 測試過所有已發布模型中最高分；Mythos 5.2 據稱在 Anthropic 內部的 CVE Rediscovery 評測中，比 Opus 5.5 多找出 10.2% 的漏洞。另一方面，Alibaba 開放了限時的 **Qwen4-Max-Preview** 公開預覽（2026 年 11 月 11 日至 25 日，UTC+8，僅限 Token Plan 存取，不提供按量付費），是其下一代旗艦模型：具備 1M token 情境窗、支援文字／圖片／影片輸入，但截至本次查核尚未公開參數量、基準測試分數，或開放權重的發布時程；第三方報導指出此預覽模型將於 11 月 25 日窗口結束時自動下線。另有一則來自可信度較低媒體的「Gemini 4 Carbon」於 11 月 10 日發布的說法，本週查核未獲 Google、DeepMind 或任何其他媒體的佐證，故暫不納入，待有官方來源再補上；DeepMind 領導層先前的公開說法（詳見下方條目）仍是預計於年底前推出，尚無確認日期。本週同時查核了其他實驗室（OpenAI、Meta、DeepSeek、Moonshot、Alibaba 除上述預覽版外、Mistral、xAI、Z.ai、Cohere）：過去 7 到 10 天內沒有其他消息達到查證門檻。來源：[Anthropic: Introducing Claude Fable 5.2 and Claude Mythos 5.2](https://www.anthropic.com/claude-fable-and-mythos-5-2)、[fourweekmba.com: Alibaba opens a 350-hour Qwen4-Max preview with 1M context](https://fourweekmba.com/ai-alibaba-opens-a-350-hour-qwen4-max-preview-with-1m-context/)、[alphasignal.ai: Alibaba launches Qwen4-Max with agent-first coding and 1M token support](https://alphasignal.ai/news/alibaba-launches-qwen4-max-with-agent-first-coding-and-1m-token-support)。
>
> **2026 年 11 月中更新（查核於 2026 年 11 月 9 日）：** OpenAI 接連推出兩款新的 API 模型。**GPT-6 Cyber**（11 月 5 日）是針對網路安全調校的 GPT-6 Astra 變體，用於經授權的漏洞研究（尋找、重現漏洞並驗證修補結果），限定於 OpenAI 的「Daybreak Red」客戶層級（先提供給已核准的客戶，之後再擴大），據報每 1M token 定價為 $20.00/$100.00，在 OpenAI 內部的 ExploitGym 基準測試中得分 48.5%，優於前一代 GPT-5.6 Cyber 的 32.1%（此為 OpenAI 自行回報的數據，尚未經獨立驗證）。**GPT-Image 2.6**（Flare 與 Sunburst，11 月 4 日）取代了 GPT-Image 2.5，於 ChatGPT（包含免費方案的所有方案）、Codex 與 API 全面上線：Flare 主打快速產出草稿（OpenAI 宣稱生成速度約快 50%），Sunburst 則主打更佳的編輯與細節一致性，兩者皆新增 GIF 輸出、圖內標註與 SVG 匯出功能。另外，**Moonshot 在 Hugging Face 上架了 Kimi K3.1 Pro 的開放權重**（`moonshotai/Kimi-K3.1-Pro`，據報為 11 月 4 日），履行該模型 10 月 23 日 API 發布時的承諾，解答了下方條目中「尚未確認權重」的懸念。第三方報導描述這是一個 2.8T 參數、104B 啟用的 MoE，具備 1M token 情境窗與文字加圖片輸入，以 MXFP4 格式發行，採用自訂的 MIT 風格授權，對大型託管 API 轉售業者附加額外條款；據報其託管 API 定價為每 1M token $2.00/$10.00。本段所有數字皆來自多個獨立第三方媒體對 OpenAI 與 Moonshot 自家變更紀錄或系統卡的一致報導，並非直接讀取第一方來源：本次查核環境的網路白名單再次阻擋了 openai.com、huggingface.co 與多數追蹤站，僅 anthropic.com 可連通。本週同時查核了其他實驗室（Anthropic、Google/DeepMind、Meta、DeepSeek、Alibaba/Qwen、Mistral、xAI、Z.ai、Cohere）：過去 7 到 10 天內沒有其他消息達到查證門檻。Google DeepMind 的 Gemini 4 仍未發布；DeepMind 自家領導層表示該模型即將完成，預計於年底前推出，但尚無確認日期。來源：[VentureBeat: OpenAI launches GPT-6 Cyber](https://venturebeat.com/ai/openai-launches-gpt-6-cyber-with-stronger-exploit-research-and-higher-api-price-than-anthropic-and-google)、[elser.ai: GPT Image 2.6, what's new in Flare and Sunburst](https://www.elser.ai/blog/gpt-image-2-6-what-s-new-in-flare-and-sunburst)、[ai-tldr.dev: Kimi K3.1 Pro open weights](https://ai-tldr.dev/releases/moonshot-kimi-k3-1-pro-open-weights/)。
>
> **2026 年 11 月初更新（查核於 2026 年 11 月 2 日）：** Mistral 於 2026 年 10 月 29 日在 Hugging Face 上架 **Mistral Large 4** 的開放權重（`mistralai/Mistral-Large-4-1T-A52B`），接續下方 10 月 6 日的 API 預覽版本。該 repo 提供 FP8 與 NVFP4 兩種 checkpoint（未發布 BF16 版本），下載不需申請存取權限，並採用新訂的 Mistral Ecosystem Open-Weight License（一種修改版 MIT 授權）；新增的條件是若以託管 API 形式將此模型轉售給第三方，需另外取得商業授權，內部使用則不受限制。這解答了 10 月 6 日條目中「Mistral 尚未確認具體日期」的懸念。本週同時查核了其他實驗室（Anthropic、OpenAI、Google/DeepMind、Meta、DeepSeek、Moonshot、Alibaba/Qwen、xAI、Z.ai、Cohere）：過去 7 到 10 天內沒有其他消息達到查證門檻。Anthropic 新聞頁在 10 月 26 日至 28 日間僅發布商業與政策類文章（向 SEC 遞交 S-1 申請以籌備首次公開發行、一項藥物開發合作、一項與 GSA 的政府合作），未見新模型。Moonshot 於 10 月 23 日發布的預告短片提及「Kimi K3.1」，部分第三方追蹤網站已將其列為當日發布，但 Moonshot 官方模型清單與 Hugging Face 組織頁面仍未列出 K3.1，故暫不納入，待官方公告再補上。Alibaba 傳聞中的 Qwen 4 27B 開放權重模型（於 9 月 22 日 Apsara 大會預告）截至本次查核仍無確認發布日期或 Hugging Face 權重。附註：本次查核環境的網路白名單再次阻擋了對 huggingface.co 等主要來源的直接存取，因此以上細節是根據多個獨立第三方媒體對同一日期與數字的一致報導整理而成，並非直接讀取第一方來源。來源：[Online Tech Tips: Mistral releases Large 4 open-weight frontier AI model](https://www.online-tech-tips.com/mistral-releases-large-4-open-weight-frontier-ai-model/)、[DEV Community: Mistral Large 4's 1T weights are out](https://dev.to/gabrielanhaia/mistral-large-4s-1t-weights-are-out-serve-it-as-an-api-to-others-and-you-need-a-license-1pkc)。
>
> **2026 年 10 月下旬更新（查核於 2026 年 10 月 26 日）：** DeepSeek 發布了 **DeepSeek-V4.1-Flash-1017**（10 月 17 日），是對 9 月 V4.1-Flash 的訓練後更新版本，於 DeepSeek 網頁版、行動應用程式與 API 以 `deepseek-flash` 名稱提供，開放權重已上架 Hugging Face，採 MIT 授權。DeepSeek 自家模型卡回報 DeepSWE v1.1 達 77.0 分（較前一版 V4.1-Flash 的 74.2 分提升，且優於 Kimi K3 的 67.5、GLM-5.3 的 66.9、GPT-5.6 Sol 的 73.0，以及 Claude Opus 5 的 74.0，皆採同一測試框架），同時新增供代理式網路檢索使用的 Search API 與 Fetch API。第三方追蹤站回報其情境窗為 1M token、最大輸出 384K token，價格為每 1M token $0.30/$1.20；本次查核環境無法直接連上 huggingface.co 或 DeepSeek 官方 API 文件重新驗證，因此情境窗與價格數字應視為第三方來源，有待確認。本週同時查核了其他實驗室（Anthropic、OpenAI、Google/DeepMind、Meta、Moonshot、Alibaba/Qwen、Mistral、xAI、Z.ai、Cohere）：過去 7 到 10 天內沒有其他消息達到查證門檻。Anthropic 新聞頁僅在 10 月 18 日至 22 日間發布政策／治理類文章（Agent Skills 捐贈、Long-Term Benefit Trust 新任成員、public benefit fund 更新），未見新模型。另有傳聞中的 OpenAI「GPT-6.1 Terra」僅見於 10 月 19 日一則引述 The Information 的社群貼文，並非 OpenAI 官方公告，故暫不納入，待有官方來源再補上。來源：[DeepSeek-V4.1-Flash-1017（Hugging Face）](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017)、[TechNode: DeepSeek releases V4.1-Flash-1017 with stronger coding and agent capabilities](https://technode.com/2026/10/19/deepseek-releases-v4-1-flash-1017-with-stronger-coding-and-agent-capabilities/)。
>
> **2026 年 10 月中更新（查核於 2026 年 10 月 19 日）：** OpenAI 於 9 月預覽的新世代產品線 **GPT-6 Astra**，已於 10 月 7 日在 ChatGPT 的 Chat 分頁正式推出 **GPT-6 Sol**（Plus、Pro、Business、Enterprise 方案）與 **GPT-6 Luna**（Free、Go 方案，自 10 月 8 日起），同時推出新功能「Intelligent UI」，讓回覆得以呈現互動式元件（計算機、比較表、小工具），而非僅限純文字。Astra 本身僅供 Pro 方案的推理模式使用；依 OpenAI 自家 Preparedness Framework 系統卡所述，Astra 是首款在網路安全能力上被評為「Critical」等級的模型，Sol 與 Luna 則在網路安全與生物／化學領域被評為「High」等級（AI 自我提升能力則未達 High）。依 OpenAI 定價頁面（由多個第三方追蹤站回報，本次查證環境未能直接重新驗證）：Sol 每 1M token 為 $2.00/$10.00，Luna 標準為每 1M token $0.10/$0.50，超過 272K 上下文則為 $0.20/$0.75。這是 OpenAI 首款廣泛推出的「6 代」模型；GPT-5.6（Sol/Terra/Luna）仍是前一代產品線，且在 Chat 以外的場景不受影響。來源：[OpenAI: Introducing GPT-6 Sol and Luna](https://openai.com/index/introducing-gpt-6-sol-and-luna/)、[OpenAI: GPT-6 Astra](https://openai.com/index/gpt-6-astra/)。
>
> **2026 年 10 月初更新（查核於 2026 年 10 月 12 日）：** Anthropic 發布了 Claude 5.5 家族的第三款模型 **Claude Haiku 5.5**（10 月 7 日，`claude-haiku-5-5`），接續 Claude Sonnet 5.5（9 月 28 日）與 Claude Opus 5.5（9 月下旬）。Haiku 5.5 採用依提示長度分級的定價：提示在 100K token 以內每 1M 為 $0.10/$0.50，超過 100K token 則為每 1M $0.50/$2.50，相較 Haiku 4.5 統一價每 1M $1/$5，依 Anthropic 說法平均降價約 75%。這是首款具備可調效力控制（Low、Med、High、Xhigh、Max）的 Haiku 級模型，Anthropic 回報 OSWorld 2.1（離線子集）達 72.4%，相較 Haiku 4.5 的 15.7% 與 OpenAI GPT-6 Luna 的 48.9%（皆為 Anthropic 自行回報的數據，尚待獨立驗證）。來源：[Anthropic](https://www.anthropic.com/claude-haiku-5-5)。
>
> 另外，**Mistral Large 4** 於 10 月 6 日透過 Mistral Studio 與 Mistral API 進入公開預覽：一個約 1.05T 參數、原生多模態的 Mixture-of-Experts 模型（各媒體回報的啟用參數不一致，介於 49B 至 52B 之間），開放權重預計於 10 月稍晚釋出，但 Mistral 尚未確認具體日期。目前流傳的基準測試與價格數字（輸入約每 1M $0.68 至 $1.36、輸出每 1M $2.09 至 $4.18）皆來自第三方媒體報導，並非 Mistral 官方定價頁面公布的數字，應視為初步資訊，有待確認。來源：[Let's Data Science](https://letsdatascience.com/news/mistral-debuts-large-4-open-weight-model-preview-cbf9e0b5)、[Le Monde Informatique](https://www.lemondeinformatique.fr/actualites/lire-mistral-devoile-large-4-un-modele-a-plus-de-1-000-milliards-de-parametres-100838.html)。
>
> **2026 年 6 月重點：** Anthropic 發布了 **Claude Fable 5**（6 月 9 日，`claude-fable-5`，每 1M 為 $10/$50，1M 上下文），這是其能力最強的廣泛發布模型：一款經過安全處理、可供一般使用的 Mythos 級模型，在敏感主題上配有 Opus 4.8 後援保護機制。**Claude Mythos 5** 於同日推出，作為提供給 Project Glasswing 合作夥伴的無限制版本，以不到 Mythos Preview 一半的價格接替之。
>
> **6 月 10 日至 26 日更新：** 6 月接著出現密集的第二波發布潮。**Google DeepMind DiffusionGemma**（6 月 10 日，Apache 2.0）是 Google DeepMind 首款開放權重的文字擴散模型：一個 26B 的 Mixture-of-Experts（約 4B 啟用），以平行方式對多個 token 區塊去噪，在單張 H100 上達成約 4 倍更快的生成速度，代價是相較標準 Gemma 4 犧牲部分品質。**Gemini 3.5 Live Translate**（6 月 9 日，建構於 Gemini 3 Pro）透過 Gemini Live API 與 AI Studio，在公開預覽中加入跨 70 多種語言的即時語音對語音翻譯。**Cohere North Mini Code 1.0**（6 月 9 日，Apache 2.0）是 Cohere 首款開放編碼模型，一個可在單張 H100 上執行的 30B / 3B 啟用 MoE。**Moonshot Kimi K2.7 Code**（6 月 12 日，Modified MIT）將 K2.6 針對長週期軟體工作進行調校（1T / 32B 啟用 MoE，思考 token 約減少 30%）。**Z.ai GLM-5.2**（6 月 13 日提供編碼方案存取，6 月 16 至 17 日以 MIT 授權開放權重）是一個約 753B / 40B 啟用的 MoE，具備 1M 上下文，回報 SWE-Bench Pro 62.1，在該基準測試上領先 GPT-5.5，價格約為每 1M $1.40 / $4.40。**xAI Grok Imagine Video 1.5** 於 6 月 16 日進入一般可用（影像轉影片並含同步音訊，每秒影片 $0.080），而 **Grok 4.3** 於 6 月 15 日登上 Amazon Bedrock（每 1M $1.25 / $2.50，為 xAI 在該平台的首款模型）。Alibaba 官方的 Qwen Cloud 變更紀錄列出一則 6 月快照，為 **Qwen 3.7-Max** 加入視覺（其 5 月推出時僅支援文字），不過部分獨立報導將該視覺更新歸於 Qwen 3.7-Plus，因此在依賴它之前請先查證。另外，6 月 12 日 Anthropic 在一項美國出口管制指令後暫停了 Claude Fable 5 與 Claude Mythos 5 的存取，Mythos 5 後來獲准提供給一小批美國機構。接著在 6 月 26 日，OpenAI 預覽了 **GPT-5.6**（Sol、Terra 與 Luna），其新世代產品線，以有限發布形式提供給一小群獲美國政府核准的合作夥伴，理由是雙用途網路安全疑慮，呼應了 Anthropic 的限制；Sol 宣稱創下新的 Terminal-Bench 2.1 紀錄，而 Terra 以約一半的成本鎖定 GPT-5.5 等級的品質。此處的編碼分數大多由廠商自行回報；請在獨立排行榜上確認。
>
> **2026 年 5 月回顧：** Anthropic Claude Opus 4.8（5 月 28 日，價格與 Opus 4.7 相同為 $5/$25；Dynamic Workflows 研究預覽支援數百個平行子代理；快速模式 $10/$50，比 Opus 4.7 快速模式便宜 3 倍）；OpenAI GPT-5.5（4 月 23 日）與 GPT-5.5 Instant（5 月 5 日，ChatGPT 的預設）；Claude Opus 4.7（4 月 16 日，於 Bedrock/Vertex/Foundry 一般可用）；Google Gemma 4（4 月 2 日，Apache 2.0）與 Gemini 3.2 Flash（5 月 5 日低調推出）；DeepSeek V4 Pro 與 V4 Flash（4 月 24 日；V4 Pro 的 75% 折扣於 5 月 22 日 **永久化**，新標價自 6 月 1 日起為每 1M $0.435/$0.87）；Moonshot Kimi K2.6（4 月 20 日，1T MoE / 32B 啟用）；Alibaba Qwen 3.6 Plus / 3.6-35B-A3B / 3.6 Max-Preview；Mistral Medium 3.5（4 月 29 日，統一了聊天/推理/編碼/視覺）；Meta Muse Spark（4 月 8 日，Meta 首款閉權重模型）；Llama 4 Behemoth 因能力疑慮，發布暫緩至 2026 年秋季。在 Fable 5 發布前，SWE-bench Verified 已公布的領先者：Claude Mythos Preview 93.9%、GPT-5.5 88.7%、Claude Opus 4.8 88.6%；ARC-AGI-2 領先者：GPT-5.5 達 85.0%。Anthropic 形容 Fable 5 在幾乎所有受測基準測試上都達到最先進水準；發布貼文中並未提供標準的數值分數，因此請在排行榜上查證。

## 目錄

- [模型分類別](#model-categories)
- [前沿模型（2026 年 5 月）](#frontier-models)
- [推理模型](#reasoning-models)
- [開源模型](#open-source-models)
- [專用模型](#specialized-models)
- [嵌入模型](#embedding-models)
- [模型選型框架與語意路由](#model-selection-framework)
- [主權 AI 與資料落地](#sovereign-ai-and-data-residency)
- [能力比較](#capability-comparison)
- [面試問題](#interview-questions)
- [參考資料](#references)

---

## 模型分類別 {#model-categories}

### 依能力等級（2026 年 4 月實況）

| 等級 | 特性 | 範例 | 使用情境 |
|------|-----------------|----------|----------|
| **前沿** | 最先進的推理、代理式精熟度 | Claude Fable 5、Claude Opus 4.8、GPT-5.5、Gemini 3.1 Pro、Grok 4.3 | 複雜推理、編碼、生產環境代理 |
| **快速/高效** | 低於 200ms、成本最佳化 | Gemini 3.1 Flash、GPT-5.5-mini、Claude Haiku 4.5、DeepSeek V4 Flash | 高流量串流、UI、即時 |
| **久經考驗** | 成熟、廣泛部署、穩定 | Claude Sonnet 4.6、GPT-5.5 Instant、Gemini 3.1 Pro | 企業級生產環境工作負載 |
| **小型/邊緣** | 私有、邊緣、專用 | Llama 4 Scout、Mistral Small 4、Phi-4 | 本地隱私、裝置端、MoE 高效 |
| **重推理** | 延展的內部 CoT | Claude Opus 4.8（thinking）、GPT-5.5 reasoning、Gemini 3.1 Pro Deep Think、DeepSeek-R1 | 數學、程式碼除錯、多步驟邏輯 |

### 依推理模式（2025–2026）

| 模式 | 能力 | 模型 | 使用情境 |
|------|------------|--------|----------|
| **標準** | 快速、直覺式回應 | GPT-5.5-mini、Claude Sonnet 4.6 | 聊天、簡單擷取 |
| **延展思考** | 輸出前的內部草稿 CoT | Claude Opus 4.8、GPT-5.5 reasoning、DeepSeek-R1 | 數學、程式碼除錯、規劃 |
| **混合** | 使用者可控的推理深度 | Claude Opus 4.8、GPT-5.5 | 複雜度不固定的任務 |

---

## 前沿模型（2026 年 6 月）

### Claude Fable 5（Anthropic）- 2026 年 6 月新品

| 屬性 | 數值 |
|-----------|-------|
| 模型 ID | `claude-fable-5` |
| 上下文視窗 | 1M tokens（Opus 4.7 tokenizer；同樣的文字約比 4.7 之前的模型多 30% 的 token） |
| 最大輸出 | 128K tokens |
| 輸入成本 | 每 1M tokens $10.00 |
| 輸出成本 | 每 1M tokens $50.00 |
| 思考 | 自適應思考，始終開啟（無獨立的延展思考切換） |
| 多模態 | 文字 + 視覺（依 Anthropic 在視覺任務上達到新的最先進水準） |
| 基準測試 | 依 Anthropic 在幾乎所有受測基準測試上都達到最先進水準；在 Cognition 的 FrontierCode 上取得最高前沿分數，在 Hebbia Finance Benchmark、ViBench 與 CursorBench 上最高。標準數值分數（SWE-bench、GPQA）未在發布貼文中公布。 |
| 發布 | 2026 年 6 月 9 日（在 Claude API、AWS 上的 Claude Platform、Amazon Bedrock、Vertex AI、Microsoft Foundry 一般可用） |

**這是什麼：** 一款經過安全處理、可供一般使用的 Mythos 級模型。在此之前，Mythos 產品線（Mythos Preview 的 SWE-bench Verified 93.9%）因雙用途網路安全疑慮，僅限約 11 個 Project Glasswing 合作夥伴使用。Fable 5 藉由搭配保守的保護措施，將該能力等級帶給所有人。

**Opus 4.8 後援保護機制：** 當 Fable 5 的分類器偵測到請求落入三個類別之一（攻擊性網路技術、與生物武器相鄰的生物學與化學，或試圖蒸餾該模型）時，回應會被默默委派給 **Claude Opus 4.8**，並會告知使用者。Anthropic 表示這會在不到 5% 的工作階段中觸發，且刻意調得保守，因此有些無害的請求也會被攔下。在架構上，這是 **以模型分層路由作為安全控制**（而不僅是成本控制）的一個生產環境範例。

**最適合：** 最高要求的推理、長週期代理式工作、視覺密集的任務，以及能力上限比單位成本更重要的工作負載。Anthropic 回報它維持自主運作的時間比以往任何 Claude 模型都長。

**考量：** 每 token 價格是 Opus 4.8 的 2 倍（$10/$50 對比 $5/$25），因此只應將觸及能力上限的工作路由給它。Mythos 級流量帶有 30 天的資料保留要求（不用於訓練；有存取紀錄；在幾乎所有情況下 30 天後刪除），這對合規審查很重要。在訂閱方案上，6 月 9 至 22 日免額外費用納入，之後改為消耗用量點數。發布時並無 Fable 級的快速模式，也無公布的快取/批次折扣；請查看價格頁面。

### Claude Mythos 5（Anthropic）- 受限存取

| 屬性 | 數值 |
|-----------|-------|
| 模型 ID | `claude-mythos-5` |
| 狀態 | 有限可用：Project Glasswing 合作夥伴與特定生物學研究人員 |
| 關聯 | 與 Fable 5 為相同的底層模型，在部分領域解除了保護措施 |
| 定價 | 每 1M $10 / $50（不到 Mythos Preview 的一半） |
| 發布 | 2026 年 6 月 9 日 |

**為何重要：** 以相當或略強的能力與低得多的價格接替 Claude Mythos Preview。Fable/Mythos 的拆分將雙軌發布模式正式化：一個有保護措施的一般發布，一個提供給經審核防禦者的無限制發布。

### Claude Opus 4.8（Anthropic）- 2026 年 5 月

| 屬性 | 數值 |
|-----------|-------|
| 上下文視窗 | 1M tokens（整個視窗皆為標準定價） |
| 輸入成本 | 每 1M tokens $5.00（與 4.7 相同） |
| 輸出成本 | 每 1M tokens $25.00（與 4.7 相同） |
| 快取：5 分鐘寫入 | 每 1M tokens $6.25 |
| 快取：1 小時寫入 | 每 1M tokens $10.00 |
| 快取：命中 / 刷新 | 每 1M tokens $0.50 |
| Batch API | 每 1M $2.50 / $12.50（5 折） |
| 快速模式（研究預覽） | 每 1M $10 / $50（約快 2.5 倍；比 Opus 4.7 快速模式便宜 3 倍，後者為 $30 / $150） |
| 延展思考 | 原生、自適應模式 |
| 多模態 | 文字 + 更高解析度視覺 |
| SWE-bench Verified | 88.6% |
| SWE-Bench Pro | 69.2%（從 Opus 4.7 的 64.3% 提升） |
| Terminal-Bench 2.1 | 74.6%（GPT-5.5 仍以 78.2% 領先） |
| GDPval-AA | 1890 Elo（從 Opus 4.7 的 1753 提升） |
| OSWorld-Verified | 82.3% |
| Online-Mind2Web | 84% |
| 發布 | 2026 年 5 月 28 日（在 Claude API、AWS Bedrock、Vertex AI 一般可用） |

**最適合：** 在 Claude Code 中長時間執行的自主編碼工作、程式庫規模的遷移、需要平行子代理的代理式工作流程，以及對齊與誠實度提升有重要意義的工作負載。

**相較 Opus 4.7 的關鍵功能：**
- **Dynamic Workflows**（研究預覽）：Claude 在單一 Claude Code 工作階段中規劃工作並執行數百個平行子代理，驗證其輸出後回報。適用於跨數十萬行的程式庫規模遷移。
- **任務中系統訊息**：Messages API 現在接受對話中途的系統訊息，有助於在不結束工作階段的情況下引導長時間的代理執行。
- **可選的快速模式**，以約 2.5 倍速度提供，每 1M $10 / $50，定價比 Opus 4.7 快速模式低 3 倍。
- **力度控制切換**，在 `claude.ai` 與 Cowork 中讓使用者逐回合調校推理深度。
- **擴展的 Claude Code 速率限制**。

**考量：** Tokenizer 與 Opus 4.7 引入的相同（同樣的固定文字最多比 4.7 之前的 tokenizer 多 35% 的 token）。GPT-5.5 仍以 88.7% 保持 SWE-Bench Verified 排行榜冠軍，並以 78.2% 領先 Terminal-Bench 2.1。GPQA Diamond 相較 Opus 4.7 下滑 0.6 分。Anthropic 的 tokenizer 變更意味著，同樣的文字其 token 計數與帳單無法直接與 4.7 之前的模型相比。截至 2026 年 5 月 29 日 **並無 Claude Sonnet 4.8 發布**；Sonnet 4.6 仍是生產環境的主力。

### Claude Opus 4.7（Anthropic）

| 屬性 | 數值 |
|-----------|-------|
| 上下文視窗 | 1M tokens |
| 最大輸出 | 128K tokens |
| 輸入成本 | 每 1M tokens $5.00（與 4.6 相同） |
| 輸出成本 | 每 1M tokens $25.00（與 4.6 相同） |
| 延展思考 | 原生、自適應模式 |
| 多模態 | 文字 + 更高解析度視覺 |
| SWE-bench Verified（自適應） | 87.6%（2026 年 5 月 13 日） |
| 發布 | 2026 年 4 月 16 日（在 API、Bedrock、Vertex、Microsoft Foundry 一般可用） |

**最適合：** 自主編碼代理（驅動 Claude Code）、多檔重構、複雜推理。與 4.6 同價，對多數工作負載而言是直接升級。
**考量：** 對成本敏感的工作負載請使用 Sonnet 4.6；Opus 4.7 主要用於需要頂尖編碼/代理式品質的任務。

### Claude Mythos Preview（Anthropic）- 已被 MYTHOS 5 接替

| 屬性 | 數值 |
|-----------|-------|
| 狀態 | 受限研究預覽，僅限 Project Glasswing 合作夥伴（約 11 家機構：AWS、Apple、Cisco、Google、Microsoft、NVIDIA、Palo Alto 等） |
| 受限原因 | 雙用途網路安全能力 |
| SWE-bench Verified | 93.9%（2026 年 5 月 13 日；Fable 5 / Mythos 5 發布前已公布的最先進水準） |
| 發布 | 2026 年 4 月 7 日（受限合作夥伴預覽）；於 2026 年 6 月 9 日由 Claude Mythos 5 以不到一半的價格接替 |

**最適合：** 歷史參考。其能力等級已於 2026 年 6 月 9 日以 Claude Fable 5 形式進入一般可用；新的 Glasswing 工作應以 Mythos 5 為目標。

### Claude Opus 4.6（Anthropic）

| 屬性 | 數值 |
|-----------|-------|
| 上下文視窗 | 1M tokens |
| 最大輸出 | 128K tokens |
| 輸入成本 | 每 1M tokens $5.00 |
| 輸出成本 | 每 1M tokens $25.00 |
| 延展思考 | 原生自適應思考（可設定 budget_tokens） |
| 多模態 | 文字 + 視覺 |
| 亮點 | 能力最強的 Anthropic 模型；卓越的編碼與推理 |
| 發布 | 2026 年 2 月 |

**最適合：** 最複雜的推理、自主軟體工程、代理式工作流程。
**考量：** 高階定價；對不需要頂尖能力的任務請使用 Sonnet 4.6。

### Claude Sonnet 4.6（Anthropic）

| 屬性 | 數值 |
|-----------|-------|
| 上下文視窗 | 1M tokens |
| 輸入成本 | 每 1M tokens $3.00 |
| 輸出成本 | 每 1M tokens $15.00 |
| 延展思考 | 支援 |
| 多模態 | 文字 + 視覺 |
| 亮點 | 處理先前需要 Opus 級的任務；最佳的成本/品質平衡 |
| 發布 | 2026 年 2 月 |

**最適合：** 生產環境編碼代理（驅動 Claude Code）、大規模的複雜推理。
**考量：** 現在以更低成本涵蓋多數 Opus 級任務。對多數工作負載而言是強力的預設選項。

### GPT-5.4（OpenAI）

| 屬性 | 數值 |
|-----------|-------|
| 上下文視窗 | 272K tokens（標準）；可使用延展 |
| 輸入成本 | 每 1M tokens $2.50 |
| 輸出成本 | 每 1M tokens $15.00 |
| 多模態 | 文字、視覺、原生 computer use |
| 亮點 | 內建 computer-use 能力；相較 GPT-5.2 減少 33% 事實錯誤；結合編碼 + 代理式優勢 |
| 發布 | 2026 年 3 月 |

**最適合：** 含 computer use 的代理式工作流程、編碼、專業任務。
**考量：** 長上下文定價在 272K 以上 token 時翻倍。

### GPT-5.4-mini（OpenAI）

| 屬性 | 數值 |
|-----------|-------|
| 上下文視窗 | 272K tokens |
| 輸入成本 | 每 1M tokens $0.75 |
| 輸出成本 | 每 1M tokens $4.50 |
| 亮點 | GPT-5 級高流量工作負載的最佳成本/效能 |
| 發布 | 2026 年 3 月 |

**最適合：** 高流量 API 呼叫、成本最佳化的推理、生產環境聊天機器人。

### GPT-5.4 Pro（OpenAI）

| 屬性 | 數值 |
|-----------|-------|
| 上下文視窗 | 272K tokens |
| 輸入成本 | 每 1M tokens $30.00 |
| 輸出成本 | 每 1M tokens $180.00 |
| 亮點 | 最強推理能力；最艱難任務的高階等級 |
| 發布 | 2026 年 3 月 |

**最適合：** 競賽級數學、複雜的多步驟推理。
**考量：** 非常昂貴；大量使用請改用標準 GPT-5.4 或 mini。

### GPT-5.6 Sol / Terra / Luna（OpenAI）- 2026 年 6 月新品（有限預覽）

| 屬性 | 數值 |
|-----------|-------|
| 變體 | Sol（旗艦）、Terra（均衡）、Luna（快速、低成本） |
| 狀態 | 透過 API 與 Codex 向一小群獲美國政府核准的合作夥伴有限預覽；規劃在「未來數週內」廣泛進入一般可用 |
| 定價 | 預覽期間未完全公開；Terra 定位為以約一半成本提供 GPT-5.5 等級品質 |
| 推理 | 新增「max」推理力度與一種使用子代理加速複雜工作的「ultra」模式 |
| 基準測試 | Sol 創下新的 Terminal-Bench 2.1 紀錄，是 OpenAI 在網路安全方面最強的模型，據回報在 ExploitBench 上以約三分之一的輸出 token 匹配 Anthropic 的 Mythos Preview（廠商回報） |
| 發布 | 2026 年 6 月 26 日 |

**這是什麼：** OpenAI 的新世代旗艦產品線。如同數週前 Anthropic 的 Fable 5 與 Mythos 5，此次發布應美國政府要求因雙用途網路安全能力而設下門檻，使政府限制的前沿發布成為 2026 年 6 月一個值得注意的模式。OpenAI 已表示，將該核准流程作為長期預設做法是它所不認同的。

**最適合：** 前沿編碼、網路安全研究，以及在它一般可用後的長週期代理式工作。在此之前，請視其為預覽，並保留 GPT-5.5 作為可用的生產環境等級。

### GPT-5.5（OpenAI）- 2026 年 5 月新品

| 屬性 | 數值 |
|-----------|-------|
| 上下文視窗 | 1M tokens |
| 輸入成本 | 每 1M tokens $5.00 |
| 輸出成本 | 每 1M tokens $30.00 |
| 多模態 | 文字、影像、音訊、影片 |
| ARC-AGI-2 | 85.0%（2026 年 5 月 13 日 - 領先者） |
| 發布 | 2026 年 4 月 23 日 |

**最適合：** 最高品質的多模態工作負載；目前 ARC-AGI-2 領先者。定位為「面向真實工作的新一類智慧」，在頂級推理 + 多模態方面取代 GPT-5.4。
**考量：** 輸入成本約為 GPT-5.4 的 2 倍（$2.50 → $5.00），輸出約 2 倍（$15 → $30）。對價格不划算的聊天工作負載請使用 GPT-5.5 Instant。

### GPT-5.5 Instant（OpenAI）- 2026 年 5 月新品

| 屬性 | 數值 |
|-----------|-------|
| 狀態 | 自 2026 年 5 月 5 日起為 ChatGPT 的預設與 API 中的 `chat-latest` |
| 幻覺降低 | 在高風險提示（醫療/法律/金融）上相較 GPT-5.3 Instant 減少 52.5% |
| AIME 2025 | 81.2%（從 GPT-5.3 Instant 的 65.4% 提升） |
| 回應長度 | 比前一代少約 30% 的字數/行數 |
| 發布 | 2026 年 5 月 5 日 |

**最適合：** 預設的等同 ChatGPT 工作負載、即時聊天、降低幻覺有重要意義的高風險領域。
**考量：** 取代 GPT-5.3 Instant 成為聊天預設。GPT-5.2-chat-latest 與 GPT-5.3-chat-latest 於 2026 年 5 月 8 日棄用。

### GPT-Realtime-2、Translate、Whisper（OpenAI）- 2026 年 5 月新品

| 屬性 | 數值 |
|-----------|-------|
| 能力 | 具備 GPT-5 級推理的即時語音 |
| Translate 涵蓋範圍 | 70+ 種輸入 → 13 種輸出語言 |
| 定價 | 每 1M 音訊 token $32 / $64（輸入/輸出） |
| 發布 | 2026 年 5 月 7 日 |

**最適合：** 即時語音代理、多語言翻譯、語音優先產品。Realtime API Beta 已於 2026 年 5 月 12 日移除，Realtime-2 是受支援的路徑。

### Gemini 3.1 Pro（Google）

| 屬性 | 數值 |
|-----------|-------|
| 上下文視窗 | 1M tokens |
| 輸入成本 | 每 1M tokens $2.00（標準）；$4.00（200K+） |
| 輸出成本 | 每 1M tokens $12.00（標準）；$18.00（200K+） |
| 多模態 | 原生：文字、視覺、音訊、影片 |
| 亮點 | 最先進的 Google 推理；強大的代理式與編碼能力 |
| 發布 | 2026 年 2 月 |

**最適合：** 複雜推理、多模態分析、長上下文工作負載。
**考量：** 取代了 Gemini 3 Pro Preview。Gemini 2.5 Pro/Flash 於 2026 年 6 月棄用。

### Gemini 3.1 Flash（Google）

| 屬性 | 數值 |
|-----------|-------|
| 上下文視窗 | 1M tokens |
| 輸入成本 | 每 1M tokens $0.10 |
| 輸出成本 | 每 1M tokens $3.00 |
| 多模態 | 原生：文字、視覺、音訊、影片 |
| 亮點 | 最快的 Google 模型；高流量的最佳價格/效能 |
| 發布 | 2026 年 3 月 |

**最適合：** 即時多模態應用、高流量管線、長上下文 RAG。

### Gemini 3.2 Flash（Google）- 2026 年 5 月新品

| 屬性 | 數值 |
|-----------|-------|
| 狀態 | 於 2026 年 5 月 5 日在 iOS Gemini 應用程式與 Google AI Studio 低調推出（尚無正式公告） |
| 發布 | 2026 年 5 月 5 日 |

**最適合：** 高流量工作負載中 3.1 Flash 的可能接替者。請視為預覽，定價與完整能力揭露待官方發布。

### Gemini Deep Research / Deep Research Max（Google）- 2026 年 5 月新品

| 屬性 | 數值 |
|-----------|-------|
| 建構於 | Gemini 3.1 Pro |
| 能力 | MCP 支援；原生圖表/資訊圖生成；延展的測試時運算；非同步背景工作流程 |
| 發布 | 2026 年 4 月 21 日 |

**最適合：** 研究代理、文件綜整、長時間執行的非同步工作流程。MCP 支援使其成為 Google 首個具備一流工具整合的研究代理產品。

### Gemini Robotics-ER 1.6（Google DeepMind）- 2026 年 5 月新品

| 屬性 | 數值 |
|-----------|-------|
| 領域 | 實體機器人、具身推理 |
| 新能力 | 讀取儀表/視鏡 |
| 部署 | Boston Dynamics Spot |
| 發布 | 2026 年 4 月 14 日 |

**最適合：** 需要視覺語言接地以執行實體動作的機器人應用。透過 Gemini API 與 AI Studio 提供。

### Grok 4（xAI）

| 屬性 | 數值 |
|-----------|-------|
| 上下文視窗 | 256K tokens |
| 輸入成本 | 每 1M tokens $3.00 |
| 輸出成本 | 每 1M tokens $15.00 |
| 亮點 | 原生工具使用與即時搜尋；具競爭力的推理 |
| 發布 | 2025 年 7 月（Grok 4.20 beta：2026 年 2 月） |

**最適合：** 即時網路研究、重推理任務、即時 X/網路整合。
**考量：** Grok 4.1 Fast 以 $0.20/$0.50 提供高流量使用。

### 模型比較：前沿等級（2026 年 6 月）

| 模型 | 推理 | 編碼 | 上下文 | 代理式 | 成本 |
|-------|-----------|--------|---------|---------|------|
| Claude Fable 5 | ★★★★★ | ★★★★★ | ★★★★★ | ★★★★★ | $$$$$ |
| Claude Mythos 5（受限） | ★★★★★ | ★★★★★ | ★★★★★ | ★★★★★ | $$$$$ |
| Claude Opus 4.8 | ★★★★★ | ★★★★★ | ★★★★★ | ★★★★★ | $$$$ |
| Claude Opus 4.7 | ★★★★★ | ★★★★★ | ★★★★★ | ★★★★★ | $$$$ |
| GPT-5.5 | ★★★★★ | ★★★★★ | ★★★★★ | ★★★★★ | $$$$ |
| Claude Opus 4.6 | ★★★★★ | ★★★★★ | ★★★★★ | ★★★★★ | $$$$ |
| GPT-5.4 | ★★★★★ | ★★★★★ | ★★★★ | ★★★★★ | $$$ |
| Claude Sonnet 4.6 | ★★★★★ | ★★★★★ | ★★★★★ | ★★★★★ | $$$ |
| Gemini 3.1 Pro | ★★★★★ | ★★★★ | ★★★★★ | ★★★★ | $$ |
| Grok 4 | ★★★★ | ★★★★ | ★★★★ | ★★★★ | $$$ |
| GPT-5.4-mini | ★★★★ | ★★★★ | ★★★★ | ★★★ | $ |
| Gemini 3.1 Flash | ★★★ | ★★★ | ★★★★★ | ★★★ | $ |
| GPT-5.5 Instant | ★★★★ | ★★★★ | ★★★★ | ★★★★ | $$ |

### 生產環境傳承與成熟度

雖然前沿模型在基準測試上領先，許多企業系統仍仰賴 **久經考驗** 的模型：

| 模型家族 | 投入生產時間 | 成熟度說明 |
|--------------|------------------|---------------|
| **GPT-4o** | 2024 年 5 月 | 最成熟的生態系；最低的延遲變異；最高的速率限制。 |
| **Claude 3.5 Sonnet / 3.7 Sonnet** | 2024 年 6 月 | 工具使用可靠度與結構化輸出的黃金標準。 |
| **Gemini 2.5 Pro** | 2025 年 3 月 | 已於大規模驗證；穩定的長上下文。將於 2026 年 6 月棄用，由 3.x 取代。 |
| **o1 / o3** | 2024 年 9 月 | 對推理模型的失效模式有充分理解；o3 取代了 o1。 |

**為何留在「較舊」的前沿模型上？**
1. **一致性**：新模型有「發布視窗」的延遲尖峰與行為變化。
2. **成本效益**：上一代在新版發布後往往便宜 50-80%。
3. **防護機制調校**：安全與審核層更為精煉。

---

## 開源模型 {#open-source-models}

### Llama 4 家族（Meta）-- 2026 年 4 月新品

| 模型 | 參數量 | 上下文 | 架構 | 備註 |
|-------|------------|---------|--------------|-------|
| Llama 4 Scout | 17B 啟用 / 16 個專家（MoE） | 10M | 稀疏 MoE | 業界領先的 10M 上下文；可放進單張 H100；勝過 Gemma 3、Gemini 2.0 Flash-Lite |
| Llama 4 Maverick | 17B 啟用 / 128 個專家（MoE） | 1M | 稀疏 MoE | 勝過 GPT-4o 與 Gemini 2.0 Flash；以一半的啟用參數與 DeepSeek V3 相當 |
| Llama 4 Behemoth | 約 288B 啟用（估計） | - | 密集 MoE | 仍在訓練；在 STEM 基準測試上勝過 GPT-4.5、Gemini 2.0 Pro |

**優勢：**
- 首個採用 Mixture-of-Experts 架構的 Llama 世代
- 從底層起即原生多模態（文字、影像、影片輸入）
- 在 Hugging Face 上開放權重；透過 WhatsApp、Messenger、Instagram 上的 Meta AI 提供
- Scout 的 10M token 上下文視窗在開放模型中為業界領先

### Llama 3.x 家族（Meta）-- 上一代

| 模型 | 參數量 | 上下文 | 授權 | 備註 |
|-------|------------|---------|---------|-------|
| Llama 3.3 70B | 70B | 128K | Llama 3.3 | 仍廣泛部署；強力的通用模型 |
| Llama 3.1 405B | 405B | 128K | Llama 3.1 | 最大的密集 Meta 模型；正被 Llama 4 取代 |

**備註：** Llama 3.x 在生產環境中仍廣泛使用，但拜 MoE 之賜，Llama 4 Scout/Maverick 以更低的啟用參數量提供更優異的效能。

### DeepSeek 家族

| 模型 | 參數量 | 上下文 | 狀態 | 備註 |
|-------|------------|---------|--------|-------|
| **DeepSeek V4 Pro** | 1.6T 總計 / 49B 啟用（MoE） | 1M | 一般可用 | 2026 年 4 月 24 日預覽。在 1M token 下使用 V3.2 約 27% 的運算 / 10% 的記憶體。SWE-bench Verified 80.6%。NIST CAISI 評估（2026 年 5 月）將其定位為落後美國前沿約 8 個月（Elo 約 800）。在 Hugging Face 上開放權重。**API：每 1M 輸入/輸出 $0.435 / $0.87（75% 折扣於 2026 年 5 月 22 日永久化，6 月 1 日生效）。** 快取命中輸入 $0.003625/M。 |
| **DeepSeek V4 Flash** | 284B 總計 / 13B 啟用（MoE） | 1M | 一般可用 | 面向高吞吐量工作負載的較小啟用變體。**API：每 1M $0.14 / $0.28（快取命中 $0.0028/M）。** 截至 2026 年 5 月最便宜的前沿級 1M 上下文 API。 |
| DeepSeek-V3.2 | 671B（MoE） | 128K | 前沿 | 通用；98% 快取命中折扣（基礎每 1M $0.28/$0.42）。新建專案大多已由 V4 Flash 取代。 |
| DeepSeek-V3 | 671B（MoE，37B 啟用） | 128K | 前沿 | 以訓練成本的一小部分達到 GPT-4o 水準；開放權重。 |
| DeepSeek-R1 | 671B（MoE） | 128K | 推理 | 在數學/程式碼上匹配 o1；首個開源推理模型。 |
| DeepSeek-R1-Distill | 7B–70B | - | 推理 | 蒸餾至較小的模型；具成本效益的推理。 |

**2026 年 5 月關鍵脈絡**：DeepSeek V4 Pro（4 月 24 日發布，其 75% 促銷折扣於 5 月 22 日永久化）以成本的一小部分，在多項基準測試上縮小了與美國前沿模型的差距。在每 1M $0.435 / $0.87 下，V4 Pro 在可相比的任務上比 Claude Opus 4.7（$5 / $25）約便宜 10 倍，比 GPT-5.5（$5 / $30）便宜 5-10 倍。V4 Flash 將底價進一步壓低至每 1M $0.14 / $0.28，並具備相同的 1M 上下文視窗。兩者的 98% 快取命中折扣，使 V4 成為提示對快取友善的高流量 RAG 與分類工作負載的主導選擇。據報導，DeepSeek R2（R1 的推理接班者）因 Huawei Ascend 訓練挑戰而持續延後。

### Moonshot Kimi 家族 - 2026 年 5 月新品

| 模型 | 參數量 | 上下文 | 備註 |
|-------|------------|---------|-------|
| **Kimi K2.6** | 1T 總計 / 32B 啟用（MoE） | - | 2026 年 4 月 20 日發布。Modified MIT 授權。原生影片輸入；Agent Swarm 可擴展至 300 個子代理與 4,000 個協調步驟。在 SWE-Bench Pro 上與 GPT-5.5 打平（58.6%）；SWE-bench Verified 約 80.2%。 |
| **Kimi K2.7 Code** | 1T 總計 / 32B 啟用（MoE） | 256K | 2026 年 6 月 12 日新品。在 K2.6 上以編碼為重心建構（Modified MIT），配有 MoonViT 視覺編碼器。據回報在 Moonshot 自家的 Kimi Code Bench v2 上比 K2.6 高約 +21.8%，且思考 token 約少 30%（廠商基準測試）。API 約每 1M $0.95 / $4.00。 |
| Kimi K2-Thinking-0905 | - | - | 首個在 AIME 2025 上達到 100% 的模型（推理變體）。 |

**最適合：** 長週期代理工作負載、影片理解、作為閉源前沿替代方案的開放權重代理堆疊。

### Alibaba Qwen 3.x 家族 - 2026 年 5 月新品

| 模型 | 參數量 | 授權 | 備註 |
|-------|------------|---------|-------|
| **Qwen 3.6 Max-Preview** | 約 1T MoE | 商業預覽 | 約 2026 年 4 月 20–27 日發布。262K 上下文。依 Alibaba 在六項編碼基準測試上居首。 |
| **Qwen 3.6-Plus** | - | - | 2026 年 4 月 2 日發布。強化編碼。 |
| **Qwen 3.6-35B-A3B** | 35B / 3B 啟用 MoE | Apache 2.0 | 2026 年 4 月 16 日發布。開放權重主力。 |
| Qwen2.5-Coder-32B | 32B | Apache 2.0 | 上一代開放編碼領先者。 |
| Qwen2.5-72B | 72B | Apache 2.0 | 上一代多語言領先者。 |
| Qwen2.5-7B | 7B | Apache 2.0 | 高效的自架選項。 |

### Mistral 家族

| 模型 | 參數量 | 上下文 | 備註 |
|-------|------------|---------|-------|
| **Mistral Medium 3.5** | 128B 密集 | 256K | 2026 年 5 月新品。2026 年 4 月 29 日發布。將 Magistral（推理）+ Pixtral（視覺）+ Devstral 2（編碼）併入單一模型。在 SWE-Bench Verified 上 77.6%。每 M 輸入 token $1.50。 |
| **Voxtral TTS** | 4B 開放權重 | 串流 | 2026 年 5 月新品（3 月 23 日發布，CC BY-NC 4.0）。70ms 延遲、9 種語言、3 秒語音複製。 |
| Mistral Large 3 | 675B（MoE，41B 啟用） | 256K | 稀疏 MoE；與最佳開放權重模型相當；在 LMArena 上為 OSS 非推理類第 2 名。 |
| Mistral Small 4 | - | 256K | 混合 instruct/推理/編碼；2026 年 3 月發布。 |
| Mistral 3（14B/8B/3B） | 3B–14B | - | 統一家族：多語言、多模態、Apache 2.0。 |
| Mixtral 8x22B | 141B（MoE） | - | 上一代；對吞吐量而言仍可用。 |

### Google Gemma 家族 - 2026 年 5 月新品

| 模型 | 參數量 | 上下文 | 授權 | 備註 |
|-------|------------|---------|---------|-------|
| **Gemma 4（31B 密集）** | 31B | 256K | Apache 2.0 | 2026 年 4 月 2 日發布。140+ 種語言；原生視覺/音訊；function calling。 |
| **Gemma 4（26B-A4B MoE）** | 26B / 4B 啟用 | 256K | Apache 2.0 | 稀疏 MoE 變體。 |
| **Gemma 4 E4B** | 8B | 256K | Apache 2.0 | 適合邊緣。 |
| **Gemma 4 E2B** | 5.1B / 2.3B 啟用 | 256K | Apache 2.0 | 最小變體；行動/嵌入式。 |
| **DiffusionGemma（26B-A4B MoE）** | 26B / 約 4B 啟用 | 256K | Apache 2.0 | 2026 年 6 月 10 日新品。Google DeepMind 首款開放權重的文字擴散模型；以平行方式對多個 token 區塊去噪，達成約 4 倍更快的生成速度（單張 H100 上 1000+ tokens/秒）。品質低於標準 Gemma 4；瞄準低延遲與行內編輯。 |

### Zhipu / Z.ai GLM 家族 - 2026 年 6 月新品

| 模型 | 參數量 | 上下文 | 授權 | 備註 |
|-------|------------|---------|---------|-------|
| **GLM-5.2** | 約 753B 總計 / 約 40B 啟用（MoE） | 1M | MIT | 2026 年 6 月 13 日提供編碼方案存取；6 月 16 至 17 日開放權重。專為長週期代理式編碼與工具使用打造。回報 SWE-Bench Pro 62.1（在該基準測試上領先 GPT-5.5 的 58.6），長週期編碼分數接近閉源前沿；數據為廠商回報。API 約每 1M $1.40 / $4.40；權重在 Hugging Face 上。 |

**最適合：** 看重 1M 上下文與寬鬆授權的開放權重代理式編碼與長週期工具使用。請在獨立排行榜上查證基準測試宣稱。

### Meta Muse Spark（閉權重）- 2026 年 5 月策略轉向

| 屬性 | 數值 |
|-----------|-------|
| 授權 | **閉權重** - Meta Superintelligence Labs 的首款專有模型 |
| 能力 | 具備 Instant / Thinking / Contemplating 模式的多模態推理 |
| 發布 | 2026 年 4 月 8 日 |

**策略意義：** Meta 自最初 Llama 時代以來的首款非開放模型。這顯示前沿品質的工作可能需要一個閉源開發的回饋迴圈。Llama 4 Behemoth 的發布同時因能力疑慮暫緩至 2026 年秋季。開放對閉源的平衡現在呈雙層：閉源前沿領先 6–12 個月；開放權重則透過蒸餾、RL 與生態系迭代迎頭趕上。

---

## 專用模型 {#specialized-models}

### 編碼精熟度（2026 年 6 月）

| 模型 | 專長 | 為何勝出 |
|-------|----------------|-------------|
| **Claude Fable 5** | 能力上限 | Mythos 級編碼現已一般可用；依 Anthropic 在 Cognition 的 FrontierCode 上取得最高前沿分數，並在 CursorBench 上達到最先進水準；價格為 Opus 4.8 的 2 倍 |
| **GPT-5.5** | 單次編碼領先者（已公布） | SWE-bench Verified 88.7%；Terminal-Bench 2.1 78.2% |
| **Claude Opus 4.8** | 長時間執行的代理式編碼 | SWE-bench Verified 88.6%；SWE-Bench Pro 69.2%；在 Claude Code 中以平行子代理執行 Dynamic Workflows |
| **Claude Opus 4.7** | 前代旗艦編碼 | SWE-bench Verified 87.6%；SWE-Bench Pro 64.3% |
| **Claude Sonnet 4.6** | 主力編碼 | 以更低成本驅動 Claude Code；1M 上下文 |
| **Llama 4 Maverick** | 開源編碼 | 開放權重；在編碼基準測試上具競爭力 |
| **Qwen 3.6 Coder / Qwen2.5-Coder-32B** | 自架編碼 | 自架 IDE 的最佳性價比 |
| **DeepSeek V4 Pro / R1-Distill-70B** | 開放推理 + 程式碼 | 70B 級的最佳開放推理；V4 Pro 為開放權重 1.6T/49B 啟用 MoE |
| **Z.ai GLM-5.2** | 開放代理式編碼 | 2026 年 6 月；約 753B / 40B 啟用 MoE，1M 上下文，MIT；回報 SWE-Bench Pro 62.1 在該基準測試上領先 GPT-5.5（廠商回報）；約每 1M $1.40 / $4.40 |
| **Kimi K2.7 Code** | 開放長週期編碼 | 2026 年 6 月；1T / 32B 啟用 MoE，Modified MIT；從 K2.6 調校以更少的思考 token 處理軟體工作 |
| **Cohere North Mini Code 1.0** | 開放輕量編碼 | 2026 年 6 月；單張 H100 上的 30B / 3B 啟用 MoE，Apache 2.0；Cohere 首款開放編碼模型 |

### 推理與數學

| 模型 | 方法 | 最適合 |
|-------|----------|----------|
| **Claude Fable 5** | 在 Mythos 能力等級上始終開啟的自適應思考 | 能力上限勝過成本的最艱難推理問題 |
| **Claude Opus 4.8（thinking）** | 含平行子代理的自適應思考 | 軟體規劃、程式庫規模工作、代理式推理 |
| **GPT-5.5 reasoning** | 最大運算量推理 | 競賽數學（Instant 上 AIME 2025 81.2%）、ARC-AGI-2 85.0% 領先者 |
| **Gemini 3.1 Pro Deep Think** | 持續的思維鏈 | 科學推理、GPQA Diamond 領先者 |
| **DeepSeek-R1** | 基於 RL 的思考 | 開源邏輯推論、具競爭力的數學 |
| **Grok 4.3（DeepSearch）** | 以網路接地的推理 | 需要即時資訊的研究任務 |

### 長上下文（1M+）

| 模型 | 視窗 | 回想效能 |
|-------|--------|-------------------|
| **Llama 4 Scout** | 10M | 業界領先的開放權重上下文視窗 |
| **Gemini 3.1 Pro / Flash** | 1M | 1M 上下文的最佳品質；已於大規模驗證 |
| **Claude Fable 5** | 1M | Anthropic 回報在長工作階段中以持久記憶提升了長上下文效能 |
| **Claude Opus 4.8 / 4.7 / Sonnet 4.6** | 1M | 整個 1M 皆為標準定價；可靠的回想 |
| **Llama 4 Maverick** | 1M | 具 MoE 效率的開放權重 1M 上下文 |

---

## 嵌入模型 {#embedding-models}

### API 嵌入模型（2026 年 5 月）

| 模型 | 維度 | 最大 Token | MTEB 分數 | 每 1M 成本 |
|-------|------------|------------|------------|---------|
| OpenAI text-embedding-3-large | 3072 | 8191 | 64.6 | $0.13 |
| OpenAI text-embedding-3-small | 1536 | 8191 | 62.3 | $0.02 |
| Voyage-3 | 1024 | 32000 | 67.8 | $0.06 |
| Cohere embed-v3 | 1024 | 512 | 66.4 | $0.10 |
| Google text-embedding-004 | 768 | 2048 | 66.1 | $0.025 |

### 開源嵌入模型

| 模型 | 維度 | 最大 Token | MTEB | 備註 |
|-------|------------|------------|------|-------|
| BGE-large-en-v1.5 | 1024 | 512 | 63.9 | 指令調校 |
| E5-mistral-7b-instruct | 4096 | 32768 | 66.6 | 配合指令時表現強 |
| Nomic-embed-text-v1.5 | 768 | 8192 | 62.3 | 長上下文、開放 |
| GTE-Qwen2-7B | 3584 | 32K | 72.1 | 最先進的開放嵌入 |

### 嵌入選型指南

| 需求 | 推薦 | 原因 |
|-------------|-------------|-----|
| 最佳品質 | Voyage-3 或 text-embedding-3-large | 最高 MTEB |
| 具成本效益 | text-embedding-3-small | 每 1M $0.02 |
| 自架 | GTE-Qwen2-7B | 最佳開放 MTEB |
| 長文件 | Nomic 或 Voyage-3 | 8K+ 上下文 |
| 多語言 | Cohere embed-v3 | 為多語言打造 |

---

## 模型選型框架

### 決策樹

```mermaid
flowchart TD
    Root{"你的主要限制是什麼？"}

    Root -->|"成本"| Cost["使用較小的模型，<br/>考慮開源"]
    Root -->|"品質 + 推理"| Quality["使用前沿模型"]
    Root -->|"延遲"| Latency["使用快速模型"]
    Root -->|"自架"| SelfHost["使用開放模型"]
    Root -->|"隱私"| Privacy["自架或使用地端"]

    Cost --> CostA["對成本非常敏感：<br/>DeepSeek V4 Flash、GPT-5.5-mini、<br/>Claude Haiku 4.5、Gemini 3.1 Flash"]
    Cost --> CostB["中等預算：<br/>Claude Sonnet 4.6、GPT-5.5 Instant、<br/>DeepSeek V4 Pro"]

    Quality --> QualityA["最高推理：<br/>Claude Fable 5、Claude Opus 4.8 (thinking)、<br/>GPT-5.5 reasoning、Gemini 3.1 Pro Deep Think"]
    Quality --> QualityB["編碼 + 推理：<br/>搭配 Dynamic Workflows 的 Claude Opus 4.8、<br/>Claude Sonnet 4.6 (Extended Thinking)、GPT-5.5"]

    Latency --> LatencyA["<100ms 回應：<br/>Gemini 3.1 Flash、GPT-5.5-mini"]
    Latency --> LatencyB["<500ms 回應：<br/>Claude Haiku 4.5、Claude Opus 4.8 快速模式、<br/>Grok 4.1 Fast"]

    SelfHost --> SelfHostA["最大能力：<br/>Llama 4 Maverick、DeepSeek-V3"]
    SelfHost --> SelfHostB["良好平衡：<br/>Llama 4 Scout、Llama 3.3 70B、Qwen2.5-72B"]
    SelfHost --> SelfHostC["邊緣/行動：<br/>Mistral 3 3B、Phi-4"]

    Privacy --> PrivacyA["選擇具備適當授權<br/>的開放模型"]
```

### 語意路由

靜態決策樹正被 **語意路由器（Semantic Routers）** 取代：
- **運作方式**：一個小而快的嵌入模型將查詢向量化。若它匹配某個「已知簡單」的叢集，就路由到便宜的模型（Gemini 3.1 Flash、DeepSeek V4 Flash、Claude Haiku 4.5）。若它命中某個「代理式/邏輯」叢集，就路由到 Claude Opus 4.8 或帶推理的 GPT-5.5。
- **效益**：在無硬編碼規則的情況下自動化成本最佳化。
- **實作**：如 `semantic-router`（Python）等工具，或自訂的 Weaviate/Pinecone 分類器。

---

## 主權 AI 與資料落地 {#sovereign-ai-and-data-residency}

**2026 年的法規現實：**
企業必須遵循 GDPR（歐盟）、DPDPA（印度）、Saudi Arabia PDPL，以及各產業規範。「主權 AI」現在已是一個產品類別。

| 解決方案 | 供應商 | 使用情境 |
|----------|----------|----------|
| **Azure Government/Sovereign** | Microsoft | 40+ 地區的專屬基礎設施；獲核准用於 US Gov/EU NIS2 |
| **AWS Sovereign Cloud** | Amazon | 實體隔離的 VPC；符合 GDPR 的歐盟地區 |
| **Google Distributed Cloud** | Google | 氣隙隔離的地端 Gemini 部署 |
| **Private Llama 4 / 3.3** | Meta（自架） | 最大的資料主權；開放權重（Llama 4 MoE 或 3.3 密集） |
| **DeepSeek（自架）** | DeepSeek（開放） | 開放權重；無資料離開你的基礎設施 |
| **Mistral Large 3（自架）** | Mistral（Apache 2.0） | 675B MoE；開放權重；強力多語言 |

**取捨**：主權雲相較標準全球地區帶有 **20-30% 的溢價**，但對金融與政府而言是必要的。

### 大規模成本比較（2026 年 5 月）

假設每天 1M 請求，1K 輸入 + 500 輸出 token：

| 模型 | 每日輸入成本 | 每日輸出成本 | 每月總計 |
|-------|----------------|-----------------|-------------|
| Claude Sonnet 4.6 | $3,000 | $7,500 | $315,000 |
| GPT-5.4 | $2,500 | $7,500 | $300,000 |
| Gemini 3.1 Pro | $2,000 | $6,000 | $240,000 |
| GPT-5.4-mini | $750 | $2,250 | $90,000 |
| Gemini 3.1 Flash | $100 | $1,500 | $48,000 |
| 自架 Llama 4 Scout* | - | - | 約 $15,000 |
| 自架 Llama 3.3 70B* | - | - | 約 $50,000 |

*自架 Llama 4 Scout 可放進單張 H100；Llama 3.3 70B 假設使用 4 張 H100 GPU

---

## 能力比較 {#capability-comparison}

### 基準測試效能（2026 年 5 月）

| 模型 | MMLU | HumanEval | SWE-bench Verified | 備註 |
|-------|------|-----------|--------------------|-------|
| **Claude Opus 4.6** | - | - | - | 在推理與編碼上皆為頂尖；具體分數請查最新 |
| **GPT-5.4** | - | - | - | 相較 GPT-5.2 減少 33% 事實錯誤；強力編碼 + 代理式 |
| **Claude Sonnet 4.6** | - | - | - | 在許多任務上逼近 Opus 級 |
| **Gemini 3.1 Pro** | - | - | - | 最先進的 Google 推理 |
| **Grok 4** | - | - | - | 具競爭力的推理；即時網路整合 |
| **Llama 4 Maverick** | - | - | - | 在已回報的基準測試上勝過 GPT-4o、Gemini 2.0 Flash |
| **DeepSeek-R1** | 90.8 | 92.6 | 49.2% | 首個開源推理模型；數學/程式碼強 |

*來源：各自的技術報告與 LMSYS Chatbot Arena / LMArena，2026 年 4 月。最新模型（Opus 4.6、GPT-5.4、Gemini 3.1）的基準測試分數變動快速，請務必對照當前的排行榜查證。*

### 任務專屬建議（2026 年 5 月）

| 任務 | 推薦模型 | 原因 |
|------|--------------------|-----|
| **自主編碼代理** | Claude Sonnet 4.6 / Opus 4.6 | 驅動 Claude Code；1M 上下文；頂尖工具可靠度 |
| **複雜推理** | GPT-5.4 Pro、Claude Opus 4.6（thinking）、DeepSeek-R1 | 最強推理能力 |
| **代理式 Computer Use** | GPT-5.4 | 首個具備原生 computer-use 能力的通用模型 |
| **高流量 API** | Gemini 3.1 Flash、GPT-5.4-mini | 同類中每 token 成本最低 |
| **長上下文 RAG** | Gemini 3.1 Pro/Flash（1M）、Claude Sonnet 4.6（1M） | 已驗證的長距離回想 |
| **超長上下文** | Llama 4 Scout（10M） | 業界領先的 10M 上下文；開放權重 |
| **多模態即時** | Gemini 3.1 Flash | 原生即時音訊/影片/文字 |
| **私有生產環境** | Llama 4 Maverick、Llama 3.3 70B、Qwen2.5-72B | 高能力且本地掌控 |
| **開源編碼** | Llama 4 Maverick、Qwen2.5-Coder-32B | 開放權重、強力編碼基準測試 |
| **創意/聊天** | GPT-5.4 | 強力的對話品質與指令遵循 |

---

## 面試問題 {#interview-questions}

### 問：你會如何為一個生產環境 RAG 系統選擇模型？

**強答案：**
我會跨以下面向評估：

**1. 品質需求：**
- 在實際領域的代表性查詢上測試
- 衡量答案正確性、幻覺率、引用準確度

**2. 成本分析：**
```
每月成本 = 每天請求數 × 30 × 平均_token × 費率
```
務必為前 2-3 名候選計算。

**3. 延遲需求：**
- 若需要 <200ms TTFT：Gemini 3.1 Flash、Claude Haiku 4.5、GPT-5.4-mini
- 若品質至上：以 Claude Opus 4.6 或 GPT-5.4 接受 2-3 秒

**4. 營運需求：**
- 自架：Llama 4 Scout/Maverick、DeepSeek-V3
- 合規 / 資料落地：Azure Sovereign 或自架

**5. 實務選型：**
- 以 Claude Sonnet 4.6 或 GPT-5.4 開始做原型
- 為 80% 的查詢 A/B 測試 Gemini 3.1 Flash（成本）
- 透過語意路由將困難查詢保留給前沿模型

### 問：請說明專有與開源模型之間的取捨。

**強答案：**
| 因素 | 專有（OpenAI、Anthropic） | 開源（Llama、DeepSeek） |
|--------|--------------------------------|-----------------------------|
| 品質 | 普遍較高（略高） | 快速追趕中 |
| 成本 | 按 token 計價 | 運算 + 營運 |
| 掌控 | 有限 | 完全 |
| 隱私 | 資料送往供應商 | 留在地端 |
| 更新 | 自動 | 手動 |
| 客製化 | 有限的微調 | 完全微調 |
| 營運負擔 | 無 | 可觀 |

**關鍵洞見（2026）**：DeepSeek-V3/R1 以及現在的 Llama 4 改變了這場對話，開放模型在許多基準測試上匹配或勝過 GPT-4o。隨著 Llama 4 Maverick 以一半的啟用參數在推理上匹配 DeepSeek V3，差距比以往更窄。

### 問：GPT-5.4 Pro 與 Claude Opus 4.6 的延展思考有何不同？

**強答案：**
兩者都使用內部思維鏈，但機制不同：

- **GPT-5.4 Pro**：OpenAI 的最大運算量推理等級（每 1M tokens $30/$180）。為推理配置高運算量。內部思考不對外揭露。為 o3 產品線的接班者。
- **Claude Opus 4.6 自適應思考**：在獨立的 `<thinking>` 區塊中回傳思考 token。可設定 `budget_tokens`。你可檢視推理鏈以利除錯。整個 1M 上下文，128K 最大輸出。

**生產環境選擇**：在除錯與建立信任方面，Claude 可見的思考更為透明。在數學/競賽任務上追求最大原始推理能力時，GPT-5.4 Pro 領先。追求具成本效益的推理時，Claude Sonnet 4.6 或 GPT-5.4-mini 是強力選擇。

---

## 參考資料 {#references}

- Anthropic: https://platform.claude.com/docs/en/about-claude/models/overview
- OpenAI Platform: https://developers.openai.com/api/docs/models
- Google AI: https://ai.google.dev/gemini-api/docs/models
- Meta Llama: https://www.llama.com/
- DeepSeek: https://api-docs.deepseek.com/
- xAI Grok: https://docs.x.ai/developers/models
- Mistral AI: https://docs.mistral.ai/models/
- LMArena Leaderboard: https://lmarena.ai/
- Hugging Face Open LLM Leaderboard: https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard

---

*下一篇：[能力評估](02-capability-assessment.md)*
