# EVREN LLM API

Açık ağırlıklı model filosu — OpenAI uyumlu tek uç noktadan, API anahtarınız ve kredi bakiyenizle erişilir. Tamamı yurt içi bare-metal H200 kümesinde çalışır.

* **Model:** 14
* **Laboratuvar:** 8
* **Bağlam:** 1M
* **Parametre:** 1,8T

---

## İlk çağrınıza kadar dört adım

### 1. Anahtar oluşturun
`/api-keys` sayfasından bir anahtar üretin (`evren_llm_...` biçiminde).

```http
X-API-Key: evren_llm_...
```

Her isteğin başlığına (`Headers`) bu satırı ekleyin - Postman'de `Headers` sekmesine `Key: X-API-Key`, `Value: <anahtarınız>` girin.

### 2. Kullanım şartlarını onaylayın
* `GET /v1/terms/status` → yanıttaki `current_version` sayısını not edin
* `GET /v1/terms/text` ile metni okuyun
* `POST /v1/terms/accept` gövdesine **az önce not ettiğiniz sayıyı** yazın: `{"version": <1. adımdaki sayı>}`

Hesap başına bir kez gerekir - yeni esaslı sürüm yayınlanmadıkça tekrar istenmez. Bu adımı atlarsanız `403 terms_not_accepted` alırsınız. Test Alanı'ndaki anahtar kutusu bu üç adımı tek tıkla yapar.

### 3. Model seçin
Aşağıdaki tablodan modelin kısa kimliğini (örn. `glm-5.3`) veya tam repo adını (örn. `zai/glm-5.3-fp8`) seçin ya da geçidin otomatik yönlendirmesi için `auto` yazın. Her iki format da API tarafından tam olarak desteklenmektedir.

### 4. İlk çağrınızı yapın
`POST /v1/chat/completions` - OpenAI SDK'sı veya düz `curl` ile. Aşağıdaki tablodaki `ⓘ` ikonu hazır kod örnekleri açar.

---

## Göreve Özel Çağrı Örnekleri (OpenAI & Codex Uyumlu)

Akıl yürütme, araç kullanımı, çok modlu görsel, belge OCR, ses transkripsiyonu, metinden ses üretimi, tipli karar ve içerik güvenliği için doğrudan kopyalanabilir hazır yükler.

### Araç / Tools
**Sözleşme Ayrımı:** Standart sohbet için `/v1/chat/completions` (nested: `tools[].function.name`), OpenAI Codex CLI için `/v1/responses` (flat: `tools[].name`) kullanılır. Geçit, parametresiz fonksiyonlar için boş `properties: {}` toleransına sahiptir.

#### POST /v1/chat/completions (Nested Biçim) (json)
```json
{
  "model": "glm-5.3",
  "messages": [{"role": "user", "content": "Ankara hava durumu nedir?"}],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "Şehir için anlık hava durumunu döner",
        "parameters": {
          "type": "object",
          "properties": {
            "city": {"type": "string", "description": "Şehir adı"}
          },
          "required": ["city"]
        }
      }
    }
  ],
  "tool_choice": "auto"
}
```

#### POST /v1/responses (Codex CLI / Flat Biçim) (json)
```json
{
  "model": "glm-5.3",
  "input": "Ankara hava durumu nedir?",
  "tools": [
    {
      "type": "function",
      "name": "get_weather",
      "description": "Şehir için anlık hava durumunu döner",
      "parameters": {
        "type": "object",
        "properties": {
          "city": {"type": "string"}
        },
        "required": ["city"]
      }
    }
  ]
}
```

*(Not: HTML kaynağında Akıl Yürütme, Görsel / Vision, Belge OCR, Ses / ASR, Ses Üretimi / TTS, Karar / Laya · Clef ve Güvenlik / Moderasyon sekmelerinin içerikleri kapalı/boş olarak kaydedilmiştir.)*

---

## Geliştirici Teknik Sözleşmesi ve Kritik İlkeler

### Akıl Yürütme ve Bütçe (`max_tokens ≥ 2048`)
* **Ortak Token Havuzu:** DeepSeek ve Qwen gibi akıl yürüten modellerde `max_tokens` değeri hem düşünme hem de nihai yanıt için ortak kullanılır. Yanıtın yarım kalmaması için bu değeri en az **2048** (önerilen: **4096**) olarak belirleyin.
* **Düşünme Akışı:** Modelin iç muhakeme süreci `delta.reasoning` alanı üzerinden iletilir; resmi OpenAI kütüphaneleri bu alanı otomatik olarak ayrıştırır.

### Hız Sınırları ve Kotalar (`25M Günlük · 500k TPM`)
* **25 Milyon Günlük Kota:** Hesabınıza günlük 25.000.000 token kullanım kotası tanımlanır; kota bir üst sınırdır, kullanılan token'lar model fiyatından kredi bakiyenizden düşülür. Bu kota LLM, OCR, embedding, rerank ve karar modelleri (Laya, Clef) dahil tüm modellerin ve tüm API anahtarlarınızın toplamıdır; yeni anahtar oluşturmak kotayı artırmaz. `POST /v1/moderations` ve `POST /v1/responses/input_tokens` ücretsizdir, kotaya yazılmaz. (HTTP 429 hesap kotasını, 503 anlık sunucu doluluğunu belirtir.)
* **Kalan Kota:** Günlük kalan tokenı ve sıfırlanma zamanını aynı API anahtarıyla `GET /v1/quota` ucundan okuyabilirsiniz. Bu değerler her yanıtta `x-evren-daily-remaining-tokens` başlığıyla da gelir.
* **Dakikada 500k Token:** Normal hız sınırı 500k TPM'dir. Ancak DeepSeek (1M) gibi modellerde tek seferde gönderilen 500k üzeri devasa analiz istekleri engellenmeden kabul edilir.
* **Kısa Bekleme:** Dakikalık limitiniz dolsa bile sistem hesabınızı kilitlemez; bekleme süresi en fazla 60 saniyedir.
* **Önbellek İndirimi:** Ajan araçlarının (Cline, opencode, Codex) her turda yeniden gönderdiği bağlam sunucu önbelleğinden okunur. Önbellekten gelen girdi token'ları kotaya **%3** ağırlıkla yazılır; kullanım sayfasındaki "Önbellekten" ve "Kotaya yansıyan" sütunlarında görebilirsiniz. İsteklerinizin başını (sistem istemi, araç tanımları) sabit tutmak önbellek oranını artırır.

### Kesintisiz Akış & Heartbeat (`: keep-alive (10s)`)
* **Bağlantı Koruma:** Model uzun süre düşünürken aradaki proxy ve ağ bağlantılarının kopmaması için sunucu her 10 saniyede bir `: keep-alive` sinyali gönderir.
* **İstemci Ayarı:** Kendi SSE istemcinizi geliştiriyorsanız, iki nokta (`:`) ile başlayan bu yorum satırlarını JSON ayrıştırmasına sokmadan doğrudan atlayın.

---

## Uçtan uca örnek - anahtar oluşturmadan sohbete kadar

### `GET /v1/models`
Hesabınıza tanımlı modelleri listeleyin.

**İstek:**
```bash
curl "https://evren-llmapi.ssyz.org.tr/v1/models" \
  -H "X-API-Key: evren_llm_..."
```

**Yanıt (200):**
```json
{
  "object": "list",
  "data": [
    {
      "id": "glm-5.3",
      "object": "model",
      "created": 1757900000,
      "owned_by": "evren",
      "task": "chat",
      "modalities": ["text"],
      "pricing": {
        "prompt_token_price": 0.000005293,
        "completion_token_price": 0.000016635,
        "cached_prompt_token_price": 0.000000982,
        "reasoning_token_price": 0.000016635,
        "audio_minute_price": null,
        "price_unit": "token",
        "peak": {
          "multiplier": 2.0, "days": [1, 2, 3, 4, 5], "start": "09:00", "end": "18:00",
          "timezone": "Europe/Istanbul", "excluded_dates": ["2027-01-01"], "active_now": false
        },
        "currency": "CR",
        "free_until": null
      }
    },
    {
      "id": "qwen3-asr-1.7b",
      "object": "model",
      "created": 1757900000,
      "owned_by": "evren",
      "task": "audio_transcription",
      "modalities": ["audio", "text"],
      "pricing": {
        "prompt_token_price": 0.0,
        "completion_token_price": 0.0,
        "cached_prompt_token_price": null,
        "reasoning_token_price": null,
        "audio_minute_price": 0.011342,
        "price_unit": "minute",
        "peak": { "multiplier": 2.0, "...": "..." },
        "currency": "CR",
        "free_until": null
      }
    },
    {
      "id": "auto",
      "object": "model",
      "created": 1757900000,
      "owned_by": "evren",
      "task": "chat",
      "modalities": ["text"],
      "pricing": null
    }
  ]
}

# fiyatlar token (ses modellerinde dakika) başına CR'dir; "auto" yönlendirdiği modelin fiyatından ücretlenir.
# yoğun saat penceresinde kabul edilen istekte tüm fiyatlar peak.multiplier ile çarpılır,
# uygulanan çarpan yanıttaki X-Evren-Quota-Weight başlığında görünür.
```

### `GET /v1/models/{model}`
Tek bir modelin kartı - bağlam, çıktı tavanı ve kabul ettiği parametreler.

**İstek:**
```bash
curl "https://evren-llmapi.ssyz.org.tr/v1/models/glm-5.3" \
  -H "X-API-Key: evren_llm_..."
```

**Yanıt (200):**
```json
{
  "id": "glm-5.3",
  "object": "model",
  "created": 1789343626,
  "owned_by": "evren",
  "task": "chat",
  "modalities": ["text"],
  "pricing": {
    "prompt_token_price": 0.000005293,
    "completion_token_price": 0.000016635,
    "cached_prompt_token_price": 0.000000982,
    "reasoning_token_price": 0.000016635,
    "audio_minute_price": null,
    "price_unit": "token",
    "peak": {
      "multiplier": 2.0, "days": [1, 2, 3, 4, 5], "start": "09:00", "end": "18:00",
      "timezone": "Europe/Istanbul", "excluded_dates": ["2027-01-01"], "active_now": false
    },
    "currency": "CR",
    "free_until": null
  },
  "context_length": 524288,
  "default_max_output_tokens": 16384,
  "capabilities": {
    "tools": true, "thinking": true, "reasoning_effort": true,
    "reasoning_effort_values": null,
    "reasoning_effort_aliases": {"medium": "high", "minimal": "low"},
    "vision": false, "max_images_per_request": null,
    "response_format": true, "seed": true, "top_k": true, "stop": true
  },
  "precision": "FP8"
}

# anahtarınızın göremediği ya da var olmayan model:
# 404 {"error": {"code": "model_not_found", "evren": {"suggested_models": ["glm-5.3"]}, ...}}
```

### `GET /v1/terms/status`
Kullanım şartlarını kabul edip etmediğinizi öğrenin.

**İstek:**
```bash
curl "https://evren-llmapi.ssyz.org.tr/v1/terms/status" \
  -H "X-API-Key: evren_llm_..."
```

**Yanıt (200):**
```json
{
  "current_version": 1,
  "is_material": true,
  "doc_path": "docs/legal/LLM_TERMS_OF_SERVICE_v1.md",
  "accepted": false
}
```

### `GET /v1/terms/text`
Kabul etmeden önce metnin kendisini okuyun.

**İstek:**
```bash
curl "https://evren-llmapi.ssyz.org.tr/v1/terms/text" \
  -H "X-API-Key: evren_llm_..."
```

**Yanıt (200):**
```json
{
  "version": 1,
  "doc_path": "docs/legal/LLM_TERMS_OF_SERVICE_v1.md",
  "content": "# EVREN LLM Gateway — Kullanım Şartları ...\n\n(tam metin)"
}
```

### `POST /v1/terms/accept`
`current_version`'ı olduğu gibi geri gönderip onaylayın.

**İstek:**
```bash
curl -X POST "https://evren-llmapi.ssyz.org.tr/v1/terms/accept" \
  -H "X-API-Key: evren_llm_..." \
  -H "Content-Type: application/json" \
  -d '{"version": 1}'
```

**Yanıt (200):**
```json
{
  "accepted_version": 1,
  "accepted_at": "2026-09-15T16:21:24.012042+00:00"
}
```

### `POST /v1/chat/completions`
İlk sohbet çağrınız - şartlar onaylandıktan SONRA çalışır.

**İstek:**
```bash
curl -X POST "https://evren-llmapi.ssyz.org.tr/v1/chat/completions" \
  -H "X-API-Key: evren_llm_..." \
  -H "Content-Type: application/json" \
  -d '{"model": "auto", "messages": [{"role": "user", "content": "Merhaba"}]}'
```

**Yanıt (200):**
```json
{
  "id": "chatcmpl-87fa178ae2a2b84a",
  "object": "chat.completion",
  "created": 1757900000,
  "model": "zai/glm-5.3-fp8",
  "choices": [
    { "index": 0, "message": { "role": "assistant", "content": "Merhaba! Size nasıl yardımcı olabilirim?" }, "finish_reason": "stop" }
  ],
  "usage": { "prompt_tokens": 12, "completion_tokens": 9, "total_tokens": 21 }
}
```

---

## Uç noktalar ve model seçimi

OpenAI uyumlu istemcilerde temel adres `https://evren-llmapi.ssyz.org.tr/v1` olarak yazılır. Claude Code gibi Anthropic istemcilerinde ise adres `/v1` olmadan girilir (aşağıdaki Claude Code bölümüne bakın). Anahtarınızı `/api-keys` sayfasından oluşturabilirsiniz.

`model` alanına aşağıdaki tablodaki `api_name` değerlerinden birini yazın. Her satırın sağındaki `ⓘ` ikonu o modele ait kod örneklerini açar.

> Model seçmek istemiyorsanız `"auto"` yazın — gateway isteği aday havuzundaki uygun modele yönlendirir. Bu bir model değil, yönlendirme kipidir; bu yüzden aşağıdaki tabloda listelenmez.

---

## Model seçim rehberi

Görevinize uyan modeller kataloğun `task` ve `capabilities` alanlarından süzülür; liste filo değiştikçe kendiliğinden güncellenir. Önce görevi seçin, ardından parametre desteğini ve medya sınırlarını model ayrıntı penceresinden kontrol edin, en sonda bağlam penceresini ve fiyatı karşılaştırın. Taç simgesi amiral modeli gösterir.

| İhtiyaç | Uygun modeller | Uç ve kontrol edilecek alan |
| :--- | :--- | :--- |
| **Genel sohbet ve akıl yürütme**<br>Soru-cevap, analiz, çok adımlı akıl yürütme ve uzun belge özetleme. Uzun geçmiş için bağlam penceresi en büyük olanı, en zor görevler için amiral modeli seçin; düşünen modellerde `max_tokens` en az 2048 olmalıdır. | `gemma-4-31b`, `deepseek-v4.1-flash`, `glm-5.3`, `qwen3.8-flash-next` | `POST /v1/chat/completions`<br>Kontrol edin: `context_length · capabilities.reasoning_effort` |
| **Kod üretimi ve ajan döngüsü**<br>Kod yazma, araç çağırma (tools) ve JSON şemasıyla yapılandırılmış çıktı. Araç çağrısını yalnız `capabilities.tools` değeri true olan modeller kabul eder; diğerleri isteği 400 ile reddeder. | `qwen3-vl-30b`, `gemma-4-31b`, `deepseek-v4.1-flash`, `glm-5.3`, `qwen3.8-flash-next` | `POST /v1/chat/completions`<br>Kontrol edin: `capabilities.tools · capabilities.response_format` |
| **Görüntü anlama**<br>Ekran görüntüsü, fatura, grafik, el yazısı ve birden çok görseli birlikte yorumlama. Görseli base64 data URI olarak gömün; istek başına görsel sınırı aşılırsa en eski görseller bir notla değiştirilir ve `X-Evren-Images-Dropped` başlığıyla bildirilir. | `qwen3-vl-30b`, `gemma-4-31b`, `deepseek-v4.1-flash`, `qwen3.8-flash-next` | `POST /v1/chat/completions`<br>Kontrol edin: `capabilities.image_input · max_images_per_request` |
| **Video anlama**<br>Videodaki olayları zaman sırasıyla anlatma ve sahne sorgulama. Videoyu `data:video/mp4;base64` olarak gömün ve `ffmpeg -movflags +faststart` ile hazırlayın; süre ve çözünürlük sınırı model ayrıntı penceresinde yazar. | `qwen3-vl-30b` | `POST /v1/chat/completions`<br>Kontrol edin: `capabilities.video_input · max_video_seconds` |
| **Belge OCR**<br>Taranmış belge ve PDF'ten metin, tablo ve düzen kutuları çıkarma. Sohbet ucu yerine OCR ucu kullanılır; görsel ya da PDF gömülü gönderilir, uzak URL kabul edilmez. | `dots-ocr`, `deepseek-ocr-2` | `POST /v1/ocr`<br>Kontrol edin: `task = ocr` |
| **Gömme (vektörleştirme)**<br>RAG ve anlamsal arama için metni vektöre çevirme. Vektör boyutu `dimensions` parametresiyle ayarlanabilir. | `qwen3-embedding-8b` | `POST /v1/embeddings`<br>Kontrol edin: `task = embedding` |
| **Yeniden sıralama**<br>Arama sonuçlarını sorguya göre alaka düzeyine dizme; belgeler metin olarak gönderilir. | `qwen3-reranker-8b` | `POST /v1/rerank`<br>Kontrol edin: `task = rerank` |
| **İçerik güvenliği**<br>Metni güvenli, tartışmalı veya güvensiz olarak sınıflandırma ve risk kategorilerini bildirme; yanıt OpenAI moderasyon biçimindedir. | `qwen3-guard-4b` | `POST /v1/moderations`<br>Kontrol edin: `task = guard` |
| **Ses tanıma (ASR)**<br>Ses kaydını metne çevirme ve altyazı üretme; dosya `multipart/form-data` ile `file` alanında gönderilir, `srt` ve `verbose_json` biçimleri desteklenir. | `qwen3-asr-1.7b` | `POST /v1/audio/transcriptions`<br>Kontrol edin: `task = audio_transcription` |
| **Ses üretimi (TTS)**<br>Metni doğal sese çevirme. Hazır seslerden birini `voice` alanında seçin; akışlı yanıt yalnız `pcm` biçiminde döner. | `voxcpm2` | `POST /v1/audio/speech`<br>Kontrol edin: `task = tts` |
| **Tipli karar ve sınıflandırma**<br>Metin (görsel destekli modellerde görsel de) için `choice`, `score` ve `noul` sorularını tek geçişte olasılıklarıyla yanıtlama; bu modeller metin üretmez. | `clef`, `laya` | `POST /v1/systemone`<br>Kontrol edin: `task = decision` |

Model seçmek istemiyorsanız sohbet uçlarında model alanına `"auto"` yazın; geçit isteği yük ve yeteneğe göre uygun modele yönlendirir ve seçilen modeli `X-Evren-Routed-Model` başlığında bildirir. Görsel ile araç çağırmayı birlikte kullanacaksanız model adını açıkça yazın.

---

## OpenAI API Uyumluluğu

EVREN LLM API, OpenAI'nin yayınladığı REST sözleşmesini (istek/yanıt şeması, hata gövdesi, akış çerçevesi) uygular. Bu sayede resmi `openai` SDK'ları (Python, Node.js, Go, Java, .NET) hiçbir kod değişikliği gerektirmeden çalışır - tek yapmanız gereken `base_url` ve `api_key` alanlarını kurumunuza tanımlı değerlerle değiştirmektir.

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://evren-llmapi.ssyz.org.tr/v1",
    api_key="evren_llm_...",
)
response = client.chat.completions.create(model="auto", messages=[...])
```

### Desteklenen uçlar
* `/v1/chat/completions`: Sohbet tamamlama - streaming (SSE) dahil
* `/v1/responses`: OpenAI'nin yeni Responses API şekli (Codex CLI)
* `/v1/ocr`: Belge ve taranmış sayfa OCR çıkarımı (dots-ocr, deepseek-ocr-2)
* `/v1/audio/transcriptions`: Ses → metin (Whisper uyumlu istek şekli)
* `/v1/audio/speech`: Metin → ses (OpenAI TTS uyumlu; mp3, wav, flac, opus, pcm)
* `/v1/embeddings`: Metin gömme vektörü üretimi
* `/v1/rerank`: Belge yeniden sıralama - OpenAI'de yok, Cohere/Jina sözleşmesiyle uyumlu
* `/v1/systemone`: Tipli karar (choice / score / noul) - OpenAI'de yok, Jev sözleşmesiyle uyumlu
* `/v1/models`: Hesaba tanımlı model kataloğu ve fiyatlandırma
* `/v1/models/{model}`: Tek bir modelin kartı - bağlam uzunluğu, yetenekler, fiyat
* `/v1/responses/input_tokens`: Responses isteğinin girdi token sayısı (instructions ve araçlar dahil) - ücretsiz
* `/v1/moderations`: Metin içerik denetimi (OpenAI moderasyon şekli, içerik güvenlik modeli) - ücretsiz

### Kimlik doğrulama ve Akış
* **Kimlik doğrulama:** hem SDK'ların otomatik gönderdiği `Authorization: Bearer <anahtar>` başlığı hem de düz `X-API-Key` başlığı kabul edilir.
* **Akış (streaming):** `stream: true` ile standart `text/event-stream` (SSE) çerçevesi döner - SDK'nın kendi akış iteratörü doğrudan çalışır.

### EVREN'e özgü genişletmeler
Aşağıdakiler OpenAI sözleşmesinin **üzerine eklenen**, standart SDK davranışını **bozmayan** ek bilgi alanlarıdır - resmi SDK'lar hangi istisnanın fırlatılacağına sadece HTTP durum koduna bakarak karar verir, bu ek alanları sessizce yok sayar.

* `error.evren`: Hata gövdesinde ek alt-alan (kalan kota, alternatif model, kabul edilmesi gereken sürüm). Resmi SDK'lar bu alanı YOK SAYAR, akışı bozmaz.
* `X-Evren-Credits-*`: Yanıt başlıklarında HOLD/kalan bakiye bilgisi - kredi ekonomisinin şeffaflığı için.
* **Kullanım şartları kapısı:** İlk çağrıdan önce tek seferlik onay gerektirir (yukarıdaki adım 2) - OpenAI'nin sözleşmesinde karşılığı yoktur, EVREN'e özgüdür.

### Düşünen (reasoning) modellerde dikkat
* `max_tokens` düşünme token'larını da kapsar. Model bütçeyi düşünürken bitirirse yanıt `finish_reason: "length"` ile boş ya da yarım gelir. Tavanı yüksek tutun veya düşünme gerekmiyorsa `thinking: false` gönderin.
* `thinking: false` tüm sohbet modellerinde düşünmeyi kapatır. İstemciniz ek parametre gönderemiyorsa (ör. AnythingLLM), API Anahtarları sayfasında anahtar satırını genişletip *Düşünme modu* seçeneğini kapatın. O anahtarla gelen isteklerde modeller düşünmeden yanıt verir; istekte düşünme parametresi açıkça gönderilirse o geçerli olur.
* DeepSeek gibi modellerde `<think>` ve `</think>` özel belirteçtir. Bu etiketleri istemde düz metin olarak geçirirseniz (ör. bu etiketlerle ilgili kod ya da log üzerinde çalışırken) model düşünmeyi o noktada bitirir ve düşünme metninin devamı `content` alanına geçer. Etiketleri kaçışlı yazın: `&lt;/think&gt;` ya da `<\/think>`.

---

## Responses API — sohbet zinciri, token sayımı ve sınırlar

**Zincir (`previous_response_id`):** Geçit her yanıtı kendi deposunda saklar. Devam isteğinde tüm geçmişi yeniden göndermek yerine yalnız yeni girdiyi ve önceki yanıtın `id` değerini gönderin. Kayıtlar 7 gün tutulur, kullanılan zincirin süresi her devamda yenilenir; bir zincir en fazla 1.000 tur uzayabilir. `store: false` gönderilen yanıt saklanmaz ve zincire bağlanamaz. Süresi dolmuş, silinmiş ya da başka bir hesaba ait kimlik `400 previous_response_not_found` döner; Codex gibi ajanlar bu durumda tam geçmişle yeniden dener.

**Python OpenAI SDK — Zincirli Responses (python):**
```python
from openai import OpenAI

client = OpenAI(base_url="https://evren-llmapi.ssyz.org.tr/v1", api_key="evren_llm_...")

first = client.responses.create(model="glm-5.3", input="Bana bir şehir öner.")
# yalnız yeni girdi gönderilir, önceki turlar sunucudaki zincirden eklenir
second = client.responses.create(
    model="glm-5.3",
    previous_response_id=first.id,
    input="Orada ne yemeliyim?",
)
print(second.output_text)
```

Kayıtlı yanıtlar `GET /v1/responses/{id}` ile okunur, `DELETE /v1/responses/{id}` ile silinir; `GET /v1/responses/{id}/input_items` o turda gönderilen girdi ögelerini sayfalı döner.

**Token sayımı (`POST /v1/responses/input_tokens`):** İsteği göndermeden önce girdinin kaç token tutacağını öğrenin. `instructions` ve fonksiyon araçlarının şemaları da sayılır, `previous_response_id` verilirse zincirin tamamı hesaba katılır. Zincirdeki düşünme (reasoning) ve araç çağrısı geçmişi de sayılır; sonuç asıl yanıttaki `usage.input_tokens` ile birebir eşleşir (glm-5.3, deepseek-v4.1-flash, qwen3.8-flash-next ve mimo-v2.6-pro'da ölçüldü). Ücretsizdir, günlük kotaya yazılmaz. `auto` ile çalışmaz; somut bir model adı verin.

**cURL — Girdi Token Sayısı (bash):**
```bash
curl -s "https://evren-llmapi.ssyz.org.tr/v1/responses/input_tokens" \
  -H "Authorization: Bearer $EVREN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "glm-5.3",
    "instructions": "Kısa yanıt ver.",
    "input": "Ankara için hava durumu nedir?"
  }'
```

**Yanıt (200) (json):**
```json
{"object": "response.input_tokens", "input_tokens": 30}
```

> `background: true` (arka planda çalıştırma) ve `conversation` (Conversations API) desteklenmez; istek `400 unsupported_parameter` ile reddedilir ve `error.param` alanı hangi parametre olduğunu yazar. Uzun yanıtlar için `stream: true`, sohbeti sürdürmek için `previous_response_id` kullanın.

---

## Claude Code ve Anthropic uyumlu istemciler

Geçit Anthropic Messages API'sini de uygular (`POST /v1/messages`: akış, araç çağırma, görsel ve `count_tokens`).

> Anthropic istemcileri adresin sonuna `/v1/messages`'ı kendisi ekler. Temel adresi `/v1` olmadan yazın: `https://evren-llmapi.ssyz.org.tr`

**macOS / Linux:**
```bash
export ANTHROPIC_BASE_URL="https://evren-llmapi.ssyz.org.tr"
export ANTHROPIC_AUTH_TOKEN="evren_llm_..."
export ANTHROPIC_MODEL="glm-5.3"
export ANTHROPIC_DEFAULT_OPUS_MODEL="glm-5.3"
export ANTHROPIC_DEFAULT_SONNET_MODEL="glm-5.3"
export ANTHROPIC_DEFAULT_HAIKU_MODEL="qwen3.8-flash-next"
export CLAUDE_CODE_SUBAGENT_MODEL="glm-5.3"
export CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1
claude
```

**Windows PowerShell:**
```powershell
$env:ANTHROPIC_BASE_URL = "https://evren-llmapi.ssyz.org.tr"
$env:ANTHROPIC_AUTH_TOKEN = "evren_llm_..."
$env:ANTHROPIC_MODEL = "glm-5.3"
$env:ANTHROPIC_DEFAULT_OPUS_MODEL = "glm-5.3"
$env:ANTHROPIC_DEFAULT_SONNET_MODEL = "glm-5.3"
$env:ANTHROPIC_DEFAULT_HAIKU_MODEL = "qwen3.8-flash-next"
$env:CLAUDE_CODE_SUBAGENT_MODEL = "glm-5.3"
$env:CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC = "1"
claude
```

* Model adı olarak model tablosundaki `api_name` değerini yazın (ör. `glm-5.3`, `qwen3.8-flash-next`, `deepseek-v4.1-flash`). Claude model adları tanınmaz.
* Claude Code başlık üretme gibi arka plan işleri ve alt ajanlar için ayrı model adları kullanır; yukarıdaki `ANTHROPIC_DEFAULT_*` ve `CLAUDE_CODE_SUBAGENT_MODEL` değişkenleri tanımlanmazsa bu istekler Claude model adlarıyla gönderilir ve geçitte tanınmaz.
* Açılışta görülebilen `unrecognized_model` uyarısı Claude Code'un kendi uyarısıdır, çalışmayı etkilemez.

---

## Eşzamanlılık ve hız sınırları

Her 429 yanıtı `Retry-After` başlığını ve hangi sınıra takıldığınızı gösteren `error.code` değerini taşır:

* `concurrency_limit_exceeded` — Hesabınızın tüm modellerdeki toplam eşzamanlı istek sınırı doldu.
* `fair_share_limit_exceeded` — Model yoğunken her hesabın o modelde açabileceği istek sayısı paylaştırılır; payınız doldu. Pay, yanıttaki `error.evren.concurrency_limit` alanında yazar.
* `rate_limit_exceeded` — API anahtarınızın dakikalık istek sınırı aşıldı.
* `token_rate_limit_exceeded` — Kısa süreli token penceresi doldu; `error.evren.resets_at` pencerenin açılacağı anı verir.
* `daily_token_limit_exceeded` — Günlük token kotanız doldu (tüm anahtarlarınızın toplamı).

Güncel sınırlarınızı ve o anki kullanımınızı `GET /v1/quota?model=<api_name>` ile sorgulayın: `concurrency_limit`, `concurrent_requests` ve model yoğunken `model_concurrency_limit` döner.

Toplu işlerde paralelliği bu değerle sınırlayın, 429 aldığınızda `Retry-After` kadar bekleyip tekrar deneyin. Model `503 model_capacity_exhausted` dönerse filo o an doludur; kısa bir süre sonra tekrar deneyin.

---

## Model Kataloğu ve Fiyatlandırma

**Fiyatlandırma:** Kullanım kredi (CR) bakiyenizden düşülür; birim fiyatlar 1M token (ses modellerinde dakika) başınadır ve her modelin kartında o modelin ücret kalemleri (girdi, önbellekten girdi, çıktı, düşünme ya da ses dakikası) ayrı gösterilir. Yoğun saatlerde (Hafta içi 09:00–18:00 TSİ) fiyatlar ×2 uygulanır; şu an yoğun saat dilimindesiniz.

### — Akıl Yürütme · Kod · Ajan

| # | Model (Repo / API Adı / Lisans-Etiket) | Parametre | Bağlam | Modalite | Fiyat | Görev |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | `google/gemma-4-31b`<br>**`gemma-4-31b`** (`Gemma`) | **31,3**<br>yoğun (dense) · görsel kodlayıcı dahil | 256K token | metin, görsel | Girdi: `0,378`<br>Önbellekten girdi: `0,045`<br>Çıktı: `1,285`<br>*(CR / 1M token · yoğun saat ×2)* | **Hızlı sohbet ve belge okuma**<br>Görüntü anlama, nesne tespiti (bbox), ekran/arayüz yorumlama, grafik okuma, el yazısı çözümleme. Düşük gecikmeli günlük iş modeli. |
| 02 | `deepseek/deepseek-v4.1-flash`<br>**`deepseek-v4.1-flash`** (`1017` - 17 Ekim 2026 sürümü — 18 Ekim 2026'dan beri hizmette, `MIT`) | **763**<br>552B omurga + 196B Engram · ~16B aktif | 1M token | metin, görsel | Girdi: `0,567`<br>Önbellekten girdi: `0,011`<br>Çıktı: `2,268`<br>*(CR / 1M token · yoğun saat ×2)* | **Yeni nesil kod ve ajan modeli**<br>DeepSWE 77,0 ve Terminal-Bench 4.0 42,3 ile ajan görevlerinde **en güçlü DeepSeek**. Görevleri daha kısa çıktılarla tamamlar. **1M bağlam**, görsel girdi ve 1-100 arası ayarlanabilir düşünme bütçesi. |
| 03 | `zai/glm-5.3-fp8`<br>**`glm-5.3`** (`Z.ai GLM`) | **753**<br>~40B aktif · MoE | 512K token<br>*(mimari 1M)* | metin | Girdi: `5,293`<br>Önbellekten girdi: `0,982`<br>Çıktı: `16,635`<br>*(CR / 1M token · yoğun saat ×2)* | **Amiral model**<br>Derin akıl yürütme, kod üretimi, çok adımlı ajan döngüsü, uzun belge analizi. Filodaki **en yetenekli** model. |
| 04 | `qwen/qwen3.8-flash-next`<br>**`qwen3.8-flash-next`** (`Apache-2.0`) | **180**<br>~6B aktif · MoE | 256K token | metin, görsel | Girdi: `0,567`<br>Önbellekten girdi: `0,06`<br>Çıktı: `1,776`<br>*(CR / 1M token · yoğun saat ×2)* | **Yüksek hacimli sohbet**<br>Vibe coding ve uzun bağlam ajan görevleri. Aktif parametresi düşük olduğu için **en yüksek eşzamanlılık**; görsel yetenek ikincil. |

### — Görsel Anlama

| # | Model (Repo / API Adı / Lisans-Etiket) | Parametre | Bağlam | Modalite | Fiyat | Görev |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 05 | `qwen/qwen3-vl-30b-a3b`<br>**`qwen3-vl-30b`** (`Apache-2.0`) | **31,1**<br>~3B aktif · MoE | 256K token | metin, görsel, video | Girdi: `0,491`<br>Önbellekten girdi: `0,049`<br>Çıktı: `1,965`<br>*(CR / 1M token · yoğun saat ×2)* | **Görsel ve video akıl yürütme**<br>Belge, grafik, ekran görüntüsü ve birden çok görseli birlikte yorumlar; **video girdisini de anlar** (istek başına 1 video). Görsel ve video base64 olarak gömülü gönderilir. |

### — Arama · Gömme · Güvenlik

| # | Model (Repo / API Adı / Lisans-Etiket) | Parametre | Bağlam | Modalite | Fiyat | Görev |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 06 | `qwen/qwen3-embedding-8b`<br>**`qwen3-embedding-8b`** (`Apache-2.0`) | **7,6**<br>yoğun (dense) | 40K token | metin | Girdi: `0,037`<br>*(CR / 1M token · yoğun saat ×2)* | **Metin gömme (vektörleştirme)**<br>Türkçe gömme ölçütü TR-TEB'de **birinci** (64,58). Matryoshka ile 32-4096 arası ayarlanabilir vektör boyutu. |
| 07 | `qwen/qwen3-vl-reranker-8b`<br>**`qwen3-reranker-8b`** (`Apache-2.0`) | **8,8**<br>yoğun (dense) · Qwen3-VL-Reranker | 4K token | metin | Girdi: `0,189`<br>*(CR / 1M token · yoğun saat ×2)* | **Yeniden sıralama (rerank)**<br>Arama sonuçlarını sorguya göre alaka düzeyine dizer (**POST /v1/rerank**). Model çok modlu bir sıralayıcıdır; geçitteki uç şu an **yalnızca metin** belge kabul eder. |
| 08 | `qwen/qwen3guard-gen-4b`<br>**`qwen3-guard-4b`** (`Apache-2.0`) | **4,4**<br>yoğun (dense) | 32K token | metin | Girdi: `0,68`<br>Çıktı: `0,68`<br>*(CR / 1M token · yoğun saat ×2)* | **İçerik güvenliği**<br>Metinleri **güvenli**, **tartışmalı** veya **güvensiz** olarak sınıflandırır ve tespit edilen risk kategorilerini bildirir. OpenAI moderasyon biçimi için **POST /v1/moderations** (ücretsiz), ham model çıktısı için sohbet ucu kullanılır. |

### — Karar · Sınıflandırma

| # | Model (Repo / API Adı / Lisans-Etiket) | Parametre | Bağlam | Modalite | Fiyat | Görev |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 09 | `Cloudflare/clef`<br>**`clef`** (`Apache-2.0`) | **27**<br>Qwen3.8-27B omurga + ortak karar başlığı · Cloudflare | 16K token | metin, görsel | Girdi: `0,68`<br>*(CR / 1M token · yoğun saat ×2)* | **Görsel destekli karar modeli**<br>Metin üretmez: **choice**, **score** ve **noul** sorularını **tek geçişte** olasılıklarıyla yanıtlar; metnin yanında **en fazla 4 görsel** de okur. Uzun belge, sözleşme ve çok alanlı JSON kayıtlarında Laya'dan belirgin şekilde daha isabetli. Yalnızca **POST /v1/systemone** ucundan çağrılır. |
| 10 | `evren/laya-tr-v5`<br>**`laya`** (`Apache-2.0`) | **0,32**<br>mmBERT-base · EVREN Türkçe ince ayarı | 8K token<br>*(varsayılan 1K · max_len ile 8K)* | metin | Girdi: `0,68`<br>*(CR / 1M token · yoğun saat ×2)* | **Tipli karar motoru**<br>Metin üretmez: bir metin için tanımladığınız **choice**, **score** ve **noul** (evet/hayır) sorularını **tek geçişte** olasılıklarıyla yanıtlar. Talep yönlendirme, aciliyet, şikâyet ve iptal riski, içerik denetimi. Yalnızca **POST /v1/systemone** ucundan çağrılır. |

### — Belge ve Ses

| # | Model (Repo / API Adı / Lisans-Etiket) | Parametre | Bağlam | Modalite | Fiyat | Görev |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 11 | `rednote/dots.mocr`<br>**`dots-ocr`** (`MIT`)<br>*Uyarı: Yalnızca Belge/OCR (POST /v1/ocr) — Sohbet ucunu desteklemez.* | **3,0**<br>yoğun (dense) | 128K token | metin, görsel | Girdi: `0,6`<br>Çıktı: `1,8`<br>*(CR / 1M token · yoğun saat ×2)* | **İnteraktif belge OCR + SVG**<br>Grafik, tablo, bilimsel şekil ve kimyasal diyagramı doğrudan **SVG koduna** çevirir. olmOCR ölçütü 83,9. |
| 12 | `deepseek/deepseek-ocr-2`<br>**`deepseek-ocr-2`** (`MIT`)<br>*Uyarı: Yalnızca Belge/OCR (POST /v1/ocr) — Sohbet ucunu desteklemez.* | **3,4**<br>yoğun (dense) | 8K token | metin, görsel | Girdi: `0,6`<br>Çıktı: `1,8`<br>*(CR / 1M token · yoğun saat ×2)* | **Toplu arşiv OCR**<br>Yüksek hacimli belge dijitalleştirme. Toplu iş kuyruğunda çalışır, maliyeti en düşük OCR yolu. |
| 13 | `qwen/qwen3-asr-1.7b`<br>**`qwen3-asr-1.7b`** (`Apache-2.0`) | **2,3**<br>dil modeli 1,7B + ses kodlayıcı | 32K token<br>*(ses penceresi ~30 sn)* | metin | İşlenen ses: `0,011342`<br>*(CR / dakika · yoğun saat ×2)* | **Konuşma tanıma (ASR)**<br>Ses kaydını metne çevirir. 30 dil desteği; **Türkçe teyitli**. Toplantı, çağrı merkezi ve altyazı akışları için. |
| 14 | `openbmb/VoxCPM2`<br>**`voxcpm2`** (`Apache-2.0`) | **2**<br>MiniCPM4 omurga + difüzyon ses çözücü · OpenBMB | 4K token<br>*(istek başına 4.096 karakter · uzun metin cümle cümle bölünür)* | metin, ses | Üretilen ses: `0,002268`<br>*(CR / dakika · yoğun saat ×2)* | **Metinden sese (TTS)**<br>Metni **48 kHz** stüdyo kalitesinde doğal sese çevirir. Çok dilli testte Türkçe kelime hata oranı **%0,82**; sayı, tarih ve kısaltmaları Türkçe okur. Dört hazır ses sunar (**deniz**, **ece**, **emre**, **kaan**); aynı ses seçilen ayrı istekler de aynı konuşmacıyla okunur. Dilerseniz sesi İngilizce bir tarifle de belirleyebilirsiniz (**instructions**); uzun metinler baştan sona aynı sesle okunur. Gerçek zamanın ~8 katı hızla üretir, akışlı yanıtta ilk ses yaklaşık 1 saniyede gelir. **POST /v1/audio/speech** ucundan çağrılır. |

---

## Sorun giderme: ekranda gördüğünüz hata metni

Hata gövdesi OpenAI biçimindedir: `error.message` ekranda gördüğünüz metin, `error.code` ise kalıcı hata kodudur. Gördüğünüz metni ya da kodu arama kutusuna yapıştırın; model adı ve sayılar farklı olsa da ilgili satır bulunur.

> Çözüm adımlarından sonra sorun sürüyorsa yanıt başlığındaki `X-Request-Id` (izleme numarası) değerini Sorun Panosu'ndaki destek talebinize ekleyin. Akışlı yanıtlarda aynı değer `X-Evren-Request-Id` başlığında da döner.

### Kimlik doğrulama ve erişim

| Ekranda görünen metin / kod | Olası neden | Çözüm |
| :--- | :--- | :--- |
| `API anahtarı eksik`<br>HTTP `401` · `unauthorized` | İstekte `Authorization` veya `X-API-Key` başlığı yok. | `Authorization: Bearer evren_llm_...` başlığını ekleyin. |
| `Geçersiz API anahtarı`<br>HTTP `401` · `unauthorized` | Anahtar hatalı, iptal edilmiş ya da süresi dolmuş. | API Anahtarları sayfasından yeni anahtar üretin; önekin `evren_llm_` olduğunu doğrulayın (`evren_plt_` bu geçitte geçmez). |
| `Authorization ve X-API-Key farklı anahtarlar içeriyor`<br>HTTP `400` · `bad_request` | İki kimlik başlığı farklı anahtar taşıyor. | Yalnız bir başlık gönderin. |
| `Hesap askıya alındı / Hesap deaktif`<br>HTTP `403` · `forbidden` | Hesap durumu çağrıya izin vermiyor. | Platform yönetimiyle iletişime geçin. |
| `Bu kredi hesabına artık üye değilsiniz`<br>HTTP `403` · `forbidden` | Anahtar, üyeliğiniz sona eren bir organizasyonun kredi hesabına bağlı. | Kendi hesabınıza bağlı yeni bir anahtar üretin. |
| `kullanım şartlarının güncel sürümünü (v<n>) kabul etmeniz gerekiyor`<br>HTTP `403` · `terms_not_accepted` | Kullanım şartlarının güncel sürümü kabul edilmemiş. | Metni `GET /v1/terms/text` ile okuyun, `POST /v1/terms/accept` ile `{"version": <n>}` gönderin; sürüm `error.evren.required_terms_version` alanındadır. |
| `geçersiz versiyon - mevcut yayınlanan sürüm: <n>`<br>HTTP `400` · `terms_version_mismatch` | Kabul isteğindeki sürüm güncel değil. | `GET /v1/terms/status` yanıtındaki `current_version` değerini gönderin. |
| `bu anahtar '<ad>' modeline erişemiyor`<br>HTTP `403` · `forbidden` | Model, anahtarın izinli model listesinde değil. | API Anahtarları sayfasında anahtarın izinli modellerini genişletin ya da izinli bir model seçin. |
| `Kamu API'si şu anda geçici olarak kapalı, lütfen daha sonra tekrar deneyin.`<br>HTTP `503` · `public_api_closed` | Hizmet bakım nedeniyle geçici olarak kapalı. | Duyuruları izleyin, bakım bitince tekrar deneyin. |

### Model adı ve uç seçimi

| Ekranda görünen metin / kod | Olası neden | Çözüm |
| :--- | :--- | :--- |
| `model bulunamadı: <ad>`<br>HTTP `404` · `model_not_found` | Model adı kayıtlı değil ya da yazım hatası var. | `error.evren.suggested_models` içindeki adı kullanın; geçerli adları `GET /v1/models` ile listeleyin. |
| `model '<ad>' kullanımdan kaldırıldı`<br>HTTP `404` · `model_deprecated` | Model yayından kaldırıldı. | `error.evren.replacement_model` içindeki modele geçin. |
| `model '<ad>' henüz kamuya açık değil`<br>HTTP `400` · `bad_request` | Model henüz genel kullanıma açılmadı. | Katalogdaki başka bir model seçin. |
| `Model '<ad>' sohbet arayüzünü desteklemez. Taranmış belgeler için lütfen POST /v1/ocr ucunu kullanın.`<br>HTTP `400` · `endpoint_mismatch` | OCR modeli sohbet ucundan çağrıldı. | `POST /v1/ocr` ucunu kullanın. |
| `'<ad>' metin üretmeyen bir karar modeli - tipli sorular için POST /v1/systemone kullanın`<br>HTTP `400` · `endpoint_mismatch` | Karar modeli sohbet ucundan çağrıldı. | `POST /v1/systemone` ucunu kullanın. |
| `'<ad>' metinden ses üreten bir model - POST /v1/audio/speech ucunu kullanın`<br>HTTP `400` · `endpoint_mismatch` | Ses üretim modeli sohbet ucundan çağrıldı. | `POST /v1/audio/speech` ucunu kullanın. |
| `model '<ad>' sohbet ucunu desteklemiyor (görev: <görev>)`<br>HTTP `400` · `bad_request` | Gömme, sıralama veya ses tanıma modeli sohbet ucundan çağrıldı. | Göreve ait ucu kullanın: `/v1/embeddings`, `/v1/rerank` ya da `/v1/audio/transcriptions`. |
| `auto için token sayılamaz; somut bir model adı verin`<br>HTTP `400` · `invalid_model` | Token sayma ucunda model olarak `auto` verildi. | Somut bir model adı verin. |

### Parametre, yetenek ve bağlam

| Ekranda görünen metin / kod | Olası neden | Çözüm |
| :--- | :--- | :--- |
| `model '<ad>' '<parametre>' parametresini desteklemiyor`<br>HTTP `400` · `bad_request` | `tools`, `response_format`, `seed`, `top_k`, `stop`, `reasoning_effort` veya `thinking` bu modelde kapalı. | İlgili `capabilities` alanı `true` olan bir model seçin ya da parametreyi kaldırın. |
| `model '<ad>' reasoning_effort olarak yalnız şunları kabul ediyor: …`<br>HTTP `400` · `bad_request` | Geçersiz akıl yürütme düzeyi gönderildi. | Hata metninde listelenen değerlerden birini kullanın (`capabilities.reasoning_effort_values`). |
| `model '<ad>' için n>1 desteklenmiyor (maliyet çoklayıcı)`<br>HTTP `400` · `bad_request` | `n` parametresi 1'den büyük. | `n` göndermeyin; birden çok yanıt için ayrı istekler atın. |
| `max_tokens=<n> modelin bağlam penceresini (<c>) aşıyor`<br>HTTP `400` · `context_length_exceeded` | `max_tokens` modelin bağlam penceresinden büyük. | `max_tokens` değerini modelin `context_length` değerinin altına indirin. |
| `İstem (<p>) + çıktı tavanı (<m>) modelin bağlam penceresini (<c>) aşıyor`<br>HTTP `400` · `context_length_exceeded` | Konuşma geçmişi ile çıktı tavanı birlikte pencereye sığmıyor. | Geçmişi kısaltın, `max_tokens` değerini düşürün ya da bağlam penceresi daha büyük bir model seçin. |
| `İstek gövdesi geçerli UTF-8 değil.`<br>HTTP `400` · `invalid_utf8` | İstek gövdesi UTF-8 ile kodlanmamış. | Gövdeyi UTF-8 olarak gönderin. |
| `'<id>' kimlikli önceki yanıt bulunamadı`<br>HTTP `400` · `previous_response_not_found` | `previous_response_id` zinciri kırık: kayıt süresi dolmuş, silinmiş ya da başka hesaba ait. | Tam geçmişle yeni bir zincir başlatın. |
| `yanıt zinciri <n> turu aştı; tam geçmişle yeni bir zincir başlat`<br>HTTP `400` · `response_chain_too_long` | Yanıt zinciri azami tur sayısını aştı. | Tam geçmişle yeni bir zincir başlatın. |
| `Doğrulama özeti; error.param hatalı alanı gösterir`<br>HTTP `422` · `validation_error` | Gövde şemaya uymuyor (örneğin karar modeline uzak URL ya da fazla görsel). | `error.param` alanında adı geçen alanı düzeltin. |

### Görüntü, video ve dosya girdileri

| Ekranda görünen metin / kod | Olası neden | Çözüm |
| :--- | :--- | :--- |
| `model '<ad>' '<tür>' içerik türünü desteklemiyor (feature_not_enabled …)`<br>HTTP `400` · `feature_not_enabled` | Bu girdi türü (görsel, video, ses, dosya) seçilen modelde kapalı. | Model seçim rehberinde *Görüntü anlama* ya da *Video anlama* satırındaki bir modeli seçin. |
| `'<istenen>' adıyla gelen istekler '<ad>' modeline yönlendiriliyor; bu model '<tür>' içerik türünü desteklemiyor`<br>HTTP `400` · `feature_not_enabled` | Emekli bir model adını medya ile kullandınız; ad, medyayı desteklemeyen bir modele yönleniyor. | Medyayı destekleyen modeli kendi adıyla çağırın. |
| `model '<ad>' medyayı yalnız gömülü kabul eder - '<tür>' için base64 data URI gönderin`<br>HTTP `400` · `media_url_not_allowed` | Uzak URL geçit tarafından indirilemedi (özel IP, zaman aşımı, boyut sınırı ya da yanlış Content-Type). | Medyayı `data:image/...;base64` ya da `data:video/...;base64` olarak gömülü gönderin. |
| `model '<ad>' görseli yalnız gömülü kabul eder - image bloğunu source.type=base64 ile gönderin`<br>HTTP `400` · `media_url_not_allowed` | `/v1/messages` isteğinde görsel URL kaynağıyla gönderildi. | Görsel bloğunda `source.type: "base64"` kullanın. |
| `model '<ad>' görsel çözünürlüğü en fazla <n> piksel olabilir (gönderilen: <G>x<Y>)`<br>HTTP `400` · `media_limit_exceeded` | Görsel alanı modelin piksel sınırını aşıyor; platform görseli küçültmez. | Görseli istemcide yeniden boyutlandırıp tekrar gönderin. |
| `model '<ad>' görsel başına en fazla <n> bayt kabul eder (gönderilen: <m>)`<br>HTTP `400` · `media_limit_exceeded` | Görsel dosyası modelin bayt sınırını aşıyor. | Görseli sıkıştırın ya da çözünürlüğünü düşürün. |
| `model '<ad>' istek başına en fazla <n> video kabul eder`<br>HTTP `400` · `media_limit_exceeded` | İstekteki video sayısı modelin sınırını aşıyor. | Videoları ayrı isteklere bölün. |
| `model '<ad>' video süresi en fazla <n> sn olabilir (gönderilen: <s> sn)`<br>HTTP `400` · `media_limit_exceeded` | Video süresi modelin sınırını aşıyor; platform videoyu kırpmaz. | Videoyu kısaltın (`ffmpeg -t <sn>`). |
| `model '<ad>' video çözünürlüğü en fazla <n> piksel olabilir (gönderilen: <G>x<Y>)`<br>HTTP `400` · `media_limit_exceeded` | Video kare çözünürlüğü modelin sınırını aşıyor. | Çözünürlüğü düşürün (`ffmpeg -vf scale=-2:720`). |
| `model '<ad>' video başına en fazla <n> bayt kabul eder (gönderilen: <m>)`<br>HTTP `400` · `media_limit_exceeded` | Video dosyası modelin bayt sınırını aşıyor. | Bit hızını düşürün ya da videoyu kısaltın. |
| `istek gövdesi çok büyük (limit: <n> bayt)`<br>HTTP `413` · `payload_too_large` | İstek gövdesi geçidin boyut sınırını aşıyor (base64 kodlama yükü yaklaşık 4/3 oranında büyütür). | Gömülü medyayı küçültün ya da birden çok isteğe bölün. |
| `'<ad>' görsel kabul etmiyor`<br>HTTP `400` · `bad_request` | Görsel kabul etmeyen bir karar modeline görsel gönderildi. | Görselli karar için görsel destekli bir karar modeli seçin. |
| `görseller yaklaşık <n> token tutuyor, '<ad>' penceresi <c> token - çözünürlüğü düşürün`<br>HTTP `400` · `bad_request` | Görsellerin token karşılığı modelin bağlam penceresine sığmıyor. | Görsellerin uzun kenarını 1.024 piksele indirin ya da görsel sayısını azaltın. |
| `OCR görseli boyut sınırını aşıyor`<br>HTTP `400` · `bad_request` | OCR dosyası boyut sınırını aşıyor. | Dosyayı küçültün ya da sayfalara bölün. |
| `PDF en fazla <n> sayfa olabilir (<m> sayfa gönderildi)`<br>HTTP `400` · `bad_request` | PDF sayfa sınırından uzun. | PDF'i parçalara bölüp ayrı isteklerle gönderin. |
| `OCR görseli açılamadı / OCR girdisi geçerli base64 değil`<br>HTTP `400` · `bad_request` | Dosya bozuk ya da `data:` öneki/biçim yanlış. | Geçerli PNG, JPEG ya da PDF dosyasını doğru `data:` önekiyle gönderin. |
| `Yanıt başlığında X-Evren-Images-Dropped: <n>`<br>HTTP `200` | İstek başına görsel sınırı aşıldı; en eski görseller bir notla değiştirildi (istek reddedilmedi). | Konuşmadaki eski görselleri azaltın; ayrıntı `usage.evren.input_reductions` alanındadır. |

### Kredi, kota ve kapasite

| Ekranda görünen metin / kod | Olası neden | Çözüm |
| :--- | :--- | :--- |
| `Yetersiz kredi. Gerekli: <x>, Mevcut: <y>`<br>HTTP `402` · `insufficient_credits` | İsteğin tahmini tutarı kredi bakiyesini aşıyor. | Bakiye ekleyin ya da `max_tokens` değerini düşürün; kalan bakiye `error.evren.remaining_credits_cr` alanındadır. |
| `İstek limiti aşıldı. <n> saniye sonra tekrar deneyin.`<br>HTTP `429` · `rate_limit_exceeded` | Anahtarın dakikalık istek sınırı doldu. | `Retry-After` süresi kadar bekleyin; `X-RateLimit-*` başlıklarını izleyin. |
| `Dakikalık token limitiniz aşıldı.`<br>HTTP `429` · `token_rate_limit_exceeded` | Hesabın dakikalık token penceresi doldu. | `error.evren.resets_at` zamanına kadar bekleyin. |
| `Günlük token limitiniz aşıldı (tüm API anahtarlarınızın toplamı).`<br>HTTP `429` · `daily_token_limit_exceeded` | Tüm anahtarlarınızın paylaştığı günlük token kotası doldu. | `error.evren.resets_at` zamanında kota sıfırlanır; o zamana kadar bekleyin. |
| `Eşzamanlı istek sınırınız doldu, devam eden isteklerden biri tamamlanınca tekrar deneyin.`<br>HTTP `429` · `concurrency_limit_exceeded` | Hesabın tüm modellerdeki eşzamanlı istek sınırı doldu. | Paralel istek sayısını `error.evren.concurrency_limit` altına indirin; durumu `GET /v1/quota` ile izleyin. |
| `Model şu an yoğun; hesabınız bu modelde en fazla <n> eşzamanlı istek açabilir.`<br>HTTP `429` · `fair_share_limit_exceeded` | Model yoğunken hesabınızın o modeldeki eşzamanlı istek payı doldu. | Paralel istek sayısını hata metnindeki değerin altına indirin; devam eden bir istek bitince tekrar deneyin. |
| `Modeller şu an yoğun; yoğunlukta hesabınız tüm modellerde toplam en fazla <n> eşzamanlı istek açabilir.`<br>HTTP `429` · `fair_share_limit_exceeded` | Yoğunlukta hesabınızın tüm modellerdeki toplam eşzamanlı istek payı doldu. | Toplam paralel istek sayısını hata metnindeki değerin altına indirin. |
| `Model şu anda dolu, lütfen kısa bir süre sonra tekrar deneyin.`<br>HTTP `503` · `model_capacity_exhausted` | Model filosu geçici olarak dolu; kotanızdan bağımsızdır. | `Retry-After` süresi kadar bekleyin ya da model alanına `auto` yazın. |
| `'auto' şu anda tüm adaylarda dolu veya erişilemez, lütfen tekrar deneyin.`<br>HTTP `503` · `auto_pool_exhausted` | `auto` yönlendirmesinin tüm adayları dolu ya da erişilemez. | `Retry-After` sonrasında tekrar deneyin ya da `error.evren.alternative_models` içinden bir model seçin. |

### Akış, boş yanıt ve sunucu hataları

| Ekranda görünen metin / kod | Olası neden | Çözüm |
| :--- | :--- | :--- |
| `content boş, finish_reason: "length" (reasoning_budget_exhausted)`<br>HTTP `200` | `max_tokens` bütçesi düşünme aşamasında tükendi; yanıt metni üretilemedi. | `max_tokens` değerini en az 2048'e (önerilen 4096) çıkarın. |
| `Model bu istek için boş yanıt döndürdü, lütfen tekrar deneyin.`<br>HTTP `200` | Model içerik üretmeden bitirdi (web sohbet portalı). | Tekrar deneyin; sürerse çıktı tavanını artırın ya da başka bir model seçin. |
| `(terminated) / akış yarıda kesildi` | İstemci `: keep-alive` yorum satırlarını bozuk olay sanıyor ya da okuma zaman aşımı kısa. | SSE yorum satırlarını yok sayın ve okuma zaman aşımını en az 120 sn yapın. |
| `istek sonucu belirsiz - model isteği almış olabilir`<br>HTTP `503` · `execution_unknown` | İstek modele ulaşmış olabilir ama yanıt alınamadı. | Aynı `Idempotency-Key` ile otomatik yeniden denemeyin; durumu `GET /v1/requests/{id}` ile sorgulayın. |
| `Servis şu an yoğun, birkaç saniye sonra tekrar deneyin.`<br>HTTP `503` · `service_busy` | Geçici sunucu yoğunluğu. | `Retry-After` süresi kadar bekleyip tekrar deneyin. |
| `İşlem yarıda kesildi, lütfen tekrar deneyin.`<br>HTTP `503` · `query_canceled` | İşlem sunucu tarafında iptal edildi. | İsteği tekrar gönderin. |
| `Beklenmeyen bir hata oluştu.`<br>HTTP `500` · `internal_error` | Beklenmeyen sunucu hatası. | `X-Request-Id` değeriyle Sorun Panosu'nda kayıt açın. |

`<ad>`, `<n>` gibi alanlar istekteki gerçek değerle dolar. Metin platform hata kataloğunda özelleştirilebilir; kodunuzda kararı her zaman `error.code` ile verin. 429 ve bazı 503 yanıtlarında `Retry-After` başlığı döner, bu süre kadar bekleyin.
