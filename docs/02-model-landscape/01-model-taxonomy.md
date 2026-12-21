# Model Taxonomy

This chapter provides a comprehensive guide to the model landscape as of **June 2026**, covering model families, capabilities, and selection criteria for production systems.

> **Last verified: December 21, 2026.** The model landscape evolves rapidly. Always cross-check with provider pricing pages and release notes.
>
> **Late December 2026 update (verified December 21, 2026):** Mistral shipped the first two models in a new **Mistral 5** family, **Mistral 5 Flash** and **Mistral 5 Nano**, on December 17, 2026, as an open-weight preview co-developed with Nvidia. Both are Mixture-of-Experts models with a 1M-token context window (Flash: 422B total / 24B active parameters; Nano: 95B total, with active-parameter figures varying by outlet between 6.7B and 7B). Multiple trackers report pricing of $0.21 / $0.60 per 1M tokens for Flash and $0.105 / $0.30 for Nano (cached input $0.025 and $0.0125 respectively), under a new Mistral Ecosystem Open-Weight 5 license that gates large-scale commercial hosting (sources disagree on whether the threshold is a flat $1B in annual revenue or left unspecified). Artificial Analysis's Intelligence Index reportedly scores Flash at 40, the top open-weight model outside China on that index, versus 26 for Mistral's own Large 4 covered below. Separately, DeepSeek shipped **DeepSeek-V4.1-Flash-1214** (December 14, 2026), a post-training refresh of the October V4.1-Flash-1017 covered below, served as `deepseek-flash` with unchanged pricing and API access; third-party coverage reports it was trained jointly on Nvidia GPUs and Huawei Ascend 950DT chips, adds parallel tool calls and stronger long-horizon computer use, and scores 48.1% on one internal agentic benchmark (up from 41.5% for the prior checkpoint, DeepSeek's own figures). Sources disagree on whether open weights shipped alongside this update, so treat that detail as unconfirmed pending a Hugging Face listing this sandbox could not reach directly. Sources: [TechCrunch: Mistral takes aim at China's open AI dominance with two new models](https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/), [SiliconANGLE: Mistral announces Nano and Flash, the first two Mistral 5 AI family models](https://siliconangle.com/2026/12/17/mistral-announces-nano-and-flash-the-first-two-mistral-5-ai-family-models/), [Crypto Briefing: Mistral 5 Flash tops open models outside China](https://cryptobriefing.com/mistral-5-flash-tops-open-models-outside-china/), [TestingCatalog: DeepSeek releases V4.1-Flash-1214 with better computer use](https://www.testingcatalog.com/deepseek-releases-v4-1-flash-1214-with-better-computer-use/), [TechNode: DeepSeek updates V4.1-Flash, trained jointly on Nvidia and Huawei Ascend chips](https://technode.com/2026/12/15/deepseek-updates-v4-1-flash-trained-jointly-on-nvidia-and-huawei-ascend-chips).
>
> **Correction (verified December 21, 2026): Gemini 4 has in fact been shipping since early October, not "unreleased" as this page's entries from November 9 through December 14 state.** A broader re-check this week turned up Google's own blog posts plus consistent reporting across many independent outlets that this sandbox's earlier, more restrictive searches had missed: **Gemini 4 Argon** was announced September 30, 2026 for Fairwind Program cyber-defense partners and reached general availability on the paid Gemini API October 13, 2026 ($2.00 / $10.00 per 1M tokens introductory, doubling to $4.00 / $20.00 on December 1 as scheduled). **Gemini 4 Carbon**, the hardest-task tier, followed with a restricted cyber-defender rollout announced October 28 and wider paid-API access reported around November 10. **Gemini 4 Neon**, a mid-tier model Google positions between Carbon and a faster Hydrogen tier, launched November 18, 2026 (1M context, $3.00 / $15.00 per 1M, a claimed 32% lower cost per task than Carbon at default effort) and has since replaced Argon in the Gemini app's model picker. Every prior sweep that checked this (recorded in the entries below, November 9 through December 14) found this sandbox's network allowlist blocking Google's own domains and treated the single secondary-outlet claims it could reach as uncorroborated; this week's wider check instead found the same facts independently confirmed by many trackers, so the "Gemini 4 remains unreleased" language in those entries should be read as superseded. This page follows a no-rewrite convention for historical entries, so they are left as originally written below; readers should treat Gemini 4 (Carbon / Argon / Neon / Hydrogen) as Google's current frontier line, not the Gemini 3.1 Pro listed in the June 2026 launch-era tables further down this chapter. Other labs checked this week (Anthropic, OpenAI, Meta, Moonshot, Alibaba/Qwen, xAI, Z.ai, Cohere): nothing else cleared the sourcing bar in the past 7-10 days; Anthropic's news this week was policy and product, not a new model (a joint Claude/Codex/Meta scam-network takedown disclosed December 15, a Sydney data-center lease, and a Claude Partner Network reseller launch in Japan and Korea). This sandbox's network allowlist again blocked direct access to mistral.ai, huggingface.co, blog.google, artificialanalysis.ai, and every other secondary-tracker domain cited above and below, with only anthropic.com and platform.claude.com resolving, so all figures in this update rest on multiple independent secondary outlets rather than a direct fetch. Sources: [Google: Introducing Gemini 4 Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/), [Digital Trends: Google says Gemini 4 Neon can hang with Claude Opus 5.5 and GPT-6.2 Sol for less](https://www.digitaltrends.com/computing/google-says-gemini-4-neon-can-hang-with-claude-opus-5-5-and-gpt-6-2-sol-for-less/), [Let's Data Science: Google DeepMind launches Gemini 4 Neon with lower cost per task](https://letsdatascience.com/news/google-deepmind-launches-gemini-4-neon-with-lower-cost-per-t-00b19126), [apidog: Gemini 4 Carbon release date and API access](https://apidog.com/blog/gemini-4-carbon-release-date/), [Propakistani: Gemini 4 Argon beats GPT-6 Astra at 40% the cost](https://propakistani.pk/2026/10/01/gemini-4-argon-beats-gpt-6-astra-at-40-the-cost/).
>
> **Mid-December 2026 update (verified December 14, 2026):** OpenAI shipped **GPT-6.3 Astra** on December 11, 2026 (`gpt-6.3-astra`), succeeding the GPT-6.2 Astra/Sol pair covered below, after CEO Sam Altman publicly acknowledged GPT-6.2's reception had been lukewarm ("please forgive us for the last model," posted to X the same day). Pricing is unchanged from GPT-6.2 Astra at $8.00 / $40.00 per 1M tokens (cached input $0.40; some trackers report a long-context tier above 272K input tokens at $16.00 input / $60.00 output), and OpenAI roughly tripled the included Astra usage for Plus, Pro, and Business/Enterprise plans versus the GPT-6.2 Astra tier at no extra charge. Per secondary coverage of OpenAI's own Preparedness Framework (not independently re-verified by this sandbox), it carries over GPT-6.2 Astra's Critical capability rating in cybersecurity. Artificial Analysis's Intelligence Index gives it a score of 63; no SWE-bench or FrontierCode figures were found in the sources checked this week. Separately, this sweep caught a release the December 7 sweep below missed: **Z.ai's GLM-5.4 pay-per-token Model API went live on December 2, 2026**, resolving the "pending an internal security assessment" note in that entry; multiple third-party trackers report pricing unchanged from GLM-5.3 at $1.40 / $4.40 per 1M tokens (cached input $0.26 per 1M), though Z.ai's own pricing page was unreachable from this sandbox, so treat the figures as third-party-sourced. Also caught this week: **Cohere released Transcribe 2 (2B parameters) and Transcribe 2 Nano (450M)** on December 7, 2026, open-weight (Apache 2.0) speech-recognition models adding word-level timestamps, automatic language detection, and a choice of verbatim or cleaned-up transcripts, at the same 14-language coverage as the March 2026 original; reported English word error rates vary by outlet (4.39% vs. 4.97%, apparently measured on different benchmark sets), both Cohere-reported pending independent reproduction. Other labs checked this week (Anthropic, Google/DeepMind, Meta, DeepSeek, Moonshot, Alibaba/Qwen, Mistral, xAI): nothing else cleared the sourcing bar in the past 7-10 days. Anthropic's own newsroom shows no new model news between December 7 and 14 (only an August Risk Report update on December 10 and joint post-quantum-cryptography posts with OpenAI on December 2, 4, and 5); Gemini 4 remains unreleased per the most recent Google DeepMind leadership statements recorded in the entries below, with no new corroborated release claim this week. This sandbox's network allowlist again blocked direct access to openai.com, x.ai, mistral.ai, ai.meta.com, qwen.ai, huggingface.co, artificialanalysis.ai, and the Fortune/CNBC/TechCrunch/Z.ai-tracker domains, with only anthropic.com and platform.claude.com resolving, so the figures above rest on multiple independent secondary outlets rather than a direct fetch. Sources: [Fortune: OpenAI launches a new flagship model, GPT-6.3 Astra](https://fortune.com/2026/12/11/openai-launches-new-frontier-model-gpt-6-3-ceo-sam-altman-says-it-is-not/), [CNBC: OpenAI announces GPT-6.3 Astra after lukewarm reception to its previous model](https://www.cnbc.com/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html), [Artificial Analysis: GPT-6.3 Astra](https://artificialanalysis.ai/models/gpt-6-3-astra), [apidog: How Much Does GLM-5.4 Cost?](https://apidog.com/blog/glm-5-4-pricing/), [TechCrunch: Cohere updates its open-source transcription model, launches a Nano version](https://techcrunch.com/2026/12/07/cohere-updates-its-open-source-transcription-model-launches-a-nano-version/).
>
> **Early December 2026 update (verified December 7, 2026):** Alibaba open-sourced **Qwen4-35B-A3B** on Hugging Face under Apache 2.0 (December 4, 2026), the first open-weight release in the Qwen4 family following the closed-weight Qwen4-Max launch covered below. It's a multimodal (text, image, video) Mixture-of-Experts model with a native 1M-token context window; parameter counts vary by source, Alibaba's own figures say 35B total / 3B active, while Artificial Analysis's provider metadata counts roughly 57B total (including embeddings and a multi-token-prediction module) with an active-parameter figure closer to 3.8B. Checkpoints ship in BF16, FP8, and GGUF with day-0 support in vLLM, SGLang, and llama.cpp. Artificial Analysis's Intelligence Index score (Xhigh effort) is 25, well above the roughly-9 median for other open-weight models in the 40B-150B range, at about $0.55 per evaluated task (versus $3.27 for Alibaba's own Qwen4-Max); the same benchmark flags it as token-hungry, averaging around 205K output tokens per task (about 160K of them reasoning tokens), nearly double the median for similarly sized open models. Separately, this sweep also turned up a release the November 23 sweep missed: **Z.ai shipped GLM-5.4** that same day (November 23, 2026), described in secondary coverage as its first "Loop Transformer" architecture, where some layers run twice to approximate the capacity of a larger model. Access at launch was Coding-Plan-only (GLM Coding Plan, ZCode, Z.ai Chat); the pay-per-token Model API remained pending an internal security assessment as of this check, with no confirmed date for open weights. Z.ai's own launch post did not disclose flagship benchmark scores, API pricing, or a parameter count, and claims of 2T-3T-parameter scale circulating in secondary coverage are unverified, so treat GLM-5.4 as a thin-sourced, access-limited release pending Z.ai's own numbers. Checked and explicitly excluded: a single AI-industry newsletter's claim that Google doubled Gemini 4 Carbon/Argon list pricing to $4.00/$20.00 per 1M tokens on December 1, which would imply a Gemini 4 release already shipped; this directly conflicts with Google DeepMind leadership's own public statements (recorded in the entries below) that Gemini 4 had no confirmed public release date as of the two prior sweeps, and no corroborating source for either a release or this pricing change was found, so it stays out pending an official source. Anthropic's own newsroom shows no new model news between November 24 and December 7 (only IPO-closing posts on November 18 and 20, and joint posts on post-quantum cryptography on December 2 and 5 with OpenAI). This sandbox's network allowlist again blocked direct access to huggingface.co, artificialanalysis.ai, openai.com, x.ai, mistral.ai, ai.meta.com, and qwen.ai, with only anthropic.com resolving, so the Qwen4-35B-A3B and GLM-5.4 figures above rest on multiple independent secondary outlets rather than a direct fetch; other labs checked this week (OpenAI, Meta, DeepSeek, Moonshot, Mistral, xAI, Cohere): nothing else cleared the sourcing bar in the past 7-10 days. Sources: [fourweekmba: Alibaba Releases Qwen4-35B-A3B, an Open Model With 3B Active](https://fourweekmba.com/ai-alibaba-releases-qwen4-35b-a3b-an-open-model-with-3b-active/), [Let's Data Science: Alibaba Qwen releases open-weight Qwen4-35B-A3B under Apache-2.0](https://letsdatascience.com/news/alibaba-qwen-releases-open-weight-qwen4-35b-a3b-under-apache-dfa38350), [Artificial Analysis: Qwen4 35B A3B](https://artificialanalysis.ai/models/qwen4-35b-a3b), [Let's Data Science: Z.ai Launches GLM-5.4, Its First Loop Transformer Flagship](https://letsdatascience.com/news/zai-launches-glm-54-its-first-loop-transformer-flagship-7b50e4c7).
>
> **Month-end November 2026 update (verified November 23, 2026):** Alibaba followed up on the Qwen4-Max-Preview noted below by fully launching **Qwen4-Max** on November 16, 2026: a 2.4T-parameter, natively multimodal (text, image, video) Mixture-of-Experts model with a roughly 1M-token context window (Artificial Analysis measured 984K in its own test harness). List pricing is $1.50 / $4.50 per 1M tokens per Alibaba Cloud's press materials, though a few trackers and regional endpoints report slightly lower figures (as low as $1.41-$1.43 / $4.24-$4.28), so check Alibaba Cloud's own pricing page before budgeting. Artificial Analysis's Intelligence Index gives it a score of 43 (Alibaba Cloud is currently its only listed API provider) at roughly $3.27 per task, a bit above Kimi K3.1 Pro's $3.68-per-task cost but below several frontier models on the same index. Breaking with Qwen's usual open-weight pattern, Qwen4-Max itself ships closed-weight at launch; Alibaba says smaller Qwen4-family models will get open weights later, with no confirmed date. Separately, OpenAI shipped **GPT-6.2 Astra** and **GPT-6.2 Sol** on November 17, 2026, succeeding the GPT-6 Sol/Luna GA covered below (multiple secondary outlets report Astra had been due in October as "GPT-6.1 Astra" but was delayed after reportedly failing OpenAI's internal safety and alignment testing, not independently confirmed by this sandbox). Pricing: Astra $8.00 / $40.00 per 1M tokens (roughly 20% below the prior Astra tier per several trackers), Sol unchanged at $2.00 / $10.00 per 1M. Benchmark figures circulating this week conflict across secondary trackers (on Cognition's FrontierCode 2.0, one tracker has Sol at 43.8% and Astra at 44.2%, under a one-point gap; Artificial Analysis's Intelligence Index gives Astra 62 and Sol 57) and this sandbox could not reach openai.com directly to check OpenAI's own figures, so treat all of the above as third-party-sourced pending confirmation. A single outlet's claim of a "Gemini 4 Neon" release on November 18 found no corroboration from Google, DeepMind, or any other outlet checked this week; Google DeepMind leadership's own public statements this week describe only limited pre-release partner access (including to cybersecurity reviewers under the US voluntary pre-release framework), with still no confirmed public release date for Gemini 4. Other labs checked this week (Meta, DeepSeek, Moonshot, Mistral, xAI, Z.ai, Cohere): nothing else cleared the sourcing bar in the past 7-10 days; this sandbox's network allowlist again blocked direct access to technode.com, alibabacloud.com, artificialanalysis.ai, and the OpenAI-coverage trackers, with only anthropic.com resolving, so the figures above rest on multiple independent secondary outlets rather than a direct fetch. Sources: [Alibaba Cloud: Alibaba Unveils Qwen4-Max](https://www.alibabacloud.com/en/press-room/alibaba-unveils-qwen4-max), [TechNode: Alibaba launches Qwen4-Max with lower API prices and a million-token context window](https://technode.com/2026/11/16/alibaba-launches-qwen4-max-with-lower-api-prices-and-a-million-token-context-window/), [Artificial Analysis: Qwen4-Max provider benchmarks](https://artificialanalysis.ai/models/qwen4-max/providers), [officechai: OpenAI Releases GPT-6.2 Astra & GPT-6.2 Sol](https://officechai.com/ai/gpt-6-2-sol-gpt-6-2-astra-benchmarks/).
>
> **Late November 2026 update (verified November 16, 2026):** Anthropic shipped **Claude Fable 5.2** and **Claude Mythos 5.2** (November 9, 2026, `claude-fable-5-2`), the same underlying model released two ways: Fable adds cybersecurity and biology safeguards and is generally available on all platforms (Claude API, AWS, Google Cloud, Microsoft Azure), while Mythos drops those specific safeguards and stays restricted to vetted organizations in Anthropic's Cyber Verification and Life Sciences Verification Programs. Pricing is $8.00 / $40.00 per 1M tokens standard, with an optional fast mode (up to 2.5x faster token generation) at $16.00 / $80.00 per 1M, both about 20% cheaper than Fable 5's June launch price ($10/$50); outputs run up to 30% faster than the 5.1 generation. Anthropic's own benchmarks (vendor-reported, safeguards on, highest effort setting) put both models a step above Claude Opus 5.5: FrontierSWE v2 69.9% (vs. 62.3% for Opus 5.5), Humanity's Last Exam with tools 74.2% (vs. 67.7%), OSWorld 2.1 89.3% (vs. 87.2%), and FrontierCode 2.0 49.1% at Xhigh effort, the highest of any released model Anthropic tested; Mythos 5.2 reportedly finds 10.2% more vulnerabilities than Opus 5.5 on Anthropic's internal CVE Rediscovery evaluation. Separately, Alibaba opened a time-boxed public preview of **Qwen4-Max-Preview** (November 11-25, 2026, UTC+8, Token Plan access only, no pay-as-you-go), its next flagship model: 1M-token context, text/image/video input, but no parameter count, benchmark scores, or open-weight date disclosed as of this check; third-party coverage reports the preview model retires automatically when the window ends on November 25. A single lower-tier outlet's claim of a "Gemini 4 Carbon" release on November 10 found no corroboration from Google, DeepMind, or any other outlet checked this week, so it stays out pending an official source; DeepMind leadership's own public statement (noted in the entry below) still says Gemini 4 is expected before year end with no confirmed date. Other labs checked this week (OpenAI, Meta, DeepSeek, Moonshot, Alibaba beyond the preview above, Mistral, xAI, Z.ai, Cohere): nothing else cleared the sourcing bar in the past 7-10 days. Sources: [Anthropic: Introducing Claude Fable 5.2 and Claude Mythos 5.2](https://www.anthropic.com/claude-fable-and-mythos-5-2), [fourweekmba.com: Alibaba opens a 350-hour Qwen4-Max preview with 1M context](https://fourweekmba.com/ai-alibaba-opens-a-350-hour-qwen4-max-preview-with-1m-context/), [alphasignal.ai: Alibaba launches Qwen4-Max with agent-first coding and 1M token support](https://alphasignal.ai/news/alibaba-launches-qwen4-max-with-agent-first-coding-and-1m-token-support).
>
> **Mid-November 2026 update (verified November 9, 2026):** OpenAI shipped two new API models in quick succession. **GPT-6 Cyber** (November 5, 2026) is a cybersecurity-tuned GPT-6 Astra variant for authorized vulnerability research (finding, reproducing, and verifying fixes for exploits), gated behind OpenAI's "Daybreak Red" customer tier (rolling out to approved customers first, then widening), reportedly priced at $20.00 / $100.00 per 1M tokens, and scoring 48.5% on OpenAI's internal ExploitGym benchmark versus 32.1% for the prior GPT-5.6 Cyber (OpenAI's own figures, not independently reproduced). **GPT-Image 2.6** (Flare and Sunburst, November 4, 2026) replaced GPT-Image 2.5 across ChatGPT (all tiers, including Free), Codex, and the API: Flare targets fast drafts (OpenAI claims roughly 50% faster generation), Sunburst targets higher editing and detail consistency, and both add GIF output, in-image markup, and SVG export. Separately, **Moonshot released the Kimi K3.1 Pro open weights** on Hugging Face (`moonshotai/Kimi-K3.1-Pro`, reported November 4, 2026), as promised at the model's October 23 API launch; this resolves the "no confirmed weights yet" note in the entry below. Third-party coverage describes a 2.8T-parameter, 104B-active MoE with a 1M-token context and text-plus-image input, shipped in MXFP4, under a custom MIT-style license with added terms for large hosted-API resellers; reported hosted-API pricing is $2.00 / $10.00 per 1M tokens. All figures in this paragraph come from multiple independent secondary outlets citing OpenAI's and Moonshot's own changelogs or system cards, not a direct fetch: this sandbox's network allowlist again blocked openai.com, huggingface.co, and most trackers, with only anthropic.com resolving. Other labs checked this week (Anthropic, Google/DeepMind, Meta, DeepSeek, Alibaba/Qwen, Mistral, xAI, Z.ai, Cohere): nothing else cleared the sourcing bar in the past 7 to 10 days. Google DeepMind's Gemini 4 remains unreleased; DeepMind's own leadership says it is nearing completion and expected before year end, with no confirmed date yet. Sources: [VentureBeat: OpenAI launches GPT-6 Cyber](https://venturebeat.com/ai/openai-launches-gpt-6-cyber-with-stronger-exploit-research-and-higher-api-price-than-anthropic-and-google), [elser.ai: GPT Image 2.6, what's new in Flare and Sunburst](https://www.elser.ai/blog/gpt-image-2-6-what-s-new-in-flare-and-sunburst), [ai-tldr.dev: Kimi K3.1 Pro open weights](https://ai-tldr.dev/releases/moonshot-kimi-k3-1-pro-open-weights/).
>
> **Early November 2026 update (verified November 2, 2026):** Mistral released the open weights for **Mistral Large 4** on Hugging Face on October 29, 2026 (`mistralai/Mistral-Large-4-1T-A52B`), following its October 6 API preview covered below. The repo ships FP8 and NVFP4 checkpoints (no BF16 release), downloads with no gating, and uses a new Mistral Ecosystem Open-Weight License (a modified MIT license); the added condition is that reselling the model as a hosted API to third parties needs a separate commercial license, while internal use stays unrestricted. This resolves the "no confirmed date yet" noted in the October 6 preview entry. Other labs checked this week (Anthropic, OpenAI, Google/DeepMind, Meta, DeepSeek, Moonshot, Alibaba/Qwen, xAI, Z.ai, Cohere): nothing else cleared the sourcing bar in the past 7-10 days. Anthropic's news page shows only business and policy posts between October 26-28 (an SEC S-1 filing for a proposed IPO, a drug-development partnership, a GSA government partnership), no new model. A Moonshot teaser clip on October 23 named "Kimi K3.1," and some third-party trackers already list it as released that day, but Moonshot's own model list and Hugging Face org still show no K3.1 entry, so it stays out pending an official announcement. Alibaba's rumored Qwen 4 27B open-weight model (teased at the September 22 Apsara conference) likewise has no confirmed release date or Hugging Face weights as of this check. Note: this sandbox's network allowlist again blocked direct access to huggingface.co and the other primary sources, so the details above rest on multiple independent secondary outlets agreeing on the same date and figures, not a direct fetch. Sources: [Online Tech Tips: Mistral releases Large 4 open-weight frontier AI model](https://www.online-tech-tips.com/mistral-releases-large-4-open-weight-frontier-ai-model/), [DEV Community: Mistral Large 4's 1T weights are out](https://dev.to/gabrielanhaia/mistral-large-4s-1t-weights-are-out-serve-it-as-an-api-to-others-and-you-need-a-license-1pkc).
>
> **Late October 2026 update (verified October 26, 2026):** DeepSeek shipped **DeepSeek-V4.1-Flash-1017** (October 17, 2026), a post-training refresh of September's V4.1-Flash, served as `deepseek-flash` on the DeepSeek web app, mobile app, and API, with open weights on Hugging Face under the MIT license. DeepSeek's own model card reports DeepSWE v1.1 at 77.0 (up from 74.2 for the prior V4.1-Flash, and ahead of Kimi K3's 67.5, GLM-5.3's 66.9, GPT-5.6 Sol's 73.0, and Claude Opus 5's 74.0 on the same harness), alongside new Search and Fetch APIs for agentic web retrieval. Third-party trackers report a 1M-token context window, 384K max output, and $0.30 / $1.20 per 1M tokens; this sandbox could not reach huggingface.co or DeepSeek's own API docs directly to re-verify, so treat the context and pricing figures as third-party-sourced pending confirmation. Other labs checked this week (Anthropic, OpenAI, Google/DeepMind, Meta, Moonshot, Alibaba/Qwen, Mistral, xAI, Z.ai, Cohere): nothing else cleared the sourcing bar in the past 7-10 days. Anthropic's news page shows only policy/governance posts (an Agent Skills donation, a Long-Term Benefit Trust appointment, a public benefit fund update) between October 18-22, no new model. A reported OpenAI "GPT-6.1 Terra" traces to a single October 19 social-media post citing The Information, not an OpenAI announcement, so it stays out pending an official source. Sources: [DeepSeek-V4.1-Flash-1017 (Hugging Face)](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017), [TechNode: DeepSeek releases V4.1-Flash-1017 with stronger coding and agent capabilities](https://technode.com/2026/10/19/deepseek-releases-v4-1-flash-1017-with-stronger-coding-and-agent-capabilities/).
>
> **Mid-October 2026 update (verified October 19, 2026):** OpenAI's next-generation line, previewed in September as **GPT-6 Astra**, reached general availability in ChatGPT's Chat tab on October 7 as **GPT-6 Sol** (Plus, Pro, Business, Enterprise) and **GPT-6 Luna** (Free, Go, from October 8), alongside a new "Intelligent UI" feature that lets replies render interactive elements (calculators, comparison tables, small tools) instead of plain text only. Astra itself stays Pro-reasoning-only; per OpenAI's own Preparedness Framework system card, it's the first model rated **Critical** capability in cybersecurity, while Sol and Luna are rated **High** capability in cybersecurity and biological/chemical domains (not High in AI self-improvement). Per OpenAI's pricing page (as reported by multiple third-party trackers, not independently re-verified by this sandbox): Sol $2.00 / $10.00 per 1M tokens, Luna $0.10 / $0.50 per 1M tokens standard, $0.20 / $0.75 beyond 272K context. This is OpenAI's first broadly shipped "6-series" model; GPT-5.6 (Sol/Terra/Luna) remains the prior generation and is unaffected outside Chat. Sources: [OpenAI: Introducing GPT-6 Sol and Luna](https://openai.com/index/introducing-gpt-6-sol-and-luna/), [OpenAI: GPT-6 Astra](https://openai.com/index/gpt-6-astra/).
>
> **Early October 2026 update (verified October 12, 2026):** Anthropic shipped the third model in its Claude 5.5 family, **Claude Haiku 5.5** (October 7, `claude-haiku-5-5`), following Claude Sonnet 5.5 (September 28) and Claude Opus 5.5 (late September). Haiku 5.5 uses prompt-length tiered pricing: $0.10/$0.50 per 1M tokens for prompts up to 100K tokens, $0.50/$2.50 above that, versus Haiku 4.5's flat $1/$5, a roughly 75% average cost cut per Anthropic. It's the first Haiku-class model with an adjustable effort control (Low, Med, High, Xhigh, Max), and Anthropic reports OSWorld 2.1 (offline subset) at 72.4% versus 15.7% for Haiku 4.5 and 48.9% for OpenAI's GPT-6 Luna (all Anthropic's own figures, independent verification pending). Source: [Anthropic](https://www.anthropic.com/claude-haiku-5-5).
>
> Separately, **Mistral Large 4** entered public preview on October 6 via Mistral Studio and the Mistral API: a roughly 1.05T-parameter, natively multimodal Mixture-of-Experts model (active-parameter count reported inconsistently across outlets, 49B to 52B), with downloadable open weights promised later in October and no confirmed date yet from Mistral itself. Benchmark and pricing figures circulating (roughly $0.68 to $1.36 input, $2.09 to $4.18 output per 1M tokens) come from third-party coverage, not Mistral's own published pricing page, so treat them as preliminary. Sources: [Let's Data Science](https://letsdatascience.com/news/mistral-debuts-large-4-open-weight-model-preview-cbf9e0b5), [Le Monde Informatique](https://www.lemondeinformatique.fr/actualites/lire-mistral-devoile-large-4-un-modele-a-plus-de-1-000-milliards-de-parametres-100838.html).
>
> **June 2026 headline:** Anthropic released **Claude Fable 5** (June 9, `claude-fable-5`, $10/$50 per 1M, 1M context), its most capable widely released model: a Mythos-class model made safe for general availability, with an Opus 4.8 fallback safeguard on sensitive topics. **Claude Mythos 5** ships the same day as the unrestricted variant for Project Glasswing partners, succeeding Mythos Preview at less than half its price.
>
> **June 10-26 update:** A dense second wave of June launches followed. **Google DeepMind DiffusionGemma** (June 10, Apache 2.0) is Google DeepMind's first open-weight text-diffusion model: a 26B Mixture-of-Experts (~4B active) that denoises blocks of tokens in parallel for roughly 4x faster generation on a single H100, trading some quality versus standard Gemma 4. **Gemini 3.5 Live Translate** (June 9, built on Gemini 3 Pro) added real-time speech-to-speech translation across 70+ languages in public preview via the Gemini Live API and AI Studio. **Cohere North Mini Code 1.0** (June 9, Apache 2.0) is Cohere's first open coding model, a 30B / 3B-active MoE that runs on one H100. **Moonshot Kimi K2.7 Code** (June 12, Modified MIT) tunes K2.6 for long-horizon software work (1T / 32B-active MoE, roughly 30% fewer thinking tokens). **Z.ai GLM-5.2** (coding-plan access June 13, open weights under MIT June 16-17) is a ~753B / 40B-active MoE with a 1M context that reports SWE-Bench Pro 62.1, ahead of GPT-5.5 on that benchmark, at roughly $1.40 / $4.40 per 1M. **xAI Grok Imagine Video 1.5** reached general availability June 16 (image-to-video with synchronized audio, $0.080 per second of video), and **Grok 4.3** arrived on Amazon Bedrock June 15 ($1.25 / $2.50 per 1M, xAI's first model there). Alibaba's official Qwen Cloud changelog lists a June snapshot adding vision to **Qwen 3.7-Max** (text-only at its May launch), though some independent coverage attributes that vision update to Qwen 3.7-Plus instead, so verify before relying on it. Separately, on June 12 Anthropic suspended access to Claude Fable 5 and Claude Mythos 5 following a US export-control directive, with Mythos 5 later cleared for a limited set of US institutions. Then on June 26, OpenAI previewed **GPT-5.6** (Sol, Terra, and Luna), its next-generation line, in a limited release to a small set of US-government-approved partners over dual-use cybersecurity concerns, echoing the Anthropic restriction; Sol claims a new Terminal-Bench 2.1 record and Terra targets GPT-5.5-level quality at about half the cost. Coding scores here are largely vendor-reported; confirm on independent leaderboards.
>
> **May 2026 recap:** Anthropic Claude Opus 4.8 (May 28, same $5/$25 price as Opus 4.7; Dynamic Workflows research preview with hundreds of parallel subagents; fast mode at $10/$50 is 3x cheaper than the Opus 4.7 fast mode); OpenAI GPT-5.5 (April 23) and GPT-5.5 Instant (May 5, default in ChatGPT); Claude Opus 4.7 (April 16, GA on Bedrock/Vertex/Foundry); Google Gemma 4 (April 2, Apache 2.0) and Gemini 3.2 Flash (quiet rollout May 5); DeepSeek V4 Pro and V4 Flash (April 24; 75% V4 Pro discount made **permanent** May 22, new list price $0.435/$0.87 per 1M from June 1); Moonshot Kimi K2.6 (April 20, 1T MoE / 32B active); Alibaba Qwen 3.6 Plus / 3.6-35B-A3B / 3.6 Max-Preview; Mistral Medium 3.5 (April 29, unified chat/reasoning/coding/vision); Meta Muse Spark (April 8, first closed-weight Meta model); Llama 4 Behemoth release paused through fall 2026 amid capability concerns. SWE-bench Verified published leaders before the Fable 5 launch: Claude Mythos Preview 93.9%, GPT-5.5 88.7%, Claude Opus 4.8 88.6%; ARC-AGI-2 leader: GPT-5.5 at 85.0%. Anthropic describes Fable 5 as state of the art on nearly all tested benchmarks; standard numeric scores were not in the launch post, so verify on the leaderboards.

## Table of Contents

- [Model Categories](#model-categories)
- [Frontier Models (May 2026)](#frontier-models)
- [Reasoning Models](#reasoning-models)
- [Open Source Models](#open-source-models)
- [Specialized Models](#specialized-models)
- [Embedding Models](#embedding-models)
- [Model Selection Framework & Semantic Routing](#model-selection-framework)
- [Sovereign AI & Data Residency](#sovereign-ai-and-data-residency)
- [Capability Comparison](#capability-comparison)
- [Interview Questions](#interview-questions)
- [References](#references)

---

## Model Categories {#model-categories}

### By Capability Level (April 2026 Reality)

| Tier | Characteristics | Examples | Use Case |
|------|-----------------|----------|----------|
| **Frontier** | State-of-the-art reasoning, agentic mastery | Claude Fable 5, Claude Opus 4.8, GPT-5.5, Gemini 3.1 Pro, Grok 4.3 | Complex reasoning, coding, production agents |
| **Fast/Efficient** | Sub-200ms, cost-optimized | Gemini 3.1 Flash, GPT-5.5-mini, Claude Haiku 4.5, DeepSeek V4 Flash | High-volume streaming, UI, real-time |
| **Battle-Tested** | Mature, widely-deployed, stable | Claude Sonnet 4.6, GPT-5.5 Instant, Gemini 3.1 Pro | Enterprise production workloads |
| **Small/Edge** | Private, edge, specialized | Llama 4 Scout, Mistral Small 4, Phi-4 | Local privacy, on-device, MoE-efficient |
| **Reasoning-Heavy** | Extended internal CoT | Claude Opus 4.8 (thinking), GPT-5.5 reasoning, Gemini 3.1 Pro Deep Think, DeepSeek-R1 | Math, code debug, multi-step logic |

### By Reasoning Mode (2025–2026)

| Mode | Capability | Models | Use Case |
|------|------------|--------|----------|
| **Standard** | Fast, intuitive response | GPT-5.5-mini, Claude Sonnet 4.6 | Chat, simple extraction |
| **Extended Thinking** | Internal scratchpad CoT before output | Claude Opus 4.8, GPT-5.5 reasoning, DeepSeek-R1 | Math, code debugging, planning |
| **Hybrid** | User-controllable reasoning depth | Claude Opus 4.8, GPT-5.5 | Variable complexity tasks |

---

## Frontier Models (June 2026)

### Claude Fable 5 (Anthropic) - June 2026 NEW

| Attribute | Value |
|-----------|-------|
| Model ID | `claude-fable-5` |
| Context Window | 1M tokens (Opus 4.7 tokenizer; roughly 30% more tokens than pre-4.7 models for the same text) |
| Max Output | 128K tokens |
| Input Cost | $10.00 / 1M tokens |
| Output Cost | $50.00 / 1M tokens |
| Thinking | Adaptive thinking, always on (no separate extended-thinking toggle) |
| Multimodal | Text + Vision (new state of the art on vision tasks per Anthropic) |
| Benchmarks | State of the art on nearly all tested benchmarks per Anthropic; highest frontier score on Cognition's FrontierCode, highest on the Hebbia Finance Benchmark, ViBench, and CursorBench. Standard numeric scores (SWE-bench, GPQA) were not published in the launch post. |
| Released | June 9, 2026 (GA on Claude API, Claude Platform on AWS, Amazon Bedrock, Vertex AI, Microsoft Foundry) |

**What it is:** A Mythos-class model made safe for general availability. Until now the Mythos line (SWE-bench Verified 93.9% on Mythos Preview) was restricted to ~11 Project Glasswing partners over dual-use cybersecurity concerns. Fable 5 brings that capability tier to everyone by pairing it with conservative safeguards.

**The Opus 4.8 fallback safeguard:** When Fable 5's classifiers detect a request in one of three categories (offensive cyber techniques, bioweapon-adjacent biology and chemistry, or attempts to distill the model), the response is silently delegated to **Claude Opus 4.8** and the user is informed. Anthropic says this triggers in under 5% of sessions and is deliberately tuned conservative, so some harmless requests get caught. Architecturally this is a production example of **model-tier routing as a safety control**, not just a cost control.

**Best for:** The most demanding reasoning, long-horizon agentic work, vision-heavy tasks, and workloads where capability ceiling matters more than unit cost. Anthropic reports it sustains autonomous operation longer than any previous Claude model.

**Considerations:** 2x the per-token price of Opus 4.8 ($10/$50 vs $5/$25), so route only ceiling-bound work to it. Mythos-class traffic carries a 30-day data retention requirement (not used for training; access-logged; deleted after 30 days in almost all cases), which matters for compliance reviews. On subscription plans it was included at no extra cost June 9-22, then moved to usage credits. There is no Fable-tier fast mode or published cache/batch discount at launch; check the pricing page.

### Claude Mythos 5 (Anthropic) - RESTRICTED ACCESS

| Attribute | Value |
|-----------|-------|
| Model ID | `claude-mythos-5` |
| Status | Limited availability: Project Glasswing partners and select biology researchers |
| Relationship | Same underlying model as Fable 5 with safeguards lifted in some areas |
| Pricing | $10 / $50 per 1M (less than half of Mythos Preview) |
| Released | June 9, 2026 |

**Why it matters:** Succeeds Claude Mythos Preview at comparable or somewhat stronger capability and much lower price. The Fable/Mythos split formalizes a two-track release pattern: one safeguarded general release, one unrestricted release for vetted defenders.

### Claude Opus 4.8 (Anthropic) - May 2026

| Attribute | Value |
|-----------|-------|
| Context Window | 1M tokens (standard pricing across the full window) |
| Input Cost | $5.00 / 1M tokens (same as 4.7) |
| Output Cost | $25.00 / 1M tokens (same as 4.7) |
| Cache: 5m write | $6.25 / 1M tokens |
| Cache: 1h write | $10.00 / 1M tokens |
| Cache: hit / refresh | $0.50 / 1M tokens |
| Batch API | $2.50 / $12.50 per 1M (50% discount) |
| Fast mode (research preview) | $10 / $50 per 1M (about 2.5x faster; 3x cheaper than the Opus 4.7 fast mode which was $30 / $150) |
| Extended Thinking | Native, adaptive mode |
| Multimodal | Text + Higher-resolution Vision |
| SWE-bench Verified | 88.6% |
| SWE-Bench Pro | 69.2% (up from 64.3% on Opus 4.7) |
| Terminal-Bench 2.1 | 74.6% (GPT-5.5 still leads at 78.2%) |
| GDPval-AA | 1890 Elo (up from 1753 on Opus 4.7) |
| OSWorld-Verified | 82.3% |
| Online-Mind2Web | 84% |
| Released | May 28, 2026 (GA on Claude API, AWS Bedrock, Vertex AI) |

**Best for:** Long-running autonomous coding work in Claude Code, codebase-scale migrations, agentic workflows that need parallel subagents, and workloads where the alignment and honesty gains matter.

**Key features over Opus 4.7:**
- **Dynamic Workflows** (research preview): Claude plans the work and runs hundreds of parallel subagents in a single Claude Code session, verifies their outputs, and reports back. Suited for codebase-scale migrations across hundreds of thousands of lines.
- **Mid-task system messages**: The Messages API now accepts system messages mid-conversation, useful for steering long agent runs without ending the session.
- **Optional fast mode** at roughly 2.5x speed for $10 / $50 per 1M, priced 3x lower than the Opus 4.7 fast mode.
- **Effort-control toggle** in `claude.ai` and Cowork lets users tune reasoning depth per turn.
- **Expanded Claude Code rate limits**.

**Considerations:** Tokenizer is the same one introduced in Opus 4.7 (up to 35% more tokens than the pre-4.7 tokenizer for the same fixed text). GPT-5.5 still holds the SWE-Bench Verified leaderboard at 88.7% and leads Terminal-Bench 2.1 at 78.2%. GPQA Diamond slipped 0.6 pts versus Opus 4.7. Anthropic's tokenizer change means token counts and bills for the same text are not directly comparable to pre-4.7 models. There is **no Claude Sonnet 4.8 release** as of May 29, 2026; Sonnet 4.6 remains the production workhorse.

### Claude Opus 4.7 (Anthropic)

| Attribute | Value |
|-----------|-------|
| Context Window | 1M tokens |
| Max Output | 128K tokens |
| Input Cost | $5.00 / 1M tokens (same as 4.6) |
| Output Cost | $25.00 / 1M tokens (same as 4.6) |
| Extended Thinking | Native, Adaptive mode |
| Multimodal | Text + Higher-resolution Vision |
| SWE-bench Verified (Adaptive) | 87.6% (May 13, 2026) |
| Released | April 16, 2026 (GA on API, Bedrock, Vertex, Microsoft Foundry) |

**Best for:** Autonomous coding agents (powers Claude Code), multi-file refactors, complex reasoning. Same pricing as 4.6 - straight upgrade for most workloads.
**Considerations:** Use Sonnet 4.6 for cost-sensitive workloads; Opus 4.7 mainly for tasks requiring peak coding/agentic quality.

### Claude Mythos Preview (Anthropic) - SUCCEEDED BY MYTHOS 5

| Attribute | Value |
|-----------|-------|
| Status | Restricted research preview, Project Glasswing partners only (~11 orgs: AWS, Apple, Cisco, Google, Microsoft, NVIDIA, Palo Alto, etc.) |
| Reason for restriction | Dual-use cybersecurity capabilities |
| SWE-bench Verified | 93.9% (May 13, 2026; the published SOTA before the Fable 5 / Mythos 5 launch) |
| Released | April 7, 2026 (restricted partner preview); succeeded by Claude Mythos 5 on June 9, 2026 at less than half the price |

**Best for:** Historical reference. Its capability tier reached general availability as Claude Fable 5 on June 9, 2026; new Glasswing work should target Mythos 5.

### Claude Opus 4.6 (Anthropic)

| Attribute | Value |
|-----------|-------|
| Context Window | 1M tokens |
| Max Output | 128K tokens |
| Input Cost | $5.00 / 1M tokens |
| Output Cost | $25.00 / 1M tokens |
| Extended Thinking | Native adaptive thinking (configurable budget_tokens) |
| Multimodal | Text + Vision |
| Highlights | Most capable Anthropic model; exceptional coding and reasoning |
| Released | February 2026 |

**Best for:** Most complex reasoning, autonomous software engineering, agentic workflows.
**Considerations:** Premium pricing; use Sonnet 4.6 for tasks that don't need peak capability.

### Claude Sonnet 4.6 (Anthropic)

| Attribute | Value |
|-----------|-------|
| Context Window | 1M tokens |
| Input Cost | $3.00 / 1M tokens |
| Output Cost | $15.00 / 1M tokens |
| Extended Thinking | Supported |
| Multimodal | Text + Vision |
| Highlights | Handles tasks previously requiring Opus tier; best cost/quality balance |
| Released | February 2026 |

**Best for:** Production coding agents (powers Claude Code), complex reasoning at scale.
**Considerations:** Now covers most Opus-level tasks at lower cost. Strong default for most workloads.

### GPT-5.4 (OpenAI)

| Attribute | Value |
|-----------|-------|
| Context Window | 272K tokens (standard); extended available |
| Input Cost | $2.50 / 1M tokens |
| Output Cost | $15.00 / 1M tokens |
| Multimodal | Text, Vision, native computer use |
| Highlights | Built-in computer-use capabilities; 33% fewer factual errors vs GPT-5.2; combines coding + agentic strengths |
| Released | March 2026 |

**Best for:** Agentic workflows with computer use, coding, professional tasks.
**Considerations:** Long-context pricing doubles at 272K+ tokens.

### GPT-5.4-mini (OpenAI)

| Attribute | Value |
|-----------|-------|
| Context Window | 272K tokens |
| Input Cost | $0.75 / 1M tokens |
| Output Cost | $4.50 / 1M tokens |
| Highlights | Best cost/performance for high-volume GPT-5 tier workloads |
| Released | March 2026 |

**Best for:** High-volume API calls, cost-optimized reasoning, production chatbots.

### GPT-5.4 Pro (OpenAI)

| Attribute | Value |
|-----------|-------|
| Context Window | 272K tokens |
| Input Cost | $30.00 / 1M tokens |
| Output Cost | $180.00 / 1M tokens |
| Highlights | Maximum reasoning power; premium tier for hardest tasks |
| Released | March 2026 |

**Best for:** Competition-level math, complex multi-step reasoning.
**Considerations:** Very expensive; use standard GPT-5.4 or mini for volume.

### GPT-5.6 Sol / Terra / Luna (OpenAI) - June 2026 NEW (limited preview)

| Attribute | Value |
|-----------|-------|
| Variants | Sol (flagship), Terra (balanced), Luna (fast, low cost) |
| Status | Limited preview via API and Codex to a small group of US-government-approved partners; broad general availability planned "in the coming weeks" |
| Pricing | Not fully public during the preview; Terra is pitched at GPT-5.5-level quality for about half the cost |
| Reasoning | Adds a new "max" reasoning effort and an "ultra" mode that uses subagents to accelerate complex work |
| Benchmarks | Sol sets a new Terminal-Bench 2.1 record and is OpenAI's strongest model for cybersecurity, reported to match Anthropic's Mythos Preview on ExploitBench at roughly one third the output tokens (vendor-reported) |
| Released | June 26, 2026 |

**What it is:** OpenAI's next-generation flagship line. As with Anthropic's Fable 5 and Mythos 5 a few weeks earlier, the release is gated at the request of the US government over dual-use cybersecurity capability, which makes government-restricted frontier launches a notable June 2026 pattern. OpenAI has said it disagrees with the approval process as a long-term default.

**Best for:** Frontier coding, cybersecurity research, and long-horizon agentic work once it is generally available. Until then treat it as preview and keep GPT-5.5 as the available production tier.

### GPT-5.5 (OpenAI) - May 2026 NEW

| Attribute | Value |
|-----------|-------|
| Context Window | 1M tokens |
| Input Cost | $5.00 / 1M tokens |
| Output Cost | $30.00 / 1M tokens |
| Multimodal | Text, Image, Audio, Video |
| ARC-AGI-2 | 85.0% (May 13, 2026 - leader) |
| Released | April 23, 2026 |

**Best for:** Highest-quality multimodal workloads; current ARC-AGI-2 leader. Pitched as "new class of intelligence for real work" - replaces GPT-5.4 for top-tier reasoning + multimodal.
**Considerations:** ~2× the input cost of GPT-5.4 ($2.50 → $5.00) and ~2× output ($15 → $30). Use GPT-5.5 Instant for chat workloads where the price isn't justified.

### GPT-5.5 Instant (OpenAI) - May 2026 NEW

| Attribute | Value |
|-----------|-------|
| Status | Default in ChatGPT and `chat-latest` in API since May 5, 2026 |
| Hallucination Reduction | 52.5% fewer on high-stakes prompts (medicine/law/finance) vs GPT-5.3 Instant |
| AIME 2025 | 81.2% (up from 65.4% on GPT-5.3 Instant) |
| Response Length | ~30% fewer words/lines than predecessor |
| Released | May 5, 2026 |

**Best for:** Default ChatGPT-equivalent workloads, instant chat, high-stakes domains where hallucination reduction matters.
**Considerations:** Replaces GPT-5.3 Instant as the chat default. GPT-5.2-chat-latest and GPT-5.3-chat-latest deprecated May 8, 2026.

### GPT-Realtime-2, Translate, Whisper (OpenAI) - May 2026 NEW

| Attribute | Value |
|-----------|-------|
| Capability | Realtime voice with GPT-5-class reasoning |
| Translate Coverage | 70+ input → 13 output languages |
| Pricing | $32 / $64 per 1M audio tokens (input/output) |
| Released | May 7, 2026 |

**Best for:** Real-time voice agents, multilingual translation, voice-first products. Realtime API Beta was removed May 12, 2026 - Realtime-2 is the supported path.

### Gemini 3.1 Pro (Google)

| Attribute | Value |
|-----------|-------|
| Context Window | 1M tokens |
| Input Cost | $2.00 / 1M tokens (standard); $4.00 (200K+) |
| Output Cost | $12.00 / 1M tokens (standard); $18.00 (200K+) |
| Multimodal | Native: Text, Vision, Audio, Video |
| Highlights | State-of-the-art Google reasoning; powerful agentic and coding capabilities |
| Released | February 2026 |

**Best for:** Complex reasoning, multimodal analysis, long-context workloads.
**Considerations:** Replaced Gemini 3 Pro Preview. Gemini 2.5 Pro/Flash deprecated June 2026.

### Gemini 3.1 Flash (Google)

| Attribute | Value |
|-----------|-------|
| Context Window | 1M tokens |
| Input Cost | $0.10 / 1M tokens |
| Output Cost | $3.00 / 1M tokens |
| Multimodal | Native: Text, Vision, Audio, Video |
| Highlights | Fastest Google model; best price/performance for high-volume |
| Released | March 2026 |

**Best for:** Real-time multimodal apps, high-volume pipelines, long-context RAG.

### Gemini 3.2 Flash (Google) - May 2026 NEW

| Attribute | Value |
|-----------|-------|
| Status | Quiet rollout in iOS Gemini app and Google AI Studio May 5, 2026 (no formal announcement yet) |
| Released | May 5, 2026 |

**Best for:** Likely successor to 3.1 Flash for high-volume workloads. Treat as preview - pricing and full capability disclosure pending official launch.

### Gemini Deep Research / Deep Research Max (Google) - May 2026 NEW

| Attribute | Value |
|-----------|-------|
| Built on | Gemini 3.1 Pro |
| Capabilities | MCP support; native chart/infographic generation; extended test-time compute; async background workflows |
| Released | April 21, 2026 |

**Best for:** Research agents, document synthesis, long-running async workflows. The MCP support makes it the first Google research-agent product with first-class tool integration.

### Gemini Robotics-ER 1.6 (Google DeepMind) - May 2026 NEW

| Attribute | Value |
|-----------|-------|
| Domain | Physical robotics, embodied reasoning |
| New capability | Reading gauges/sight glasses |
| Deployment | Boston Dynamics Spot |
| Released | April 14, 2026 |

**Best for:** Robotics applications requiring vision-language grounding for physical actions. Available via Gemini API and AI Studio.

### Grok 4 (xAI)

| Attribute | Value |
|-----------|-------|
| Context Window | 256K tokens |
| Input Cost | $3.00 / 1M tokens |
| Output Cost | $15.00 / 1M tokens |
| Highlights | Native tool use and real-time search; competitive reasoning |
| Released | July 2025 (Grok 4.20 beta: February 2026) |

**Best for:** Live web research, reasoning-heavy tasks, real-time X/web integration.
**Considerations:** Grok 4.1 Fast available at $0.20/$0.50 for high-volume.

### Model Comparison: Frontier Tier (June 2026)

| Model | Reasoning | Coding | Context | Agentic | Cost |
|-------|-----------|--------|---------|---------|------|
| Claude Fable 5 | ★★★★★ | ★★★★★ | ★★★★★ | ★★★★★ | $$$$$ |
| Claude Mythos 5 (restricted) | ★★★★★ | ★★★★★ | ★★★★★ | ★★★★★ | $$$$$ |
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

### Production Heritage & Maturity

While frontier models lead on benchmarks, many enterprise systems rely on **battle-tested** models:

| Model Family | Production Since | Maturity Note |
|--------------|------------------|---------------|
| **GPT-4o** | May 2024 | Most mature ecosystem; lowest latency variance; highest rate limits. |
| **Claude 3.5 Sonnet / 3.7 Sonnet** | June 2024 | Gold standard for tool-use reliability and structured output. |
| **Gemini 2.5 Pro** | March 2025 | Proven at scale; stable long-context. Being deprecated June 2026 in favor of 3.x. |
| **o1 / o3** | Sept 2024 | Well-understood reasoning model failure modes; o3 superseded o1. |

**Why stay on "older" frontier models?**
1. **Consistency**: New models have "release-window" latency spikes and behavior shifts.
2. **Cost Efficiency**: Previous generation is often 50-80% cheaper after a new release.
3. **Guardrail Tuning**: Security and moderation layers are more refined.

---

## Open Source Models {#open-source-models}

### Llama 4 Family (Meta) -- NEW April 2026

| Model | Parameters | Context | Architecture | Notes |
|-------|------------|---------|--------------|-------|
| Llama 4 Scout | 17B active / 16 experts (MoE) | 10M | Sparse MoE | Industry-leading 10M context; fits single H100; beats Gemma 3, Gemini 2.0 Flash-Lite |
| Llama 4 Maverick | 17B active / 128 experts (MoE) | 1M | Sparse MoE | Beats GPT-4o and Gemini 2.0 Flash; comparable to DeepSeek V3 at half active params |
| Llama 4 Behemoth | ~288B active (est.) | - | Dense MoE | Still training; outperforms GPT-4.5, Gemini 2.0 Pro on STEM benchmarks |

**Strengths:**
- First Llama generation with Mixture-of-Experts architecture
- Natively multimodal from the ground up (text, image, video input)
- Open weights on Hugging Face; available via Meta AI on WhatsApp, Messenger, Instagram
- Scout's 10M token context window is industry-leading for open models

### Llama 3.x Family (Meta) -- Previous Generation

| Model | Parameters | Context | License | Notes |
|-------|------------|---------|---------|-------|
| Llama 3.3 70B | 70B | 128K | Llama 3.3 | Still widely deployed; strong general model |
| Llama 3.1 405B | 405B | 128K | Llama 3.1 | Largest dense Meta model; being superseded by Llama 4 |

**Note:** Llama 3.x remains widely used in production, but Llama 4 Scout/Maverick offer superior performance with lower active parameter counts thanks to MoE.

### DeepSeek Family

| Model | Parameters | Context | Status | Notes |
|-------|------------|---------|--------|-------|
| **DeepSeek V4 Pro** | 1.6T total / 49B active (MoE) | 1M | GA | Previewed April 24, 2026. Uses ~27% compute / 10% memory of V3.2 at 1M tokens. SWE-bench Verified 80.6%. NIST CAISI evaluation (May 2026) places it ~8 months behind US frontier (Elo ~800). Open weights on Hugging Face. **API: $0.435 / $0.87 per 1M input/output (75% discount made permanent May 22, 2026, effective June 1).** Cache-hit input $0.003625/M. |
| **DeepSeek V4 Flash** | 284B total / 13B active (MoE) | 1M | GA | Smaller-active variant for high-throughput workloads. **API: $0.14 / $0.28 per 1M (cache-hit $0.0028/M).** Cheapest frontier-class 1M-context API as of May 2026. |
| DeepSeek-V3.2 | 671B (MoE) | 128K | Frontier | General-purpose; 98% cache-hit discount ($0.28/$0.42 per 1M base). Largely superseded by V4 Flash for new builds. |
| DeepSeek-V3 | 671B (MoE, 37B active) | 128K | Frontier | GPT-4o level at a fraction of training cost; open weights. |
| DeepSeek-R1 | 671B (MoE) | 128K | Reasoning | Matches o1 on math/code; first open-source reasoning model. |
| DeepSeek-R1-Distill | 7B–70B | - | Reasoning | Distilled to smaller models; cost-efficient reasoning. |

**Key May 2026 context**: DeepSeek V4 Pro (released April 24, with the 75% promotional discount made permanent on May 22) closed the gap with US frontier models on multiple benchmarks at a fraction of the cost. At $0.435 / $0.87 per 1M, V4 Pro is roughly 10x cheaper than Claude Opus 4.7 ($5 / $25) and 5-10x cheaper than GPT-5.5 ($5 / $30) for comparable tasks. V4 Flash drops the floor further to $0.14 / $0.28 per 1M with the same 1M context window. The 98% cache-hit discount on both makes V4 the dominant choice for high-volume RAG and classification workloads where prompts are cache-friendly. DeepSeek R2 (reasoning successor to R1) remains delayed per reports about Huawei Ascend training challenges.

### Moonshot Kimi Family - May 2026 NEW

| Model | Parameters | Context | Notes |
|-------|------------|---------|-------|
| **Kimi K2.6** | 1T total / 32B active (MoE) | - | Released April 20, 2026. Modified MIT license. Native video input; Agent Swarm scaling to 300 sub-agents and 4,000 coordinated steps. Ties GPT-5.5 on SWE-Bench Pro (58.6%); SWE-bench Verified ~80.2%. |
| **Kimi K2.7 Code** | 1T total / 32B active (MoE) | 256K | June 12, 2026 NEW. Coding-focused build on K2.6 (Modified MIT) with a MoonViT vision encoder. Reports about +21.8% over K2.6 on Moonshot's own Kimi Code Bench v2 with roughly 30% fewer thinking tokens (vendor benchmark). API about $0.95 / $4.00 per 1M. |
| Kimi K2-Thinking-0905 | - | - | First model to hit 100% on AIME 2025 (reasoning variant). |

**Best for:** Long-horizon agent workloads, video understanding, open-weight agent stack alternative to closed frontier.

### Alibaba Qwen 3.x Family - May 2026 NEW

| Model | Parameters | License | Notes |
|-------|------------|---------|-------|
| **Qwen 3.6 Max-Preview** | ~1T MoE | Commercial preview | Released ~April 20–27, 2026. 262K context. Tops six coding benchmarks per Alibaba. |
| **Qwen 3.6-Plus** | - | - | Released April 2, 2026. Enhanced coding. |
| **Qwen 3.6-35B-A3B** | 35B / 3B active MoE | Apache 2.0 | Released April 16, 2026. Open-weight workhorse. |
| Qwen2.5-Coder-32B | 32B | Apache 2.0 | Previous-generation open coding leader. |
| Qwen2.5-72B | 72B | Apache 2.0 | Previous-generation multilingual leader. |
| Qwen2.5-7B | 7B | Apache 2.0 | Efficient self-hosted option. |

### Mistral Family

| Model | Parameters | Context | Notes |
|-------|------------|---------|-------|
| **Mistral Medium 3.5** | 128B dense | 256K | May 2026 NEW. Released April 29, 2026. Merges Magistral (reasoning) + Pixtral (vision) + Devstral 2 (coding) into one model. 77.6% on SWE-Bench Verified. $1.50/M input tokens. |
| **Voxtral TTS** | 4B open-weights | streaming | May 2026 NEW (March 23 release, CC BY-NC 4.0). 70ms latency, 9 languages, 3-second voice cloning. |
| Mistral Large 3 | 675B (MoE, 41B active) | 256K | Sparse MoE; parity with best open-weight models; #2 OSS non-reasoning on LMArena. |
| Mistral Small 4 | - | 256K | Hybrid instruct/reasoning/coding; released March 2026. |
| Mistral 3 (14B/8B/3B) | 3B–14B | - | Unified family: multilingual, multimodal, Apache 2.0. |
| Mixtral 8x22B | 141B (MoE) | - | Previous gen; still viable for throughput. |

### Google Gemma Family - May 2026 NEW

| Model | Parameters | Context | License | Notes |
|-------|------------|---------|---------|-------|
| **Gemma 4 (31B dense)** | 31B | 256K | Apache 2.0 | Released April 2, 2026. 140+ languages; native vision/audio; function calling. |
| **Gemma 4 (26B-A4B MoE)** | 26B / 4B active | 256K | Apache 2.0 | Sparse MoE variant. |
| **Gemma 4 E4B** | 8B | 256K | Apache 2.0 | Edge-suitable. |
| **Gemma 4 E2B** | 5.1B / 2.3B active | 256K | Apache 2.0 | Smallest variant; mobile/embedded. |
| **DiffusionGemma (26B-A4B MoE)** | 26B / ~4B active | 256K | Apache 2.0 | June 10, 2026 NEW. Google DeepMind's first open-weight text-diffusion model; denoises blocks of tokens in parallel for roughly 4x faster generation (1000+ tokens/sec on one H100). Lower quality than standard Gemma 4; aimed at low-latency and in-line editing. |

### Zhipu / Z.ai GLM Family - June 2026 NEW

| Model | Parameters | Context | License | Notes |
|-------|------------|---------|---------|-------|
| **GLM-5.2** | ~753B total / ~40B active (MoE) | 1M | MIT | Coding-plan access June 13, 2026; open weights June 16-17. Built for long-horizon agentic coding and tool use. Reports SWE-Bench Pro 62.1 (ahead of GPT-5.5 at 58.6 on that benchmark) and a long-horizon coding score near the closed frontier; figures are vendor-reported. API roughly $1.40 / $4.40 per 1M; weights on Hugging Face. |

**Best for:** Open-weight agentic coding and long-horizon tool use where a 1M context and a permissive license matter. Verify benchmark claims on independent leaderboards.

### Meta Muse Spark (Closed Weights) - May 2026 STRATEGIC SHIFT

| Attribute | Value |
|-----------|-------|
| License | **Closed weights** - first proprietary model from Meta Superintelligence Labs |
| Capabilities | Multimodal reasoning with Instant / Thinking / Contemplating modes |
| Released | April 8, 2026 |

**Strategic significance:** Meta's first non-open model since the original Llama era. Signals that frontier-quality work may require a closed-development feedback loop. Llama 4 Behemoth release was simultaneously paused through fall 2026 amid capability concerns. The open-vs-closed equilibrium is now two-tier: frontier closed lags 6–12 months ahead; open weights catch up via distillation, RL, and ecosystem iteration.

---

## Specialized Models {#specialized-models}

### Coding Mastery (June 2026)

| Model | Specialization | Why it wins |
|-------|----------------|-------------|
| **Claude Fable 5** | Capability ceiling | Mythos-class coding now generally available; highest frontier score on Cognition's FrontierCode and SOTA on CursorBench per Anthropic; 2x Opus 4.8 price |
| **GPT-5.5** | Single-shot coding leader (published) | SWE-bench Verified 88.7%; Terminal-Bench 2.1 78.2% |
| **Claude Opus 4.8** | Long-running agentic coding | SWE-bench Verified 88.6%; SWE-Bench Pro 69.2%; Dynamic Workflows with parallel subagents in Claude Code |
| **Claude Opus 4.7** | Predecessor flagship coding | SWE-bench Verified 87.6%; SWE-Bench Pro 64.3% |
| **Claude Sonnet 4.6** | Workhorse coding | Powers Claude Code at lower cost; 1M context |
| **Llama 4 Maverick** | Open-source coding | Open weights; competitive on coding benchmarks |
| **Qwen 3.6 Coder / Qwen2.5-Coder-32B** | Self-hosted coding | Best price-to-performance for self-hosted IDEs |
| **DeepSeek V4 Pro / R1-Distill-70B** | Open reasoning + code | Best open reasoning at 70B; V4 Pro is open-weight 1.6T/49B-active MoE |
| **Z.ai GLM-5.2** | Open agentic coding | June 2026; ~753B / 40B-active MoE, 1M context, MIT; reports SWE-Bench Pro 62.1 ahead of GPT-5.5 on that benchmark (vendor-reported); about $1.40 / $4.40 per 1M |
| **Kimi K2.7 Code** | Open long-horizon coding | June 2026; 1T / 32B-active MoE, Modified MIT; tuned from K2.6 for software work with fewer thinking tokens |
| **Cohere North Mini Code 1.0** | Open lightweight coding | June 2026; 30B / 3B-active MoE on a single H100, Apache 2.0; Cohere's first open coding model |

### Reasoning & Math

| Model | Approach | Best For |
|-------|----------|----------|
| **Claude Fable 5** | Always-on adaptive thinking at the Mythos capability tier | The hardest reasoning problems where ceiling beats cost |
| **Claude Opus 4.8 (thinking)** | Adaptive thinking with parallel subagents | Software planning, codebase-scale work, agentic reasoning |
| **GPT-5.5 reasoning** | Maximum-compute reasoning | Competition math (AIME 2025 81.2% on Instant), ARC-AGI-2 85.0% leader |
| **Gemini 3.1 Pro Deep Think** | Sustained chain-of-thought | Scientific reasoning, GPQA Diamond leader |
| **DeepSeek-R1** | RL-based thinking | Open-source logical inference, competitive math |
| **Grok 4.3 (DeepSearch)** | Web-grounded reasoning | Research tasks needing live information |

### Long Context (1M+)

| Model | Window | Recall Performance |
|-------|--------|-------------------|
| **Llama 4 Scout** | 10M | Industry-leading open-weight context window |
| **Gemini 3.1 Pro / Flash** | 1M | Best quality at 1M context; proven at scale |
| **Claude Fable 5** | 1M | Anthropic reports improved long-context performance with persistent memory across long sessions |
| **Claude Opus 4.8 / 4.7 / Sonnet 4.6** | 1M | Full 1M at standard pricing; reliable recall |
| **Llama 4 Maverick** | 1M | Open-weight 1M context with MoE efficiency |

---

## Embedding Models {#embedding-models}

### API Embedding Models (May 2026)

| Model | Dimensions | Max Tokens | MTEB Score | Cost/1M |
|-------|------------|------------|------------|---------|
| OpenAI text-embedding-3-large | 3072 | 8191 | 64.6 | $0.13 |
| OpenAI text-embedding-3-small | 1536 | 8191 | 62.3 | $0.02 |
| Voyage-3 | 1024 | 32000 | 67.8 | $0.06 |
| Cohere embed-v3 | 1024 | 512 | 66.4 | $0.10 |
| Google text-embedding-004 | 768 | 2048 | 66.1 | $0.025 |

### Open Source Embedding Models

| Model | Dimensions | Max Tokens | MTEB | Notes |
|-------|------------|------------|------|-------|
| BGE-large-en-v1.5 | 1024 | 512 | 63.9 | Instruction-tuned |
| E5-mistral-7b-instruct | 4096 | 32768 | 66.6 | Strong with instructions |
| Nomic-embed-text-v1.5 | 768 | 8192 | 62.3 | Long context, open |
| GTE-Qwen2-7B | 3584 | 32K | 72.1 | State-of-the-art open embedding |

### Embedding Selection Guide

| Requirement | Recommended | Why |
|-------------|-------------|-----|
| Best quality | Voyage-3 or text-embedding-3-large | Highest MTEB |
| Cost-efficient | text-embedding-3-small | $0.02/1M |
| Self-hosted | GTE-Qwen2-7B | Best open MTEB |
| Long documents | Nomic or Voyage-3 | 8K+ context |
| Multilingual | Cohere embed-v3 | Built for multilingual |

---

## Model Selection Framework

### Decision Tree

```mermaid
flowchart TD
    Root{"What is your primary constraint?"}

    Root -->|"Cost"| Cost["Use smaller model,<br/>consider open source"]
    Root -->|"Quality + Reasoning"| Quality["Use frontier models"]
    Root -->|"Latency"| Latency["Use fast models"]
    Root -->|"Self-hosting"| SelfHost["Use open models"]
    Root -->|"Privacy"| Privacy["Self-host or use on-prem"]

    Cost --> CostA["Very cost sensitive:<br/>DeepSeek V4 Flash, GPT-5.5-mini,<br/>Claude Haiku 4.5, Gemini 3.1 Flash"]
    Cost --> CostB["Moderate budget:<br/>Claude Sonnet 4.6, GPT-5.5 Instant,<br/>DeepSeek V4 Pro"]

    Quality --> QualityA["Highest reasoning:<br/>Claude Fable 5, Claude Opus 4.8 (thinking),<br/>GPT-5.5 reasoning, Gemini 3.1 Pro Deep Think"]
    Quality --> QualityB["Coding + reasoning:<br/>Claude Opus 4.8 with Dynamic Workflows,<br/>Claude Sonnet 4.6 (Extended Thinking), GPT-5.5"]

    Latency --> LatencyA["<100ms response:<br/>Gemini 3.1 Flash, GPT-5.5-mini"]
    Latency --> LatencyB["<500ms response:<br/>Claude Haiku 4.5, Claude Opus 4.8 fast mode,<br/>Grok 4.1 Fast"]

    SelfHost --> SelfHostA["Maximum capability:<br/>Llama 4 Maverick, DeepSeek-V3"]
    SelfHost --> SelfHostB["Good balance:<br/>Llama 4 Scout, Llama 3.3 70B, Qwen2.5-72B"]
    SelfHost --> SelfHostC["Edge/mobile:<br/>Mistral 3 3B, Phi-4"]

    Privacy --> PrivacyA["Choose open models<br/>with appropriate license"]
```

### Semantic Routing

Static decision trees are being replaced by **Semantic Routers**:
- **How it works**: A small, fast embedding model vectorises the query. If it matches a "known easy" cluster, route to a cheap model (Gemini 3.1 Flash, DeepSeek V4 Flash, Claude Haiku 4.5). If it hits an "agentic/logic" cluster, route to Claude Opus 4.8 or GPT-5.5 with reasoning.
- **Benefit**: Automates cost-optimization without hardcoded rules.
- **Implementation**: Tools like `semantic-router` (Python) or custom Weaviate/Pinecone classifiers.

---

## Sovereign AI and Data Residency

**The 2026 Regulatory Reality:**
Enterprises must comply with GDPR (EU), DPDPA (India), Saudi Arabia PDPL, and sectoral rules. "Sovereign AI" is now a product category.

| Solution | Provider | Use Case |
|----------|----------|----------|
| **Azure Government/Sovereign** | Microsoft | Dedicated infra in 40+ regions; approved for US Gov/EU NIS2 |
| **AWS Sovereign Cloud** | Amazon | Physically isolated VPCs; GDPR-safe EU regions |
| **Google Distributed Cloud** | Google | Air-gapped on-prem Gemini deployment |
| **Private Llama 4 / 3.3** | Meta (self-host) | Maximum data sovereignty; open weights (Llama 4 MoE or 3.3 dense) |
| **DeepSeek (self-host)** | DeepSeek (open) | Open weights; no data leaves your infra |
| **Mistral Large 3 (self-host)** | Mistral (Apache 2.0) | 675B MoE; open weights; strong multilingual |

**Tradeoff**: Sovereign clouds carry a **20-30% premium** over standard global regions but are mandatory for finance and government.

### Cost Comparison at Scale (May 2026)

Assume 1M requests/day, 1K input + 500 output tokens:

| Model | Input Cost/Day | Output Cost/Day | Total/Month |
|-------|----------------|-----------------|-------------|
| Claude Sonnet 4.6 | $3,000 | $7,500 | $315,000 |
| GPT-5.4 | $2,500 | $7,500 | $300,000 |
| Gemini 3.1 Pro | $2,000 | $6,000 | $240,000 |
| GPT-5.4-mini | $750 | $2,250 | $90,000 |
| Gemini 3.1 Flash | $100 | $1,500 | $48,000 |
| Self-hosted Llama 4 Scout* | - | - | ~$15,000 |
| Self-hosted Llama 3.3 70B* | - | - | ~$50,000 |

*Self-hosted Llama 4 Scout fits on a single H100; Llama 3.3 70B assumes 4x H100 GPUs

---

## Capability Comparison {#capability-comparison}

### Benchmark Performance (May 2026)

| Model | MMLU | HumanEval | SWE-bench Verified | Notes |
|-------|------|-----------|--------------------|-------|
| **Claude Opus 4.6** | - | - | - | Top-tier across reasoning and coding; specific scores check latest |
| **GPT-5.4** | - | - | - | 33% fewer factual errors vs GPT-5.2; strong coding + agentic |
| **Claude Sonnet 4.6** | - | - | - | Approaches Opus-level on many tasks |
| **Gemini 3.1 Pro** | - | - | - | State-of-the-art Google reasoning |
| **Grok 4** | - | - | - | Competitive reasoning; real-time web integration |
| **Llama 4 Maverick** | - | - | - | Beats GPT-4o, Gemini 2.0 Flash on reported benchmarks |
| **DeepSeek-R1** | 90.8 | 92.6 | 49.2% | First open-source reasoning model; math/code strong |

*Source: Respective technical reports and LMSYS Chatbot Arena / LMArena, April 2026. Benchmark scores for newest models (Opus 4.6, GPT-5.4, Gemini 3.1) are evolving rapidly -- always verify with current leaderboards.*

### Task-Specific Recommendations (May 2026)

| Task | Recommended Models | Why |
|------|--------------------|-----|
| **Autonomous Coding Agent** | Claude Sonnet 4.6 / Opus 4.6 | Powers Claude Code; 1M context; top tool reliability |
| **Complex Reasoning** | GPT-5.4 Pro, Claude Opus 4.6 (thinking), DeepSeek-R1 | Maximum reasoning power |
| **Agentic Computer Use** | GPT-5.4 | First general-purpose model with native computer-use capabilities |
| **High-Volume API** | Gemini 3.1 Flash, GPT-5.4-mini | Lowest cost per token in class |
| **Long Context RAG** | Gemini 3.1 Pro/Flash (1M), Claude Sonnet 4.6 (1M) | Verified long-range recall |
| **Ultra-Long Context** | Llama 4 Scout (10M) | Industry-leading 10M context; open weights |
| **Multimodal Real-time** | Gemini 3.1 Flash | Real-time audio/video/text native |
| **Private Production** | Llama 4 Maverick, Llama 3.3 70B, Qwen2.5-72B | High capability with local control |
| **Open-source Coding** | Llama 4 Maverick, Qwen2.5-Coder-32B | Open weights, strong coding benchmarks |
| **Creative/Chat** | GPT-5.4 | Strong conversation quality and instruction following |

---

## Interview Questions {#interview-questions}

### Q: How would you select a model for a production RAG system?

**Strong answer:**
I evaluate across these dimensions:

**1. Quality requirements:**
- Test on representative queries from the actual domain
- Measure answer correctness, hallucination rate, citation accuracy

**2. Cost analysis:**
```
Monthly cost = requests/day × 30 × avg_tokens × rate
```
Always calculate for top 2-3 candidates.

**3. Latency requirements:**
- If <200ms TTFT needed: Gemini 3.1 Flash, Claude Haiku 4.5, GPT-5.4-mini
- If quality is paramount: Accept 2-3s with Claude Opus 4.6 or GPT-5.4

**4. Operational requirements:**
- Self-hosting: Llama 4 Scout/Maverick, DeepSeek-V3
- Compliance / data residency: Azure Sovereign or self-hosted

**5. Practical selection:**
- Start with Claude Sonnet 4.6 or GPT-5.4 for prototyping
- A/B test Gemini 3.1 Flash for 80% of queries (cost)
- Keep frontier on hard queries via semantic routing

### Q: Explain the tradeoffs between proprietary and open source models.

**Strong answer:**
| Factor | Proprietary (OpenAI, Anthropic) | Open Source (Llama, DeepSeek) |
|--------|--------------------------------|-----------------------------|
| Quality | Generally higher (slightly) | Catching up rapidly |
| Cost | Per-token pricing | Compute + ops |
| Control | Limited | Full |
| Privacy | Data goes to provider | Stays on-prem |
| Updates | Automatic | Manual |
| Customization | Limited fine-tuning | Full fine-tuning |
| Ops overhead | None | Significant |

**Key insight (2026)**: DeepSeek-V3/R1 and now Llama 4 have changed this conversation -- open models match or beat GPT-4o on many benchmarks. With Llama 4 Maverick matching DeepSeek V3 on reasoning at half the active parameters, the gap is narrower than ever.

### Q: What is the difference between GPT-5.4 Pro and Claude Opus 4.6's Extended Thinking?

**Strong answer:**
Both use internal chain-of-thought, but the mechanics differ:

- **GPT-5.4 Pro**: OpenAI's maximum-compute reasoning tier ($30/$180 per 1M tokens). Allocates high compute to reasoning. Internal thoughts are not exposed. Successor to the o3 line.
- **Claude Opus 4.6 Adaptive Thinking**: Returns thinking tokens in a separate `<thinking>` block. Configurable `budget_tokens`. You can inspect the reasoning chain for debugging. Full 1M context with 128K max output.

**Production choice**: For debugging and trust-building, Claude's visible thinking is more transparent. For maximum raw reasoning power on math/competition tasks, GPT-5.4 Pro leads. For cost-effective reasoning, Claude Sonnet 4.6 or GPT-5.4-mini are strong choices.

---

## References {#references}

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

*Next: [Capability Assessment](02-capability-assessment.md)*
