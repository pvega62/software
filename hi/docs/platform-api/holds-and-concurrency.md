# गोद लेने की प्रक्रिया एवं समानांतरता

> समानांतर कार्यों का पृथक्करण, 30 मिनट की अस्थायी आरक्षण प्रक्रिया, स्वचालित अवधि समाप्ति, एवं संघर्षों का समाधान

ब्लूडहेवन पेट्स (Blüdhaven Pets), तीन भौतिक खुदरा शाखाओं एवं एक ऑनलाइन पोर्टल के माध्यम से साथी जानवरों को गोद लेने की सुविधा प्रदान करता है। दुकान में मौजूद परामर्शदाता एवं ऑनलाइन आवेदक एक ही जानवर के लिए एक साथ आवेदन कर सकते हैं। API, दोहरे बुकिंग को रोकने हेतु “परमाणु आरक्षण तंत्र” का उपयोग करता है।

## 30-मिनट की अस्थायी आरक्षण प्रक्रिया कैसे काम करती है?

जब कोई आवेदक साक्षात्कार शुरू करता है या ऑनलाइन चेकआउट प्रक्रिया शुरू करता है, तो आपके क्लाइंट एप्लिकेशन को अस्थायी रूप से प्रक्रिया को रोकने (होल्ड) का अनुरोध करना चाहिए:

**Diagram**

```mermaid
flowchart LR
    Animal["Available Animal"] --> Post["POST /adoptions/holds"]
    Post --> Hold["30-Minute Hold Granted"]
    Post -->|Second concurrent request| Conflict["HTTP 409 Conflict"]
```

**ASCII**

```text
[Available Animal] ──► POST /adoptions/holds ──► [30-Minute Hold Granted]
                             │
                             ▼ (Second concurrent request)
                    [HTTP 409 Conflict]
```

1. **राज्य सत्यापन (State Verification)**: API, `status: "AVAILABLE"` को संग्रहीत करता है एवं `health_record.spay_neuter_certified` से `true` को पढ़ता है।
2. **लॉक बनाना (Lock Creation):** API एक `AdoptionHold` रिकॉर्ड लिखता है एवं जानवर की स्थिति को `RESERVED_HOLD` पर सेट कर देता है।
3. **एक्सपायरेशन टीटीएल (Expiration TTL)**: सर्वर, डेटा के निर्माण के ठीक 1,800 सेकंड बाद एक अपरिवर्तनीय एक्सपायरेशन टाइमस्टैम्प (expiration timestamp) निर्धारित करता है।
4. **समाधान (Resolution)**.
   - यदि आवेदक कागजात पूरे करता है एवं गोद लेने की फीस भुगतान करता है, तो कर्मचारी आवेदन जमा करते हैं एवं प्रक्रिया `CONVERTED` पर आगे बढ़ जाती है।
   - यदि 30 मिनट बीत जाते हैं और कार्य पूरा नहीं होता, तो एक स्वचालित प्रणाली `EXPIRED` को चिह्नित कर देती है एवं जानवर को `AVAILABLE` पर वापस भेज देती है।

## आरक्षण को अस्थायी रूप से रोकना

पशु एवं आवेदक के पहचानकर्ताओं के साथ `POST` अनुरोध `/adoptions/holds` को भेजें।

```bash title="cURL"
curl -X POST https://api.bludhavenpets.com/v1/adoptions/holds \
  -H "Authorization: Bearer <STAFF_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "animal_id": "pet_krypto_210",
    "applicant_id": "usr_9921bc",
    "notes": "In-person consultation at the Downtown adoption floor"
  }'
```

### सफल प्रतिक्रिया

`201 Created`

```json title="Response"
{
  "id": "hld_77a28f",
  "animal_id": "pet_krypto_210",
  "applicant_id": "usr_9921bc",
  "branch_id": "loc_harbor_04",
  "status": "ACTIVE",
  "created_at": "2026-11-17T07:45:00Z",
  "expires_at": "2026-11-17T08:15:00Z",
  "seconds_remaining": 1782
}
```

## 409 संघर्ष स्थितियों का प्रबंधन

जब कोई अन्य कर्मचारी या ऑनलाइन आवेदक पहले ही पशु का दावा कर लेता है, तो एंडपॉइंट RFC 9457 `ProblemDetails` मानक का उपयोग करके HTTP `409 Conflict` लौटाता है।

```json title="409 Conflict Response"
{
  "type": "https://api.bludhavenpets.com/errors/adoption-hold-conflict",
  "title": "Adoption Hold Conflict",
  "status": 409,
  "detail": "Animal pet_krypto_210 is currently reserved under active hold hld_77a28f expiring at 2026-11-17T08:15:00Z.",
  "instance": "/adoptions/holds"
}
```

## आरक्षण को जल्दी रद्द करना

जब साक्षात्कार असफल हो जाता है या आवेदक बाहर चला जाता है, तो परामर्शदाता आरक्षण हटा देता है; अन्यथा पशु आधे घंटे तक अन्य गोद लेने वालों के लिए अदृश्य रहता है।

```bash title="cURL"
curl -X DELETE https://api.bludhavenpets.com/v1/adoptions/holds/hld_77a28f \
  -H "Authorization: Bearer <STAFF_TOKEN>"
```

`204 No Content` द्वारा रिलीज़ की पुष्टि की जाती है, एवं पशु तुरंत `AVAILABLE` पर वापस आ जाता है। यदि आरक्षण पहले से ही आवेदन में परिवर्तित हो चुका है, तो `409` लौटाया जाता है (क्योंकि रिलीज़ द्वारा प्रस्तुत आवेदन को रद्द नहीं किया जा सकता)।

### अनुशंसित ग्राहक पुनर्प्राप्ति प्रक्रिया

1. `detail` संदेश को पार्स करें या लक्षित पशु का प्रोफ़ाइल जाँचें।
2. सक्रिय प्रतीक्षा (active hold) में `expires_at` की जाँच करें।
3. यदि ग्राहक प्रतीक्षा करना चाहता है, तो उसे एक सूचना कतार (notification queue) में शामिल होने के लिए कहें; इस कतार में उसे सूचना दी जाएगी कि यदि वर्तमान अवधि समाप्त हो जाती है और कोई रूपांतरण (conversion) नहीं होता है।
4. उसी प्रजाति एवं स्वभाव-विशेषताओं (temperament profile) वाले वैकल्पिक साथी जानवर (companion animals) की पेशकश करें।
