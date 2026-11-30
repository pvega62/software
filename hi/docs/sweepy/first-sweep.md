# अपनी पहली स्वचालित नौकरी खोज

> अपनी पहली स्वचालित नौकरी खोज चलाएं, और देखें कि Sweepy नौकरियों की खोज, जाँच एवं मूल्यांकन कैसे करता है।

आपना कॉन्फ़िगरेशन प्रोफ़ाइल (configuration profile) तैयार कर लिया है। इस ट्यूटोरियल में, आप अपनी पहली स्वचालित नौकरी खोज चलाएंगे एवं उसकी रिपोर्टें देखेंगे।

## स्वीप चलाएँ

1. उस फ़ोल्डर में टर्मिनल खोलें जिसमें आपका `sweepy` क्लोन है। यदि आपने पिछले चरण के बाद टर्मिनल बंद कर दिया है, तो उसे फिर से खोलें एवं `sweepy` पर वापस जाएँ।

    ```powershell title="Terminal"
    cd sweepy
    ```

2. अपने प्रोफ़ाइल के साथ इंजन (engine) चलाएँ।

    ```powershell title="Terminal"
    sweepy --profile profiles/paralegal_nyc.yaml
    ```

Sweepy, `profiles` फ़ोल्डर में `paralegal_nyc.yaml` को शामिल करता है; इसका संक्षिप्त रूप भी काम करता है।

```powershell title="Terminal"
sweepy --run
```

`--run`, आपके द्वारा पहले सहेजे गए प्रोफ़ाइल का उपयोग करता है।

:::tip
यदि आपने अपना प्रोफ़ाइल “विजार्ड” (wizard) की मदद से बनाया है, तो Sweepy ने उसे `profiles/alex_rivera_paralegal.yaml` के रूप में सहेजा है। यह नाम आपके नाम एवं आपके पहले नौकरी के शीर्षक का संयोजन है। बंडल्ड प्रीसेट (bundled preset) के बजाय इसी पथ का उपयोग करें।
:::

## टर्मिनल आउटपुट को समझना

Sweepy काम करते समय रीयल-टाइम प्रगति संदेश (real-time progress messages) प्रिंट करता है। आपको इसके साथ कोई इंटरैक्शन करने की आवश्यकता नहीं है; बस देखते रहें एवं इंतज़ार करें।

नीचे दिया गया टर्मिनल आउटपुट एलेक्स के “पैरालीगल स्वीप” (Paralegal Sweep) प्रोग्राम से प्राप्त हुआ है। इसे केवल उदाहरण के रूप में ही देखें; सटीक गिनतियाँ, फ़ाइलनाम एवं स्कोर हर बार चलाने पर बदल जाते हैं।

```text title="Terminal output"
================================================================================
Sweepy v3.1.0
Profile: Alex Rivera — Paralegal, Legal Assistant, Litigation Support Specialist, Legal Secretary (New York, NY)
Execution method: cli
================================================================================

[1/5] Loading profile...
  * Profile loaded: profiles/paralegal_nyc.yaml
  * Search titles: Paralegal, Legal Assistant, Litigation Support Specialist, Legal Secretary
  * Location: New York, NY (including remote)

[2/5] Discovering roles...
  * Cross-board duplicate checking: enabled
  -> Searching Greenhouse............... Found 0 postings
  -> Searching Ashby.................... Found 1 postings
  -> Searching Lever.................... Found 0 postings
  -> Searching Workable................. Found 1 postings
  -> Searching SmartRecruiters.......... Found 0 postings
  -> Searching Breezy HR................ Found 0 postings
  -> Searching Glassdoor................ Found 30 postings
  -> Searching Indeed................... Found 20 postings
  -> Searching LinkedIn................. Found 66 postings
  -> Searching Built In NYC............. Found 19 postings
  * Total discovered: 137 postings

[3/5] Validating URLs...
  -> Checking all 137 links for active status...
  Keeping unverified (HTTP 403): https://www.glassdoor.com/job-listing/j?jl=1010301949473
  Keeping unverified (HTTP 403): https://www.glassdoor.com/job-listing/j?jl=1010301526719
  ...
  * 137 active postings remain (90 unverified)

[4/5] Scoring against resume...
  -> Parsing resume: Alex_Rivera_Resume.pdf
  -> Extracted 46 keywords: Westlaw, LexisNexis, e-discovery, Contract Review, Legal Research, Litigation Support, relativity, document management...
  -> Scoring 137 roles against keywords...
  * Scored all 137 roles (range: 3% — 92%)

[5/5] Generating reports...
  -> Building PDF: 4 pages (24 roles)
  * PDF saved: results\paralegal_nyc_2026-10-21-010656.pdf
  -> Building CSV: 137 rows, 41 columns
  * Tracking: ready to fill in Excel, Sheets, or Notion
  * CSV saved: results\paralegal_nyc_2026-10-21-010656.csv

================================================================================
Sweep Complete!
  Active roles found: 137
  Top match: Litigation Paralegal at Hoagland Longo Moran Dunst Doukas (92%)
  Reports saved to: results
================================================================================
```

“स्वीप” प्रक्रिया में कुछ मिनट लगते हैं; यह आपकी इंटरनेट गति, कैश स्थिति एवं प्लेटफॉर्मों की संख्या पर निर्भर करता है।

### स्वीप चरण

| स्टेज | क्या होता है | किस बात पर ध्यान देना है |
|:------|:-------------|:------------------|
| **प्रोफ़ाइल लोडिंग** | आपकी YAML कॉन्फ़िगरेशन फ़ाइल को पढ़ता है | यह सुनिश्चित करता है कि आपके शीर्षक एवं स्थान आपके प्रोफ़ाइल से मेल खाते हैं |
| **डिस्कवरी (Discovery)** | प्रत्येक आवेदक ट्रैकिंग प्रणाली को खोज अनुरोध भेजता है | यह दिखाता है कि प्रत्येक प्लेटफॉर्म ने कितने “कच्चे” पोस्टिंग (raw postings) वापस किए |
| **वैलिडेशन (Validation)** | प्रत्येक लिंक की जाँच करता है, फिर मृत/अप्रभावी पोस्टिंग्स को हटा देता है | अवैलिडेटेबल (unverifiable) पोस्टिंग्स को `unverified` के रूप में चिह्नित करता है |
| **स्कोरिंग** | आपके रिज्यूमे से शब्दों को निकालता है एवं प्रत्येक भूमिका को अंक देता है | शब्दों की संख्या एवं अंकों की सीमा दिखाता है |
| **उत्पादन (Generation)** | PDF कार्ड निर्देशिका, CSV निर्यात, एवं अन्य सक्षम प्रारूपों का निर्माण करता है | उन फ़ाइल पथों को प्रदर्शित करता है जहाँ इंजन आपकी रिपोर्टें सहेजता है |

:::note
जब प्लेटफॉर्म “हार्ड 404” या “सॉफ्ट-404” पेज लौटाती है, और जब कनेक्शन विफल हो जाता है, तो Sweepy उस पोस्टिंग को हटा देता है।
“स्वीप” प्रोग्राम, तब पोस्टिंग को हटा देता है जब प्लेटफॉर्म 404 (हार्ड/सॉफ्ट) त्रुटि दिखाती है, या कनेक्शन विफल हो जाता है।
कुछ मामलों में 401, 403, 408, 425, 429, 500, 502, 503, 504 त्रुटियाँ दिखाई जाती हैं; या कोई प्रतिक्रिया ही नहीं मिलती।
Sweepy पोस्टिंग्स को “रन” (run) में रखता है एवं उन्हें `unverified` के रूप में चिह्नित करता है।
:::

## अपनी फ़ाइलों का पता लगाएँ

जब स्वीप (sweep) प्रक्रिया पूरी हो जाती है, तो `results` फोल्डर को अपने Sweepy इंस्टॉलेशन में खोलें।

```powershell title="Terminal"
Get-ChildItem results
```

इस फोल्डर में ऐसी फाइलें होती हैं जिन पर आज की तारीख एवं समय अंकित होता है; फाइलों के नाम में “रन-टाइम” भी दर्ज होता है, जो `export.timezone` द्वारा सेट किए गए समय-जोन के अनुसार होता है (डिफ़ॉल्ट रूप से यह आपके कंप्यूटर के समय के अनुसार होता है)।

```text title="Terminal output"
    Directory: C:\Users\Alex\sweepy\results

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a---          10/21/2026 1:06 AM          19065 paralegal_nyc_2026-10-21-010656.pdf
-a---          10/21/2026 1:06 AM         215694 paralegal_nyc_2026-10-21-010656.csv
```

:::tip[Windows पर त्वरित खोलें]
फाइल एक्सप्लोरर (File Explorer) में PDF फाइल पर डबल-क्लिक करें, या तुरंत इसे खोलने के लिए टर्मिनल (terminal) में निम्न कमांड चलाएँ:

```powershell title="Terminal"
start results\paralegal_nyc_2026-10-21-010656.pdf
```
:::

## दैनिक स्वीप्स चलाना

Sweepy दैनिक स्वीप्स का समर्थन करता है। नई पोस्टिंग्स पकड़ने के लिए हर सुबह वही कमांड चलाएँ:

```powershell title="Terminal"
sweepy --run
```

प्रत्येक बार जब नए पोस्टिंग्स मिलते हैं, तो उनका नाम उस तारीख एवं समय के साथ संग्रहीत कर दिया जाता है; इसलिए कोई भी नया परिणाम पुराने परिणामों पर ओवरराइट नहीं करता। जब कोई नया पोस्टिंग नहीं मिलता, तो प्रोग्राम “`No new postings since your last sweep`” प्रिंट करता है एवं “`results`” फ़ोल्डर को अपरिवर्तित छोड़ देता है। समय के साथ, “`results`” फ़ोल्डर में आपकी नौकरी-खोज का पूरा इतिहास जमा हो जाता है।

:::tip[दैनिक स्वीप स्वचालित करें]
विंडोज़ पर, आप हर सुबह 8:00 बजे स्कैन करने के लिए एक शेड्यूल्ड टास्क (scheduled task) बना सकते हैं। मैकओएस/लिनक्स पर, “`cron`” जॉब (job) का उपयोग करें। [कमांड-लाइन संदर्भ](https://pvega62.github.io/software/hi/docs/sweepy/reference/cli-reference.md#प्रतिदिन-के-आधार-पर-रन-स्केजुल-करें) दोनों तरीकों को विस्तार से बताता है।
:::

आपना पहला स्वचालित स्कैन पूरा कर चुके हैं। अब, PDF फ़ाइल खोलें एवं मैच स्कोर एवं रंगीन बैज (color badges) की समीक्षा करें।

**[अपनी परिणाम रिपोर्ट खोलें](https://pvega62.github.io/software/hi/docs/sweepy/understanding-results.md).**
