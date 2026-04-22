# Phase 5 — B2 Qualitative Examples (Full Tables)

**Hero model:** XLM-R AutoLoss  
**Total tables:** 42  (14 teams × 3 categories)  
**Display window:** ±5 words around featured switch  

**Legend:**

- `true_sw` = ground-truth label (1 = switch, 0 = no switch, — = OTHER)
- `pred_sw` = model prediction
- `match` = ✓ if true_sw == pred_sw, ✗ otherwise, — for OTHER

---

## Success

### Arabic — Success (row 27, sentence length: 14 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 0 | أنا | 0 | 0 | ✓ |  |
| 1 | فعلا | 0 | 0 | ✓ |  |
| 2 | ما | 0 | 0 | ✓ |  |
| 3 | حبيت | 0 | 0 | ✓ |  |
| 4 | فيلم | 1 | 1 | ✓ | ← featured TP |
| 5 | Anyone | 0 | 1 | ✗ | (other false alarm) |
| 6 | but | 1 | 1 | ✓ | (other correct switch) |
| 7 | You، | 1 | 0 | ✗ | (other missed switch) |
| 8 | it | 0 | 0 | ✓ |  |
| 9 | felt | 0 | 0 | ✓ |  |

### Cantonese — Success (row 41, sentence length: 28 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 6 | ， | — | — | — |  |
| 7 | 真 | 0 | 0 | ✓ |  |
| 8 | 係 | 0 | 0 | ✓ |  |
| 9 | 好多 | 0 | 1 | ✗ | (other false alarm) |
| 10 | 嘢 | 0 | 1 | ✗ | (other false alarm) |
| 11 | 學 | 1 | 1 | ✓ | ← featured TP |
| 12 | 。 | — | — | — |  |
| 13 | Those | 0 | 0 | ✓ |  |
| 14 | days | 0 | 0 | ✓ |  |
| 15 | were | 0 | 0 | ✓ |  |
| 16 | full | 0 | 0 | ✓ |  |

### Chinese — Success (row 11, sentence length: 14 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 3 | 会 | 0 | 0 | ✓ |  |
| 4 | 接到 | 0 | 0 | ✓ |  |
| 5 | 更 | 0 | 0 | ✓ |  |
| 6 | 多 | 0 | 0 | ✓ |  |
| 7 | 的 | 0 | 1 | ✗ | (other false alarm) |
| 8 | 骚扰电话 | 1 | 1 | ✓ | ← featured TP |
| 9 | ， | — | — | — |  |
| 10 | oh | 0 | 0 | ✓ |  |
| 11 | my | 0 | 0 | ✓ |  |
| 12 | god | — | — | — |  |
| 13 | ! | — | — | — |  |

### French — Success (row 15, sentence length: 25 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 5 | nouvelle | 0 | 0 | ✓ |  |
| 6 | campagne | 0 | 0 | ✓ |  |
| 7 | de | 0 | 1 | ✗ | (other false alarm) |
| 8 | vaccination | 0 | 1 | ✗ | (other false alarm) |
| 9 | cet | 0 | 0 | ✓ |  |
| 10 | été. | 1 | 1 | ✓ | ← featured TP |
| 11 | I | 0 | 0 | ✓ |  |
| 12 | think | 0 | 0 | ✓ |  |
| 13 | it's | 0 | 0 | ✓ |  |
| 14 | important | 0 | 0 | ✓ |  |
| 15 | to | 0 | 0 | ✓ |  |

### German — Success (row 85, sentence length: 18 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 2 | Heimatland | 0 | 0 | ✓ |  |
| 3 | werde | 0 | 0 | ✓ |  |
| 4 | ich | 0 | 0 | ✓ |  |
| 5 | neue | 0 | 0 | ✓ |  |
| 6 | Erfahrungen | 0 | 0 | ✓ |  |
| 7 | sammeln. | 1 | 1 | ✓ | ← featured TP |
| 8 | I | 0 | 0 | ✓ |  |
| 9 | hope | 0 | 0 | ✓ |  |
| 10 | I | 0 | 0 | ✓ |  |
| 11 | can | 0 | 0 | ✓ |  |
| 12 | bring | 0 | 0 | ✓ |  |

### Hindi — Success (row 5, sentence length: 26 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 6 | glide | 1 | 1 | ✓ | (other correct switch) |
| 7 | करने | 0 | 0 | ✓ |  |
| 8 | की | 0 | 0 | ✓ |  |
| 9 | कहानी | 0 | 0 | ✓ |  |
| 10 | बताती | 0 | 1 | ✗ | (other false alarm) |
| 11 | थीं। | 1 | 1 | ✓ | ← featured TP |
| 12 | The | 0 | 0 | ✓ |  |
| 13 | scientists | 0 | 0 | ✓ |  |
| 14 | were | 0 | 0 | ✓ |  |
| 15 | truly | 0 | 0 | ✓ |  |
| 16 | amazed | 0 | 0 | ✓ |  |

### Italian — Success (row 182, sentence length: 15 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 3 | le | 0 | 0 | ✓ |  |
| 4 | notizie | 0 | 0 | ✓ |  |
| 5 | sulla | 0 | 0 | ✓ |  |
| 6 | tecnologia | 0 | 1 | ✗ | (other false alarm) |
| 7 | più | 0 | 0 | ✓ |  |
| 8 | recente, | 1 | 1 | ✓ | ← featured TP |
| 9 | especially | 0 | 0 | ✓ |  |
| 10 | the | 0 | 0 | ✓ |  |
| 11 | ones | 0 | 1 | ✗ | (other false alarm) |
| 12 | about | 1 | 1 | ✓ | (other correct switch) |
| 13 | artificial | 1 | 1 | ✓ | (other correct switch) |

### Japanese — Success (row 25, sentence length: 17 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 7 | 、 | — | — | — |  |
| 8 | 頭痛 | 0 | 0 | ✓ |  |
| 9 | が | 0 | 0 | ✓ |  |
| 10 | 心配 | 0 | 0 | ✓ |  |
| 11 | だ | 0 | 1 | ✗ | (other false alarm) |
| 12 | よ | 1 | 1 | ✓ | ← featured TP |
| 13 | 、 | — | — | — |  |
| 14 | you | 0 | 0 | ✓ |  |
| 15 | know | — | — | — |  |
| 16 | ? | — | — | — |  |

### Korean — Success (row 0, sentence length: 17 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 2 | 여름에 | 0 | 1 | ✗ | (other false alarm) |
| 3 | 맘마미아가 | 0 | 0 | ✓ |  |
| 4 | 뉴욕으로 | 0 | 0 | ✓ |  |
| 5 | 돌아올 | 0 | 1 | ✗ | (other false alarm) |
| 6 | 거라고 | 0 | 1 | ✗ | (other false alarm) |
| 7 | 들었다. | 1 | 1 | ✓ | ← featured TP |
| 8 | The | 0 | 0 | ✓ |  |
| 9 | city | 0 | 0 | ✓ |  |
| 10 | will | 0 | 0 | ✓ |  |
| 11 | come | 0 | 0 | ✓ |  |
| 12 | alive | 0 | 0 | ✓ |  |

### Malay — Success (row 8, sentence length: 28 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 0 | Syarikat | 0 | 1 | ✗ | (other false alarm) |
| 1 | Taiwan | 1 | 1 | ✓ | (other correct switch) |
| 2 | Semiconductor | 0 | 1 | ✗ | (other false alarm) |
| 3 | Manufacturing | 1 | 1 | ✓ | ← featured TP |
| 4 | telah | 0 | 0 | ✓ |  |
| 5 | memutuskan | 0 | 0 | ✓ |  |
| 6 | hubungan | 0 | 0 | ✓ |  |
| 7 | dengan | 0 | 1 | ✗ | (other false alarm) |
| 8 | syarikat | 0 | 1 | ✗ | (other false alarm) |

### Philippines — Success (row 4, sentence length: 21 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 2 | mga | 0 | 1 | ✗ | (other false alarm) |
| 3 | kabataan | 0 | 0 | ✓ |  |
| 4 | ngayon | 0 | 0 | ✓ |  |
| 5 | ang | 0 | 0 | ✓ |  |
| 6 | interesado | 0 | 0 | ✓ |  |
| 7 | sa | 1 | 1 | ✓ | ← featured TP |
| 8 | cricket, | 0 | 1 | ✗ | (other false alarm) |
| 9 | especially | 1 | 1 | ✓ | (other correct switch) |
| 10 | dahil | 0 | 1 | ✗ | (other false alarm) |
| 11 | sa | 0 | 1 | ✗ | (other false alarm) |
| 12 | U19 | 1 | 1 | ✓ | (other correct switch) |

### Russian — Success (row 18, sentence length: 17 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 4 | подводное | 0 | 0 | ✓ |  |
| 5 | существо, | 0 | 1 | ✗ | (other false alarm) |
| 6 | которое | 0 | 0 | ✓ |  |
| 7 | когда-либо | 0 | 0 | ✓ |  |
| 8 | видели, | 0 | 0 | ✓ |  |
| 9 | и | 1 | 1 | ✓ | ← featured TP |
| 10 | scientists | 0 | 1 | ✗ | (other false alarm) |
| 11 | say | 1 | 0 | ✗ | (other missed switch) |
| 12 | оно | 0 | 0 | ✓ |  |
| 13 | живет | 0 | 0 | ✓ |  |
| 14 | с | 0 | 0 | ✓ |  |

### Spanish — Success (row 6, sentence length: 25 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 0 | El | 1 | 0 | ✗ | (other missed switch) |
| 1 | ranking | 1 | 1 | ✓ | (other correct switch) |
| 2 | del | 0 | 1 | ✗ | (other false alarm) |
| 3 | AP | 1 | 1 | ✓ | ← featured TP |
| 4 | Top | 1 | 1 | ✓ | (other correct switch) |
| 5 | 25 | — | — | — |  |
| 6 | siempre | 0 | 1 | ✗ | (other false alarm) |
| 7 | trae | 0 | 0 | ✓ |  |
| 8 | sorpresas | 0 | 1 | ✗ | (other false alarm) |

### Vietnamese — Success (row 64, sentence length: 25 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 7 | đối | 0 | 0 | ✓ |  |
| 8 | với | 0 | 0 | ✓ |  |
| 9 | mình | 0 | 1 | ✗ | (other false alarm) |
| 10 | trong | 0 | 0 | ✓ |  |
| 11 | tương | 0 | 0 | ✓ |  |
| 12 | lai. | 1 | 1 | ✓ | ← featured TP |
| 13 | I | 0 | 0 | ✓ |  |
| 14 | think | 0 | 0 | ✓ |  |
| 15 | maintaining | 0 | 0 | ✓ |  |
| 16 | a | 0 | 0 | ✓ |  |
| 17 | balanced | 0 | 0 | ✓ |  |

---

## False Alarm

### Arabic — False Alarm (row 27, sentence length: 14 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 0 | أنا | 0 | 0 | ✓ |  |
| 1 | فعلا | 0 | 0 | ✓ |  |
| 2 | ما | 0 | 0 | ✓ |  |
| 3 | حبيت | 0 | 0 | ✓ |  |
| 4 | فيلم | 1 | 1 | ✓ | (other correct switch) |
| 5 | Anyone | 0 | 1 | ✗ | ← featured FP (false alarm) |
| 6 | but | 1 | 1 | ✓ | (other correct switch) |
| 7 | You، | 1 | 0 | ✗ | (other missed switch) |
| 8 | it | 0 | 0 | ✓ |  |
| 9 | felt | 0 | 0 | ✓ |  |
| 10 | so | 0 | 0 | ✓ |  |

### Cantonese — False Alarm (row 41, sentence length: 28 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 4 | 陣 | 0 | 0 | ✓ |  |
| 5 | 時 | 0 | 0 | ✓ |  |
| 6 | ， | — | — | — |  |
| 7 | 真 | 0 | 0 | ✓ |  |
| 8 | 係 | 0 | 0 | ✓ |  |
| 9 | 好多 | 0 | 1 | ✗ | ← featured FP (false alarm) |
| 10 | 嘢 | 0 | 1 | ✗ | (other false alarm) |
| 11 | 學 | 1 | 1 | ✓ | (other correct switch) |
| 12 | 。 | — | — | — |  |
| 13 | Those | 0 | 0 | ✓ |  |
| 14 | days | 0 | 0 | ✓ |  |

### Chinese — False Alarm (row 11, sentence length: 14 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 2 | 可能 | 0 | 0 | ✓ |  |
| 3 | 会 | 0 | 0 | ✓ |  |
| 4 | 接到 | 0 | 0 | ✓ |  |
| 5 | 更 | 0 | 0 | ✓ |  |
| 6 | 多 | 0 | 0 | ✓ |  |
| 7 | 的 | 0 | 1 | ✗ | ← featured FP (false alarm) |
| 8 | 骚扰电话 | 1 | 1 | ✓ | (other correct switch) |
| 9 | ， | — | — | — |  |
| 10 | oh | 0 | 0 | ✓ |  |
| 11 | my | 0 | 0 | ✓ |  |
| 12 | god | — | — | — |  |

### French — False Alarm (row 15, sentence length: 25 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 2 | participer | 0 | 0 | ✓ |  |
| 3 | à | 0 | 0 | ✓ |  |
| 4 | la | 0 | 0 | ✓ |  |
| 5 | nouvelle | 0 | 0 | ✓ |  |
| 6 | campagne | 0 | 0 | ✓ |  |
| 7 | de | 0 | 1 | ✗ | ← featured FP (false alarm) |
| 8 | vaccination | 0 | 1 | ✗ | (other false alarm) |
| 9 | cet | 0 | 0 | ✓ |  |
| 10 | été. | 1 | 1 | ✓ | (other correct switch) |
| 11 | I | 0 | 0 | ✓ |  |
| 12 | think | 0 | 0 | ✓ |  |

### German — False Alarm (row 100, sentence length: 18 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 1 | findet | 0 | 0 | ✓ |  |
| 2 | die | 0 | 0 | ✓ |  |
| 3 | technischen | 0 | 0 | ✓ |  |
| 4 | Probleme | 0 | 0 | ✓ |  |
| 5 | beim | 0 | 0 | ✓ |  |
| 6 | E-Examen | 0 | 1 | ✗ | ← featured FP (false alarm) |
| 7 | wirklich | 0 | 0 | ✓ |  |
| 8 | ärgerlich, | 1 | 1 | ✓ | (other correct switch) |
| 9 | especially | 0 | 1 | ✗ | (other false alarm) |
| 10 | because | 0 | 0 | ✓ |  |
| 11 | it | 0 | 0 | ✓ |  |

### Hindi — False Alarm (row 5, sentence length: 26 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 5 | की | 1 | 1 | ✓ | (other correct switch) |
| 6 | glide | 1 | 1 | ✓ | (other correct switch) |
| 7 | करने | 0 | 0 | ✓ |  |
| 8 | की | 0 | 0 | ✓ |  |
| 9 | कहानी | 0 | 0 | ✓ |  |
| 10 | बताती | 0 | 1 | ✗ | ← featured FP (false alarm) |
| 11 | थीं। | 1 | 1 | ✓ | (other correct switch) |
| 12 | The | 0 | 0 | ✓ |  |
| 13 | scientists | 0 | 0 | ✓ |  |
| 14 | were | 0 | 0 | ✓ |  |
| 15 | truly | 0 | 0 | ✓ |  |

### Italian — False Alarm (row 182, sentence length: 15 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 1 | leggerà | 0 | 0 | ✓ |  |
| 2 | tutte | 0 | 0 | ✓ |  |
| 3 | le | 0 | 0 | ✓ |  |
| 4 | notizie | 0 | 0 | ✓ |  |
| 5 | sulla | 0 | 0 | ✓ |  |
| 6 | tecnologia | 0 | 1 | ✗ | ← featured FP (false alarm) |
| 7 | più | 0 | 0 | ✓ |  |
| 8 | recente, | 1 | 1 | ✓ | (other correct switch) |
| 9 | especially | 0 | 0 | ✓ |  |
| 10 | the | 0 | 0 | ✓ |  |
| 11 | ones | 0 | 1 | ✗ | (other false alarm) |

### Japanese — False Alarm (row 25, sentence length: 17 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 0 | 明日 | 0 | 0 | ✓ |  |
| 1 | は | 0 | 0 | ✓ |  |
| 2 | 天気 | 0 | 0 | ✓ |  |
| 3 | が | 0 | 0 | ✓ |  |
| 4 | 崩れ | 0 | 0 | ✓ |  |
| 5 | そう | 0 | 1 | ✗ | ← featured FP (false alarm) |
| 6 | で | 0 | 1 | ✗ | (other false alarm) |
| 7 | 、 | — | — | — |  |
| 8 | 頭痛 | 0 | 0 | ✓ |  |
| 9 | が | 0 | 0 | ✓ |  |
| 10 | 心配 | 0 | 0 | ✓ |  |

### Korean — False Alarm (row 0, sentence length: 17 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 0 | 그는 | 0 | 0 | ✓ |  |
| 1 | 이번 | 0 | 0 | ✓ |  |
| 2 | 여름에 | 0 | 1 | ✗ | ← featured FP (false alarm) |
| 3 | 맘마미아가 | 0 | 0 | ✓ |  |
| 4 | 뉴욕으로 | 0 | 0 | ✓ |  |
| 5 | 돌아올 | 0 | 1 | ✗ | (other false alarm) |
| 6 | 거라고 | 0 | 1 | ✗ | (other false alarm) |
| 7 | 들었다. | 1 | 1 | ✓ | (other correct switch) |

### Malay — False Alarm (row 8, sentence length: 28 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 0 | Syarikat | 0 | 1 | ✗ | (other false alarm) |
| 1 | Taiwan | 1 | 1 | ✓ | (other correct switch) |
| 2 | Semiconductor | 0 | 1 | ✗ | ← featured FP (false alarm) |
| 3 | Manufacturing | 1 | 1 | ✓ | (other correct switch) |
| 4 | telah | 0 | 0 | ✓ |  |
| 5 | memutuskan | 0 | 0 | ✓ |  |
| 6 | hubungan | 0 | 0 | ✓ |  |
| 7 | dengan | 0 | 1 | ✗ | (other false alarm) |

### Philippines — False Alarm (row 4, sentence length: 21 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 0 | Marami | 0 | 0 | ✓ |  |
| 1 | sa | 0 | 1 | ✗ | (other false alarm) |
| 2 | mga | 0 | 1 | ✗ | ← featured FP (false alarm) |
| 3 | kabataan | 0 | 0 | ✓ |  |
| 4 | ngayon | 0 | 0 | ✓ |  |
| 5 | ang | 0 | 0 | ✓ |  |
| 6 | interesado | 0 | 0 | ✓ |  |
| 7 | sa | 1 | 1 | ✓ | (other correct switch) |

### Russian — False Alarm (row 18, sentence length: 17 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 0 | Это | 0 | 0 | ✓ |  |
| 1 | самое | 0 | 0 | ✓ |  |
| 2 | большое | 0 | 0 | ✓ |  |
| 3 | живое | 0 | 0 | ✓ |  |
| 4 | подводное | 0 | 0 | ✓ |  |
| 5 | существо, | 0 | 1 | ✗ | ← featured FP (false alarm) |
| 6 | которое | 0 | 0 | ✓ |  |
| 7 | когда-либо | 0 | 0 | ✓ |  |
| 8 | видели, | 0 | 0 | ✓ |  |
| 9 | и | 1 | 1 | ✓ | (other correct switch) |
| 10 | scientists | 0 | 1 | ✗ | (other false alarm) |

### Spanish — False Alarm (row 6, sentence length: 25 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 0 | El | 1 | 0 | ✗ | (other missed switch) |
| 1 | ranking | 1 | 1 | ✓ | (other correct switch) |
| 2 | del | 0 | 1 | ✗ | ← featured FP (false alarm) |
| 3 | AP | 1 | 1 | ✓ | (other correct switch) |
| 4 | Top | 1 | 1 | ✓ | (other correct switch) |
| 5 | 25 | — | — | — |  |
| 6 | siempre | 0 | 1 | ✗ | (other false alarm) |
| 7 | trae | 0 | 0 | ✓ |  |

### Vietnamese — False Alarm (row 64, sentence length: 25 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 1 | khỏe | 0 | 0 | ✓ |  |
| 2 | là | 0 | 0 | ✓ |  |
| 3 | điều | 0 | 0 | ✓ |  |
| 4 | quan | 0 | 0 | ✓ |  |
| 5 | trọng | 0 | 0 | ✓ |  |
| 6 | nhất | 0 | 1 | ✗ | ← featured FP (false alarm) |
| 7 | đối | 0 | 0 | ✓ |  |
| 8 | với | 0 | 0 | ✓ |  |
| 9 | mình | 0 | 1 | ✗ | (other false alarm) |
| 10 | trong | 0 | 0 | ✓ |  |
| 11 | tương | 0 | 0 | ✓ |  |

---

## Missed Switch

### Arabic — Missed Switch (row 67, sentence length: 12 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 0 | عندما | 0 | 0 | ✓ |  |
| 1 | تستيقظ | 0 | 0 | ✓ |  |
| 2 | تيتانا | 0 | 0 | ✓ |  |
| 3 | من | 0 | 0 | ✓ |  |
| 4 | الغيبوبة، | 1 | 0 | ✗ | ← featured FN (missed) |
| 5 | she | 0 | 0 | ✓ |  |
| 6 | will | 0 | 0 | ✓ |  |
| 7 | face | 0 | 0 | ✓ |  |
| 8 | a | 0 | 0 | ✓ |  |
| 9 | challenging | 0 | 0 | ✓ |  |

### Cantonese — Missed Switch (row 86, sentence length: 18 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 0 | 今朝 | 0 | 0 | ✓ |  |
| 1 | 我 | 0 | 0 | ✓ |  |
| 2 | 喺 | 1 | 0 | ✗ | ← featured FN (missed) |
| 3 | news | 1 | 1 | ✓ | (other correct switch) |
| 4 | 睇 | 0 | 0 | ✓ |  |
| 5 | 到 | 0 | 0 | ✓ |  |
| 6 | 一單 | 0 | 0 | ✓ |  |
| 7 | 意外 | 0 | 1 | ✗ | (other false alarm) |

### Chinese — Missed Switch (row 310, sentence length: 10 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 0 | 以色列 | 0 | 0 | ✓ |  |
| 1 | 袭击 | 0 | 0 | ✓ |  |
| 2 | 贝鲁特 | 0 | 0 | ✓ |  |
| 3 | 居民区 | 1 | 0 | ✗ | ← featured FN (missed) |
| 4 | , | — | — | — |  |
| 5 | causing | 0 | 0 | ✓ |  |
| 6 | panic | 0 | 0 | ✓ |  |
| 7 | among | 0 | 0 | ✓ |  |
| 8 | locals | — | — | — |  |

### French — Missed Switch (row 127, sentence length: 18 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 0 | Le | 0 | 0 | ✓ |  |
| 1 | Barça | 0 | 0 | ✓ |  |
| 2 | va | 0 | 0 | ✓ |  |
| 3 | probablement | 1 | 0 | ✗ | ← featured FN (missed) |
| 4 | dominer | 1 | 0 | ✗ | (other missed switch) |
| 5 | le | 1 | 0 | ✗ | (other missed switch) |
| 6 | match, | 0 | 1 | ✗ | (other false alarm) |
| 7 | especially | 0 | 0 | ✓ |  |
| 8 | since | 0 | 1 | ✗ | (other false alarm) |

### German — Missed Switch (row 100, sentence length: 18 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 11 | it | 0 | 0 | ✓ |  |
| 12 | was | 0 | 1 | ✗ | (other false alarm) |
| 13 | supposed | 0 | 0 | ✓ |  |
| 14 | to | 0 | 0 | ✓ |  |
| 15 | make | 0 | 0 | ✓ |  |
| 16 | things | 1 | 0 | ✗ | ← featured FN (missed) |
| 17 | easier. | — | — | — |  |

### Hindi — Missed Switch (row 5, sentence length: 26 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 0 | वो | 0 | 0 | ✓ |  |
| 1 | हमेशा | 0 | 0 | ✓ |  |
| 2 | जंगल | 0 | 0 | ✓ |  |
| 3 | में | 1 | 0 | ✗ | ← featured FN (missed) |
| 4 | salamanders | 1 | 1 | ✓ | (other correct switch) |
| 5 | की | 1 | 1 | ✓ | (other correct switch) |
| 6 | glide | 1 | 1 | ✓ | (other correct switch) |
| 7 | करने | 0 | 0 | ✓ |  |
| 8 | की | 0 | 0 | ✓ |  |

### Italian — Missed Switch (row 226, sentence length: 18 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 4 | nel | 0 | 0 | ✓ |  |
| 5 | 1961 | — | — | — |  |
| 6 | grazie | 0 | 0 | ✓ |  |
| 7 | a | 0 | 0 | ✓ |  |
| 8 | alcuni | 0 | 0 | ✓ |  |
| 9 | piloti. | 1 | 0 | ✗ | ← featured FN (missed) |
| 10 | It's | 0 | 0 | ✓ |  |
| 11 | fascinating | 0 | 0 | ✓ |  |
| 12 | how | 0 | 0 | ✓ |  |
| 13 | they | 0 | 0 | ✓ |  |
| 14 | focused | 0 | 0 | ✓ |  |

### Japanese — Missed Switch (row 949, sentence length: 16 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 7 | は | 0 | 0 | ✓ |  |
| 8 | 、 | — | — | — |  |
| 9 | 7 | — | — | — |  |
| 10 | 日間 | 0 | 0 | ✓ |  |
| 11 | もつ | 0 | 0 | ✓ |  |
| 12 | バッテリー | 1 | 0 | ✗ | ← featured FN (missed) |
| 13 | life | 1 | 1 | ✓ | (other correct switch) |
| 14 | です | — | — | — |  |
| 15 | 。 | — | — | — |  |

### Korean — Missed Switch (row 218, sentence length: 12 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 4 | 발생했다는 | 0 | 1 | ✗ | (other false alarm) |
| 5 | 소식을 | 0 | 0 | ✓ |  |
| 6 | 들었어요. | 0 | 1 | ✗ | (other false alarm) |
| 7 | 예방접종은 | 0 | 0 | ✓ |  |
| 8 | 정말 | 0 | 0 | ✓ |  |
| 9 | 중요한 | 1 | 0 | ✗ | ← featured FN (missed) |
| 10 | health | 1 | 1 | ✓ | (other correct switch) |
| 11 | measure입니다. | — | — | — |  |

### Malay — Missed Switch (row 174, sentence length: 21 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 3 | telah | 0 | 0 | ✓ |  |
| 4 | menunjukkan | 0 | 0 | ✓ |  |
| 5 | minat | 0 | 0 | ✓ |  |
| 6 | dalam | 0 | 0 | ✓ |  |
| 7 | pemain | 0 | 0 | ✓ |  |
| 8 | muda | 1 | 0 | ✗ | ← featured FN (missed) |
| 9 | Ajax, | 0 | 1 | ✗ | (other false alarm) |
| 10 | Jorrel | 0 | 1 | ✗ | (other false alarm) |
| 11 | Hato. | 0 | 1 | ✗ | (other false alarm) |
| 12 | It's | 0 | 0 | ✓ |  |
| 13 | exciting | 0 | 0 | ✓ |  |

### Philippines — Missed Switch (row 4, sentence length: 21 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 10 | dahil | 0 | 1 | ✗ | (other false alarm) |
| 11 | sa | 0 | 1 | ✗ | (other false alarm) |
| 12 | U19 | 1 | 1 | ✓ | (other correct switch) |
| 13 | Women’s | 0 | 1 | ✗ | (other false alarm) |
| 14 | T20 | 0 | 1 | ✗ | (other false alarm) |
| 15 | World | 1 | 0 | ✗ | ← featured FN (missed) |
| 16 | Cup | 0 | 1 | ✗ | (other false alarm) |
| 17 | na | 0 | 0 | ✓ |  |
| 18 | ginaganap | 0 | 0 | ✓ |  |
| 19 | sa | 0 | 1 | ✗ | (other false alarm) |
| 20 | Malaysia. | — | — | — |  |

### Russian — Missed Switch (row 18, sentence length: 17 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 6 | которое | 0 | 0 | ✓ |  |
| 7 | когда-либо | 0 | 0 | ✓ |  |
| 8 | видели, | 0 | 0 | ✓ |  |
| 9 | и | 1 | 1 | ✓ | (other correct switch) |
| 10 | scientists | 0 | 1 | ✗ | (other false alarm) |
| 11 | say | 1 | 0 | ✗ | ← featured FN (missed) |
| 12 | оно | 0 | 0 | ✓ |  |
| 13 | живет | 0 | 0 | ✓ |  |
| 14 | с | 0 | 0 | ✓ |  |
| 15 | времен | 0 | 0 | ✓ |  |
| 16 | Наполеона. | — | — | — |  |

### Spanish — Missed Switch (row 6, sentence length: 25 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 11 | The | 0 | 0 | ✓ |  |
| 12 | sudden | 0 | 0 | ✓ |  |
| 13 | drop | 0 | 0 | ✓ |  |
| 14 | of | 0 | 0 | ✓ |  |
| 15 | Ohio | 0 | 0 | ✓ |  |
| 16 | State, | 1 | 0 | ✗ | ← featured FN (missed) |
| 17 | Miami, | 1 | 1 | ✓ | (other correct switch) |
| 18 | and | 0 | 1 | ✗ | (other false alarm) |
| 19 | Clemson | 0 | 1 | ✗ | (other false alarm) |
| 20 | really | 0 | 0 | ✓ |  |
| 21 | shakes | 0 | 0 | ✓ |  |

### Vietnamese — Missed Switch (row 253, sentence length: 26 words)

| idx | token | true_sw | pred_sw | match | note |
|----:|:------|:-------:|:-------:|:-----:|:-----|
| 0 | Bà | 0 | 0 | ✓ |  |
| 1 | ấy | 0 | 0 | ✓ |  |
| 2 | đã | 0 | 0 | ✓ |  |
| 3 | đọc | 0 | 0 | ✓ |  |
| 4 | về | 1 | 0 | ✗ | ← featured FN (missed) |
| 5 | con | 1 | 1 | ✓ | (other correct switch) |
| 6 | cá | 0 | 1 | ✗ | (other false alarm) |
| 7 | mập | 0 | 0 | ✓ |  |
| 8 | xanh | 0 | 0 | ✓ |  |
| 9 | ở | 1 | 1 | ✓ | (other correct switch) |

---

