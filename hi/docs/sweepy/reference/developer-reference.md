# Sweepy डेवलपर संदर्भ

> प्रत्येक “Sweepy” पाइपलाइन चरण को उस मॉड्यूल से जोड़ें जो उसे चलाता है, फिर मॉड्यूलों की सूची, निर्भरताओं एवं समर्थित पायथन संस्करणों की समीक्षा करें।

“Sweepy” एक छोटा पायथन प्रोजेक्ट है जो एक सरल इंजन का उपयोग करता है। यह पृष्ठ प्रत्येक पाइपलाइन (pipeline) चरण को उस मॉड्यूल से जोड़ता है जो उसे चलाता है; ताकि आप जान सकें कि कहाँ परिवर्तन करना है।

## दर्शक

यदि आप स्वीपी (Sweepy) कोड में परिवर्तन करने या नौकरी स्रोत (job source) जोड़ने की योजना बना रहे हैं, तो इस पृष्ठ को पढ़ें। समीक्षक इसका उपयोग पुल रिक्वेस्ट (pull request) को समझने के लिए कर सकते हैं। यह केवल आंतरिक तत्वों (internals) को ही कवर करता है: मॉड्यूल (modules), निर्भरताएँ (dependencies), एवं पायथन संस्करण (Python versions)।

:::tip
यदि आप “स्वीप्स” (sweeps) चलाना चाहते हैं, तो इस पृष्ठ को छोड़ दें। [इंस्टॉलेशन](https://pvega62.github.io/software/hi/docs/sweepy/installation.md) से शुरुआत करें।
:::

## पाइपलाइन चरण एवं मॉड्यूल

`swee.py` पाँच चरणों को क्रम में चलाता है। टर्मिनल प्रत्येक चरण को `[1/5]` से `[5/5]` तक प्रिंट करता है।

| स्टेज | मॉड्यूल | इसका कार्य |
|:------|:-------|:-------------|
| 1. प्रोफ़ाइल लोड कर रहा है | `engine/config.py` | आपका YAML प्रोफ़ाइल लोड एवं सत्यापित किया जा रहा है। उसी मॉड्यूल में मौजूद विजार्ड (wizard) द्वारा प्रोफ़ाइल तैयार किया जाता है। |
| 1. स्थान का पता लगाना | `engine/countries.py`, `engine/locations.py` | `search.country` से देश का नाम पढ़ता है, फिर आपके द्वारा सेट किए गए स्थानों, त्रिज्या और जीजीटीयर (gazetteer) के आधार पर क्षेत्र फिल्टर बनाता है। |
| 1. 1. योजना-संबंधी शीर्षक | `engine/sectors.py`, `engine/locales.py` | `search.sectors` को क्वेरियों (queries) एवं पहचान संबंधी शीर्षकों (recognition titles) में परिवर्तित किया जाता है; इसके बाद प्रोफाइल संबंधी देश के लिए स्थानीय शीर्षक (local titles) भी जोड़ दिए जाते हैं। |
| 2. भूमिकाओं की खोज | `engine/discovery.py` | सक्षम इंजनों को चलाता है एवं प्रत्येक प्लेटफॉर्म को वर्गीकृत करता है। |
| 2. नियोक्ता बोर्ड पढ़ना | `engine/sources/` | नामित नियोक्ता बोर्ड लोड करता है; या यदि `sources.seed_lists.enabled` सत्य है, तो वैकल्पिक “सीड-लिस्ट” बोर्ड भी लोड करता है। |
| 2. राष्ट्रीय बोर्ड पढ़ना | `engine/sources/locale_boards.py` | जब प्रोफ़ाइल इसे सक्षम करता है, तो चयनित देश के लिए सेवा प्रदान करने वाले राष्ट्रीय बोर्ड पढ़े जाते हैं। |
| 2. पढ़ने संबंधी सेवाएँ | `engine/adapters/keyed_api_adapter.py` | Adzuna, Jooble, USAJobs, और Findwork को उनकी पर्यावरण-चर की मदद से प्राप्त किया जाता है। |
| 2. डुप्लिकेटेड डेटा को हटाना | `swee.py` | प्रत्येक नौकरी लिंक के लिए परिणामों को एक ही कार्ड में मर्ज करता है. |
| 2. स्थान के आधार पर फ़िल्टरिंग | `engine/locations.py` | “देश” एवं “क्षेत्र” फ़िल्टरों को लागू करता है। `unknown_location` पढ़े न जा सकने वाली पंक्तियों का निर्णय लेता है। |
| 2. लापता जानकारियों को प्राप्त करना | `engine/backfill.py` | उन शीर्ष पदों के लिए पोस्टिंग टेक्स्ट को पढ़ता है जिनमें जानकारियाँ नहीं दी गई हैं; यह क्रम `backfill_limit` तक सीमित है। |
| 2. शिफ्ट एवं प्रमाण-पत्र के आधार पर फ़िल्टरिंग | `engine/filters.py` | केवल तभी पोस्टिंग हटाई जाती है जब प्रोफ़ाइल में निर्धारित शर्तें पूरी होती हैं, एवं तभी फ़िल्टर को रद्द किया जाता है जब फ़िल्टर से कोई पोस्टिंग नहीं बचती. |
| 3. यूआरएल की पुष्टि (Validating URLs) | `engine/validator.py` | प्रत्येक लिंक की जाँच HTTP `HEAD` अनुरोध द्वारा की जाती है, एवं `GET` वैकअप विधि भी उपलब्ध है। मृत/अकार्यशील पोस्टिंग्स हटा दी जाती हैं। |
| 4. रिज्यूम के आधार पर स्कोरिंग | `engine/scorer.py` | पोस्टिंगों एवं रिज्यूम में उल्लिखित शब्दों/शर्तों का विश्लेषण किया जाता है, फिर स्कोर दिया जाता है (`0.6 * job_cover + 0.4 * resume_cover`); ऐसी पोस्टिंगों पर टैग लगाए जाते हैं जिनके लिए लिखित उत्तर आवश्यक हैं। |
| 5. रिज्यूम ट्रैकों का रूटिंग | `engine/enrich.py` | सबसे अधिक “टर्म ओवरलैप” (term overlap) वाला ट्रैक चुना जाता है, एवं उसे मेल खाने वाला बैज (badge) का रंग असाइन किया जाता है। |
| 5. एनरिचिंग कार्ड्स | `engine/enrich.py` | कार्ड सारांश, वेतन जानकारी, एवं अनुकूलित सलाह/टिप्पणियाँ तैयार करता है। |
| 5. डिफ़ॉल्ट कार्ड पीडीएफ | `engine/report.py` | डिफ़ॉल्ट रूप से प्रति पृष्ठ छह कार्ड प्रदर्शित करता है, एवं पृष्ठों की संख्या भी लौटाता है। |
| 5. पुराने तरह की तालिका पीडीएफ | `engine/pdf_builder.py` | जब आपका प्रोफ़ाइल “`report.style: legacy`” सेट किया गया हो, तो तालिका प्रदर्शित करता है। |
| 5. डेटा निर्यात | `engine/exporter.py` | 41 CSV कॉलमों को, एवं “JSON” में दिए गए कार्डों की सूची को उसी क्रम में लिखता है; अनुरोध पर PNG छवियों को रास्टराइज़ भी करता है। |
| 5. नौकरी ट्रैकिंग | `engine/tracking.py` | आठ ट्रैकिंग कॉलम जोड़ता है, एवं पहले निर्यात किए गए डेटा को पुनः पढ़ता है। |
| 5. हैंडऑफ़ लिंक | `engine/handoff.py` | प्रत्येक ब्लॉक किए गए चैनल के लिए एक पूर्व-भरा हुआ खोज लिंक बनाता है। |
| 5. रिपोर्ट फ़ाइलनाम | `engine/timefmt.py` | रिपोर्ट फ़ाइलनाम पर “`export.timezone`” को लागू करता है। |

`engine/session.py` “स्टेटफुल मॉडल कॉन्टेक्स्ट प्रोटोकॉल” (Stateful Model Context Protocol – MCP) के लिए कार्डों को संग्रहीत करता है; कार्डों को प्रत्येक नौकरी लिंक के स्थिर हैश के आधार पर सूचीबद्ध करता है।

### परिवर्तन कहाँ करें?

| आप बदलाव चाहते हैं | |
|:-------------------|:---------|
| नौकरी का स्रोत या उसका एंडपॉइंट | `engine/sources/`; “`data/sources/`” में दी गई सूचियाँ वैकल्पिक हैं। |
| नया राष्ट्रीय बोर्ड | `engine/sources/locale_boards.py` एवं `LOCALE_SITES` |
| देश का रूटिंग पथ या स्थान का नाम | `engine/countries.py` एवं `engine/locations.py` |
| क्षेत्र, उपनाम, या अपवर्जन | `data/sectors/` एवं `engine/sectors.py` |
| स्थानीय नौकरी के शीर्षक | `data/sectors/*.yaml`, फिर `engine/locales.py` |
| शिफ्ट/प्रमाणपत्र संबंधी जानकारी | `engine/filters.py` |
| मैचिंग का तरीका | `engine/scorer.py` |
| कार्ड में क्या प्रदर्शित होता है | `engine/enrich.py`, फिर `engine/report.py` |
| लिंकों की जाँच का तरीका | `engine/validator.py` |
| कमांड-लाइन फ़्लैग | `swee.py` |
| “एमसीपी” (MCP) टूल | `server.py` |

:::tip
`server.py` कमांड-लाइन टूल के समान ही मॉड्यूल इम्पोर्ट करता है; किसी भी मॉड्यूल में परिवर्तन के बाद “एमसीपी” पथ का परीक्षण करें, क्योंकि यह दोनों एंट्री-पॉइंट्स को प्रभावित करेगा।
:::

## मॉड्यूल संदर्भ

### प्रवेश बिंदु

| मॉड्यूल | उद्देश्य |
|:-------|:--------|
| `swee.py` | पाँच-चरणीय पाइपलाइन के लिए प्राथमिक ऑर्केस्ट्रेटर एवं `argparse` कमांड-लाइन प्रवेश बिंदु। |
| `server.py` | “मॉडल कॉन्टेक्स्ट प्रोटोकॉल” (Model Context Protocol – `stdio`): ऐसा सर्वर जो एआई (AI) सहायकों (AI assistants) के लिए इंजन-संबंधी उपकरणों (engine tools) को उपलब्ध कराता है। `get_jobs` पार्स (parse) किए गए रिज्यूमे (resume) टेक्स्ट को वापस करता है; इसलिए डॉक्यूमेंट का मूल्यांकन सहायक (assistant) द्वारा किया जाता है, न कि प्रोफाइल (profile) संबंधी कीवर्डों की सूची द्वारा। |

### इंजन मॉड्यूल

| मॉड्यूल | उद्देश्य |
|:-------|:--------|
| `engine/config.py` | इंटरैक्टिव “विजार्ड” (Interactive Wizard); साथ ही YAML – डेटा को लोड (Load) करने एवं उसकी वैधता जाँचने (Validation) की प्रक्रिया। |
| `engine/discovery.py` | प्रत्येक इंजन के लिए स्क्रैपर ऑर्केस्ट्रेशन, आवेदक ट्रैकिंग प्रणाली (ATS) का पता लेना, एवं डुप्लिकेट डेटा को हटाना। |
| `engine/validator.py` | लिंक की उपलब्धता (अपटाइम) की जाँच की जाती है, साथ ही “सॉफ्ट-404” त्रुटि का पता लिया जाता है; जाँच में अविश्वसनीय लिंक भी शामिल रहते हैं। |
| `engine/scorer.py` | रिज्यूमे शब्दों का निकालना, प्रतिशत मेल (`0.6 * job_cover + 0.4 * resume_cover`), टैगिंग, एवं प्रत्येक ट्रैक का स्कोरिंग। |
| `engine/enrich.py` | सारांशों, क्षतिपूर्ति, रूटिंग के ट्रैकिंग, एवं अनुकूलित सुझावों हेतु कार्ड समृद्धीकरण (Card enrichment for summaries, compensation, tracking routing, and tailored tips). |
| `engine/session.py` | स्थिर आईडी (IDs) वाला “थ्रेड-सेफ” (Thread-safe) कार्ड स्टोर, जो “स्टेटफुल” (Stateful) MCP प्रवाह (flow) के लिए उपयोग में आता है। |
| `engine/report.py` | डिफ़ॉल्ट कार्ड-लेआउट पीडीएफ; जिसकी सीमाएँ `report_limit` द्वारा निर्धारित हैं, एवं यह `max_postings` एवं `max_cards` में से छोटे मान के अनुसार है। “स्वीप” (Sweep) की लॉग-लाइन एवं “एमसीपी” (MCP) मूल्यांकन प्रक्रिया दोनों `report_limit` को कॉल करती हैं। |
| `engine/pdf_builder.py` | `report.style: legacy` के लिए पुराना टेबल-लेआउट वाला PDF। |
| `engine/exporter.py` | CSV और JSON फ़ाइलें निर्यात की जाती हैं; साथ ही रिपोर्ट पीडीएफ़ फ़ाइलों का रास्टराइज़ेशन (rasterization) भी किया जाता है। “स्वीप” (Sweep) प्रक्रिया भूमिकाओं की रैंकिंग करती है एवं उस सूची को प्रत्येक निर्यातक (exporter) को भेजती है; यदि कोई फ़ाइल अनुरोधित न हो, तब भी “स्वीप” प्रक्रिया प्रत्येक अनुरोधित फ़ाइल को लिखती है। |
| `engine/tracking.py` | ट्रैकिंग कॉलम एवं पिछले एक्सपोर्ट्स से प्राप्त डेटा। |
| `engine/docx.py` | DOCX को `python-docx` एवं `reportlab` की मदद से PDF में परिवर्तित किया जाता है; साथ ही, एक वैकल्पिक विकल्प के रूप में Microsoft Word भी उपलब्ध है। |
| `engine/documents.py` | `--convert` के लिए दस्तावेज़ वितरण, तथा MCP कन्वर्टर; जिसमें DOCX, DOC, टेक्स्ट, Markdown, और PDF शामिल हैं। |
| `engine/logging.py` | `logs/` के तहत ऑप्ट-इन डीबग लॉग्स। |
| `engine/cache.py` | SQLite स्क्रेप कैश, क्वेरी और इंजन द्वारा निर्धारित; एक घंटे की अवधि तक कार्य करता है। |
| `engine/circuit_breaker.py` | कोड में होने वाली लगातार त्रुटियों की गिनती करता है एवं “कूलडाउन” (cooldown) के दौरान कॉल्स (calls) को रोक देता है। |
| `engine/engine_defaults.py` | साझा डिफ़ॉल्ट साइट सूचियाँ एवं इंजन सेटिंग्स; इन्हें आयात-मुक्त (import-free) रखा गया है ताकि चक्र (cycles) न बनें। |
| `engine/engines.py` | तीन वैकल्पिक इंजनों के लिए एडाप्टर रजिस्ट्री एवं इंस्टॉलर। |
| `engine/history.py` | पहले से रिपोर्ट की गई पोस्टिंग्स का स्थायी रिकॉर्ड। दैनिक स्कैन केवल नई भूमिकाओं (रोल्स) की जानकारी देता है। |
| `engine/normalize.py` | कच्ची इंजन पंक्तियों को साझा पोस्टिंग कॉलमों में सामान्यीकृत करता है। |
| `engine/salary.py` | पोस्टिंग टेक्स्ट से भुगतान का डेटा निकाला जाता है, जब बोर्ड संरचित भुगतान जानकारी छोड़ देता है। |
| `engine/sweep_config.py` | प्रोफाइल सेटिंग्स में साझा किए गए डिफ़ॉल्ट मूल्यों को लागू करता है। |
| `engine/updater.py` | चेकआउट के लिए गिट-आधारित अपडेट जाँच एवं निर्भरताओं का पुनः इंस्टॉल। |
| `engine/countries.py` | कंट्री रजिस्ट्री, तथा Indeed, Adzuna, एवं लोकेल (locale) रूट; जो ISO कोड द्वारा निर्धारित होते हैं। |
| `engine/locations.py` | पार्सिंग (parsing), गैजेटियर (gazetteer), त्रिज्या-विस्तार (radius expansion), एवं स्थान-फ़िल्टर (location filter)। |
| `engine/locales.py` | 42 देशों का लोकेल-मानचित्र (locale map), एवं स्थानीय शीर्षक-लेबल (local title labels)। |
| `engine/sectors.py` | सेक्टर-कैटलॉग (sector catalogue), उपनाम-विस्तार (alias expansion), अपवर्जन-प्रक्रिया (exclude pruning), एवं क्वेरी-प्लानर (query planner)। |
| `engine/filters.py` | शिफ्ट (shift), शेड्यूल (schedule), एवं प्रमाण-पत्र-फ़िल्टर (credential filters); जो खाली परिणामों को रोकते हैं। |
| `engine/backfill.py` | उन शीर्ष पदों (top roles) के लिए पोस्टिंग-टेक्स्ट की प्राप्ति, जो बिना किसी शरीर-डेटा के आए। |
| `engine/harvest.py` | “हार्वेस्टेड बोर्ड पूल” (harvested board pools) एवं उनके देश-टैग (country tags)। |
| `engine/handoff.py` | ऐसे खोज-लिंक (search links), जिन्हें “स्वीपी” (Sweepy) पढ़ नहीं सकता। |
| `engine/fonts.py` | PDF फ़ाइलों के लिए फ़ॉन्ट-रिज़ॉल्यूशन (font resolution); जिसमें लैटिन-1 के बाहर के चिन्ह भी शामिल हैं। |
| `engine/timefmt.py` | रिपोर्ट-फ़ाइलों के लिए टाइमज़ोन-रिज़ॉल्यूशन (timezone resolution)। |
| `engine/portfolio.py` | पोर्टफोलियो स्रोत, टुकड़ों का निकालना, एवं प्रत्येक ट्रैक की जानकारी। |
| `engine/resolve.py` | पाठक अडैप्टर्स द्वारा साझा किए गए शीर्षक एवं कंपनी मेल खाने हेतु सहायक उपकरण। |

### निर्धारित स्रोत

| मॉड्यूल | उद्देश्य |
|:-------|:--------|
| `engine/sources/__init__.py` | `data/sources/` से फेचर्स का निर्यात एवं सीड-लिस्ट (seed-list) को लोड किया जा रहा है। |
| `engine/sources/_common.py` | HTTP हेडर्स के लिए साझा सहायक उपकरण, शीर्षकों का पूर्व-फ़िल्टरिंग, एवं HTML से टेक्स्ट में रूपांतरण। |
| `engine/sources/greenhouse.py` | ग्रीनहाउस जॉब बोर्ड फेचर. |
| `engine/sources/ashby.py` | एश्बी जॉब बोर्ड फेचर. |
| `engine/sources/lever.py` | “लीवर पोस्टिंग्स फेचर”. |
| `engine/sources/workable.py` | कार्ययोग्य विजेट API फेचर। |
| `engine/sources/smartrecruiters.py` | स्मार्टरिक्रूटर पोस्टिंग फेचर. |
| `engine/sources/workday.py` | Workday CXS फेचर, पेजिंग के साथ, शीर्षक खोज, एवं सीड लोडर (Seed Loader)। |
| `engine/sources/personio.py` | Personio XML फीड फेचर. |
| `engine/sources/recruitee.py` | “रिक्रूटी ऑफर्स” (Recruitee Offers) API फेचर। |
| `engine/sources/rippling.py` | “Rippling Board” API फेचर. |
| `engine/sources/builtinnyc.py` | “Built In NYC” कैटेगरी स्क्रैपर। |
| `engine/sources/computrabajo.py` | 18 लैटिन अमेरिकी साइटों के लिए Computrabajo फेचर। |
| `engine/sources/locale_boards.py` | 21 राष्ट्रीय बोर्ड, देश के नियम, एवं प्रत्येक बोर्ड के पार्सर। |
| `engine/sources/world_boards.py` | अतिरिक्त राष्ट्रीय एवं राज्य स्तरीय बोर्ड हैं; प्रत्येक की अपनी वेबसाइट संरचना है। कुल मिलाकर चौदह बोर्ड हैं। |
| `engine/sources/africa_boards.py` | MyJobMag तीन होस्ट्स पर उपलब्ध है: CareerJunction और Tanitjobs. |

### इंजन एडाप्टर

| मॉड्यूल | उद्देश्य |
|:-------|:--------|
| `engine/adapters/__init__.py` | ऐसा रजिस्ट्री (Registry) जो प्रत्येक इंजन (engine) के नाम को उसके एडाप्टर (adapter) से जोड़ता है। |
| `engine/adapters/base.py` | `ScraperAdapter` बेस क्लास (Base Class), `User-Agent` हेडर (Header) जो सभी उपयोगकर्ताओं द्वारा साझा किया जाता है, एवं परिणामों के रूप से संबंधित सहायक उपकरण. |
| `engine/adapters/jobspy_adapter.py` | `python-jobspy` चार बोर्डों – लिंक्डइन (LinkedIn), इंडिड (Indeed), ग्लासडोर (Glassdoor), और ज़िपरेक्रूटर (ZipRecruiter) – के लिए एग्रीगेटर एडैप्टर। |
| `engine/adapters/ats_adapter.py` | `engine/sources/` में दिए गए दस नियोक्ता पाठकों के लिए एडाप्टर (Adapter)। |
| `engine/adapters/free_api_adapter.py` | छह कुंजी-रहित फीड्स (keyless feeds) के लिए एडाप्टर (Adapter). |
| `engine/adapters/keyed_api_adapter.py` | Adzuna, Jooble, USAJobs, और Findwork के लिए एडाप्टर; पर्यावरण-चर (environment-variable) के साथ प्रीफ्लाइट (preflight) प्रक्रिया। |
| `engine/adapters/hirehunt_adapter.py` | वैकल्पिक हायरहंट इंजन एडाप्टर। |
| `engine/adapters/openroles_adapter.py` | वैकल्पिक “openroles” इंजन एडाप्टर। |
| `engine/adapters/jobdrop_adapter.py` | वैकल्पिक jobdrop इंजन एडाप्टर। |

### डेटा, स्क्रिप्ट्स, एवं परीक्षण

| पथ | उद्देश्य |
|:-----|:--------|
| `data/sources/*.txt` | बोर्डों, कंपनियों, संगठनों एवं श्रेणियों के लिए “सीड” (Seed) सूचियाँ। प्रत्येक पंक्ति में पोस्टिंगों की संख्या एवं देश का टैग हो सकता है। |
| `data/geo/` | `cities.csv` (244 देशों में 34,255 शहर), `countries.json` (252 देश, 5,429 उपविभाग), `us_zips.csv`, और `us_cities.csv`। चेकआउट प्रक्रिया में सभी चार फ़ाइलें शामिल हैं। `tools/fetch_geo_data.py` इन्हें अपडेट करता है। `--postal <CC>` एक देश की डाक संबंधी जानकारी को `data/geo/postal/<CC>.csv` में लिखता है (जो git के बाहर है)। |
| `data/sectors/*.yaml` | 23 सेक्टर फाइलें: शीर्षक, उपनाम, अपवाद, स्थानीय शीर्षक, प्रमाणपत्र, एवं शिफ्ट। |
| `tools/make_sector_profile.py` | किसी क्षेत्र के आधार पर प्रोफ़ाइल बनाता है एवं आपके द्वारा नामित नियोक्ता की जानकारियों की पुष्टि करता है। |
| `tools/probe_workday_seeds.py` | प्रोब्स`workday_candidates.txt` उन बोर्डों का पता लेते हैं जिन्होंने जवाब दिया है। |
| `tools/probe_openroles_seeds.py` | OpenRoles कंपनियों की सूची की पुष्टि करता है। |
| `tools/resolve_boards.py` | किसी कंपनी के नाम को उसके ATS बोर्ड से जोड़ता है। |
| `tools/prune_ats_boards.py` | ऐसी “सीड लाइनें” (seed lines) हटा दी जाती हैं जो अब कोई उत्तर नहीं देतीं। |
| `tools/fetch_geo_data.py` | `data/geo/` में उपलब्ध चार फ़ाइलों को डाउनलोड किया जाता है एवं पुनः बनाया जाता है, तथा प्रत्येक बार `--postal <CC>` के साथ एक देश की डाक संबंधी तालिका तैयार की जाती है. |
| `scripts/make_sample.py` | नमूना रिपोर्ट के लिए बिल्डर, जो `docs/` में संग्रहीत है। |
| `tests/` | 56 pytest फ़ाइलें, प्रत्येक क्षेत्र के लिए एक-एक। ये एडाप्टर, कॉन्फ़िगरेशन, देश, दस्तावेज़, docx फ़ाइलें, इंजन, फ़िल्टर, इतिहास, स्थानीय सेटिंगें (locales), एवं संबंधित बोर्डों (locale boards) को कवर करती हैं। अन्य फ़ाइलें लॉगिंग, रिपोर्टिंग, वेतन, स्कोरिंग प्रणालियाँ, सेक्टर, सर्वर, सत्र, स्रोत डेटा (sources), ट्रैकिंग प्रणालियाँ, अपडेटर (updater), एवं वैलिडेटर (validator) से संबंधित हैं। |

:::note
जब आप `discovery.py`, `exporter.py`, या `pdf_builder.py` में कोई परिवर्तन करते हैं, तो एक विशेष परीक्षण फ़ाइल (test file) बनाएँ। इस फ़ाइल को `tests/` में रखें।
:::

## निर्भरताएँ

रनटाइम पैकेज `requirements.txt` से आते हैं। नीचे दी गई संस्करण (Versions) उसी फ़ाइल से मेल खाती हैं।

| पैकेज | संस्करण | Sweepy के लिए यह क्या करता है |
|:--------|:--------|:------------------------|
| `reportlab` | 5.0.1 | क्लिककर खोले जा सकने वाले लिंक्स के साथ स्टाइल्ड पीडीएफ रिपोर्ट तैयार करता है। |
| `pymupdf` | 1.28.2 | रिज्यूमे पीडीएफ से टेक्स्ट निकालता है एवं पीएनजी आउटपुट को रास्टराइज़ करता है। |
| `python-docx` | 1.2.0 | `.docx` संक्षिप्त विवरण (रिज्यूमे) पढ़ता है, एवं DOCX टेक्स्ट को “वर्ड” (Word) के बिना “पीडीएफ” (PDF) प्रारूप में पुनर्निर्मित करता है। |
| `requests` | 2.32.5 | ATS एंडपॉइंट्स तक पहुँचता है और प्रत्येक नौकरी के लिंक की जाँच करता है कि कोई लाइव प्रतिक्रिया मिलती है या नहीं। |
| `beautifulsoup4` | 4.15.0 | “Greenhouse”, “Lever”, “Workable” और “Built In NYC” स्रोतों से डेटा पार्स किया जाता है। |
| `pyyaml` | 6.0.3 | YAML प्रोफाइल पढ़ता है एवं लिखता है। |
| `questionary` | 2.1.1 | इंटरैक्टिव विजार्ड के प्रश्नों को चलाता है। |
| `prompt-toolkit` | 3.0.53 | यह विजार्ड (wizard) के इंटरैक्टिव टेक्स्ट इनपुट को संचालित करता है। |
| `python-jobspy` | 1.2.0 | बिना किसी API प्रमाणीकरण के LinkedIn, Indeed, Glassdoor, और ZipRecruiter से डेटा एकत्र करता है। |
| `pandas` | 2.2.3 | पोस्टिंग्स की संरचना तैयार करता है एवं CSV फ़ाइल बनाता है; तथा JSON आयात (export) करता है. |
| `mcp` | 1.30.0 | “मॉडल कॉन्टेक्स्ट प्रोटोकॉल” (Model Context Protocol) सर्वर चलाता है। |
| `anyio` | 4.12.1 | असिंक्रोनस MCP परिवहन (asynchronous MCP transport) चलाता है। |
| `tzdata` | 2026.5 | विंडोज पर IANA ज़ोन डेटाबेस को सप्लाई करता है; इसलिए `export.timezone` को `America/New_York` जैसा नाम स्वीकार किया जाता है। |

`requirements.txt` में एक वैकल्पिक पैकेज की सूची भी दी गई है। जब Word को PDF बनाना है, तो `docx2pdf` को अक्षरशः उपयोग में लाएँ।

- `docx2pdf` (0.5.2, वैकल्पिक) का उपयोग विंडोज पर माइक्रोसॉफ्ट वर्ड के माध्यम से DOCX को PDF फॉर्मेट में परिवर्तित करने हेतु किया जाता है। “Sweepy” इस प्रक्रिया को तब शुरू कर देता है, जब मशीन पर माइक्रोसॉफ्ट वर्ड उपलब्ध होता है।

:::note
`mcp` को जानबूझकर 1.x पर ही रखा गया है। 2.x SDK केवल 2026-07-28 प्रोटोकॉल के लिए है। यदि कोई क्लाइंट `server/discover` का उपयोग करता है और फिर `initialize` हैंडशेक पर वापस आ जाता है, तो उसे `-32022` त्रुटि मिलती है। VS Code Copilot भी इसी फॉलबैक प्रक्रिया का पालन करता है।
:::

:::tip
`pandas` को जानबूझकर 2.x पर ही रखा गया है। Pandas 3.x के लिए Python 3.11 या उससे नया संस्करण आवश्यक है, जबकि CI मैट्रिक्स अभी भी Python 3.10 का परीक्षण करती है।
:::

### विकास पैकेज (`requirements-dev.txt`)

| पैकेज | संस्करण | इसका कार्य |
|:--------|:--------|:-------------|
| `pytest` | 9.1.1 | `tests/` में टेस्ट सूट चलाता है। |
| `pytest-cov` | 7.1.0 | `swee.py`, `server.py`, और `engine/scorer.py` के लिए कवरेज रिपोर्ट करता है। |
| `ruff` | 0.17.0 | कोड की जाँच करता है एवं इम्पोर्ट्स को सॉर्ट करता है। |
| `tomli` | 2.2.1 | `tomllib` के लिए Python 3.10 टेस्ट चलाने हेतु आवश्यक सामग्री प्रदान करता है। |

```bash title="टर्मिनल"
pip install -r requirements.txt
pip install -r requirements-dev.txt
ruff check .
pytest -q
```

## आवश्यकताएँ एवं समर्थित Python संस्करण

| आइटम | विवरण |
|:-----|:-------|
| Python संस्करण | Sweepy को Python 3.10 या उससे नया संस्करण की आवश्यकता है, एवं प्रत्येक मॉड्यूल में 3.10 सिंटैक्स का उपयोग किया जाता है। |
| परीक्षण किए गए संस्करण | `.github/workflows/ci.yml` का CI वर्कफ्लो Ubuntu पर Python 3.10, 3.11, एवं 3.12 का उपयोग करता है। |
| लिंट लक्ष्य | `pyproject.toml`, ruff`target-version = "py310"` को सेट करता है; नए संस्करण केवल लिंट प्रक्रिया में ही सफल होते हैं। |
| पंक्ति की लंबाई | “Ruff” 100-�क्षरों की सीमा लागू करता है एवं `E501` को नजरअंदाज करता है। |
| CI चरण | नौकरी दोनों आवश्यक फ़ाइलें इंस्टॉल करती है और `ruff check .` को चलाती है, इसके बाद `pytest` को चलाती है। |

:::note
`pyproject.toml`, `requires-python = ">=3.10"` को घोषित करता है; इसलिए pip इंस्टॉलेशन के समय पुराने इंटरप्रेटर को अस्वीकार कर देता है। CI मैट्रिक्स एवं ruff लक्ष्य परीक्षण किए गए संस्करणों को निर्धारित करते हैं। Python 3.13 व्यवहार में कार्य करता है, लेकिन इस सीमा के बाहर है।
:::

:::caution[Python 3.13]
यदि कोई पूर्व-निर्मित व्हील (pre-built wheel) उपलब्ध न हो, तो `pymupdf` पैकेज को स्रोत कोड से संकलित (compile) किया जा सकता है। निर्भरताओं (dependencies) को इंस्टॉल करने से पहले [Microsoft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) को इंस्टॉल करें एवं **“Desktop development with C++”** वर्कलोड का चयन करें।
:::

## रिपॉजिटरी व्यवस्था

```text title="रिपॉजिटरी लेआउट"
swee.py              CLI entry point and sweep orchestrator
server.py            MCP server over stdio
engine/              Pipeline modules
engine/sources/      Employer, Computrabajo, national, and world board readers
engine/adapters/     Engine adapters
data/sources/        Seed lists for each reader
data/geo/            Gazetteer, country registry, and postal tables
data/geo/postal/     Per-country postal tables, built by --postal <CC>
data/sectors/        Sector files: titles, aliases, local titles, filters
tools/               Seed probes, geo refresh, and sector profile builder
profiles/            YAML search profiles
results/             Generated PDF, CSV, JSON, and PNG files
logs/                Opt-in debug logs
styles/              Vale style rules for the docs
tests/               pytest suite
```

जब आप `server.py` में किसी टूल के सिग्नेचर (tool signature) में परिवर्तन करते हैं, तो उसी कमिट (commit) में [MCP टूल संदर्भ](https://pvega62.github.io/software/hi/docs/sweepy/reference/mcp-tool-reference.md) को भी अपडेट करें।
