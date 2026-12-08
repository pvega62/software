# अपना पहला स्वीप चलाना

> अपनी पहली स्वचालित नौकरी खोज चलाएँ और देखें कि Sweepy वास्तविक समय में भूमिकाओं को खोजता, जाँचता और स्कोर करता है।

आपने अपना कॉन्फ़िगरेशन प्रोफ़ाइल बना लिया है। इस ट्यूटोरियल में, आप अपना पहला स्वीप चलाते हैं और उन रिपोर्ट्स को खोलते हैं जो यह लिखता है।

## स्वीप चलाएँ

1. 1. अपने `sweepy` क्लोन वाले फ़ोल्डर में अपना टर्मिनल खोलें। यदि आपने पिछले चरण के बाद टर्मिनल बंद कर दिया है, तो इसे फिर से खोलें और `sweepy` पर वापस जाएँ:

    ```powershell title="टर्मिनल"
    cd sweepy
    ```

2. 2. अपने प्रोफ़ाइल के साथ इंजन चलाएँ:

    ```powershell title="टर्मिनल"
    sweepy --profile profiles/paralegal_nyc.yaml
    ```

Sweepy में `paralegal_nyc.yaml` `profiles` फ़ोल्डर में शामिल है। संक्षिप्त रूप भी काम करता है:

```powershell title="टर्मिनल"
sweepy --run
```

`--run` आपके द्वारा अंतिम बार सहेजे गए प्रोफ़ाइल का पुनः उपयोग करता है।

:::tip
यदि आपने अपना प्रोफ़ाइल विज़ार्ड के साथ बनाया है, तो Sweepy ने इसे `profiles/alex_rivera_paralegal.yaml` के रूप में सहेजा है। यह नाम आपका नाम और आपका पहला नौकरी शीर्षक मिलाकर बनता है। बंडल किए गए प्रीसेट के बजाय वही पथ उपयोग करें।
:::

## टर्मिनल आउटपुट को समझना

Sweepy काम करते समय वास्तविक समय के प्रगति संदेश प्रिंट करता है। आपको इसके साथ इंटरैक्ट करने की आवश्यकता नहीं है। बस देखते रहें और प्रतीक्षा करें।

नीचे दिया गया टर्मिनल आउटपुट Alex के पैरालीगल स्वीप से आया है। इसे उदाहरणात्मक मानें: सटीक गिनतियाँ, फ़ाइल नाम और स्कोर हर चलाव के साथ बदलते हैं।

```text title="टर्मिनल आउटपुट"
================================================================================
Sweepy v4.0.0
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
  -> Searching Workday.................. Found 12 postings
  -> Searching Glassdoor................ Found 30 postings
  -> Searching Indeed................... Found 20 postings
  -> Searching LinkedIn................. Found 66 postings
  -> Searching Built In NYC............. Found 19 postings
  * Total discovered: 137 postings
  Coverage gaps (excluded from the counts above):
    [x] zip_recruiter: bot check, so the board answered nothing
  -> Dropped 8 postings outside the area filter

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

एक स्वीप में कुछ मिनट लगते हैं, जो आपकी इंटरनेट गति, कैश स्थिति और प्लेटफ़ॉर्म की संख्या पर निर्भर करता है।

लॉग तीन ऐसी पंक्तियाँ प्रिंट करता है जो परिणाम को बदलती हैं:

- **`Country: US`** Sweepy द्वारा चुने गए मार्ग का नाम बताता है। खाली देश को `undetermined` के रूप में पढ़ा जाता है, और Sweepy Indeed से संयुक्त राज्य अमेरिका माँगता है।
- **`Location filter`** त्रिज्या, ZIP और गज़ेटियर द्वारा जोड़े गए निकटवर्ती स्थानों की संख्या प्रिंट करता है।
- **`Coverage gaps`** उन सभी स्रोतों का नाम बताता है जिन्होंने कुछ भी नहीं उत्तर दिया। बॉट जाँच के पीछे का बोर्ड यहाँ दिखाई देता है, बजाय इसके कि वह कुल गिनती में गायब हो जाए।

### स्वीप चरण

| चरण | क्या होता है | किस बात पर ध्यान दें |
|:------|:-------------|:------------------|
| **प्रोफ़ाइल लोडिंग** | आपकी YAML कॉन्फ़िग फ़ाइल पढ़ता है | पुष्टि करता है कि आपके शीर्षक और स्थान आपके प्रोफ़ाइल से मेल खाते हैं |
| **खोज** | प्रत्येक एप्लिकेंट ट्रैकिंग सिस्टम को खोज अनुरोध भेजता है | दिखाता है कि प्रत्येक प्लेटफ़ॉर्म ने कितनी कच्ची पोस्टिंगें लौटाईं |
| **सत्यापन** | प्रत्येक लिंक की जाँच करता है, फिर मृत पोस्टिंगें हटाता है | अप्रमाणित पोस्टिंगें बनाए रखता है और उन्हें `unverified` के रूप में चिह्नित करता है |
| **स्कोरिंग** | आपके रेज़्यूमे से शब्द निकालता है और प्रत्येक भूमिका को स्कोर करता है | शब्द गिनती और स्कोर रेंज दिखाता है |
| **जनरेशन** | PDF कार्ड डायरेक्टरी, CSV निर्यात और कोई भी अन्य सक्षम प्रारूप बनाता है | उन फ़ाइल पथों को प्रदर्शित करता है जहाँ इंजन आपकी रिपोर्ट्स सहेजता है |

:::note
Sweepy एक पोस्टिंग को हटा देता है जब प्लेटफ़ॉर्म हार्ड 404 या सॉफ्ट-404 पृष्ठ लौटाता है, और जब कनेक्शन विफल हो जाता है।
रेट लिमिट्स, बॉट ब्लॉक्स, अस्थायी सर्वर त्रुटियाँ, और टाइमआउट पोस्टिंग के बारे में कुछ भी साबित नहीं करते।
ऐसे मामलों में 401, 403, 408, 425, 429, 500, 502, 503, या 504 लौटता है, या बिल्कुल कोई प्रतिक्रिया नहीं मिलती।
Sweepy पोस्टिंग को रन में बनाए रखता है और उसे `unverified` चिह्नित करता है।
:::

## अपनी फ़ाइलें खोजें

स्वीप पूरा होने पर, अपने Sweepy इंस्टॉल में `results` फ़ोल्डर खोलें।

```powershell title="टर्मिनल"
Get-ChildItem results
```

डायरेक्टरी में आज की तारीख़ और समय वाले स्टैम्प वाली फ़ाइलें दिखाई देती हैं। फ़ाइल नाम 24-घंटे की घड़ी पर रन समय दर्ज करता है, जो `export.timezone` द्वारा सेट किए गए ज़ोन में पढ़ा जाता है, जो डिफ़ॉल्ट रूप से आपकी मशीन की घड़ी होती है:

```text title="टर्मिनल आउटपुट"
    Directory: C:\Users\Alex\sweepy\results

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a---          10/21/2026 1:06 AM          19065 paralegal_nyc_2026-10-21-010656.pdf
-a---          10/21/2026 1:06 AM         215694 paralegal_nyc_2026-10-21-010656.csv
```

:::tip[Windows पर तेज़ी से खोलें]
File Explorer में PDF फ़ाइल पर डबल-क्लिक करें, या इसे तुरंत खोलने के लिए अपने टर्मिनल में यह कमांड चलाएँ:

```powershell title="टर्मिनल"
start results\paralegal_nyc_2026-10-21-010656.pdf
```
:::

## दैनिक स्वीप चलाना

Sweepy दैनिक स्वीप का समर्थन करता है। नई पोस्टिंगें पकड़ने के लिए हर सुबह वही कमांड चलाएँ:

```powershell title="टर्मिनल"
sweepy --run
```

नई पोस्टिंगें पाने वाला हर रन फ़ाइल नाम पर तारीख़ और समय स्टैम्प करता है, इसलिए नया रन आपके पिछले परिणामों को कभी ओवरराइट नहीं करता। जब कुछ नया नहीं आता, तो रन `No new postings since your last sweep` प्रिंट करता है और `results` को अपरिवर्तित छोड़ देता है। समय के साथ, आपका `results` फ़ोल्डर आपकी नौकरी खोज का पूरा इतिहास बनाता है।

:::tip[दैनिक स्वीप्स को स्वचालित करें]
Windows पर, आप हर सुबह 8:00 AM पर स्वीप चलाने के लिए एक शेड्यूल्ड टास्क बना सकते हैं। macOS/Linux पर, `cron` जॉब का उपयोग करें। [कमांड-लाइन संदर्भ](https://pvega62.github.io/software/hi/docs/sweepy/reference/cli-reference.md#schedule-daily-runs) दोनों तरीकों को कवर करता है।
:::

आपने अपना पहला स्वचालित स्वीप पूरा कर लिया। अब, PDF खोलें। मैच स्कोर और रंगीन बैजों की समीक्षा करें।

**[अपनी परिणाम रिपोर्ट खोलें](https://pvega62.github.io/software/hi/docs/sweepy/understanding-results.md).**
