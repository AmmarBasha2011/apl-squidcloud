Last updated: 2026-12-22

# مكتبة squidcloud للغة APL

مكتبة squidcloud للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `squidcloud`.

## التثبيت

```
عمار مكتبة تحميل squidcloud
```

أو من داخل مشروعك:

```apl
استورد squidcloud
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `squidcloud`، فلازم تكون متسطبة:

```
pip install squidcloud-client
```

## الكلمات اللي بتضيفها

**214 عنصراً عربياً** (الدوال: 206، الثوابت: 8).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `مكتبة_أنواع_إنشاء_بدف_ديمينسيونس_خيارات` | `squidcloud.types.CreatePdfDimensionsOptions` | دالة |
| `مكتبة_أنواع_إنشاء_بدف_فورمات_خيارات` | `squidcloud.types.CreatePdfFormatOptions` | دالة |
| `مكتبة_أنواع_اجينت_اوديت_سجل_حدّث_ينتري` | `squidcloud.types.AgentAuditLogUpdateEntry` | دالة |
| `مكتبة_أنواع_اجينت_اوديت_سجل_صفّي` | `squidcloud.types.AgentAuditLogFilter` | دالة |
| `مكتبة_أنواع_اجينت_اوديت_سجل_ينتري` | `squidcloud.types.AgentAuditLogEntry` | دالة |
| `مكتبة_أنواع_جبت_يماج_خيارات` | `squidcloud.types.GptImageOptions` | دالة |
| `مكتبة_أنواع_جواردريلس_خيارات` | `squidcloud.types.GuardrailsOptions` | دالة |
| `مكتبة_أنواع_ستابل_ديفوسيون_خيارات` | `squidcloud.types.StableDiffusionOptions` | دالة |
| `مكتبة_أنواع_سيسيون` | `squidcloud.types.Session` | دالة |
| `مكتبة_أنواع_سيسيون_مدة_حياة` | `squidcloud.types.SessionTtl` | دالة |
| `مكتبة_أنواع_فلوكس_خيارات` | `squidcloud.types.FluxOptions` | دالة |
| `مكتبة_أنواع_قائمة_اجينت_اوديت_لوجس_ريسبونس` | `squidcloud.types.ListAgentAuditLogsResponse` | دالة |
| `مكتبة_أنواع_قائمة_سيسيونس_ريسبونس` | `squidcloud.types.ListSessionsResponse` | دالة |
| `مكتبة_أنواع_قائمة_سيسيونس_صفّي` | `squidcloud.types.ListSessionsFilter` | دالة |
| `مكتبة_أنواع_قائمة_كنوليدج_أساس_اوديت_لوجس_ريسبونس` | `squidcloud.types.ListKnowledgeBaseAuditLogsResponse` | دالة |
| `مكتبة_أنواع_كنوليدج_أساس_اوديت_سجل_صفّي` | `squidcloud.types.KnowledgeBaseAuditLogFilter` | دالة |
| `مكتبة_أنواع_كنوليدج_أساس_اوديت_سجل_ينتري` | `squidcloud.types.KnowledgeBaseAuditLogEntry` | دالة |
| `مكتبة_أنواع_كنوليدج_أساس_سيرتش_خيارات` | `squidcloud.types.KnowledgeBaseSearchOptions` | دالة |
| `مكتبة_أنواع_لينيج_ترانسفورماتيون_ينبوت` | `squidcloud.types.LineageTransformationInput` | دالة |
| `مكتبة_أنواع_لينيج_سيستيم_فلو` | `squidcloud.types.LineageSystemFlow` | دالة |
| `مكتبة_أنواع_لينيج_فيلد` | `squidcloud.types.LineageField` | دالة |
| `مكتبة_أنواع_لينيج_كونتينت_ينبوت` | `squidcloud.types.LineageContentInput` | دالة |
| `مكتبة_أنواع_لينيج_مابينج_ينبوت` | `squidcloud.types.LineageMappingInput` | دالة |
| `مكتبة_أنواع_لينيج_هينتس` | `squidcloud.types.LineageHints` | دالة |
| `مكتبة_أنواع_لينيج_يفيدينك_ينبوت` | `squidcloud.types.LineageEvidenceInput` | دالة |
| `مكتبة_أنواع_م_جد_مطابقات_خيارات` | `squidcloud.types.MmFindMatchesOptions` | دالة |
| `مكتبة_أنواع_م_قائمة_ينتيتيس_خيارات` | `squidcloud.types.MmListEntitiesOptions` | دالة |
| `مكتبة_أنواع_م_كاتيجوري` | `squidcloud.types.MmCategory` | دالة |
| `مكتبة_أنواع_م_ينتيتي` | `squidcloud.types.MmEntity` | دالة |
| `مكتبة_أنواع_ملف_كونتيكست_ريكويست` | `squidcloud.types.FileContextRequest` | دالة |
| `مكتبة_أنواع_موديل_يد_سبيك` | `squidcloud.types.ModelIdSpec` | دالة |
| `مكتبة_أنواع_نص_كونتيكست_ريكويست` | `squidcloud.types.TextContextRequest` | دالة |
| `مكتبة_أنواع_وبسيرت_اجينت_خيارات` | `squidcloud.types.UpsertAgentOptions` | دالة |
| `مكتبة_أنواع_ويب_شورت_ورل_بولك_ريسبونس` | `squidcloud.types.WebShortUrlBulkResponse` | دالة |
| `مكتبة_أنواع_ويب_شورت_ورل_ريسبونس` | `squidcloud.types.WebShortUrlResponse` | دالة |
| `مكتبة_أنواع_ويب_ي_سيرتش_ريسبونس` | `squidcloud.types.WebAiSearchResponse` | دالة |
| `مكتبة_أنواع_ي_اجينت` | `squidcloud.types.AiAgent` | دالة |
| `مكتبة_أنواع_ي_اجينت_سيكوريتي_خيارات` | `squidcloud.types.AiAgentSecurityOptions` | دالة |
| `مكتبة_أنواع_ي_اجينت_مكب_سيرفير_إعداد` | `squidcloud.types.AiAgentMcpServerConfig` | دالة |
| `مكتبة_أنواع_ي_اجينت_ميموري_خيارات` | `squidcloud.types.AiAgentMemoryOptions` | دالة |
| `مكتبة_أنواع_ي_اجينت_يكسيكوتيون_بلان_خيارات` | `squidcloud.types.AiAgentExecutionPlanOptions` | دالة |
| `مكتبة_أنواع_ي_ادفيسور_خيارات` | `squidcloud.types.AiAdvisorOptions` | دالة |
| `مكتبة_أنواع_ي_اسك_خيارات` | `squidcloud.types.AiAskOptions` | دالة |
| `مكتبة_أنواع_ي_اوديو_إنشاء_سبيتش_خيارات` | `squidcloud.types.AiAudioCreateSpeechOptions` | دالة |
| `مكتبة_أنواع_ي_برومبت_ينجيكتيون_خيارات` | `squidcloud.types.AiPromptInjectionOptions` | دالة |
| `مكتبة_أنواع_ي_بي_خيارات` | `squidcloud.types.AiPiiOptions` | دالة |
| `مكتبة_أنواع_ي_تشات_برومبت_كوتاس` | `squidcloud.types.AiChatPromptQuotas` | دالة |
| `مكتبة_أنواع_ي_تشات_خيارات` | `squidcloud.types.AiChatOptions` | دالة |
| `مكتبة_أنواع_ي_ستروكتوريد_اوتبوت_فورمات` | `squidcloud.types.AiStructuredOutputFormat` | دالة |
| `مكتبة_أنواع_ي_سيسيون_كونتيكست` | `squidcloud.types.AiSessionContext` | دالة |
| `مكتبة_أنواع_ي_سيكوريتي_كلاسيفير_خيارات` | `squidcloud.types.AiSecurityClassifierOptions` | دالة |
| `مكتبة_أنواع_ي_فونكتيون_اتريبوتيس` | `squidcloud.types.AiFunctionAttributes` | دالة |
| `مكتبة_أنواع_ي_فونكتيون_بارام` | `squidcloud.types.AiFunctionParam` | دالة |
| `مكتبة_أنواع_ي_فونكتيون_ميتاداتا` | `squidcloud.types.AiFunctionMetadata` | دالة |
| `مكتبة_أنواع_ي_كنوليدج_أساس` | `squidcloud.types.AiKnowledgeBase` | دالة |
| `مكتبة_أنواع_ي_كنوليدج_أساس_جراف_إعداد` | `squidcloud.types.AiKnowledgeBaseGraphConfig` | دالة |
| `مكتبة_أنواع_ي_كنوليدج_أساس_جراف_سيرتش_خيارات` | `squidcloud.types.AiKnowledgeBaseGraphSearchOptions` | دالة |
| `مكتبة_أنواع_ي_كنوليدج_أساس_جراف_صفّي` | `squidcloud.types.AiKnowledgeBaseGraphFilter` | دالة |
| `مكتبة_أنواع_ي_كنوليدج_أساس_جراف_كونسيبتس_إعداد` | `squidcloud.types.AiKnowledgeBaseGraphConceptsConfig` | دالة |
| `مكتبة_أنواع_ي_كنوليدج_أساس_جراف_مسار_فاسيت_إعداد` | `squidcloud.types.AiKnowledgeBaseGraphPathFacetConfig` | دالة |
| `مكتبة_أنواع_ي_كنوليدج_أساس_ميتاداتا_فيلد` | `squidcloud.types.AiKnowledgeBaseMetadataField` | دالة |
| `مكتبة_أنواع_ي_كنوليدج_أساس_يكستيرنال_ساورك` | `squidcloud.types.AiKnowledgeBaseExternalSource` | دالة |
| `مكتبة_أنواع_ي_كنوليدج_أساس_يكستيرنال_ساورك_تريتس` | `squidcloud.types.AiKnowledgeBaseExternalSourceTraits` | دالة |
| `مكتبة_أنواع_ي_كونتيكست_ملف_خيارات` | `squidcloud.types.AiContextFileOptions` | دالة |
| `مكتبة_أنواع_ي_كونتيكست_نص_خيارات` | `squidcloud.types.AiContextTextOptions` | دالة |
| `مكتبة_أنواع_ي_كونيكتيد_اجينت_ميتاداتا` | `squidcloud.types.AiConnectedAgentMetadata` | دالة |
| `مكتبة_أنواع_ي_كونيكتيد_كنوليدج_أساس_ميتاداتا` | `squidcloud.types.AiConnectedKnowledgeBaseMetadata` | دالة |
| `مكتبة_أنواع_ي_كونيكتيد_ينتيجراتيون_ميتاداتا` | `squidcloud.types.AiConnectedIntegrationMetadata` | دالة |
| `مكتبة_أنواع_ي_كويري_اناليز_ريسولتس_خيارات` | `squidcloud.types.AiQueryAnalyzeResultsOptions` | دالة |
| `مكتبة_أنواع_ي_كويري_جينيرات_كويري_خيارات` | `squidcloud.types.AiQueryGenerateQueryOptions` | دالة |
| `مكتبة_أنواع_ي_كويري_خيارات` | `squidcloud.types.AiQueryOptions` | دالة |
| `مكتبة_أنواع_ي_كويري_سيليكت_كوليكتيونس_خيارات` | `squidcloud.types.AiQuerySelectCollectionsOptions` | دالة |
| `مكتبة_أنواع_ي_كويري_فاليدات_ويث_ي_خيارات` | `squidcloud.types.AiQueryValidateWithAiOptions` | دالة |
| `مكتبة_أنواع_ي_ملف_ورل` | `squidcloud.types.AiFileUrl` | دالة |
| `مكتبة_أنواع_ي_موديل_راوتينج_خيارات` | `squidcloud.types.AiModelRoutingOptions` | دالة |
| `مكتبة_أنواع_ي_موديل_راوتينج_ستيب` | `squidcloud.types.AiModelRoutingStep` | دالة |
| `مكتبة_أنواع_ي_موديل_راوتينج_نتيجة` | `squidcloud.types.AiModelRoutingResult` | دالة |
| `مكتبة_أنواع_ي_وساج_اتريبوتيون` | `squidcloud.types.AiUsageAttribution` | دالة |
| `مكتبة_أنواع_يكستراكت_بيانات_فروم_دوكومينت_خيارات` | `squidcloud.types.ExtractDataFromDocumentOptions` | دالة |
| `مكتبة_أنواع_يمبيدينج_موديل_يد_سبيك` | `squidcloud.types.EmbeddingModelIdSpec` | دالة |
| `مكتبة_أنواع_ينتيجراتيون_موديل_سبيك` | `squidcloud.types.IntegrationModelSpec` | دالة |
| `مكتبة_أنواع_ينتيجراتيون_يمبيدينج_موديل_سبيك` | `squidcloud.types.IntegrationEmbeddingModelSpec` | دالة |
| `مكتبة_دومين_تيمبلات_بارس_سكويد_ريجيون` | `squidcloud.domain_template.parse_squid_region` | دالة |
| `مكتبة_دومين_تيمبلات_ريسولف_باكيند_دومين` | `squidcloud.domain_template.resolve_backend_domain` | دالة |
| `مكتبة_دومين_تيمبلات_ريندير_دومين_تيمبلات` | `squidcloud.domain_template.render_domain_template` | دالة |
| `مكتبة_سيسيونس_سيسيونس_كلينت` | `squidcloud.sessions.SessionsClient` | دالة |
| `مكتبة_سيسيونس_سيسيونس_كلينت_احذف` | `squidcloud.sessions.SessionsClient.delete` | دالة |
| `مكتبة_سيسيونس_سيسيونس_كلينت_جلب` | `squidcloud.sessions.SessionsClient.get` | دالة |
| `مكتبة_سيسيونس_سيسيونس_كلينت_قائمة` | `squidcloud.sessions.SessionsClient.list` | دالة |
| `مكتبة_سيسيونس_سيسيونس_كلينت_وبسيرت` | `squidcloud.sessions.SessionsClient.upsert` | دالة |
| `مكتبة_كلينت_سكويد` | `squidcloud.client.Squid` | دالة |
| `مكتبة_كلينت_سكويد_أغلق` | `squidcloud.client.Squid.close` | دالة |
| `مكتبة_كلينت_سكويد_جلب_ويبهوك_ورل` | `squidcloud.client.Squid.get_webhook_url` | دالة |
| `مكتبة_كلينت_سكويد_سيسيونس` | `squidcloud.client.Squid.sessions` | دالة |
| `مكتبة_كلينت_سكويد_ماتشماكينج` | `squidcloud.client.Squid.matchmaking` | دالة |
| `مكتبة_كلينت_سكويد_ويب` | `squidcloud.client.Squid.web` | دالة |
| `مكتبة_كلينت_سكويد_ي` | `squidcloud.client.Squid.ai` | دالة |
| `مكتبة_كلينت_سكويد_يكستراكتيون` | `squidcloud.client.Squid.extraction` | دالة |
| `مكتبة_كلينت_سكويد_يكسيكوت_فونكتيون` | `squidcloud.client.Squid.execute_function` | دالة |
| `مكتبة_كلينت_سكويد_يكسيكوت_ويبهوك` | `squidcloud.client.Squid.execute_webhook` | دالة |
| `مكتبة_كلينت_سكويد_يكسيكوت_ي_كويري` | `squidcloud.client.Squid.execute_ai_query` | دالة |
| `مكتبة_ماتشماكينج_ماتشماكينج_كلينت` | `squidcloud.matchmaking.MatchmakingClient` | دالة |
| `مكتبة_ماتشماكينج_ماتشماكينج_كلينت_أدرج_ينتيتيس` | `squidcloud.matchmaking.MatchmakingClient.insert_entities` | دالة |
| `مكتبة_ماتشماكينج_ماتشماكينج_كلينت_إنشاء_طابق_ماكير` | `squidcloud.matchmaking.MatchmakingClient.create_match_maker` | دالة |
| `مكتبة_ماتشماكينج_ماتشماكينج_كلينت_احذف_طابق_ماكير` | `squidcloud.matchmaking.MatchmakingClient.delete_match_maker` | دالة |
| `مكتبة_ماتشماكينج_ماتشماكينج_كلينت_احذف_ينتيتي` | `squidcloud.matchmaking.MatchmakingClient.delete_entity` | دالة |
| `مكتبة_ماتشماكينج_ماتشماكينج_كلينت_جد_مطابقات` | `squidcloud.matchmaking.MatchmakingClient.find_matches` | دالة |
| `مكتبة_ماتشماكينج_ماتشماكينج_كلينت_جد_مطابقات_فور_ينتيتي` | `squidcloud.matchmaking.MatchmakingClient.find_matches_for_entity` | دالة |
| `مكتبة_ماتشماكينج_ماتشماكينج_كلينت_جلب_طابق_ماكير` | `squidcloud.matchmaking.MatchmakingClient.get_match_maker` | دالة |
| `مكتبة_ماتشماكينج_ماتشماكينج_كلينت_جلب_ينتيتي` | `squidcloud.matchmaking.MatchmakingClient.get_entity` | دالة |
| `مكتبة_ماتشماكينج_ماتشماكينج_كلينت_قائمة_طابق_ماكيرس` | `squidcloud.matchmaking.MatchmakingClient.list_match_makers` | دالة |
| `مكتبة_ماتشماكينج_ماتشماكينج_كلينت_قائمة_ينتيتيس` | `squidcloud.matchmaking.MatchmakingClient.list_entities` | دالة |
| `مكتبة_هتب_بلاتفورم_ورل_ستيل` | `squidcloud.http.platform_url_style` | دالة |
| `مكتبة_هتب_بويلد_ورل` | `squidcloud.http.build_url` | دالة |
| `مكتبة_هتب_بويلد_ورل_فروم_أساس_ورل` | `squidcloud.http.build_url_from_base_url` | دالة |
| `مكتبة_هتب_ريسولف_اب_ورل_ستيل` | `squidcloud.http.resolve_app_url_style` | دالة |
| `مكتبة_هتب_سكويد_هتب_خطأ` | `squidcloud.http.SquidHttpError` | دالة |
| `مكتبة_هتب_هتب_ترانسبورت` | `squidcloud.http.HttpTransport` | دالة |
| `مكتبة_هتب_هتب_ترانسبورت_أغلق` | `squidcloud.http.HttpTransport.close` | دالة |
| `مكتبة_هتب_هتب_ترانسبورت_بوست` | `squidcloud.http.HttpTransport.post` | دالة |
| `مكتبة_هتب_هتب_ترانسبورت_بوست_فورم` | `squidcloud.http.HttpTransport.post_form` | دالة |
| `مكتبة_هتب_هتب_ترانسبورت_جلب` | `squidcloud.http.HttpTransport.get` | دالة |
| `مكتبة_ويب_ويب_كلينت` | `squidcloud.web.WebClient` | دالة |
| `مكتبة_ويب_ويب_كلينت_إنشاء_شورت_ورل` | `squidcloud.web.WebClient.create_short_url` | دالة |
| `مكتبة_ويب_ويب_كلينت_إنشاء_شورت_ورلس` | `squidcloud.web.WebClient.create_short_urls` | دالة |
| `مكتبة_ويب_ويب_كلينت_احذف_شورت_ورل` | `squidcloud.web.WebClient.delete_short_url` | دالة |
| `مكتبة_ويب_ويب_كلينت_احذف_شورت_ورلس` | `squidcloud.web.WebClient.delete_short_urls` | دالة |
| `مكتبة_ويب_ويب_كلينت_جلب_ورل_كونتينت` | `squidcloud.web.WebClient.get_url_content` | دالة |
| `مكتبة_ويب_ويب_كلينت_ي_سيرتش` | `squidcloud.web.WebClient.ai_search` | دالة |
| `مكتبة_ي_اجينت_كلينت` | `squidcloud.ai.AgentClient` | دالة |
| `مكتبة_ي_اجينت_كلينت_احذف` | `squidcloud.ai.AgentClient.delete` | دالة |
| `مكتبة_ي_اجينت_كلينت_احذف_ريفيسيون` | `squidcloud.ai.AgentClient.delete_revision` | دالة |
| `مكتبة_ي_اجينت_كلينت_احذف_كوستوم_جواردريلس` | `squidcloud.ai.AgentClient.delete_custom_guardrails` | دالة |
| `مكتبة_ي_اجينت_كلينت_اسك` | `squidcloud.ai.AgentClient.ask` | دالة |
| `مكتبة_ي_اجينت_كلينت_اسك_ويث_انوتاتيونس` | `squidcloud.ai.AgentClient.ask_with_annotations` | دالة |
| `مكتبة_ي_اجينت_كلينت_جلب` | `squidcloud.ai.AgentClient.get` | دالة |
| `مكتبة_ي_اجينت_كلينت_حدّث_بي` | `squidcloud.ai.AgentClient.update_pii` | دالة |
| `مكتبة_ي_اجينت_كلينت_حدّث_جواردريلس` | `squidcloud.ai.AgentClient.update_guardrails` | دالة |
| `مكتبة_ي_اجينت_كلينت_حدّث_سيكوريتي` | `squidcloud.ai.AgentClient.update_security` | دالة |
| `مكتبة_ي_اجينت_كلينت_حدّث_كوستوم_جواردريلس` | `squidcloud.ai.AgentClient.update_custom_guardrails` | دالة |
| `مكتبة_ي_اجينت_كلينت_حدّث_كونيكتيد_اجينتس` | `squidcloud.ai.AgentClient.update_connected_agents` | دالة |
| `مكتبة_ي_اجينت_كلينت_حدّث_موديل` | `squidcloud.ai.AgentClient.update_model` | دالة |
| `مكتبة_ي_اجينت_كلينت_حدّث_ينستروكتيونس` | `squidcloud.ai.AgentClient.update_instructions` | دالة |
| `مكتبة_ي_اجينت_كلينت_ريستور_ريفيسيون` | `squidcloud.ai.AgentClient.restore_revision` | دالة |
| `مكتبة_ي_اجينت_كلينت_قائمة_اوديت_لوجس` | `squidcloud.ai.AgentClient.list_audit_logs` | دالة |
| `مكتبة_ي_اجينت_كلينت_قائمة_ريفيسيونس` | `squidcloud.ai.AgentClient.list_revisions` | دالة |
| `مكتبة_ي_اجينت_كلينت_وبسيرت` | `squidcloud.ai.AgentClient.upsert` | دالة |
| `مكتبة_ي_اوديو_كلينت` | `squidcloud.ai.AudioClient` | دالة |
| `مكتبة_ي_اوديو_كلينت_إنشاء_سبيتش` | `squidcloud.ai.AudioClient.create_speech` | دالة |
| `مكتبة_ي_اوديو_كلينت_ترانسكريب` | `squidcloud.ai.AudioClient.transcribe` | دالة |
| `مكتبة_ي_كنوليدج_أساس_كلينت` | `squidcloud.ai.KnowledgeBaseClient` | دالة |
| `مكتبة_ي_كنوليدج_أساس_كلينت_احذف` | `squidcloud.ai.KnowledgeBaseClient.delete` | دالة |
| `مكتبة_ي_كنوليدج_أساس_كلينت_احذف_كونتيكستس` | `squidcloud.ai.KnowledgeBaseClient.delete_contexts` | دالة |
| `مكتبة_ي_كنوليدج_أساس_كلينت_جلب` | `squidcloud.ai.KnowledgeBaseClient.get` | دالة |
| `مكتبة_ي_كنوليدج_أساس_كلينت_جلب_جراف_ستاتوس` | `squidcloud.ai.KnowledgeBaseClient.get_graph_status` | دالة |
| `مكتبة_ي_كنوليدج_أساس_كلينت_جلب_فولدير_ستاتوس` | `squidcloud.ai.KnowledgeBaseClient.get_folder_status` | دالة |
| `مكتبة_ي_كنوليدج_أساس_كلينت_جلب_كونتيكست` | `squidcloud.ai.KnowledgeBaseClient.get_context` | دالة |
| `مكتبة_ي_كنوليدج_أساس_كلينت_جلب_ملف_ستاتوس` | `squidcloud.ai.KnowledgeBaseClient.get_file_status` | دالة |
| `مكتبة_ي_كنوليدج_أساس_كلينت_ريبويلد_جراف` | `squidcloud.ai.KnowledgeBaseClient.rebuild_graph` | دالة |
| `مكتبة_ي_كنوليدج_أساس_كلينت_سيرتش` | `squidcloud.ai.KnowledgeBaseClient.search` | دالة |
| `مكتبة_ي_كنوليدج_أساس_كلينت_سيرتش_ويث_جراف_كونتيكست` | `squidcloud.ai.KnowledgeBaseClient.search_with_graph_context` | دالة |
| `مكتبة_ي_كنوليدج_أساس_كلينت_قائمة_اوديت_لوجس` | `squidcloud.ai.KnowledgeBaseClient.list_audit_logs` | دالة |
| `مكتبة_ي_كنوليدج_أساس_كلينت_قائمة_كونتيكستس` | `squidcloud.ai.KnowledgeBaseClient.list_contexts` | دالة |
| `مكتبة_ي_كنوليدج_أساس_كلينت_قائمة_كونتيكستس_باج` | `squidcloud.ai.KnowledgeBaseClient.list_contexts_page` | دالة |
| `مكتبة_ي_كنوليدج_أساس_كلينت_كويري_جراف` | `squidcloud.ai.KnowledgeBaseClient.query_graph` | دالة |
| `مكتبة_ي_كنوليدج_أساس_كلينت_وبسيرت` | `squidcloud.ai.KnowledgeBaseClient.upsert` | دالة |
| `مكتبة_ي_كنوليدج_أساس_كلينت_وبسيرت_كونتيكستس` | `squidcloud.ai.KnowledgeBaseClient.upsert_contexts` | دالة |
| `مكتبة_ي_كنوليدج_أساس_كلينت_يكسبلور_جراف` | `squidcloud.ai.KnowledgeBaseClient.explore_graph` | دالة |
| `مكتبة_ي_لينيج_كلينت` | `squidcloud.ai.LineageClient` | دالة |
| `مكتبة_ي_لينيج_كلينت_إنشاء_لينيج` | `squidcloud.ai.LineageClient.create_lineage` | دالة |
| `مكتبة_ي_لينيج_كلينت_إنشاء_مابينج` | `squidcloud.ai.LineageClient.create_mapping` | دالة |
| `مكتبة_ي_لينيج_كلينت_احذف_لينيج` | `squidcloud.ai.LineageClient.delete_lineage` | دالة |
| `مكتبة_ي_لينيج_كلينت_احذف_مابينجس` | `squidcloud.ai.LineageClient.delete_mappings` | دالة |
| `مكتبة_ي_لينيج_كلينت_اعكس_ديريكتيون` | `squidcloud.ai.LineageClient.reverse_direction` | دالة |
| `مكتبة_ي_لينيج_كلينت_تجاهل_ديسكوفيري_نتيجة` | `squidcloud.ai.LineageClient.discard_discovery_result` | دالة |
| `مكتبة_ي_لينيج_كلينت_تراك_ريكورد` | `squidcloud.ai.LineageClient.trace_record` | دالة |
| `مكتبة_ي_لينيج_كلينت_جلب_ديسكوفيري_نتيجة` | `squidcloud.ai.LineageClient.get_discovery_result` | دالة |
| `مكتبة_ي_لينيج_كلينت_جلب_كونتينت` | `squidcloud.ai.LineageClient.get_content` | دالة |
| `مكتبة_ي_لينيج_كلينت_جلب_لينيج` | `squidcloud.ai.LineageClient.get_lineage` | دالة |
| `مكتبة_ي_لينيج_كلينت_جلب_مابينج_ديفينيتيون` | `squidcloud.ai.LineageClient.get_mapping_definition` | دالة |
| `مكتبة_ي_لينيج_كلينت_حدّث_لينيج` | `squidcloud.ai.LineageClient.update_lineage` | دالة |
| `مكتبة_ي_لينيج_كلينت_ديسكوفير` | `squidcloud.ai.LineageClient.discover` | دالة |
| `مكتبة_ي_لينيج_كلينت_ساف_كونتينت` | `squidcloud.ai.LineageClient.save_content` | دالة |
| `مكتبة_ي_لينيج_كلينت_عينة_ريكوردس` | `squidcloud.ai.LineageClient.sample_records` | دالة |
| `مكتبة_ي_لينيج_كلينت_قائمة_لينيجيس` | `squidcloud.ai.LineageClient.list_lineages` | دالة |
| `مكتبة_ي_لينيج_كلينت_ميسور_مابينج` | `squidcloud.ai.LineageClient.measure_mapping` | دالة |
| `مكتبة_ي_ي_كلينت` | `squidcloud.ai.AiClient` | دالة |
| `مكتبة_ي_ي_كلينت_اجينت` | `squidcloud.ai.AiClient.agent` | دالة |
| `مكتبة_ي_ي_كلينت_اوديو` | `squidcloud.ai.AiClient.audio` | دالة |
| `مكتبة_ي_ي_كلينت_قائمة_اجينتس` | `squidcloud.ai.AiClient.list_agents` | دالة |
| `مكتبة_ي_ي_كلينت_قائمة_تشات_موديلس` | `squidcloud.ai.AiClient.list_chat_models` | دالة |
| `مكتبة_ي_ي_كلينت_قائمة_فونكتيونس` | `squidcloud.ai.AiClient.list_functions` | دالة |
| `مكتبة_ي_ي_كلينت_قائمة_كنوليدج_باسيس` | `squidcloud.ai.AiClient.list_knowledge_bases` | دالة |
| `مكتبة_ي_ي_كلينت_قائمة_يمبيدينج_موديلس` | `squidcloud.ai.AiClient.list_embedding_models` | دالة |
| `مكتبة_ي_ي_كلينت_كنوليدج_أساس` | `squidcloud.ai.AiClient.knowledge_base` | دالة |
| `مكتبة_ي_ي_كلينت_لينيج` | `squidcloud.ai.AiClient.lineage` | دالة |
| `مكتبة_ي_ي_كلينت_يماج` | `squidcloud.ai.AiClient.image` | دالة |
| `مكتبة_ي_يكسيكوت_ي_كويري` | `squidcloud.ai.execute_ai_query` | دالة |
| `مكتبة_ي_يماج_كلينت` | `squidcloud.ai.ImageClient` | دالة |
| `مكتبة_ي_يماج_كلينت_احذف_باكجراوند` | `squidcloud.ai.ImageClient.remove_background` | دالة |
| `مكتبة_ي_يماج_كلينت_جينيرات` | `squidcloud.ai.ImageClient.generate` | دالة |
| `مكتبة_يكستراكتيون_يكستراكتيون_كلينت` | `squidcloud.extraction.ExtractionClient` | دالة |
| `مكتبة_يكستراكتيون_يكستراكتيون_كلينت_إنشاء_بدف_فروم_هتمل` | `squidcloud.extraction.ExtractionClient.create_pdf_from_html` | دالة |
| `مكتبة_يكستراكتيون_يكستراكتيون_كلينت_إنشاء_بدف_فروم_ورل` | `squidcloud.extraction.ExtractionClient.create_pdf_from_url` | دالة |
| `مكتبة_يكستراكتيون_يكستراكتيون_كلينت_يكستراكت_بيانات_فروم_دوكومينت_ملف` | `squidcloud.extraction.ExtractionClient.extract_data_from_document_file` | دالة |
| `مكتبة_يكستراكتيون_يكستراكتيون_كلينت_يكستراكت_بيانات_فروم_دوكومينت_ورل` | `squidcloud.extraction.ExtractionClient.extract_data_from_document_url` | دالة |
| `مكتبة_دومين_تيمبلات_افتراضي_باكيند_دومين` | `squidcloud.domain_template.DEFAULT_BACKEND_DOMAIN` | ثابت |
| `مكتبة_سيسيونس_TYPE_تشيكينج` | `squidcloud.sessions.TYPE_CHECKING` | ثابت |
| `مكتبة_كلينت_TYPE_تشيكينج` | `squidcloud.client.TYPE_CHECKING` | ثابت |
| `مكتبة_ماتشماكينج_TYPE_تشيكينج` | `squidcloud.matchmaking.TYPE_CHECKING` | ثابت |
| `مكتبة_هتب_افتراضي_APP_URL_STYLE` | `squidcloud.http.DEFAULT_APP_URL_STYLE` | ثابت |
| `مكتبة_ويب_TYPE_تشيكينج` | `squidcloud.web.TYPE_CHECKING` | ثابت |
| `مكتبة_ي_TYPE_تشيكينج` | `squidcloud.ai.TYPE_CHECKING` | ثابت |
| `مكتبة_يكستراكتيون_TYPE_تشيكينج` | `squidcloud.extraction.TYPE_CHECKING` | ثابت |
