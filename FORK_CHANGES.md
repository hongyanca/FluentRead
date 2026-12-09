# Fork changes before adopting upstream

This records the fork-specific delta from the last integrated upstream commit `5dbe587ee` to fork commit `e87b59004d1bdabb6fb361e61210e04a13ebcb7f`, before adopting upstream commit `10152ef07d5b850589d452170e16c925eb5e4177`. The patch below is a historical record; it is not applied to the adopted upstream tree. Earlier fork changes already present in the baseline are not included in this comparison.

## Changes

- Added a local OpenAI-compatible LLM provider, including model choices, endpoint, API key and settings UI.
- Restricted selectable translation services to Ollama, Local LLM, OpenRouter and Gemini, while respecting browser availability.
- Added a configurable regular expression to remove matching text from full-page translation output, with settings, persistence and request identity integration.
- Skipped translating text containing certain English month/date patterns in single and batch requests.
- Added a reversible transformation for `.txt` pages from a `pre` element into paragraphs.
- Added a Chrome extension build helper that copies the build to a stable local directory.
- Updated documentation and tests covering these customizations.

The exact recorded delta, including paths and implementation details, follows. Some code may have been unused or changed independently upstream; this record does not assert that each behavior was active or remains absent upstream.

## Complete patch

```diff
diff --git a/build-chrome-ext.sh b/build-chrome-ext.sh
new file mode 100755
index 000000000..bee9fa336
--- /dev/null
+++ b/build-chrome-ext.sh
@@ -0,0 +1,16 @@
+#!/usr/bin/env bash
+
+set -euo pipefail
+
+PROJECT_DIR="$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)"
+STABLE_EXTENSION_DIR="${FLUENTREAD_CHROME_EXTENSION_DIR:-${HOME}/.fr-chrome-ext}"
+
+cd "$PROJECT_DIR"
+pnpm install
+pnpm run build
+
+mkdir -p "$STABLE_EXTENSION_DIR"
+cp -R .output/chrome-mv3/. "$STABLE_EXTENSION_DIR/"
+
+printf '\nChrome extension build is ready at:\n%s\n' "$STABLE_EXTENSION_DIR"
+printf 'In Chrome, choose chrome://extensions → Load unpacked and select this folder.\n'
diff --git a/docs/config/index.md b/docs/config/index.md
index 46da866b8..7d2a54def 100644
--- a/docs/config/index.md
+++ b/docs/config/index.md
@@ -20,6 +20,8 @@
 | 悬浮和划词触发方式 | 想减少误触，或让查词更快 |
 | 自动翻译与网站规则 | 某些网站总要翻译，另一些希望保持原样 |
 
+需要移除模型译文中的内部标记时，可在 **高级选项 → 译文过滤** 填写 JavaScript 正则表达式；留空表示不过滤，无效表达式会保留原译文。
+
 <figure class="doc-figure"><a href="/screenshots/ui/zh-CN/settings-general.webp" target="_blank" rel="noopener"><img class="doc-screenshot" src="/screenshots/ui/zh-CN/settings-general.webp" width="2560" height="1600" alt="FluentRead 设置页面中的语言、翻译模式与译文样式" loading="lazy" /></a><figcaption>设置页中的语言、翻译模式与译文样式。</figcaption></figure>
 
 <details class="guide-details">
diff --git a/docs/config/translation-engines.md b/docs/config/translation-engines.md
index 48e2a1d44..c7aaa64ae 100644
--- a/docs/config/translation-engines.md
+++ b/docs/config/translation-engines.md
@@ -32,7 +32,7 @@ outline: false
 | 已有翻译服务账号 | 对应的 Microsoft、Google、DeepL 等服务；按页面要求配置 |
 | 用云厂商密钥换取稳定的免费额度 | **云服务厂商**中的谷歌云、Azure、阿里云、腾讯云、百度或火山引擎；各家每月都有免费字符额度 |
 | 解释长句、语气或专业表达 | **AI 服务**，需要可用模型及服务凭据 |
-| 在本机处理翻译文字 | **本地模型翻译**、**Ollama（本地）**，或可用的 [Chrome 本地翻译](/guide/chrome-translator) |
+| 在本机处理翻译文字 | **Local LLM（OpenAI 兼容）**、**Ollama（本地）**、**本地模型翻译**，或可用的 [Chrome 本地翻译](/guide/chrome-translator) |
 
 FluentRead 免费开源，第三方服务可能单独收费。服务商的订阅、接口额度与网页聊天会员可能不同，请确认购买的是可用于接口调用的服务。
 
@@ -295,6 +295,8 @@ https://myproxy.example/v1beta/models/{model}:generateContent?key={key}
 
 ## 使用本地模型
 
+如果本地服务提供 OpenAI 兼容的 Chat Completions 接口，在 **聚合平台与接口** 中选择 **Local LLM (OpenAI-compatible)**。填写服务的 **Base URL**（可填 `/v1` Base URL 或完整 `/v1/chat/completions` 地址）、API Key 和模型名；该项独立保存密钥和地址，适用于带鉴权的自托管服务。
+
 Ollama 需要先在电脑上安装、启动并下载模型，再将本地服务接入 FluentRead。它的翻译速度取决于模型和电脑性能。
 
 在 **聚合平台与接口** 中选择 **Ollama（本地）**：默认连接 `http://127.0.0.1:11434`，无需 API Key；模型列表可直接填写本机已下载的模型名（如 `qwen3:8b`）。Ollama 运行在另一台电脑或非默认端口时，在 **服务地址** 填写完整的 `/v1/chat/completions` 地址。浏览器扩展访问 Ollama 需要允许来源，启动时设置 `OLLAMA_ORIGINS=*`，否则请求会被跨域拒绝。
diff --git a/docs/en/config/index.md b/docs/en/config/index.md
index c21d76c82..79210174d 100644
--- a/docs/en/config/index.md
+++ b/docs/en/config/index.md
@@ -14,6 +14,8 @@ Open full settings from the gear in the extension menu. Search for a setting whe
 | Hover and selection triggers | You want quicker access or fewer accidental popups |
 | Automatic translation and site rules | Some sites should always translate; others should stay as they are |
 
+To remove internal markers from model output, enter a JavaScript regular expression under **Advanced → Translation output filter**. Leave it empty to keep translations unchanged; an invalid expression leaves the output intact.
+
 <figure class="doc-figure"><a href="/screenshots/ui/en-US/settings-general.webp" target="_blank" rel="noopener"><img class="doc-screenshot" src="/screenshots/ui/en-US/settings-general.webp" width="2560" height="1600" alt="FluentRead settings for language, theme, service, and bilingual display" loading="lazy" /></a><figcaption>Start with your reading habits, then adjust the extras.</figcaption></figure>
 
 <details class="guide-details">
diff --git a/docs/en/config/translation-engines.md b/docs/en/config/translation-engines.md
index 5d6a2aafa..2b7242c73 100644
--- a/docs/en/config/translation-engines.md
+++ b/docs/en/config/translation-engines.md
@@ -47,7 +47,7 @@ These are internal Google web endpoints with no guaranteed public free quota. Av
 | Use an existing provider | The corresponding Microsoft, Google, DeepL, or other service |
 | Trade a cloud key for a stable free quota | A **Cloud vendors** service: Google Cloud, Azure, Alibaba Cloud, Tencent Cloud, Baidu, or Volcengine, each with a monthly free character quota |
 | Explain sentences, tone, or expressions | An AI service with a working model and credentials |
-| Translate text locally | **Local model translation**, **Ollama (local)**, or available [Chrome local translation](/en/guide/chrome-translator) |
+| Translate text locally | **Local LLM (OpenAI-compatible)**, **Ollama (local)**, **Local model translation**, or available [Chrome local translation](/en/guide/chrome-translator) |
 
 FluentRead is free and open source. Third-party services may charge separately. A web chat subscription does not necessarily include API access.
 
@@ -252,6 +252,8 @@ See Tencent's [official integration guide](https://cloud.tencent.com/document/pr
 
 ## Local models
 
+For a locally hosted service that exposes an OpenAI-compatible Chat Completions API, select **Local LLM (OpenAI-compatible)** under aggregation platforms. Enter its **Base URL** (either a `/v1` base URL or the full `/v1/chat/completions` URL), API key, and model name. This service stores its key and URL separately and supports authenticated self-hosted endpoints.
+
 Install and run Ollama and download a model before connecting it. Performance depends on the model and computer.
 
 Pick **Ollama (local)** under aggregation platforms: it connects to `http://127.0.0.1:11434` by default and needs no API key; enter the name of a model you have pulled (for example `qwen3:8b`). If Ollama runs on another machine or port, enter the full `/v1/chat/completions` URL in **Server URL**. Browser extensions must be allowed as an origin: start Ollama with `OLLAMA_ORIGINS=*`, otherwise requests are rejected by CORS.
diff --git a/src/app/document-translation/index.ts b/src/app/document-translation/index.ts
index 1c95e8137..28e5641e4 100644
--- a/src/app/document-translation/index.ts
+++ b/src/app/document-translation/index.ts
@@ -34,6 +34,7 @@ export {useUiI18n} from '@/src/ui/i18n';
 export {default as GlossaryLibrarySelect} from '@/src/ui/components/GlossaryLibrarySelect.vue';
 export {
     filterAvailableTranslationServices,
+    filterSelectableTranslationServices,
     getTranslationServiceUnavailableMessage,
     supportsTranslationGlossary,
 } from '@/src/services/translation/capabilities';
diff --git a/src/app/translation/client.ts b/src/app/translation/client.ts
index 237bd3981..191a01246 100644
--- a/src/app/translation/client.ts
+++ b/src/app/translation/client.ts
@@ -10,7 +10,7 @@
  */
 
 import browser from 'webextension-polyfill';
-import {shouldSkipTranslationForTarget} from '@/src/core/language/detect';
+import {containsEnglishMonthDate, shouldSkipTranslationForTarget} from '@/src/core/language/detect';
 import {resolveConfiguredModel, services, servicesType} from '@/src/core/config/catalog';
 import {isModelThinkingEnabled} from '@/src/core/config/modelThinking';
 import {isNativeTranslationBatchEnabled} from '@/src/core/config/nativeBatch';
@@ -327,7 +327,8 @@ export async function translateText(origin: string, context: string = document.t
 
   assertTranslationCredentials(selectedService, selectedModel);
   // 如果目标语言与当前文本语言相同，直接返回原文
-  if (!skipLanguageDetection && shouldSkipTranslationForTarget(origin, selectedLanguages.targetLanguage)) {
+  if (!skipLanguageDetection && (containsEnglishMonthDate(origin)
+    || shouldSkipTranslationForTarget(origin, selectedLanguages.targetLanguage))) {
     return origin;
   }
 
@@ -443,7 +444,8 @@ export async function translateTextBatch(
   throwIfAborted(signal);
   // 与单条请求共用证据；快照固定目标语言，重试不重算索引，也不会把已跳过的槽重新提交。
   const pendingIndexes = origins.flatMap((origin, index) =>
-    skipLanguageDetection || !shouldSkipTranslationForTarget(origin, selectedLanguages.targetLanguage) ? [index] : []);
+    skipLanguageDetection || (!containsEnglishMonthDate(origin)
+      && !shouldSkipTranslationForTarget(origin, selectedLanguages.targetLanguage)) ? [index] : []);
   if (pendingIndexes.length === 0) return [...origins];
   const pendingOrigins = pendingIndexes.map(index => origins[index]!);
   const pageContext = await resolvePageContext(
diff --git a/src/core/config/catalog.ts b/src/core/config/catalog.ts
index 4dbd32387..ead9ccc51 100644
--- a/src/core/config/catalog.ts
+++ b/src/core/config/catalog.ts
@@ -71,8 +71,20 @@ export const services = {
     cerebras: "cerebras", // Cerebras
     deepinfra: "deepinfra", // DeepInfra
     perplexity: "perplexity", // Perplexity
+    localLlama: "localLlama", // 自托管 OpenAI-compatible LLM，支持 API Key 与自定义 Base URL
 };
 
+export const selectableTranslationServiceIds = new Set<string>([
+    services.ollama,
+    services.localLlama,
+    services.openrouter,
+    services.gemini,
+]);
+
+export function isSelectableTranslationService(service: string): boolean {
+    return selectableTranslationServiceIds.has(service);
+}
+
 /**
  * 云服务厂商的凭据字段名称。各家控制台对同一对密钥的叫法都不同，
  * 设置页表单、缺失凭据提示与连接测试文案统一从这里取名，避免三处各写一版。
@@ -151,6 +163,7 @@ export const servicesType = {
         services.openrouter,
         services.grok,
         services.newapi,
+        services.localLlama,
         ...referenceAiPlatformServices,
     ]),
     // 首批由 Vercel AI SDK 的 OpenAI-compatible provider 承接。其他 AI
@@ -174,6 +187,7 @@ export const servicesType = {
         services.openrouter,
         services.grok,
         services.newapi,
+        services.localLlama,
         ...referenceAiPlatformServices,
     ]),
     // 需要 token
@@ -204,6 +218,7 @@ export const servicesType = {
         services.openrouter,
         services.grok,
         services.newapi,
+        services.localLlama,
         // 本地 Ollama 默认无鉴权，不纳入密钥要求。
         ...referenceAiPlatformServices.filter((service) => service !== services.ollama),
         // 云服务厂商统一把主密钥存放在 token[service]。
@@ -236,6 +251,7 @@ export const servicesType = {
         services.openrouter,
         services.grok,
         services.newapi,
+        services.localLlama,
         ...referenceAiPlatformServices,
     ]),
     // 需要与主密钥配对的第二段密钥，统一存放在 secret[service]。
@@ -285,6 +301,7 @@ export const servicesType = {
         services.deeplx,
         services.newapi,
         services.azureOpenai,
+        services.localLlama,
     ]),
 
     isMachine: (service: string) => servicesType.machine.has(service),
@@ -470,6 +487,7 @@ export const defaultModelIds = {
     [services.deepinfra]: "Qwen/Qwen3.5-9B",
     [services.perplexity]: "sonar",
     [services.ollama]: "gemma3:4b",
+    [services.localLlama]: "llama-3.2-3b-instruct",
 } as const;
 
 export const models = new Map<string, Array<string>>([
@@ -513,6 +531,7 @@ export const models = new Map<string, Array<string>>([
     [services.deepinfra, [defaultModelIds[services.deepinfra], "Qwen/Qwen3.5-35B-A3B", "deepseek-ai/DeepSeek-V3.2", "meta-llama/Llama-3.3-70B-Instruct", customModelString]],
     [services.perplexity, [defaultModelIds[services.perplexity], "sonar-pro", "sonar-reasoning", customModelString]],
     [services.ollama, [defaultModelIds[services.ollama], "qwen3:8b", "gemma3:12b", "llama3.2:3b", "mistral:7b", customModelString]],
+    [services.localLlama, [defaultModelIds[services.localLlama], "llama-3.1-8b-instruct", "qwen2.5-7b-instruct", customModelString]],
 ]);
 
 // 每个需要模型选择的 AI 服务都把列表第一项作为开箱即用的默认模型。
@@ -654,6 +673,7 @@ export const options = {
         {value: services.deepinfra, label: "DeepInfra", catalogKind: "platform"},
         {value: services.perplexity, label: "Perplexity", catalogKind: "platform"},
         {value: services.ollama, label: "Ollama", description: "连接本机 Ollama，无需密钥，模型与数据都留在本地。", catalogKind: "platform", searchTerms: ["local localhost 本地"]},
+        {value: services.localLlama, label: "Local LLM (OpenAI-compatible)", description: "连接自托管 OpenAI 兼容模型服务，可设置 API Key 与接口地址。", catalogKind: "platform", searchTerms: ["local llama self-hosted vllm lm studio"]},
         {value: services.custom, label: "自定义接口", catalogKind: "platform"},
     ],
     display: [
diff --git a/src/core/config/constants.ts b/src/core/config/constants.ts
index 7e8385c07..3daa864f3 100644
--- a/src/core/config/constants.ts
+++ b/src/core/config/constants.ts
@@ -48,6 +48,9 @@ export function getMimoEndpoint(billingPlan: string, region: string): string {
 /** 本地 Ollama 的默认监听地址；用户可在代理地址中改为局域网主机。 */
 export const DEFAULT_OLLAMA_ENDPOINT = "http://127.0.0.1:11434/v1/chat/completions";
 
+/** Local LLM 默认兼容地址；用户可单独填写自托管端点并配置其 API Key。 */
+export const DEFAULT_LOCAL_LLM_ENDPOINT = "http://localhost:11434/v1/chat/completions";
+
 /** Azure AI Translator 的全球接入点；地域只通过请求头声明，域名保持不变。 */
 export const AZURE_TRANSLATOR_ENDPOINT = "https://api.cognitive.microsofttranslator.com/translate";
 
@@ -98,6 +101,7 @@ export const urls: any = {
     [services.deepinfra]: "https://api.deepinfra.com/v1/openai/chat/completions",
     [services.perplexity]: "https://api.perplexity.ai/chat/completions",
     [services.ollama]: DEFAULT_OLLAMA_ENDPOINT,
+    [services.localLlama]: DEFAULT_LOCAL_LLM_ENDPOINT,
     // 云服务厂商机器翻译。Azure、阿里云与火山引擎的实际域名由所选地域决定，
     // 这里登记默认地域的地址，供凭据绑定与设置页展示使用。
     [services.googleCloudTranslation]: "https://translation.googleapis.com/language/translate/v2",
diff --git a/src/core/config/model.ts b/src/core/config/model.ts
index d101b528f..52ccf444e 100644
--- a/src/core/config/model.ts
+++ b/src/core/config/model.ts
@@ -415,6 +415,7 @@ export class Config {
     translationCacheMaxBytes: number; // 翻译缓存内容容量上限（字节）
     translationCacheMaxEntries: number; // 翻译缓存条数上限
     enableAIContext: boolean; // 是否为 AI 翻译附加网页上下文
+    outputFilter: string; // 注入网页前从译文中移除的正则匹配
     glossaryEnabled: boolean; // 是否在支持的翻译服务中使用本地术语库
     glossaryLibraries: GlossaryLibrary[]; // 有序术语库；首个匹配译名优先
     documentGlossaryIds: string[] | null; // 文档术语选择；null 跟随全局，空数组停用
@@ -619,6 +620,7 @@ export class Config {
         this.translationCacheMaxBytes = DEFAULT_TRANSLATION_CACHE_MAX_BYTES;
         this.translationCacheMaxEntries = DEFAULT_TRANSLATION_CACHE_MAX_ENTRIES;
         this.enableAIContext = false; // 默认关闭 AI 智能上下文，避免意外增加请求体和费用
+        this.outputFilter = '';
         this.glossaryEnabled = false;
         this.glossaryLibraries = [];
         this.documentGlossaryIds = null;
@@ -1508,6 +1510,7 @@ export function normalizeConfig(value: unknown): Config {
         },
     );
     normalized.enableAIMultiSegment = source.enableAIMultiSegment === true;
+    normalized.outputFilter = typeof source.outputFilter === 'string' ? source.outputFilter : '';
     return normalized;
 }
 
diff --git a/src/core/language/detect.ts b/src/core/language/detect.ts
index 64ebeea2e..e61aec38d 100644
--- a/src/core/language/detect.ts
+++ b/src/core/language/detect.ts
@@ -14,6 +14,11 @@ import {identifyTextLanguage} from './identify';
 /** Chrome LanguageDetector 结果低于此边界时按未知语言处理。 */
 export const MIN_CHROME_LANGUAGE_CONFIDENCE = 0.4;
 
+/** 识别独立英文日历日期，避免把页面时间标签误送去翻译。 */
+export function containsEnglishMonthDate(text: string): boolean {
+    return /\b(?:Jan(?:uary)?|Feb(?:ruary)?|Mar(?:ch)?|Apr(?:il)?|May|Jun(?:e)?|Jul(?:y)?|Aug(?:ust)?|Sep(?:tember)?|Oct(?:ober)?|Nov(?:ember)?|Dec(?:ember)?)\.?\s+\d{1,2}(?:st|nd|rd|th)?(?:,?\s+\d{4})?\b|\b\d{1,2}(?:st|nd|rd|th)?\s+(?:Jan(?:uary)?|Feb(?:ruary)?|Mar(?:ch)?|Apr(?:il)?|May|Jun(?:e)?|Jul(?:y)?|Aug(?:ust)?|Sep(?:tember)?|Oct(?:ober)?|Nov(?:ember)?|Dec(?:ember)?)\.?[,]?\s+\d{4}\b/iu.test(text);
+}
+
 /**
  * 返回文本的规范语言代码。可信识别结果优先；否则使用统计最佳猜测，供朗读音色、本地模型源语言等
  * 需要猜测的场景使用。普通话书写体系不明确时返回 cmn，无法识别返回 und。该结果不能单独作为跳过依据。
diff --git a/src/core/translation/text.ts b/src/core/translation/text.ts
index b98a435ac..1d51e0304 100644
--- a/src/core/translation/text.ts
+++ b/src/core/translation/text.ts
@@ -21,6 +21,16 @@ import {
     normalizeMinTranslationTextLength,
 } from '@/src/core/config/pageTranslation';
 
+/** 注入网页前按用户正则移除模型标记；空值或无效表达式保留原译文。 */
+export function applyTranslationOutputFilter(text: string, pattern: string): string {
+    if (!pattern.trim()) return text;
+    try {
+        return text.replace(new RegExp(pattern, 'gs'), '');
+    } catch {
+        return text;
+    }
+}
+
 const identifierPatterns = [
     /^https?:\/\/\S+$/iu,
     /^(?:[a-z0-9-]+\.)+[a-z]{2,}(?:[:/?#]\S*)?$/iu,
diff --git a/src/features/full-page-translation/content/plainText.ts b/src/features/full-page-translation/content/plainText.ts
new file mode 100644
index 000000000..7033acbf2
--- /dev/null
+++ b/src/features/full-page-translation/content/plainText.ts
@@ -0,0 +1,47 @@
+/**
+ * @file src/features/full-page-translation/content/plainText.ts
+ * 文件职责：把浏览器直接打开的 .txt 文档临时转换为可发现的段落节点，并在全文翻译结束时恢复原始 pre。
+ * 主要内容：校验 .txt URL 与 body > pre 结构、按空行拆分段落、创建 FluentRead 专属容器，并以原节点身份执行可逆恢复。
+ * 模块边界：本模块只处理纯文本页面的临时 DOM 适配，不发现翻译候选、不发起请求、不保存配置；会话启动与恢复由全文翻译 runtime 调用。
+ */
+
+interface PlainTextTransformation {
+    pre: HTMLPreElement;
+    container: HTMLDivElement;
+}
+
+let activeTransformation: PlainTextTransformation | null = null;
+
+export function transformPlainTextPage(documentRef: Document = document): boolean {
+    if (activeTransformation?.container.isConnected) return true;
+    activeTransformation = null;
+    const pathname = documentRef.location?.pathname;
+    if (!pathname?.toLowerCase().endsWith('.txt')) return false;
+
+    const body = documentRef.body;
+    const pre = body.querySelector(':scope > pre');
+    if (pre?.tagName.toLowerCase() !== 'pre') return false;
+    const paragraphs = (pre.textContent || '').split(/\n\s*\n/).map((value) => value.trim()).filter(Boolean);
+    if (paragraphs.length === 0) return false;
+
+    const container = documentRef.createElement('div');
+    container.id = 'fluent-read-plain-text';
+    container.style.cssText = 'white-space: pre-wrap; font-family: monospace; padding: 8px; line-height: 1.6;';
+    for (const paragraph of paragraphs) {
+        const element = documentRef.createElement('p');
+        element.textContent = paragraph;
+        element.style.cssText = 'margin: 0.5em 0;';
+        container.appendChild(element);
+    }
+    pre.replaceWith(container);
+    activeTransformation = {pre: pre as HTMLPreElement, container};
+    return true;
+}
+
+export function restorePlainTextPage(): void {
+    const transformation = activeTransformation;
+    activeTransformation = null;
+    if (transformation?.container.isConnected) {
+        transformation.container.replaceWith(transformation.pre);
+    }
+}
diff --git a/src/features/full-page-translation/content/translationConfigSnapshot.ts b/src/features/full-page-translation/content/translationConfigSnapshot.ts
index 67c24f9ec..1adc3ab36 100644
--- a/src/features/full-page-translation/content/translationConfigSnapshot.ts
+++ b/src/features/full-page-translation/content/translationConfigSnapshot.ts
@@ -16,6 +16,7 @@ export interface FullPageTranslationConfigSnapshot {
     useCache: boolean;
     enableAIContext: boolean;
     enableAIMultiSegment: boolean;
+    outputFilter?: string;
     /** 缺省兼容既有会话，原生服务默认开启；新会话显式冻结服务独立偏好。 */
     enableNativeBatch?: boolean;
     displayMode: 'bilingual' | 'single';
diff --git a/src/features/full-page-translation/content/translationRequest.ts b/src/features/full-page-translation/content/translationRequest.ts
index 4c4af731f..f339794d4 100644
--- a/src/features/full-page-translation/content/translationRequest.ts
+++ b/src/features/full-page-translation/content/translationRequest.ts
@@ -6,6 +6,7 @@
  */
 import {resolveConfiguredModel, services, servicesType} from '@/src/core/config/catalog';
 import {styles} from '@/src/core/config/constants';
+import {applyTranslationOutputFilter} from '@/src/core/translation/text';
 import {
     parseTranslationSlots,
     serializeTranslationSlots,
@@ -41,6 +42,7 @@ export function getTranslationInvocationIdentity(snapshot: FullPageTranslationCo
     return JSON.stringify([
         snapshot.profileId ?? '', snapshot.service, snapshot.model, snapshot.thinking,
         snapshot.sourceLanguage, snapshot.targetLanguage, snapshot.displayMode, snapshot.style,
+        snapshot.outputFilter ?? '',
         snapshot.longParagraphLineBreak ?? false, snapshot.translationBeforeOriginal ?? false,
         snapshot.enableAIContext, snapshot.enableAIMultiSegment, snapshot.enableNativeBatch !== false,
         snapshot.glossaryRevision, snapshot.glossaryIds,
@@ -145,6 +147,7 @@ export function captureFullPageTranslationConfig(
         useCache: config.useCache,
         enableAIContext: config.enableAIContext,
         enableAIMultiSegment: config.enableAIMultiSegment,
+        outputFilter: config.outputFilter,
         enableNativeBatch: isNativeTranslationBatchEnabled(service, config.nativeBatchTranslationEnabled),
         displayMode: overrides.displayMode
             ?? (config.display === styles.bilingualTranslation ? 'bilingual' : 'single'),
@@ -841,7 +844,7 @@ async function translateTextSlotsDirectly(
     return translateSlotsIndividually(origins, snapshot, signal, queueSession, context);
 }
 
-export async function translateTextSlots(
+async function translateTextSlotsRaw(
     origins: readonly string[],
     snapshot: FullPageTranslationConfigSnapshot,
     signal?: AbortSignal,
@@ -882,7 +885,7 @@ export async function translateTextSlots(
             addProse(text.slice(cursor));
             return pieces;
         });
-        const translations = await translateTextSlots(prose, snapshot, signal, queueSession, fullPageSession, forceFailedRequest, batchOwner);
+        const translations = await translateTextSlotsRaw(prose, snapshot, signal, queueSession, fullPageSession, forceFailedRequest, batchOwner);
         if (translations.length !== prose.length) return [];
         return parts.map(pieces => pieces.map(piece => typeof piece === 'number' ? translations[piece] : piece).join(''));
     }
@@ -973,3 +976,18 @@ export async function translateTextSlots(
 
     return execute(signal, queueSession);
 }
+
+export async function translateTextSlots(
+    origins: readonly string[],
+    snapshot: FullPageTranslationConfigSnapshot,
+    signal?: AbortSignal,
+    queueSession?: TranslationQueueSession,
+    fullPageSession?: FullPageTranslationSessionCache,
+    forceFailedRequest = false,
+    batchOwner?: Element,
+): Promise<string[]> {
+    const translations = await translateTextSlotsRaw(
+        origins, snapshot, signal, queueSession, fullPageSession, forceFailedRequest, batchOwner,
+    );
+    return translations.map(translation => applyTranslationOutputFilter(translation, snapshot.outputFilter ?? ''));
+}
diff --git a/src/features/settings/ui/SettingsSections.vue b/src/features/settings/ui/SettingsSections.vue
index 067d99223..bb2fea383 100644
--- a/src/features/settings/ui/SettingsSections.vue
+++ b/src/features/settings/ui/SettingsSections.vue
@@ -313,6 +313,13 @@
 
     <!-- 高级选项 -->
     <section v-if="hasVisitedSection('settings-advanced')" v-show="props.activeSection === 'settings-advanced'" id="settings-advanced" class="settings-section">
+      <SettingsPanel name="translation-output-filter" :active="props.activePanel">
+        <SettingsGroup title="译文过滤" description="在译文显示前移除匹配内容；留空时不过滤">
+          <SettingsItem label="过滤正则表达式" description="使用 JavaScript 正则表达式；例如 <\|channel>.*?<channel\|> 可移除模型内部标记">
+            <el-input v-model="config.outputFilter" type="textarea" :rows="2" aria-label="译文过滤正则表达式" />
+          </SettingsItem>
+        </SettingsGroup>
+      </SettingsPanel>
       <SettingsPanel name="recognition" :active="props.activePanel">
 <SettingsGroup :title="t('settings.pageRecognition.title')">
         <SettingsItem :label="t('settings.pageRecognition.allNodes')" :description="t('settings.pageRecognition.description')">
@@ -1186,6 +1193,7 @@ const createServiceCompute = (serviceSource: ServiceSource) => ({
   cloudRegionOptions: computed(() => cloudRegionOptions[serviceSource.value] || []),
   defaultCloudRegion: computed(() => getDefaultCloudRegion(serviceSource.value)),
   showOllamaEndpoint: computed(() => serviceSource.value === services.ollama),
+  showLocalLlamaEndpoint: computed(() => serviceSource.value === services.localLlama),
   model: computed(() => models.get(serviceSource.value) || []),
   showCustom: computed(() => isCustomOpenAIProviderId(serviceSource.value)),
   showCustomOpenAI: computed(() => Boolean(getCustomOpenAIProvider(config.value.customOpenAIProviders, serviceSource.value))),
diff --git a/src/features/settings/ui/services/ServiceConfiguration.vue b/src/features/settings/ui/services/ServiceConfiguration.vue
index 3866650d9..181bc0042 100644
--- a/src/features/settings/ui/services/ServiceConfiguration.vue
+++ b/src/features/settings/ui/services/ServiceConfiguration.vue
@@ -147,6 +147,16 @@
       </div>
     </div>
 
+    <div v-if="compute.showLocalLlamaEndpoint" class="connection-field" data-local-llm-endpoint>
+      <div class="connection-field-label">
+        <strong>Base URL</strong>
+        <FieldHelp :content="translateLegacy('自托管 OpenAI 兼容服务地址；可填写以 /v1 结尾的 Base URL 或完整 Chat Completions 接口地址')" />
+      </div>
+      <div class="connection-field-control">
+        <el-input v-model="config.proxy[service]" aria-label="Local LLM Base URL" :placeholder="DEFAULT_LOCAL_LLM_ENDPOINT" />
+      </div>
+    </div>
+
     <div v-if="compute.showToken && compute.showServiceSecret" class="connection-field credential-field" :data-cloud-credential="compute.showCloudVendor ? 'token' : undefined">
       <div class="connection-field-label">
         <strong>{{ compute.showCloudVendor ? compute.cloudCredentialLabels.token : 'API Key' }}</strong>
@@ -470,7 +480,7 @@ import { DEFAULT_DEEPLX_ENDPOINT, requiresDeepLXToken } from '@/src/core/config/
 import { getDeepLEndpoint } from '@/src/core/config/deepl'
 import browser from 'webextension-polyfill'
 import { requestConfigSave, waitForConfigPersistenceQueue } from '@/src/services/config/store'
-import { CONNECTION_TEST_MESSAGE, DEFAULT_OLLAMA_ENDPOINT, getAliyunTranslationEndpoint, getMimoEndpoint, MINIMAX_ENDPOINTS } from '@/src/core/config/constants'
+import { CONNECTION_TEST_MESSAGE, DEFAULT_LOCAL_LLM_ENDPOINT, DEFAULT_OLLAMA_ENDPOINT, getAliyunTranslationEndpoint, getMimoEndpoint, MINIMAX_ENDPOINTS } from '@/src/core/config/constants'
 import { chromeTranslationPreparationStore } from '@/src/platform/browser/chromeTranslationPreparationRequest'
 import { ElMessage, ElTabs, ElTabPane } from 'element-plus'
 import 'element-plus/es/components/tabs/style/css'
diff --git a/src/providers/translation/ai-sdk/endpoints.ts b/src/providers/translation/ai-sdk/endpoints.ts
index 178a469da..0d4ebf531 100644
--- a/src/providers/translation/ai-sdk/endpoints.ts
+++ b/src/providers/translation/ai-sdk/endpoints.ts
@@ -65,6 +65,7 @@ export const AI_SDK_COMMON_SERVICE_IDS = Object.freeze([
     services.siliconCloud,
     services.openrouter,
     services.grok,
+    services.localLlama,
     // OpenAI 兼容平台使用标准 chat/completions，直接复用通用路由。
     ...referenceAiPlatformServices,
 ]);
@@ -177,6 +178,9 @@ export function getAiSdkEndpointRoute(service: string): AiSdkEndpointRoute | nul
 
 function resolveCommonEndpoint(service: string, config: AiSdkEndpointConfig): string {
     const proxy = config.proxy?.[service]?.trim();
+    if (service === services.localLlama) {
+        return normalizeCustomEndpoint(proxy || urls[service], 'Local LLM Base URL');
+    }
     if (proxy) return proxy;
 
     if (service === services.minimax) {
diff --git a/src/services/translation/capabilities.ts b/src/services/translation/capabilities.ts
index a14f74a37..164ddea0a 100644
--- a/src/services/translation/capabilities.ts
+++ b/src/services/translation/capabilities.ts
@@ -6,7 +6,7 @@
  * 模块边界：本文件位于翻译 application service 层，负责用例编排和端口契约；不挂载页面 UI，且不应把某家供应商的网络细节扩散到 feature，具体 HTTP 协议由 providers/platform 实现。
  */
 
-import {services, servicesType} from '@/src/core/config/catalog';
+import {isSelectableTranslationService, services, servicesType} from '@/src/core/config/catalog';
 import {isNativeBatchTranslationService} from '@/src/core/config/nativeBatch';
 import {
     browserCapabilities,
@@ -75,3 +75,12 @@ export function filterAvailableTranslationServices<TOption extends {readonly val
 ): TOption[] {
     return options.filter((option) => isTranslationServiceAvailable(option.value, capabilities));
 }
+
+/** 保留 fork 的精简服务选择策略，同时继续隐藏当前浏览器不可用的选项。 */
+export function filterSelectableTranslationServices<TOption extends {readonly value: string}>(
+    options: readonly TOption[],
+    capabilities: BrowserCapabilities = browserCapabilities,
+): TOption[] {
+    return filterAvailableTranslationServices(options, capabilities)
+        .filter(option => isSelectableTranslationService(option.value));
+}
diff --git a/src/ui/view-model/serviceCatalog.ts b/src/ui/view-model/serviceCatalog.ts
index 51b8abb5f..03e363045 100644
--- a/src/ui/view-model/serviceCatalog.ts
+++ b/src/ui/view-model/serviceCatalog.ts
@@ -65,6 +65,7 @@ const serviceWebsites = {
   cerebras: 'https://cloud.cerebras.ai/',
   deepinfra: 'https://deepinfra.com/dash',
   perplexity: 'https://www.perplexity.ai/account/api',
+  localLlama: 'https://platform.openai.com/docs/api-reference/chat',
 } satisfies Record<keyof typeof services, string>
 
 /**
diff --git a/tests/browserCapabilities.test.ts b/tests/browserCapabilities.test.ts
index 29488be92..5164317de 100644
--- a/tests/browserCapabilities.test.ts
+++ b/tests/browserCapabilities.test.ts
@@ -11,6 +11,7 @@ import {services} from '@/src/core/config/catalog';
 import {
     CHROME_TRANSLATOR_UNAVAILABLE_MESSAGE,
     filterAvailableTranslationServices,
+    filterSelectableTranslationServices,
     getTranslationServiceUnavailableMessage,
     isTranslationServiceAvailable,
     supportsTranslationBatch,
@@ -187,6 +188,17 @@ describe('translation service capability contract', () => {
         expect(options).toHaveLength(2);
     });
 
+    it('只向 fork 的选择器暴露三个指定 AI 服务', () => {
+        const options = [
+            {value: services.microsoft},
+            {value: services.localLlama},
+            {value: services.openrouter},
+            {value: services.gemini},
+        ] as const;
+        expect(filterSelectableTranslationServices(options, firefox)).toEqual(options.slice(1));
+        expect(filterSelectableTranslationServices(options)).toEqual(options.slice(1));
+    });
+
     it('只把明确实现数组协议的 provider 标记为可批量翻译', () => {
         expect(supportsTranslationBatch(services.microsoft)).toBe(true);
         expect(supportsTranslationBatch(services.freeTranslation)).toBe(true);
diff --git a/tests/translationLanguage.test.ts b/tests/translationLanguage.test.ts
index 25fbe45ea..0d7c64ab5 100644
--- a/tests/translationLanguage.test.ts
+++ b/tests/translationLanguage.test.ts
@@ -11,9 +11,15 @@ vi.mock('@/src/services/config/store', () => ({
 }));
 
 import {resolveTranslationLanguages} from '@/src/core/translation/languages';
+import {containsEnglishMonthDate} from '@/src/core/language/detect';
 import {getTranslationLanguages} from '@/src/services/translation/languages';
 
 describe('翻译请求语言隔离', () => {
+    it('识别常见英文月份日期并忽略 HTML 标签', () => {
+        expect(containsEnglishMonthDate('26 April 2026')).toBe(true);
+        expect(containsEnglishMonthDate('<time>Apr 25, 2026</time>')).toBe(true);
+        expect(containsEnglishMonthDate('April release notes')).toBe(false);
+    });
     it('优先使用请求级语言而不需要改写默认配置', () => {
         expect(getTranslationLanguages({
             sourceLanguage: 'en',
```
