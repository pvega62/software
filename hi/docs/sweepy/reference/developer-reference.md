# स्वीपी (Sweepy) डेवलपर संदर्भ

> प्रत्येक “स्वीपी” पाइपलाइन चरण को उस मॉड्यूल से जोड़ें जो उसे चलाता है; फिर मॉड्यूलों की सूची, निर्भरताओं एवं समर्थित पायथन संस्करणों की समीक्षा करें।

“स्वीपी” एक छोटा पायथन प्रोजेक्ट है। यह पृष्ठ प्रत्येक पाइपलाइन चरण को उस मॉड्यूल से जोड़ता है ताकि आप जान सकें कि कहाँ परिवर्तन करना है।

## दर्शक

दर्शक: यदि आप “स्वीपी” कोड में परिवर्तन करने या नए जॉब स्रोत जोड़ने की योजना बना रहे हैं, तो इस पृष्ठ को पढ़ें। समीक्षक इसका उपयोग पुल-रिक्वेस्ट को समझने हेतु कर सकते हैं। यह केवल आंतरिक कार्यप्रणालियों (मॉड्यूल, निर्भरताएँ एवं पायथन संस्करण) को ही कवर करता है।

यदि आप स्वीपी (Sweepy) कोड में परिवर्तन करने या कोई नया जॉब स्रोत (job source) जोड़ने की योजना बना रहे हैं, तो इस पृष्ठ को पढ़ें। समीक्षक (reviewers) इसका उपयोग पुल रिक्वेस्ट (pull request) को समझने के लिए कर सकते हैं। यह केवल आंतरिक तत्वों (internals) को ही कवर करता है: मॉड्यूल (modules), निर्भरताएँ (dependencies), एवं पायथन संस्करण (Python versions)।

:::tip
यदि आप “स्वीप्स” (sweeps) चलाना चाहते हैं, तो इस पेज को छोड़ दें। [इंस्टॉलेशन](https://pvega62.github.io/software/hi/docs/sweepy/installation.md) से शुरुआत करें।
:::

## पाइपलाइन चरण एवं मॉड्यूल

`swee.py` पाँच चरणों को क्रम में चलाता है। टर्मिनल प्रत्येक चरण को `[1/5]` से `[5/5]` तक प्रिंट करता है।

| स्टेज | मॉड्यूल | इसका कार्य |
|:------|:-------|:-------------|
| 1. प्रोफ़ाइल लोड कर रहा है | `engine/config.py` | आपका YAML प्रोफ़ाइल लोड एवं सत्यापित किया जा रहा है। उसी मॉड्यूल में मौजूद विजार्ड (wizard) आपका प्रोफ़ाइल तैयार करता है। |
| 2. भूमिकाओं की खोज | `engine/discovery.py` | क्वेरी एग्रीगेटर, `python-jobspy` के माध्यम से डेटा प्राप्त करता है एवं प्रत्येक प्लेटफॉर्म को वर्गीकृत करता है। |
| 2. भूमिकाओं की खोज | `engine/sources/` | सार्वजनिक एंडपॉइंट्स से “Greenhouse”, “Ashby”, “Lever”, “Workable” एवं “Built In NYC” बोर्ड प्राप्त करता है। |
| 2. डुप्लिकेटेड डेटा को हटाना | `swee.py` | प्रत्येक जॉब लिंक के लिए एग्रीगेटर और स्रोत परिणामों को एक ही कार्ड में मर्ज करता है। |
| 3. यूआरएल (URL) की वैधता की जाँच | `engine/validator.py` | प्रत्येक लिंक की जाँच HTTP `HEAD` अनुरोध एवं `GET` रिज़ॉल्टफॉल (fallback) तकनीक के द्वारा की जाती है; मृत/अप्रयोगी पोस्टिंग्स हटा दी जाती हैं। |
| 4. रिज्यूमे के आधार पर स्कोरिंग | `engine/scorer.py` | पोस्टिंग एवं रिज्यूमे में प्रयुक्त शब्दों का विश्लेषण किया जाता है, ततपश्चात् आवश्यकताओं एवं कीवर्ड्स के आधार पर स्कोर निर्धारित किया जाता है। ऐसी पोस्टिंगों पर टैग लगाए जाते हैं जिनमें लिखित उत्तरों की आवश्यकता होती है। |
| 5. रिज्यूमे ट्रैकों का निर्धारण | `engine/enrich.py` | सबसे अधिक समानता वाला ट्रैक चुना जाता है एवं उसे मेल खाने वाला बैज रंग आवंटित किया जाता है। |
| 5. एनरिचिंग कार्ड्स (Enriching Cards) | `engine/enrich.py` | कार्डों के सारांश, भुगतान संबंधी जानकारी, एवं अनुकूलित टिप-पाठ (tip text) तैयार करता है। |
| 5. डिफ़ॉल्ट कार्ड पीडीएफ | `engine/report.py` | डिफ़ॉल्ट रूप से प्रति पृष्ठ छह कार्ड प्रदर्शित करता है, एवं पृष्ठों की संख्या भी लौटाता है। |
| 5. पुरानी तालिका (Legacy Table) का PDF फॉर्मेट | `engine/pdf_builder.py` | यह तालिका का लेआउट प्रदर्शित करता है, जब आपका प्रोफाइल `report.style: legacy` सेट किया गया हो। |
| 5. डेटा निर्यात | `engine/exporter.py` | CSV एवं JSON फ़ाइलें बनाता है; अनुरोध पर PNG पृष्ठ छवियों को रास्टराइज़ करता है। |
| 5. नौकरी का ट्रैकिंग (Job Tracking) | `engine/tracking.py` | ट्रैकिंग संबंधी कॉलम जोड़ता है एवं पहले निर्यात किए गए डेटा को पुनः पढ़ता है, ताकि आपके द्वारा दिए गए मान पुनः प्राप्त हो सकें। |

`engine/session.py` में “स्टेटफुल मॉडल कॉन्टेक्स्ट प्रोटोकॉल” (Stateful Model Context Protocol – MCP) फ्लो के लिए कार्ड संग्रहीत होते हैं। ये कार्ड, प्रत्येक जॉब लिंक (job link) के स्थिर हैश (stable hash) द्वारा इंडेक्स किए गए थ्रेड-सेफ (thread-safe) मैप (map) में रखे जाते हैं।

### कहाँ परिवर्तन किया जाना है?

| आप बदलाव करना चाहते हैं | |
|:-------------------|:---------|
| नौकरी का स्रोत या उसका एंडपॉइंट | `engine/sources/`; साथ ही `data/sources/` में एक “सीड लिस्ट” (seed list) भी होती है। |
| मैचिंग के स्कोरिंग तरीके | `engine/scorer.py` |
| यह कार्ड क्या दिखाता है? | `engine/enrich.py`, फिर `engine/report.py` |
| लिंकों की जाँच कैसे की जाती है | `engine/validator.py` |
| कमांड-लाइन फ्लैग (command-line flag) | `swee.py` |
| एक “एमसीपी” (MCP) टूल | `server.py` |

:::tip
`server.py`, कमांड-लाइन टूल के समान ही इंजन मॉड्यूल इम्पोर्ट करता है; किसी भी इंजन परिवर्तन के बाद “एमसीपी” पथ का परीक्षण करें, क्योंकि एक सुधार दोनों एंट्री-पॉइंट्स को प्रभावित करता है।
:::

## मॉड्यूल संदर्भ

### प्रवेश बिंदु

| मॉड्यूल (Module) | उद्देश्य (Purpose): |
|:-------|:--------|
| `swee.py` | पाँच-चरणीय पाइपलाइन के लिए प्राथमिक ऑर्केस्ट्रेटर एवं `argparse` कमांड-लाइन प्रवेश बिंदु। |
| `server.py` | “मॉडल कॉन्टेक्स्ट प्रोटोकॉल” (Model Context Protocol – `stdio`) सर्वर, जो एआई (AI) सहायकों को इंजन उपकरणों तक पहुँच प्रदान करता है। “`get_jobs`” पार्स किया गया रिज्यूमे टेक्स्ट वापस करता है, ताकि सहायक दस्तावेज़ का मूल्यांकन कर सके; न कि केवल प्रोफ़ाइल की कीवर्ड सूची का। |

### इंजन मॉड्यूल

| मॉड्यूल (Module) | उद्देश्य (Purpose): |
|:-------|:--------|
| `engine/config.py` | इंटरैक्टिव विजार्ड (interactive wizard), साथ ही डेटा लोडिंग एवं सत्यापन की सुविधा। |
| `engine/discovery.py` | `python-jobspy` के लिए स्क्रैपर ऑर्केस्ट्रेशन, एप्लिकेंट ट्रैकिंग सिस्टम (ATS) का पता लेना, एवं डुप्लिकेट डेटा को हटाना। |
| `engine/validator.py` | लिंकों की उपलब्धता की जाँच एवं “सॉफ्ट-404” त्रुटियों का पता लेना; अवैध/अविश्वसनीय लिंक भी प्रक्रिया में बने रहते हैं। |
| `engine/scorer.py` | रिज्यूमे से जानकारियाँ निकालना, प्रतिशत आधार पर मैचिंग, टैगिंग (tagging), एवं प्रत्येक ट्रैक का स्कोरिंग (per-track scoring). |
| `engine/enrich.py` | कार्डों को समृद्ध बनाने हेतु उपयोगी फीचर (card enrichment features for summaries, compensation, track routing, etc.). |
| `engine/session.py` | “थ्रेड-सेफ” (thread-safe) कार्ड स्टोर एवं “स्टेटफुल” (stateful) “एमसीपी” प्रवाह (stateful MCP flow) के लिए स्थिर आईडी (stable IDs). |
| `engine/report.py` | डिफ़ॉल्ट कार्ड-लेआउट प्रारूप. |
| `engine/pdf_builder.py` | `report.style: legacy` के लिए पुराना (लेगेसी) टेबल-लेआउट वाला PDF। |
| `engine/exporter.py` | “सीएसवी” (CSV) एवं “एपीएनजी” (PNG) फॉर्मेट में डेटा निर्यात; रिपोर्ट पीडीएफ़ (report PDF) का रास्टराइज़ेशन (rasterization). |
| `engine/tracking.py` | ट्रैकिंग हेतु आवश्यक कॉलम (tracking columns), एवं पिछले निर्यातों से जानकारियों का उपयोग. |
| `engine/docx.py` | “DOCX” को पीडीएफ़ में परिवर्तित करने हेतु “`python-docx`” एवं “`reportlab`” का उपयोग; साथ ही “माइक्रोसॉफ्ट वर्ड” (Microsoft Word) के रूप में डेटा प्रस्तुत करने की सुविधा। |
| `engine/documents.py` | `--convert` एवं MCP कन्वर्टर के लिए दस्तावेज़ वितरण; जिसमें DOCX, DOC, टेक्स्ट, मार्कडाउन (Markdown) एवं PDF शामिल हैं। |
| `engine/logging.py` | `logs/` के तहत ऑप्ट-इन (Opt-in) डीबग लॉग (debug logs)। |
| `engine/cache.py` | क्वेरी (query) एवं इंजन सेट के आधार पर SQLite स्क्रेप कैश (SQLite scrape cache); जिसकी अवधि एक घंटा है। |
| `engine/circuit_breaker.py` | लगातार स्रोत त्रुटियों (source errors) की गिनती, एवं कूलडाउन (cooldown) के दौरान कॉल्स (calls) को रोकना। |
| `engine/engine_defaults.py` | साझा डिफ़ॉल्ट साइट सूचियाँ (shared default site lists) एवं इंजन सेटिंग्स (engine settings); चक्रों (cycles) से बचने के लिए इन्हें इम्पोर्ट-मुक्त (import-free) रखा जाता है। |
| `engine/engines.py` | वैकल्पिक इंजनों जैसे hirehunt, openroles, apify, एवं jobdrop के लिए एडाप्टर रजिस्ट्री (adapter registry) एवं इंस्टॉलर (installer)। |
| `engine/history.py` | पहले से रिपोर्ट किए गए पोस्टिंग्स का स्थायी रिकॉर्ड; दैनिक स्कैन केवल नई पोस्टिंग्स को दिखाता है। |
| `engine/normalize.py` | कच्ची इंजन पंक्तियों (raw engine rows) को साझा पोस्टिंग कॉलमों (shared posting columns) में सामान्यीकृत (normalize) करना। |
| `engine/salary.py` | जब कोई बोर्ड (board) संरचित वेतन (structured pay) छोड़ देता है, तो पोस्टिंग टेक्स्ट से वेतन निकालना (pay extraction from posting text). |
| `engine/sweep_config.py` | प्रोफ़ाइल सेटिंग्स (profile settings) में साझा इंजन डिफ़ॉल्ट्स (shared engine defaults) को लागू करना। |
| `engine/updater.py` | चेकआउट (checkout) के लिए गिट-आधारित अपडेट जाँच (Git-based update check) एवं निर्भरताओं का पुनः इंस्टॉल (dependency reinstall). |

### निर्धारित स्रोत

| मॉड्यूल (Module) | उद्देश्य (Purpose): |
|:-------|:--------|
| `engine/sources/__init__.py` | `data/sources/` से डेटा लेने एवं सीड-लिस्ट (seed-list) लोड करना. |
| `engine/sources/_common.py` | HTTP हेडर्स (headers), शीर्षकों का पूर्व-फ़िल्टरिंग (title pre-filtering), एवं HTML से टेक्स्ट में रूपांतरण के लिए सहायक उपकरण (helpers). |
| `engine/sources/greenhouse.py` | ग्रीनहाउस जॉब बोर्ड फ़ेचर (Greenhouse job board fetcher). |
| `engine/sources/ashby.py` | एशबी जॉब बोर्ड फ़ेचर (Ashby job board fetcher). |
| `engine/sources/lever.py` | लेवर पोस्टिंग फ़ेचर (Lever postings fetcher). |
| `engine/sources/workable.py` | वर्केबल विजेट एपीआई फ़ेचर (Workable widget API fetcher). |
| `engine/sources/builtinnyc.py` | बिल्ट-इन एनवाईसी कैटेगरी स्क्रैपर. |

### इंजन एडाप्टर

| मॉड्यूल (Module) | उद्देश्य (Purpose): |
|:-------|:--------|
| `engine/adapters/__init__.py` | प्रत्येक इंजन के नाम को उसके एडाप्टर से मैप करने वाला रजिस्ट्री (registry). |
| `engine/adapters/base.py` | `ScraperAdapter` बेस क्लास, साझा `User-Agent` हेडर, और result-shape हेल्पर। |
| `engine/adapters/jobspy_adapter.py` | `python-jobspy` एग्रीगेटर, लिंक्डइन (LinkedIn), इंडिड (Indeed), ग्लासडोर (Glassdoor), एवं ज़िपरेक्रूटर (ZipRecruiter) के लिए उपयोग में आता है। |
| `engine/adapters/ats_adapter.py` | `engine/sources/` में निर्धारित ATS फेचर्स (ATS fetchers) के ऊपर एक अनुकूलक (Adapter)। |
| `engine/adapters/hirehunt_adapter.py` | वैकल्पिक हायरहंट इंजन (Hirehunt engine) अनुकूलक। |
| `engine/adapters/openroles_adapter.py` | वैकल्पिक ओपनरोल्स इंजन (Openroles engine) अनुकूलक। |
| `engine/adapters/apify_adapter.py` | वैकल्पिक एपिफाई एक्टर (Apify actor) अनुकूलक। |
| `engine/adapters/jobdrop_adapter.py` | वैकल्पिक जॉबड्रॉप इंजन (Jobdrop engine) अनुकूलक। |

### डेटा, स्क्रिप्ट्स, एवं परीक्षण

| पथ (Path) | उद्देश्य (Purpose) |
|:-----|:--------|
| `data/sources/*.txt` | बोर्डों (Boards), कंपनियों (Companies), संगठनों (Organizations), एवं श्रेणियों (Categories) के लिए सीड लिस्टें (Seed lists). |
| `scripts/make_sample.py` | `docs/` में संग्रहीत नमूना रिपोर्ट (Sample report) के लिए बिल्डर (Builder). |
| `tests/` | प्रत्येक क्षेत्र (Area) के लिए एक फ़ाइल वाला pytest सूट (pytest suite): अनुकूलक (Adapters), कॉन्फ़िगरेशन (Config), दस्तावेज़ (Documents), docx, इंजन (Engines), एनरिच (Enrich), हिस्ट्री (History), लॉगिंग (Logging), एवं रिपोर्ट (Report); अतिरिक्त फ़ाइलें वेतन (Salary), स्कोरर (Scorer), सर्वर (Server), सेशन (Session), स्रोत (Sources), स्वीपी (Swee), ट्रैकिंग (Tracking), अपडेटर (Updater), एवं वैलिडेटर (Validator) को कवर करती हैं। |

:::note
जब आप `discovery.py`, `exporter.py`, या `pdf_builder.py` में परिवर्तन करते हैं, तो एक विशेष परीक्षण फ़ाइल (dedicated test file) जोड़ें; इसे `tests/` में रखें।
:::

## निर्भरताएँ

रनटाइम पैकेज (Runtime packages) `requirements.txt` से आते हैं; निम्नलिखित संस्करण उस फ़ाइल के अनुरूप हैं।

| पैकेज (Package) | संस्करण (Version) | Sweepy के लिए कार्य (What it does for Sweepy) |
|:--------|:--------|:------------------------|
| `reportlab` | 5.0.1 | क्लिककर खोले जा सकने वाले लिंक्स (clickable links) के साथ स्टाइल्ड पीडीएफ रिपोर्ट (styled PDF report) बनाता है। |
| `pymupdf` | 1.28.2 | रिज्यूमे पीडीएफ़ से टेक्स्ट निकालता है एवं पीएनजी आउटपुट (PNG exports) को रास्टराइज़ करता है। |
| `python-docx` | 1.2.0 | `.docx` रिज्यूमे पढ़ता है एवं DOCX के टेक्स्ट को वर्ड (Word) के बिना पीडीएफ के रूप में पुनर्निर्मित करता है। |
| `requests` | 2.32.5 | ATS एंडपॉइंट्स (ATS endpoints) तक पहुँचता है एवं प्रत्येक नौकरी लिंक (job link) की लाइव प्रतिक्रिया (live response) जाँचता है। |
| `beautifulsoup4` | 4.15.0 | ग्रीनहाउस (Greenhouse), लेवर (Lever), वर्केबल (Workable), एवं बिल्ट इन एनवाईसी (Built In NYC) स्रोतों से डेटा पार्स करता है। |
| `pyyaml` | 6.0.3 | YAML प्रोफ़ाइलें पढ़ता एवं लिखता है। |
| `questionary` | 2.1.1 | इंटरैक्टिव विजार्ड (interactive wizard) के प्रश्नों को चलाता है। |
| `prompt-toolkit` | 3.0.53 | विजार्ड के इंटरैक्टिव टेक्स्ट इनपुट (interactive text input) को संचालित करता है। |
| `python-jobspy` | 1.2.0 | बिना किसी API क्रेडेंशियल (API credentials) के लिंक्डइन (LinkedIn), इंडिड (Indeed), ग्लासडोर (Glassdoor), एवं ज़िपरेक्रूटर (ZipRecruiter) से डेटा एकत्र करता है। |
| `pandas` | 2.2.3 | पोस्टिंग्स (Postings) को संरचित करता है एवं JSON आउटपुट (exports) तैयार करता है। |
| `mcp` | 1.30.0 | “मॉडल कॉन्टेक्स्ट प्रोटोकॉल” (Model Context Protocol) सर्वर (server) चलाता है। |
| `anyio` | 4.12.1 | असिंक्रोनस MCP परिवहन (asynchronous MCP transport) चलाता है। |
| `tzdata` | 2026.5 | Windows पर IANA ज़ोन डेटाबेस (IANA zone database) प्रदान करता है; इसलिए `export.timezone`, `America/New_York` जैसा नाम स्वीकार करता है। |

`requirements.txt` एक वैकल्पिक पैकेज (optional package) की भी सूची देता है। जब Word से PDF बनाया जाना हो, तो `docx2pdf` को अनकमेंट ( uncomment) करें।

- `docx2pdf` (0.5.2, वैकल्पिक) Windows पर Microsoft Word के माध्यम से DOCX को PDF में परिवर्तित करता है। Sweepy, जब भी मशीन पर Microsoft Word मौजूद होता है, इसका उपयोग करता है।

:::note
`mcp` को जानबूझकर 1.x पर ही रखा गया है। 2.x SDK केवल 2026-07-28 के प्रोटोकॉल के लिए है। यदि कोई क्लाइंट `server/discover` की जाँच करता है और फिर `initialize` हैंडशेक पर वापस आ जाता है, तो उसे `-32022` त्रुटि मिलती है। VS Code Copilot भी इसी फॉलबैक (fallback) प्रक्रिया का पालन करता है।
:::

:::tip
`pandas` जानबूझकर 2.x संस्करण पर ही रहता है। Pandas 3.x के लिए Python 3.11 या उससे नया संस्करण आवश्यक है, लेकिन CI प्रक्रिया अभी भी Python 3.10 का परीक्षण करती है।
:::

### विकास पैकेज (`requirements-dev.txt`)

| पैकेज | संस्करण | कार्य |
|:--------|:--------|:-------------|
| `pytest` | 9.1.1 | `tests/` में परीक्षण सेट (test suite) चलाता है। |
| `pytest-cov` | 7.1.0 | `swee.py`, `server.py`, एवं `engine/scorer.py` के लिए कवरेज रिपोर्ट तैयार करता है। |
| `ruff` | 0.17.0 | कोड की जाँच करता है एवं इम्पोर्ट (imports) को सॉर्ट करता है। |
| `tomli` | 2.2.1 | Python 3.10 परीक्षणों के लिए `tomllib` प्रदान करता है। |

```bash title="Terminal"
pip install -r requirements.txt
pip install -r requirements-dev.txt
ruff check .
pytest -q
```

## आवश्यकताएँ एवं समर्थित Python संस्करण

| आइटम | विवरण |
|:-----|:-------|
| Python संस्करण | Sweepy के लिए Python 3.10 या उससे नया संस्करण आवश्यक है, एवं प्रत्येक मॉड्यूल (module) में 3.10 सिंटैक्स (syntax) का उपयोग किया जाता है। |
| परीक्षण किए गए संस्करण | `.github/workflows/ci.yml` में CI वर्कफ्लो, Ubuntu पर Python 3.10, 3.11, और 3.12 को चलाता है। |
| लिंट टार्गेट | `pyproject.toml`, `target-version = "py310"` को सेट करता है। केवल नए (newer) तत्व ही लिंट प्रक्रिया में असफल हो जाते हैं। |
| पंक्ति की लंबाई | “Ruff” 100-�क्षरों की सीमा लागू करता है एवं `E501` को नजरअंदाज कर देता है। |
| CI चरण | यह प्रक्रिया दोनों आवश्यक फ़ाइलों को इंस्टॉल करती है एवं `ruff check .` को `pytest` से पहले चलाती है। |

:::note
`pyproject.toml`, `requires-python = ">=3.10"` की घोषणा करता है; इसलिए इंस्टॉलेशन के समय pip पुराने इंटरप्रेटर को अस्वीकार कर देता है। CI मैट्रिक्स एवं ruff टारगेट, परीक्षण की जाने वाली सीमाओं को परिभाषित करते हैं। पायथन 3.13 व्यवहार में काम करता है, लेकिन उन सीमाओं के बाहर है।
:::

:::caution[Python 3.13]
यदि कोई पहले से बना हुआ पैकेज उपलब्ध न हो, तो `pymupdf` पैकेज को स्रोत कोड से कंपाइल किया जा सकता है। इसके लिए [Microsoft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) को इंस्टॉल करें, एवं निर्भरताओं (dependencies) को इंस्टॉल करने से पहले “Desktop development with C++” वर्कलोड (workload) का चयन करें।
:::

## रिपॉजिटरी व्यवस्था

```text title="Repository layout"
swee.py              CLI entry point and sweep orchestrator
server.py            MCP server over stdio
engine/              Pipeline modules
engine/sources/      Deterministic ATS fetchers
engine/adapters/     Aggregator and optional engine adapters
data/sources/        Seed lists for each fetcher
profiles/            YAML search profiles
results/             Generated PDF, CSV, JSON, and PNG files
logs/                Opt-in debug logs
styles/              Vale style rules for the docs
tests/               pytest suite
```

जब आप `server.py` में किसी टूल का सिग्नेचर (tool signature) बदलते हैं, तो उसी कमिट (commit) में [MCP टूल संदर्भ](https://pvega62.github.io/software/hi/docs/sweepy/reference/mcp-tool-reference.md) को भी अपडेट करें।
