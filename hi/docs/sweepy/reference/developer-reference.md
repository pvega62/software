# स्वीपी (Sweepy) डेवलपर संदर्भ

> प्रत्येक “स्वीपी” पाइपलाइन चरण को उस मॉड्यूल से जोड़ें जो उसे चलाता है; फिर मॉड्यूलों की सूची, निर्भरताओं एवं समर्थित पायथन संस्करणों की समीक्षा करें।

“स्वीपी” एक छोटा पायथन प्रोजेक्ट है। यह पृष्ठ प्रत्येक पाइपलाइन चरण को उस मॉड्यूल से जोड़ता है ताकि आप जान सकें कि कहाँ परिवर्तन करना है।

## दर्शक

यदि आप “स्वीपी” कोड में परिवर्तन करने या नए जॉब स्रोत जोड़ने की योजना बना रहे हैं, तो इस पृष्ठ को पढ़ें। समीक्षक इसका उपयोग पुल-रिक्वेस्ट को समझने हेतु कर सकते हैं। यह केवल आंतरिक कार्यप्रणालियों (मॉड्यूल, निर्भरताएँ एवं पायथन संस्करण) को ही कवर करता है।

यदि आप स्वीपी (Sweepy) कोड में परिवर्तन करने या कोई नया जॉब स्रोत (job source) जोड़ने की योजना बना रहे हैं, तो इस पृष्ठ को पढ़ें। समीक्षक (reviewers) इसका उपयोग पुल रिक्वेस्ट (pull request) को समझने के लिए कर सकते हैं। यह केवल आंतरिक तत्वों (internals) को ही कवर करता है: मॉड्यूल (modules), निर्भरताएँ (dependencies), एवं पायथन संस्करण (Python versions)।

:::tip
यदि आप “स्वीप्स” (sweeps) चलाना चाहते हैं, तो इस पेज को छोड़ दें। [इंस्टॉलेशन](https://pvega62.github.io/software/hi/docs/sweepy/installation.md) से शुरुआत करें।
:::

## पाइपलाइन चरण एवं मॉड्यूल

`swee.py` पाँच चरणों को क्रम में चलाता है। टर्मिनल प्रत्येक चरण को `[1/5]` से `[5/5]` तक प्रिंट करता है।

| स्टेज | मॉड्यूल | इसका कार्य |
|:------|:-------|:-------------|
| 1. प्रोफ़ाइल लोड कर रहा है | `engine/config.py` | आपका YAML प्रोफ़ाइल लोड एवं सत्यापित किया जा रहा है। उसी मॉड्यूल में मौजूद विजार्ड (wizard) आपका प्रोफ़ाइल तैयार करता है। |
| 1. स्थान का निराकरण | `engine/countries.py`, `engine/locations.py` | `search.country` से देश पढ़ता है या स्थान का नाम, फिर आपके द्वारा सेट किए गए स्थानों, त्रिज्या और गज़ेटियर से क्षेत्र फ़िल्टर बनाता है। |
| 1. शीर्षकों की योजना | `engine/sectors.py`, `engine/locales.py` | `search.sectors` को क्वेरी और पहचान शीर्षकों में बदलता है, फिर प्रोफ़ाइल देश के लिए स्थानीय शीर्षक जोड़ता है। |
| 2. भूमिकाओं की खोज | `engine/discovery.py` | सक्षम इंजन चलाता है और प्रत्येक प्लेटफ़ॉर्म का वर्गीकरण करता है। |
| 2. नियोक्ता बोर्डों को पढ़ना | `engine/sources/` | उनके सार्वजनिक एंडपॉइंट्स से दस नियोक्ता रीडर प्राप्त करता है और सीड फ़ाइलों में देश टैग लागू करता है। |
| 2. राष्ट्रीय बोर्डों को पढ़ना | `engine/sources/locale_boards.py` | 21 राष्ट्रीय बोर्ड पढ़ता है, प्रत्येक बाज़ार के लिए एक साइट। ब्लॉक डिफ़ॉल्ट रूप से बंद है। |
| 2. कुंजी-आधारित सेवाओं को पढ़ना | `engine/adapters/keyed_api_adapter.py` | अपनी एनवायरनमेंट-वेरिएबल कुंजियों से Adzuna, Jooble, USAJobs और Findwork को क्वेरी करता है। |
| 2. डुप्लिकेशन हटाना | `swee.py` | परिणामों को प्रत्येक नौकरी लिंक के लिए एक कार्ड में विलय करता है। |
| 2. स्थान के अनुसार फ़िल्टर करना | `engine/locations.py` | देश गेट और क्षेत्र फ़िल्टर लागू करता है। `unknown_location` अपठनीय पंक्तियों का निर्णय लेता है। |
| 2. गायब बॉडीज़ प्राप्त करना | `engine/backfill.py` | ऐसी शीर्ष भूमिकाओं के लिए पोस्टिंग पाठ पढ़ता है जो बिना बॉडी के आईं, `backfill_limit` द्वारा सीमित। |
| 2. शिफ्ट और प्रमाणपत्र के अनुसार फ़िल्टर करना | `engine/filters.py` | पोस्टिंग को केवल तभी हटाता है जब प्रोफ़ाइल शर्तें सेट करे, और तब पीछे हट जाता है जब फ़िल्टर स्वीप को खाली कर दे। |
| 3. यूआरएल (URL) की वैधता की जाँच | `engine/validator.py` | प्रत्येक लिंक की जाँच HTTP `HEAD` अनुरोध एवं `GET` रिज़ॉल्टफॉल (fallback) तकनीक के द्वारा की जाती है; मृत/अप्रयोगी पोस्टिंग्स हटा दी जाती हैं। |
| 4. रिज़्यूमे के विरुद्ध स्कोरिंग | `engine/scorer.py` | पोस्टिंग और रिज़्यूमे शब्द निकालता है, फिर `0.6 * job_cover + 0.4 * resume_cover` को स्कोर करता है। लिखित उत्तर मांगने वाली पोस्टिंगों पर टैग लगाता है। |
| 5. रिज़्यूमे ट्रैकों का मार्गदर्शन | `engine/enrich.py` | सबसे अधिक शब्द-ओवरलैप वाला ट्रैक चुनता है और मेल खाने वाला बैज रंग निर्धारित करता है। |
| 5. एनरिचिंग कार्ड्स (Enriching Cards) | `engine/enrich.py` | कार्डों के सारांश, भुगतान संबंधी जानकारी, एवं अनुकूलित टिप-पाठ (tip text) तैयार करता है। |
| 5. डिफ़ॉल्ट कार्ड पीडीएफ | `engine/report.py` | डिफ़ॉल्ट रूप से प्रति पृष्ठ छह कार्ड प्रदर्शित करता है, एवं पृष्ठों की संख्या भी लौटाता है। |
| 5. पुरानी तालिका (Legacy Table) का PDF फॉर्मेट | `engine/pdf_builder.py` | यह तालिका का लेआउट प्रदर्शित करता है, जब आपका प्रोफाइल `report.style: legacy` सेट किया गया हो। |
| 5. डेटा निर्यात | `engine/exporter.py` | एक ही क्रमबद्ध कार्ड सूची से 41 CSV कॉलम और JSON फ़ाइल को उसी क्रम में लिखता है। यह अनुरोध पर PNG पृष्ठ छवियों को रास्टराइज़ करता है। |
| 5. नौकरी ट्रैकिंग | `engine/tracking.py` | आठ ट्रैकिंग कॉलम जोड़ता है और पहले के निर्यात पढ़ता है ताकि आपके द्वारा दर्ज किए गए मान वापस आएँ। |
| 5. हैंडऑफ़ लिंक | `engine/handoff.py` | प्रत्येक ब्लॉक्ड चैनल के लिए एक पूर्व-भरा खोज लिंक बनाता है। |
| 5. रिपोर्ट क्लॉक | `engine/timefmt.py` | रिपोर्ट फ़ाइल नाम स्टैम्प पर `export.timezone` लागू करता है। |

`engine/session.py` में “स्टेटफुल मॉडल कॉन्टेक्स्ट प्रोटोकॉल” (Stateful Model Context Protocol – MCP) फ्लो के लिए कार्ड संग्रहीत होते हैं। ये कार्ड, प्रत्येक जॉब लिंक (job link) के स्थिर हैश (stable hash) द्वारा इंडेक्स किए गए थ्रेड-सेफ (thread-safe) मैप (map) में रखे जाते हैं।

### कहाँ परिवर्तन किया जाना है?

| आप बदलाव करना चाहते हैं | |
|:-------------------|:---------|
| एक नौकरी स्रोत या उसका एंडपॉइंट | `engine/sources/`, प्लस `data/sources/` में एक सीड सूची |
| एक नया राष्ट्रीय बोर्ड | `engine/sources/locale_boards.py` और `LOCALE_SITES` |
| देश रूटिंग या एक स्थान का नाम | `engine/countries.py` और `engine/locations.py` |
| एक क्षेत्र, उपनाम, या बाहर करना | `data/sectors/` और `engine/sectors.py` |
| स्थानीय नौकरी शीर्षक | `data/sectors/*.yaml`, फिर `engine/locales.py` |
| एक शिफ्ट या प्रमाणपत्र शब्द | `engine/filters.py` |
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
| `engine/discovery.py` | प्रत्येक इंजन के लिए स्क्रेपर ऑर्केस्ट्रेशन, एप्लिकेंट ट्रैकिंग सिस्टम (ATS) पहचान, और डुप्लिकेशन हटाना। |
| `engine/validator.py` | लिंकों की उपलब्धता की जाँच एवं “सॉफ्ट-404” त्रुटियों का पता लेना; अवैध/अविश्वसनीय लिंक भी प्रक्रिया में बने रहते हैं। |
| `engine/scorer.py` | रेज़्यूमे शब्द निकालना, प्रतिशत मेल (`0.6 * job_cover + 0.4 * resume_cover`), टैगिंग, और प्रति-ट्रैक स्कोरिंग। |
| `engine/enrich.py` | कार्डों को समृद्ध बनाने हेतु उपयोगी फीचर (card enrichment features for summaries, compensation, track routing, etc.). |
| `engine/session.py` | “थ्रेड-सेफ” (thread-safe) कार्ड स्टोर एवं “स्टेटफुल” (stateful) “एमसीपी” प्रवाह (stateful MCP flow) के लिए स्थिर आईडी (stable IDs). |
| `engine/report.py` | डिफ़ॉल्ट कार्ड-लेआउट PDF, `report_limit` द्वारा सीमित, जो `max_postings` और `max_cards` में से छोटा है। स्वीप की लॉग लाइन और MCP आकलन गेट दोनों `report_limit` को कॉल करते हैं। |
| `engine/pdf_builder.py` | `report.style: legacy` के लिए पुराना (लेगेसी) टेबल-लेआउट वाला PDF। |
| `engine/exporter.py` | CSV और JSON निर्यात, साथ ही रिपोर्ट PDFs का PNG रास्टराइज़ेशन। स्वीप भूमिकाओं को एक बार रैंक करता है और वह सूची प्रत्येक निर्यातक को पास करता है, और खाली स्वीप भी प्रत्येक अनुरोधित फ़ाइल लिखता है। |
| `engine/tracking.py` | ट्रैकिंग हेतु आवश्यक कॉलम (tracking columns), एवं पिछले निर्यातों से जानकारियों का उपयोग. |
| `engine/docx.py` | “DOCX” को पीडीएफ़ में परिवर्तित करने हेतु “`python-docx`” एवं “`reportlab`” का उपयोग; साथ ही “माइक्रोसॉफ्ट वर्ड” (Microsoft Word) के रूप में डेटा प्रस्तुत करने की सुविधा। |
| `engine/documents.py` | `--convert` एवं MCP कन्वर्टर के लिए दस्तावेज़ वितरण; जिसमें DOCX, DOC, टेक्स्ट, मार्कडाउन (Markdown) एवं PDF शामिल हैं। |
| `engine/logging.py` | `logs/` के तहत ऑप्ट-इन (Opt-in) डीबग लॉग (debug logs)। |
| `engine/cache.py` | क्वेरी (query) एवं इंजन सेट के आधार पर SQLite स्क्रेप कैश (SQLite scrape cache); जिसकी अवधि एक घंटा है। |
| `engine/circuit_breaker.py` | लगातार स्रोत त्रुटियों (source errors) की गिनती, एवं कूलडाउन (cooldown) के दौरान कॉल्स (calls) को रोकना। |
| `engine/engine_defaults.py` | साझा डिफ़ॉल्ट साइट सूचियाँ (shared default site lists) एवं इंजन सेटिंग्स (engine settings); चक्रों (cycles) से बचने के लिए इन्हें इम्पोर्ट-मुक्त (import-free) रखा जाता है। |
| `engine/engines.py` | तीन वैकल्पिक इंजनों के लिए एडाप्टर रजिस्ट्री और इंस्टॉलर। |
| `engine/history.py` | पहले से रिपोर्ट किए गए पोस्टिंग्स का स्थायी रिकॉर्ड; दैनिक स्कैन केवल नई पोस्टिंग्स को दिखाता है। |
| `engine/normalize.py` | कच्ची इंजन पंक्तियों (raw engine rows) को साझा पोस्टिंग कॉलमों (shared posting columns) में सामान्यीकृत (normalize) करना। |
| `engine/salary.py` | जब कोई बोर्ड (board) संरचित वेतन (structured pay) छोड़ देता है, तो पोस्टिंग टेक्स्ट से वेतन निकालना (pay extraction from posting text). |
| `engine/sweep_config.py` | प्रोफ़ाइल सेटिंग्स (profile settings) में साझा इंजन डिफ़ॉल्ट्स (shared engine defaults) को लागू करना। |
| `engine/updater.py` | चेकआउट (checkout) के लिए गिट-आधारित अपडेट जाँच (Git-based update check) एवं निर्भरताओं का पुनः इंस्टॉल (dependency reinstall). |
| `engine/countries.py` | देश रजिस्ट्री और ISO कोड द्वारा कुंजीकृत Indeed, Adzuna, तथा लोकेल रूट्स। |
| `engine/locations.py` | स्थान पार्सिंग, गज़ेटियर, त्रिज्या विस्तार, और स्थान फ़िल्टर। |
| `engine/locales.py` | 42-देश लोकेल मानचित्र और स्थानीय शीर्षक लेबल। |
| `engine/sectors.py` | क्षेत्र कैटलॉग, एलियास विस्तार, बाहर करने की प्रूनिंग, और क्वेरी प्लानर। |
| `engine/filters.py` | शिफ्ट, शेड्यूल, और क्रेडेंशियल फ़िल्टर, साथ ही खाली परिणाम के मामले में पीछे हटने वाला गार्ड। |
| `engine/backfill.py` | बिना बॉडी के आए शीर्ष भूमिकाओं के लिए पोस्टिंग-पाठ फ़ेच। |
| `engine/harvest.py` | एकत्रित बोर्ड पूल और उनके देश टैग। |
| `engine/handoff.py` | उन चैनलों के लिए पहले से भरे गए खोज लिंक जिन्हें Sweepy पढ़ नहीं सकता। |
| `engine/fonts.py` | PDF के लिए फ़ॉन्ट रिज़ॉल्यूशन, जिसमें Latin-1 के बाहर के प्रतीक भी शामिल हैं। |
| `engine/timefmt.py` | रिपोर्ट फ़ाइल नामों के लिए टाइमज़ोन रिज़ॉल्यूशन। |
| `engine/portfolio.py` | पोर्टफ़ोलियो स्रोत, पीस निकालना, और प्रति-ट्रैक लुकअप। |
| `engine/resolve.py` | रीडर एडैप्टर्स द्वारा साझा किए गए शीर्षक और कंपनी मेलिंग हेल्पर्स। |

### निर्धारित स्रोत

| मॉड्यूल (Module) | उद्देश्य (Purpose): |
|:-------|:--------|
| `engine/sources/__init__.py` | `data/sources/` से डेटा लेने एवं सीड-लिस्ट (seed-list) लोड करना. |
| `engine/sources/_common.py` | HTTP हेडर्स (headers), शीर्षकों का पूर्व-फ़िल्टरिंग (title pre-filtering), एवं HTML से टेक्स्ट में रूपांतरण के लिए सहायक उपकरण (helpers). |
| `engine/sources/greenhouse.py` | ग्रीनहाउस जॉब बोर्ड फ़ेचर। |
| `engine/sources/ashby.py` | एशबी जॉब बोर्ड फ़ेचर। |
| `engine/sources/lever.py` | लेवर पोस्टिंग फ़ेचर (Lever postings fetcher). |
| `engine/sources/workable.py` | वर्केबल विजेट एपीआई फ़ेचर (Workable widget API fetcher). |
| `engine/sources/smartrecruiters.py` | स्मार्टरिक्रूटर्स पोस्टिंग्स फ़ेचर। |
| `engine/sources/workday.py` | वर्कडे CXS फ़ेचर, पेजिंग, शीर्षक खोज, और सीड लोडर के साथ। |
| `engine/sources/personio.py` | पर्सोनियो XML फ़ीड फ़ेचर। |
| `engine/sources/recruitee.py` | रिक्रूटी ऑफ़र्स API फ़ेचर। |
| `engine/sources/rippling.py` | रिप्लिंग बोर्ड API फ़ेचर। |
| `engine/sources/builtinnyc.py` | बिल्ट-इन एनवाईसी कैटेगरी स्क्रैपर. |
| `engine/sources/computrabajo.py` | 18 लैटिन अमेरिकी साइट्स के लिए कंप्यूट्राबाजो फ़ेचर। |
| `engine/sources/locale_boards.py` | 21 राष्ट्रीय बोर्ड, देश नियम, और प्रति-बोर्ड पार्सर्स। |
| `engine/sources/world_boards.py` | अतिरिक्त राष्ट्रीय और राज्य बोर्ड, प्रत्येक की अपनी स्वयं की पृष्ठ संरचना है; कुल चौदह। |
| `engine/sources/africa_boards.py` | MyJobMag तीन होस्टों पर: CareerJunction और Tanitjobs। |

### इंजन एडाप्टर

| मॉड्यूल (Module) | उद्देश्य (Purpose): |
|:-------|:--------|
| `engine/adapters/__init__.py` | प्रत्येक इंजन के नाम को उसके एडाप्टर से मैप करने वाला रजिस्ट्री (registry). |
| `engine/adapters/base.py` | `ScraperAdapter` बेस क्लास, साझा `User-Agent` हेडर, और परिणाम-आकार सहायक। |
| `engine/adapters/jobspy_adapter.py` | `python-jobspy` चार बोर्डों के लिए एग्रीगेटर एडाप्टर, जिनमें LinkedIn, Indeed, Glassdoor और ZipRecruiter शामिल हैं। |
| `engine/adapters/ats_adapter.py` | `engine/sources/` में दस नियोक्ता रीडरों पर एडाप्टर। |
| `engine/adapters/free_api_adapter.py` | छह की-लेस फीडों के लिए एडाप्टर। |
| `engine/adapters/keyed_api_adapter.py` | Adzuna, Jooble, USAJobs और Findwork के लिए एडाप्टर, जिसमें एनवायरनमेंट-वेरिएबल प्रीफ्लाइट शामिल है। |
| `engine/adapters/hirehunt_adapter.py` | वैकल्पिक हायरहंट इंजन (Hirehunt engine) अनुकूलक। |
| `engine/adapters/openroles_adapter.py` | वैकल्पिक ओपनरोल्स इंजन (Openroles engine) अनुकूलक। |
| `engine/adapters/jobdrop_adapter.py` | वैकल्पिक जॉबड्रॉप इंजन (Jobdrop engine) अनुकूलक। |

### डेटा, स्क्रिप्ट्स, एवं परीक्षण

| पथ (Path) | उद्देश्य (Purpose) |
|:-----|:--------|
| `data/sources/*.txt` | बोर्डों, कंपनियों, संगठनों और श्रेणियों के लिए सीड सूचियाँ; प्रत्येक पंक्ति का अंत पोस्टिंग गिनती और देश टैग के साथ हो सकता है। |
| `data/geo/` | `cities.csv` (244 देशों में 34,255 शहर), `countries.json` (252 देश, 5,429 उपविभाग), `us_zips.csv`, और `us_cities.csv`; चेकआउट में चारों फ़ाइलें शामिल हैं। `tools/fetch_geo_data.py` उन्हें रिफ़्रेश करता है। `--postal <CC>` एक देश डाक तालिका को `data/geo/postal/<CC>.csv` में लिखता है, git के बाहर। |
| `data/sectors/*.yaml` | 23 सेक्टर फ़ाइलें: शीर्षक, उपनाम, बाहर किए गए मामले, स्थानीय शीर्षक, प्रमाणपत्र, और शिफ्ट। |
| `tools/make_sector_profile.py` | एक सेक्टर से प्रोफ़ाइल बनाता है और आपके द्वारा नामित नियोक्ता बोर्डों की पुष्टि करता है। |
| `tools/probe_workday_seeds.py` | `workday_candidates.txt` की जाँच करता है और जिन बोर्डों ने उत्तर दिया उन्हें लिखता है। |
| `tools/probe_openroles_seeds.py` | OpenRoles की कंपनी सूची की पुष्टि करता है। |
| `tools/resolve_boards.py` | किसी कंपनी के नाम को उसके ATS बोर्ड में परिवर्तित करता है। |
| `tools/prune_ats_boards.py` | ऐसी सीड लाइनें हटा देता है जो अब उत्तर नहीं देतीं। |
| `tools/fetch_geo_data.py` | `data/geo/` में दिए गए चार फ़ाइलों को डाउनलोड करके पुनः बनाता है, और `--postal <CC>` के साथ एक बार में एक देश की डाक तालिका बनाता है। |
| `scripts/make_sample.py` | `docs/` में संग्रहीत नमूना रिपोर्ट (Sample report) के लिए बिल्डर (Builder). |
| `tests/` | 56 pytest फ़ाइलें, प्रत्येक क्षेत्र के लिए एक। ये एडैप्टर, कॉन्फ़िग, देश, दस्तावेज़, docx, इंजन, enrich, फ़िल्टर, इतिहास, लोकेल और लोकेल बोर्ड को कवर करती हैं। अतिरिक्त फ़ाइलें लॉगिंग, रिपोर्ट, सैलरी, स्कोरर, सेक्टर, सर्वर, सेशन, स्रोत, swee, ट्रैकिंग, अपडेटर और वैलिडेटर को कवर करती हैं। |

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
| `beautifulsoup4` | 4.15.0 | Greenhouse, Lever, Workable और Built In NYC स्रोतों से HTML को पार्स करता है। |
| `pyyaml` | 6.0.3 | YAML प्रोफ़ाइलें पढ़ता एवं लिखता है। |
| `questionary` | 2.1.1 | इंटरैक्टिव विजार्ड (interactive wizard) के प्रश्नों को चलाता है। |
| `prompt-toolkit` | 3.0.53 | विजार्ड के इंटरैक्टिव टेक्स्ट इनपुट (interactive text input) को संचालित करता है। |
| `python-jobspy` | 1.2.0 | बिना API क्रेडेंशियल के LinkedIn, Indeed, Glassdoor और ZipRecruiter को स्क्रैप करता है। |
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

```bash title="टर्मिनल"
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
यदि कोई पूर्व-निर्मित व्हील (pre-built wheel) उपलब्ध न हो, तो `pymupdf` पैकेज को स्रोत कोड से ही कंपाइल (compile) किया जा सकता है। निर्भरताओं (dependencies) को इंस्टॉल करने से पहले [Microsoft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) इंस्टॉल करें एवं **“Desktop development with C++”** वर्कलोड (workload) चुनें।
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

जब आप `server.py` में किसी टूल का सिग्नेचर (tool signature) बदलते हैं, तो उसी कमिट (commit) में [MCP टूल संदर्भ](https://pvega62.github.io/software/hi/docs/sweepy/reference/mcp-tool-reference.md) को भी अपडेट करें।
