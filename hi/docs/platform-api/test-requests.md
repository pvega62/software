# संदर्भ में परीक्षण अनुरोध

> Try It” कंसोल तैनात साइट पर अनुरोधों का कैसे जवाब देता है, सैंडबॉक्स गेटवे को कैसे कॉल किया जाता है, एवं टोकन या API कुंजी का उपयोग सुरक्षा आवश्यकताओं को पूरा करने हेतु कैसे किया जाता है।

“स्केलर संदर्भ” (Scalar Reference) लाइव अनुरोध भेजता है। **सैंडबॉक्स गेटवे** (Sandbox Gateway) सर्वरों की सूची का नेतृत्व करता है, एवं वहाँ भेजे गए अनुरोध वास्तविक नेटवर्क के माध्यम से जाते हैं। एक शेल (shell) भी उन्हीं अनुरोधों को चला सकती है। इसके बजाय **ब्राउज़र डेमो** (Browser Demo) का उपयोग करें; जवाब पृष्ठ पर ही मिल जाएगा, बिना किसी खाते या स्थानीय प्रक्रिया के।

## ब्राउज़र डेमो कैसे काम करता है?

प्रकाशित अनुबंध (Published Contract) तीन लक्ष्यों की सूची देता है। उनमें से एक, `/software/api-mock`, वह पृष्ठ है जिस पर आप पहले से ही मौजूद हैं। संदर्भ पृष्ठ (Reference Page) में मौजूद अनुरोध हैंडलर (Request Handler), अनुबंध के स्वयं के उदाहरणों से उत्पन्न प्रतिक्रिया-शरीरों (Response Bodies) के आधार पर उस पथ पर आने वाले अनुरोधों का जवाब देता है।

यह डिज़ाइन तीन समस्याओं को एक साथ हल करता है:

- **कोई मिश्रित सामग्री ब्लॉक नहीं है।** HTTPS पर लोड हुई पृष्ठ से `http://localhost` को कॉल नहीं किया जा सकता। समान-उत्पत्ति (same-origin) के नियमों का पालन करने से ब्राउज़रों द्वारा अस्वीकृत अनुरोधों से बचा जा सकता है।
- ## अपना पहला अनुरोध भेजें।
- **कोई सर्वर चालू रखने की आवश्यकता नहीं है।** GitHub Pages स्थिर फ़ाइलें (static files) प्रदान करता है, और एक स्थिर होस्ट (static host) मॉक सर्वर (mock server) नहीं चला सकता। हैंडलर (handler) आगंतुक के ब्राउज़र में ही चलता है।

:::note[प्रतिक्रियाएँ कॉन्ट्रैक्ट से आती हैं]

प्रत्येक “बॉडी” (body) स्कीमा उदाहरणों (schema examples) से उत्पन्न होती है। फील्ड नाम (field names), एनम्स (enums), माइक्रोचिप पैटर्न, एवं RFC 9457 मानक सभी विनिर्देशों के अनुरूप होते हैं। “प्रोडक्शन” (production) या “सैंडबॉक्स” (sandbox) लक्ष्यों का चयन करने पर वास्तविक होस्ट (real host) पर कार्यवाही होती है।

:::

## अपना पहला अनुरोध भेजें

1. [इंटरैक्टिव API संदर्भ](https://pvega62.github.io/software/hi/docs/platform-api/reference.md) खोलें।
2. सुनिश्चित करें कि सर्वर ड्रॉपडाउन में “Sandbox gateway” दिखाया जा रहा है; इस रूट के लिए कोई प्रमाण-पत्र (credential) आवश्यक नहीं है।
3. `GET /animals/{animalId}` को खोलें, `pet_krypto_210` को पथ (path) के रूप में दर्ज करें, और **Send** पर क्लिक करें।

प्रतिक्रिया में Krypto का रिकॉर्ड, माइक्रोचिप का विवरण (`985141002348123`), रेबीज टैग (`RB-2026-9921`), एवं स्थिति (`AVAILABLE`) प्राप्त होगी।

## कौन-से रूटों के लिए प्रमाण-पत्र आवश्यक हैं?

“Adoption Catalog” एवं वह रूट जो टेस्ट वेबफिक (test webhook) को स्वीकार करता है, सार्वजनिक हैं; संभावित गोद लेने वाले व्यक्ति अकाउंट बनाने से पहले कैटलॉग देख सकते हैं, एवं प्राप्तकर्ता के लिए कोई प्रमाण-पत्र आवश्यक नहीं है। शेष रूटों के लिए सुरक्षा आवश्यकताएँ हैं:

| रूट | आवश्यकता |
|---|---|
| `GET /animals` | कोई आवश्यकता नहीं। सार्वजनिक कैटलॉग। |
| `GET /animals/{animalId}` | कोई आवश्यकता नहीं। सार्वजनिक पशु प्रोफाइल। |
| `POST /applicants` | कोई आवश्यकता नहीं। अकाउंट बनाने हेतु पंजीकरण आवश्यक है। |
| `POST /sessions` | कोई आवश्यकता नहीं। साइन-इन करने पर टोकन (token) प्राप्त होता है। |
| `POST /webhooks/test-dispatch` | कोई आवश्यकता नहीं। प्राप्तकर्ता के लिए कोई प्रमाण-पत्र आवश्यक नहीं है। |
| बाकी सभी मामलों में | OAuth 2.0 बेयरर टोकन (bearer token), या उन रूट्स पर `X-API-Key` जो कुंजी (key) स्वीकार करते हैं। |

**ब्राउज़र डेमो** (Browser demo) इन आवश्यकताओं को नज़रअंदाज़ करता है; इसलिए हर रूट बिना क्रेडेंशियल (credential) के भी कार्य करता है। सैंडबॉक्स गेटवे (sandbox gateway) इन आवश्यकताओं की जाँच करता है, इसलिए वहाँ एक अनुरोध असफल हो सकता है, जबकि डेमो में वही अनुरोध सफल हो जाता है।

## अनुरोध की प्रमाणीकरण प्रक्रिया

अनुबंध (contract) एक वास्तविक प्रमाणीकरण सर्वर (real authorization server) का उल्लेख करता है; इसलिए `bludhaven_oauth` एंट्री (entry) “कनेक्ट” (Connect) बटन प्रदर्शित करती है, न कि पेस्ट फील्ड (paste field)। “कनेक्ट” पर क्लिक करने पर सैंडबॉक्स गेटवे पर सहमति स्क्रीन (consent screen) दिखाई देती है।

| कंसोल इंट्री (Console entry) | क्रिया (Action) | हेडर (Header) |
|---|---|---|
| `bludhaven_oauth` | “कनेक्ट” (Connect), स्वीकार करें (Approve), फिर भेजें (Send) | `Authorization: Bearer <token>` |
| `api_key` | Paste `bpk_sandbox_pos_7f3a91c4` | `X-API-Key: <key>` |

“रजिस्टर कुंजी” (Register key) खुदरा रूट्स (retail routes) को कवर करती है; किसी जानवर (animal) संबंधी जानकारी के लिए `bpk_sandbox_ops_2d8be05f` पेस्ट करें। [प्रमाणीकरण गाइड](https://pvega62.github.io/software/hi/docs/platform-api/authentication.md) में बताया गया है कि प्रत्येक प्रकाशित कुंजी (published key) किस कार्य के लिए उपयोग में आती है।

शेल (shell) पैनल (panel) को छोड़कर सीधे हेडर (header) को भेज देती है।

```bash
curl https://sandbox.bludhaven-pets.workers.dev/retail/inventory \
  -H "X-API-Key: bpk_sandbox_pos_7f3a91c4"
```

एक सुरक्षित रूट जिसका हेडर न हो, `401 Unauthorized` के साथ `ProblemDetails` बॉडी (body) एवं `WWW-Authenticate` चैलेंज (challenge) भी वापस करता है। काल्पनिक कुंजी (made-up key) भी इसी तरह असफल हो जाती है, क्योंकि गेटवे उस कुंजी का मान अपने रजिस्ट्री (registry) में खोजता है।

## चलाने योग्य प्रक्रियाएँ

### एक जानवर का रिकॉर्ड पढ़ें

`GET /animals/pet_krypto_210` को भेजें। प्रतिक्रिया में `Animal` स्कीमा, नेस्टेड हेल्थ रिकॉर्ड, एवं $150 की प्लेसमेंट फीस वापस आती है। पाथ मान को `pet_krypto_999` से बदल दें; हैंडलर अभी भी प्रतिक्रिया देगा, क्योंकि यह रूट टेम्पलेट के अनुरूप है (न कि संग्रहीत रिकॉर्ड के)।

### एक “कॉन्फ्लिक्टिंग होल्ड” (conflicting hold) प्रक्रिया का प्रयास करें।

`animal_id` को `pet_krypto_210` पर सेट करके और कोई भी `applicant_id` देकर `POST /adoptions/holds` भेजें। पहला कॉल नए होल्ड आईडी, 30 मिनट का `expires_at` और `seconds_remaining` काउंटडाउन के साथ `201 Created` लौटाता है। उसी `animal_id` के साथ इसे दोबारा भेजें, तो हैंडलर `409 Conflict` और एक `ProblemDetails` बॉडी लौटाता है जिसमें वह होल्ड नामित होता है जिसने आपको रोका।

पहली प्रतिक्रिया से होल्ड आईडी कॉपी करके `GET /adoptions/holds/{holdId}` को पुनः भेजें (होल्ड की जानकारी पढ़ने हेतु), या `DELETE /adoptions/holds/{holdId}` को (जानवर को रिलीज़ करने हेतु)। रिलीज़ करने पर लॉक हट जाता है, इसलिए अगला होल्ड प्रयास सफल हो जाता है। लॉक पृष्ठ सत्र के दौरान लागू रहता है एवं पुनः लोड करने पर रीसेट हो जाता है।

यह प्रक्रिया दर्शाती है कि क्लाइंट कैसे `type`, `title`, एवं `detail` को पढ़ सकता है; असफलता के बजाय गोद लेने वाले व्यक्ति को वेटलिस्ट (waitlist) प्रदान की जाती है।

### रिफंड (refund) का रिकॉर्ड बनाएँ।

`POST /refunds` को `application_id` को `app_2026_1188` पर, `amount_cents` को `10000` पर, एवं `reason` को `CANCELLATION_AFTER_48H` पर भेजें। हैंडलर प्लेसमेंट शुल्क (placement fee) एवं आवश्यक सामग्रियों की जानकारी (supplies) को `breakdown` में प्रदान करेगा; साथ ही वह जमा राशि (deposit) एवं लाइसेंस शुल्क (license fee) का भी उल्लेख करेगा जिसे वह रोककर रखा। रिकन्सिलिएशन जॉब (reconciliation job) ठीक उसी रूप में डेटा पढ़ेगा।

### ऐसी प्रक्रिया का अनुरोध करें जिसका उल्लेख अनुबंध में न हो।

`GET /animals/pet_krypto_210/notes` को भेजें। ऐसा कोई ऑपरेशन नहीं है जो इस पथ (path) के अनुरूप हो; इसलिए हैंडलर `404` को `ProblemDetails` के साथ लौटाता है। यह प्रतिक्रिया (response) क्लाइंट को आवश्यक त्रुटि-संबंधी जानकारी प्रदान करती है।

## सैंडबॉक्स गेटवे (sandbox gateway) को कॉल करें।

**सैंडबॉक्स गेटवे**, बिना ब्राउज़र के हर प्रक्रिया को संचालित करता है।

```bash
curl https://sandbox.bludhaven-pets.workers.dev/animals/pet_krypto_210
```

सुरक्षित रूटों के लिए टोकन (token) या पहचान-कुंजी (key) आवश्यक है; कुंजी पाथ में हेडर के रूप में होती है एवं कोई अन्य आदान-प्रदान नहीं होता।

```bash
curl https://sandbox.bludhaven-pets.workers.dev/retail/inventory \
  -H "X-API-Key: bpk_sandbox_pos_7f3a91c4"
```

टोकन पथ (token path) “mint” से शुरू होता है।

```bash
curl -X POST https://sandbox.bludhaven-pets.workers.dev/oauth/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials" \
  -d "client_id=bludhaven-staff-portal" \
  -d "scope=write:animals"
```

प्रतिक्रिया (response) से `access_token` को अगले कॉल (call) में कॉपी करें।

```bash
curl -X POST https://sandbox.bludhaven-pets.workers.dev/animals \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"name": "Orion", "species": "dog", "microchip_id": "985141002348999", "intake_branch_id": "loc_harbor_04"}'
```

उस हेडर (header) को हटा दें; वही कॉल `401` के साथ `ProblemDetails` बॉडी (body) एवं `WWW-Authenticate` चैलेंज (challenge) को वापस करता है। किसी भी प्रकार का काल्पनिक मान (made-up value) भेजें, तो गेटवे (gateway) उसी तरह जवाब देगा। यदि वास्तविक प्रमाण-पत्र (real credential) भेजा जाए जिसमें `write:animals` न हो, तो कॉल `403` के साथ `insufficient_scope` को वापस करेगा।

[प्रमाणीकरण गाइड](https://pvega62.github.io/software/hi/docs/platform-api/authentication.md) सहमति स्क्रीन (consent screen), दो प्रकाशित कुंजियों (published keys), एवं दस स्कोपों (scopes) को कवर करता है।

होल्ड्स (holds) का व्यवहार कंसोल में वैसा ही होता है। पहले `POST /adoptions/holds` को दो बार भेजें, फिर `animal_id` को भेजें; दूसरी बार `409` लौटेगा, जिसमें उस “लाइव होल्ड” (live hold) का नाम होगा। उसका आईडी (id) कॉपी करें, फिर `GET /adoptions/holds/{holdId}` से काउंटडाउन पढ़ें, या `DELETE /adoptions/holds/{holdId}` से जानवर को रिलीज़ करें।

`GET /health` गेटवे द्वारा लोड किए गए अनुबंध (contract), ऑपरेशनों की संख्या (operation count), लाइव होल्डों की संख्या (live hold count), OAuth एंडपॉइंट्स (OAuth endpoints), एवं प्रकाशित की गई कुंजियों की संख्या की जानकारी देता है। डिप्लॉय (deploy) के बाद इसे चलाएँ ताकि यह सुनिश्चित हो सके कि गेटवे नेटवर्क तक पहुँच गया है।

### सीधे स्टोरेज पर अपलोड का परीक्षण करें।

एक हस्ताक्षरित अपलोड URL जनरेट करें, फिर फाइलों को एप्लिकेशन API के माध्यम से न पारित करते हुए सीधे स्टोरेज पर बाइनरी बाइट्स (binary bytes) स्ट्रीम करें।

```bash
# 1. Request presigned upload URL (needs write:animals scope)
curl -X POST https://sandbox.bludhaven-pets.workers.dev/animals/pet_krypto_210/photos \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"content_type": "image/jpeg", "caption": "Krypto in harbor yard"}'
```

प्रतिक्रिया में `upload_url` शामिल होता है, जिसमें HMAC हस्ताक्षर (signature) एवं समाप्ति-तिथि होती है। मानक HTTP `PUT` का उपयोग करके बाइट्स को सीधे स्ट्रीम करें।

```bash
# 2. PUT binary file directly to storage endpoint
curl -X PUT "<UPLOAD_URL>" \
  -H "Content-Type: image/jpeg" \
  --data-binary "@photo.jpg"
```

छेड़छाड़ किया गया या समाप्त हुआ हस्ताक्षर `403` को वापस करता है; सफल अपलोड `200` के साथ प्रमाणित SHA-256 चेकसम (verified SHA-256 checksum) एवं सार्वजनिक CDN URL को वापस करता है।

### नकली वेबफिक (simulated webhook) का परीक्षण करें।

एक हस्ताक्षरित वेबफिक इवेंट (signed webhook event) भेजें ताकि यह सुनिश्चित हो सके कि आपका HMAC प्राप्तकर्ता (receiver) स्थानीय रूप से कार्य कर रहा है।

```bash
curl -X POST https://sandbox.bludhaven-pets.workers.dev/webhooks/test-dispatch \
  -H "Content-Type: application/json" \
  -o webhook-dispatch.json
```

गेटवे अपने पूर्ण उदाहरण पेलोड (full example payload) का हस्ताक्षर करता है एवं प्रतिक्रिया (response) `webhook-dispatch.json` पर लिखता है। इसे `node scripts/verify-webhook.mjs webhook-dispatch.json` के साथ सत्यापित करें। [वेबहुक्स गाइड](https://pvega62.github.io/software/hi/docs/platform-api/webhooks.md) में Node.js एवं Python में हस्ताक्षरण प्रक्रिया (signing scheme) का वर्णन है।

संदर्भ कंसोल (reference console) में यह कॉल **Webhooks** श्रेणी में सूचीबद्ध है। इसे **Browser demo** के खिलाफ भेजें; प्रतिक्रिया में दिया गया हेडर (header) इसे सत्यापित करेगा, क्योंकि डेमो (demo) अनुरोध के समय ही हस्ताक्षर करता है।

:::warning[होल्ड रीसेट हो सकते हैं]

गेटवे (Gateway), अल्पकालिक “एज आइसोलेट्स” (Edge Isolates) पर चलता है। पुनर्चक्रित (Recycled) “आइसोलेट”, उन “होल्ड्स” (Holds) को खो देता है जिन्हें यह बनाता है; इसलिए कोई “होल्ड आईडी” (Hold ID), कार्य करने के तुरंत बाद ही `404` को वापस कर सकता है। ऐसी स्थिति में, `404` को “रिलीज़ हुए जानवर” (Released Animal) के रूप में नहीं, बल्कि एक ताज़े “होल्ड” (Fresh Hold) के रूप में ही माना जाना चाहिए।

:::

## प्रत्येक लक्ष्य (target) क्या कर सकता है…

| क्षमता (Capability) | ब्राउज़र डेमो (Browser demo) | सैंडबॉक्स गेटवे (Sandbox gateway) | प्रोडक्शन (Production) |
|---|---|---|---|
| तैनात साइट पर कार्य करता है | हाँ | हाँ | हाँ, क्रेडेंशियल के साथ (Yes, with credentials) |
| अनुबंध-अनुरूप डेटा लौटाता है | हाँ | हाँ | हाँ |
| अपनाई गई नियमों/प्रक्रियाओं (adoption state machine) का पालन करता है। | डेटा को संग्रहीत करता है, पढ़ता है, एवं फिर उसे जारी (release) करता है। | डेटा को संग्रहीत करता है, पढ़ता है, एवं फिर उसे उपयोग के लिए तैयार करता है। | Yes |
| 30-मिनट की “होल्ड” अवधि लागू करता है | केवल काउंटडाउन (Countdown only, no reaper) | काउंटडाउन, कोई “रीपर” (reaper) नहीं; पुनः सेट किया जा सकता है | हाँ |
| अनुरोधों के बीच रिकॉर्ड बनाए रखता है (Persists records between requests) | केवल “होल्ड” डेटा तक | केवल तब तक जब तक एजोलेट पुनः सेट न हो जाए | हाँ |
| क्रेडेंशियल की आवश्यकता है (Requires a credential) | नहीं | हाँ, सुरक्षित मार्गों पर (Yes, on secured routes) | हाँ |
| टोकन हस्ताक्षर (token signature) एवं दायरे (scope) की जाँच करें | नहीं | हाँ | हाँ। |

कोई भी टारगेट (target) अनुरोध-शरीर (request body) की जाँच स्कीमा (schema) के अनुसार नहीं करता है; कॉन्ट्रैक्ट (contract) ही अनुरोध-शरीर के आकार का वर्णन करता है, एवं गेटवे (gateway) उसी आकार के अनुसार प्रतिक्रिया देता है।

## संबंधित मार्गदर्शिकाएँ

- [इंटरैक्टिव API संदर्भ](https://pvega62.github.io/software/hi/docs/platform-api/reference.md) – वह कंसोल (console) जो इन अनुरोधों को भेजता है।
- [डोमेन मॉडल](https://pvega62.github.io/software/hi/docs/platform-api/domain-model.md) – वह “स्टेट मशीन” (state machine) जिसे न तो डेमो (demo) और न ही सैंडबॉक्स (sandbox) लागू करते हैं।
- [अपनाव एवं समानांतरता](https://pvega62.github.io/software/hi/docs/platform-api/holds-and-concurrency.md) – `409` उदाहरण के पीछे के संघर्ष के नियम।
