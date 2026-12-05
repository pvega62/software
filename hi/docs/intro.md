# परिचय

> Markdown और MDX में सॉफ्टवेयर दस्तावेज़ीकरण नमूनों का पोर्टफोलियो, जिसमें डेवलपर गाइड, हस्तलिखित और OpenAPI-आधारित API संदर्भ, तथा Sweepy उत्पाद दस्तावेज़ीकरण शामिल हैं।

## सॉफ्टवेयर दस्तावेज़ीकरण नमूने

यह पोर्टफोलियो छह प्रोजेक्ट्स में डेवलपर गाइड, API संदर्भ और केस स्टडीज़ को कवर करता है। रिपॉज़िटरी में प्रत्येक पृष्ठ की एक Markdown या MDX स्रोत फ़ाइल है ताकि आप रेंडर्ड आउटपुट की स्रोत से तुलना कर सकें।

## पोर्टफोलियो नेविगेशन

डिलीवरेबल प्रकार और डोमेन के अनुसार नमूनों को ब्राउज़ करें:

### डेवलपर और सिस्टम गाइड
- [Google Chrome पर थीम इंस्टॉल करना और लागू करना](/docs/google-chrome-theme-installation). इंटरैक्टिव UI टैब्स और रिस्पॉन्सिव लेआउट वाला ब्राउज़र कस्टमाइज़ेशन चरण-दर-चरण वर्कथ्रू।
- [Writage के साथ Microsoft Word से GitHub Wiki वर्कफ़्लो](/docs/word-github-wiki-writage). Word में Markdown लिखने और फिर GitHub Desktop के साथ विकी संशोधन कमिट करने का गाइड।
- [Stripe API से जुड़ने के लिए Postman का उपयोग](/docs/stripe-api/using-postman). Postman में प्रमाणीकरण और API अनुरोध करने का गाइड।
- [Postman Mock Server बनाना](/docs/data-pipelines/creating-postman-mock-server). वेबहुक इंटीग्रेशन और API स्कीमा का परीक्षण करने के लिए मॉक सर्वर कॉन्फ़िगर करने का व्यावहारिक ट्यूटोरियल।
- [क्लाउड ऐप लॉग्स को पाइपलाइन में रूट करना](/docs/data-pipelines/route-cloud-app-logs-guide). क्लाउड ऐप टेलीमेट्री को इनगेस्ट और फ़िल्टर करने की परिचालन प्रक्रिया।
- [ऑब्जेक्ट डेटा कैसे प्राप्त करें](/docs/typescript-tutorial/sui-data-fetcher). Sui TypeScript SDK के साथ RPC रीड क्वेरी की व्याख्या करने वाला ट्यूटोरियल।
- [ट्रांज़ैक्शन भेजने के लिए Write Operation का उपयोग](/docs/typescript-tutorial/write-transaction-tutorial). प्रोग्रामेबल ट्रांज़ैक्शन को साइन करने और ब्रॉडकास्ट करने का डेवलपर गाइड।

### Sweepy नौकरी खोज दस्तावेज़ीकरण
[Sweepy](https://github.com/pvega62/sweepy) अप्लाइंट ट्रैकिंग सिस्टम और जॉब बोर्ड्स को क्वेरी करता है, फिर प्रत्येक पोस्टिंग को रिज़्यूमे के विरुद्ध रैंक करता है। यह Python टूल ओपन सोर्स है और इसमें 16-पृष्ठीय दस्तावेज़ीकरण सेट शामिल है। यह इंस्टॉलेशन, प्रोफ़ाइल सेटअप, और PDF या CSV एक्सपोर्ट को कवर करता है। यह एक Model Context Protocol (MCP) सर्वर का भी दस्तावेज़ीकरण करता है जो AI असिस्टेंट से स्वीप्स चलाता है।

#### शुरुआत करें
- [Sweepy से परिचय](/docs/sweepy/intro). यह समझाता है कि स्वीप क्या करता है, पाइपलाइन के पाँच चरण क्या हैं, और Sweepy रिज़्यूमे को कैसे स्कोर करता है।
- [Sweepy इंस्टॉल करना](/docs/sweepy/installation). Windows, macOS और Linux पर Python, Git तथा रिपॉज़िटरी सेटअप के माध्यम से चरण-दर-चरण मार्गदर्शन।
- [Sweepy सेटअप करना](/docs/sweepy/setup). सेटअप विज़ार्ड या YAML फ़ाइल के साथ एक खोज प्रोफ़ाइल बनाता है।
- [अपना पहला स्वीप चलाना](/docs/sweepy/first-sweep). प्रोफ़ाइल बनाने से लेकर प्रगति रीडआउट तक पहले स्वीप का अनुसरण करता है।

#### परिणाम पढ़ें
- [अपने परिणामों को समझना](/docs/sweepy/understanding-results). PDF कार्ड की संरचना, मैच प्रतिशत, एप्लिकेशन बैज, और CSV ट्रैकिंग कॉलम को विस्तार से समझाता है।
- [रिज़्यूमे और मैच स्कोर](/docs/category/resumes-and-match-scores). पार्सर के लिए रिज़्यूमे फ़ॉर्मेटिंग और रिज़्यूमे से मैच प्रतिशत तक के स्कोरिंग मार्ग को कवर करता है।
- [स्वीपी कैसे रिज़्यूमे को स्कोर करता है](/docs/sweepy/guides/scoring-and-limits). प्रत्येक प्रतिशत के पीछे शब्दावली मेल की व्याख्या करता है और बताता है कि स्कोर क्या माप नहीं सकता।

#### संदर्भ और एकीकरण
- [स्वीपी कमांड और कॉन्फ़िगरेशन संदर्भ](/docs/category/command-and-configuration-reference). प्रत्येक कमांड, प्रोफ़ाइल सेटिंग और समर्थित जॉब स्रोत की सूची देता है।
- [स्वीपी MCP एकीकरण](/docs/sweepy/reference/mcp-integration). बिल्ट-इन MCP सर्वर को एंटीग्रैविटी, क्लॉड डेस्कटॉप या VS Code से जोड़ता है।
- [स्वीपी MCP टूल संदर्भ](/docs/sweepy/reference/mcp-tool-reference). सभी तेरह टूल्स, उनके पैरामीटर और उनके रिटर्न पेलोड्स का दस्तावेज़ीकरण करता है।

[स्वीपी दस्तावेज़ीकरण इंडेक्स](/docs/category/automated-job-search-with-sweepy) प्रत्येक पृष्ठ को एकत्र करता है, जिसमें इंस्टॉलेशन, पहला स्वीप, डेवलपर नोट्स और UX राइटिंग केस स्टडी शामिल हैं।

### API संदर्भ
- [स्ट्राइप API](/docs/category/stripe-api). भुगतान इंफ्रास्ट्रक्चर के लिए हस्तलिखित संदर्भ: प्रत्येक एंडपॉइंट के लिए एक पृष्ठ, साथ ही अलग कॉन्सेप्ट और क्विकस्टार्ट पृष्ठ।
  - [बैलेंस API](/docs/category/balance-apis)
  - [पेमेंट इंटेंट API](/docs/category/payment-intent-apis)
  - [रिफंड API](/docs/category/refund-apis)
- [Blüdhaven Pets API](/docs/platform-api/intro). एंटरप्राइज़ कंपैनियन एनिमल प्रबंधन, नगरपालिका लाइसेंसिंग और रिटेल इन्वेंटरी, जो OpenAPI 3.1 कॉन्ट्रैक्ट से दस्तावेज़ीकृत है।
  - [इंटरैक्टिव API संदर्भ](/docs/platform-api/reference)
  - [डोमेन मॉडल](/docs/platform-api/domain-model)
  - [प्रमाणीकरण और स्कोप्स](/docs/platform-api/authentication)
  - [त्रुटियाँ और समस्या विवरण](/docs/platform-api/errors)
  - [पेजेशन](/docs/platform-api/pagination)
  - [रेट लिमिट्स और बैकऑफ़](/docs/platform-api/rate-limits)
  - [वर्ज़निंग और चेंज पॉलिसी](/docs/platform-api/versioning)
  - [वेबहुक्स और सिग्नेचर्स](/docs/platform-api/webhooks)
  - [टेस्ट अनुरोध](/docs/platform-api/test-requests)
  - [ट्रबलशूटिंग](/docs/platform-api/troubleshooting)
  - [एडॉप्शन होल्ड्स और कंकरेंसी](/docs/platform-api/holds-and-concurrency)
  - [शुल्क और रिफंड](/docs/platform-api/fees-and-refunds)
  - [कंप्लायंस और लाइसेंसिंग](/docs/platform-api/compliance-and-licensing)
- [डेटाडॉग लॉग इनगेस्टिशन एपीआई](/docs/data-pipelines/api-ingest-stream). बैच टेलीमेट्री डेटा जमा करने के लिए स्ट्रीमिंग API संदर्भ।
- Sui TypeScript SDK संदर्भ:
  - [`SuiClient.getObject`](/docs/typescript-tutorial/api-reference/api-get-object)
  - [`SuiClient.multiGetObjects`](/docs/typescript-tutorial/api-reference/api-get-multi-objects)
  - [`SuiClient.getOwnedObjects`](/docs/typescript-tutorial/api-reference/api-get-owned-objects)

### आर्किटेक्चर और अवधारणात्मक दस्तावेज़ीकरण
- [स्ट्राइप एपीआई का परिचय](/docs/stripe-api/intro). भुगतान जीवनचक्र, कुंजियाँ, पुनःप्रयास, पेजनेशन और वर्ज़निंग का अवधारणात्मक अवलोकन।
- [स्ट्राइप एपीआई की अवधारणाएँ](/docs/category/concepts). पैसा Stripe के माध्यम से कैसे चलता है, साथ ही प्रत्येक एंडपॉइंट के पीछे का साझा व्यवहार: प्रमाणीकरण, आइडेम्पोटेंसी, त्रुटियाँ, पेजनेशन, विस्तार, वर्ज़निंग और टेस्ट मोड।
- [स्ट्राइप एपीआई क्विकस्टार्ट](/docs/category/quickstart). ऐसे एंड-टू-एंड वॉकथ्रू जो कार्ड भुगतान स्वीकार करते हैं, फिर सत्यापित वेबहुक से ऑर्डर निष्पादित करते हैं।
- [इवेंट स्ट्रीम्स एवं ऑब्जर्वेबिलिटी पाइपलाइन्स](/docs/data-pipelines/concept-observability-pipelines). स्ट्रीम प्रोसेसिंग, एज रूटिंग और डेटा रूपांतरण का आर्किटेक्चरल अवलोकन।
- [क्लाउड एवं एआई (AI) के लिए समानांतर अवलोकन क्षमता (Parallel Observability for Cloud and AI)](/docs/data-pipelines/before-you-begin). एंटरप्राइज़ सिस्टम्स के लिए लॉग रूटिंग मॉडलों की तुलना करने वाला आर्किटेक्चरल गाइड।
- [The SuiClient](/docs/typescript-tutorial/sui-client-concept). यह समझाता है कि वितरित RPC क्लाइंट स्टेट क्वेरी कैसे रूट करते हैं।

### कमिट संदेश और पुल रिक्वेस्ट
- [F-ऑर्डर्ड सरणियों (F-ordered Arrays) संबंधी प्रॉब्लेमों का समाधान](/docs/cm-pr/numpy-f-ordered-arrays). एक टेक-होम लेखन अभ्यास से कमिट संदेश और पुल रिक्वेस्ट विवरण, संदर्भ के लिए प्रदान किया गया पैच भी दोहराया गया है।
- [JAX के तहत ‘ak.mean’ को डिफरेंसिएबल (differentiable) बनाना (Making ‘ak.mean’ Differentiable under JAX)](/docs/cm-pr/ak-mean-jax). एक टेक-होम लेखन अभ्यास से कमिट संदेश और पुल रिक्वेस्ट विवरण, संदर्भ के लिए प्रदान किया गया पैच भी दोहराया गया है।

### केस स्टडीज़
- [‘Artie’, एक एआई दस्तावेज़ीकरण सहायक (Designing Artie, an AI Documentation Assistant)](/docs/artie-case-study). प्रॉम्प्ट इंजीनियरिंग, OWASP LLM सुरक्षा और RAG रिट्रीवल आर्किटेक्चर का विश्लेषण करने वाला एक इंजीनियरिंग केस स्टडी।
- [जब “92%” का अलग-अलग अर्थ होता है (When “92%” Means Different Things)](/docs/sweepy/case-study). Sweepy के टर्मिनल इंटरफ़ेस में स्कोर लेबल, स्टेटस लाइन और प्रॉम्प्ट हिंट्स पर एक UX लेखन केस स्टडी।

इन दस्तावेज़ों के कच्चे Markdown स्रोतों की जाँच करने के लिए, **[गिटहब रिपॉजिटरी (GitHub Repository)](https://github.com/pvega62/software/tree/main/docs/raw-md-files)** देखें।

## डॉक्स-एज-कोड वर्कफ्लो
- VS Code और Antigravity का उपयोग करके Markdown और MDX में लेखन
- Vale के साथ प्रोज़ और स्टाइल गाइड लिंटिंग
- DeepL और Lara के साथ अंतर्राष्ट्रीयकरण और अनुवाद
- Mermaid के साथ सिस्टम आर्किटेक्चर डायग्रामिंग
- प्रत्येक रिलीज़ के हिस्से के रूप में एक कमांड-लाइन टूल और उसके MCP सर्वर के लिए प्रोडक्ट दस्तावेज़ीकरण लिखना
- Git और GitHub के साथ संस्करण नियंत्रण तथा सहयोगात्मक कोड समीक्षा
- Postman और Swagger/OpenAPI के साथ API अन्वेषण तथा सत्यापन
- साझा स्कीमा और Scalar रेंडरिंग के साथ OpenAPI 3.1 कॉन्ट्रैक्ट लेखन
- Docusaurus के साथ निरंतर डिप्लॉयमेंट

## तकनीकी स्टैक
- **Docusaurus**. स्थिर साइटें, नेविगेशन साइडबार और स्थानीयकृत संस्करण उत्पन्न करता है।
- **VS Code**. Markdown और MDX लेखन के लिए प्राथमिक संपादन सतह प्रदान करता है।
- **Postman**. API एंडपॉइंट्स का सत्यापन करता है और अनुरोध/प्रतिसाद उदाहरण उत्पन्न करता है।
- **OpenAPI 3.1 और Scalar**. Blüdhaven Pets कॉन्ट्रैक्ट को परिभाषित करता है और इसे इंटरैक्टिव तीन-पैन रेफरेंस के रूप में रेंडर करता है।
- **Vale**. Google Developer Documentation दिशानिर्देशों को लागू करने के लिए तकनीकी पाठ की लिंटिंग करता है।
- **Git और GitHub**. ब्रांचों पर परिवर्तनों का ट्रैक रखता है और साइट को डिप्लॉय करता है।
- **Mermaid**. फ्लोचार्ट और डेटा पाइपलाइन आरेख रेंडर करता है।
- **Python और MCP**. Sweepy स्वीप इंजन तथा उसे AI सहायकों से जोड़ने वाला टूल सर्वर चलाता है।
- **DeepL और Lara**. दस्तावेज़ीकरण का अन्य भाषाओं में अनुवाद स्वचालित करते हैं।

प्रत्येक पृष्ठ की एक Markdown या MDX फ़ाइल उसी रिपॉज़िटरी में होती है। रेंडर किए गए आउटपुट की उस पाठ से तुलना करें जिससे यह उत्पन्न हुआ।

> > प्रत्येक नमूना अनुसंधान और मसौदा तैयार करने से लेकर वास्तविक आउटपुट के विरुद्ध परीक्षण, समीक्षा और प्रकाशन तक एक ही पथ का पालन करता है।
