# عبد الباسط عبد الصمد — المصحف المجوّد، آية آية

نسختان من نفس القطع: 128kbps (نسخ مباشر من المصدر) و64kbps (ترميز من نفس الحدود).
الحدود محسوبة على 24 ملّي ثانية (1152 عيّنة عند 48 كيلوهرتز)، فالملفات في النسختين بنفس الإطارات ونفس المقاطع.

## الإطارات
النسختان متطابقتان في المدد والإطارات: مجموع الفاتحة 4053 إطاراً في النسختين، وهو نفسه مجموع المصدر
بالضبط (97.272 ثانية). لم يبق أي فرق بين النسختين. (كان في نسخة 128k إطار زائد في كل ملف من إزاحة
`-c copy`، وقد صُحّح بإزاحة نصف إطار في الرأس وطرح إطار من المدة.)

## السور المنشورة

| السورة | الملفات | المدى | حالة |
| --- | --- | --- | --- |
| الفاتحة (001) | 7 | 1:1 - 1:7 كاملة | مكتملة |
| البقرة (002) | — | 2:1 - 2:286 | قيد العمل |

## سجل الدفع — الفاتحة (إعادة قطع)
| النسخة | tip | ملاحظة |
| --- | --- | --- |
| 128k | c09962dc9bbe0ce9352d4574bab759494a88c07b | سبعة ملفات فقط تغيّرت، الفرق عن d774187a8673 |
| 64k | 663613cf2e828a08487f13fcf5e6778d3d08dcb0 | سبعة ملفات فقط تغيّرت، الفرق عن 958ebcd3124a |
المدد (النسختان): 001001 19.416 · 001002 10.224 · 001003 9.720 · 001004 9.240 · 001005 12.528 · 001006 12.576 · 001007 24.696 · المجموع 98.400 ثانية = 4100 إطاراً في النسختين.
القطع: كل ملف يبدأ على مطلع آيته، ومدخل الصوت 0.04 إلى 0.08 ثانية، والصمت كله في ذيل الملف السابق. 001001 يبدأ عند 0.648 ثانية على مطلع الاستعاذة.

## تحذير عن فحص المدخل (leadcheck)
الفحص يقيس على الملف المكتوب نفسه، لا على قائمة الحدود. تحذير من واقع التجربة: النسخة الأولى منه أعطت 0.00 ثانية لكل ملف، وهذا أسوأ من غياب الفحص لأنه يبدو نجاحاً. سببه أمران: `-t` كخيار إدخال يقطع النافذة فيقرأ ربعها فقط، ونافذة ثانيتين لا تحوي إلا ضجيج الغرفة فيصير ذروة الملف هي أرضية الضجيج. الصواب: `-i` أولاً ثم `-t`، ونافذة أربع ثوانٍ، واشتراط خمس إطارات متتالية داخل 20 ديسيبل من الذروة. القاعدة: قس على المخرجات وافشل بصوت عالٍ.

## الفاتحة
سبعة ملفات. 001001 هو الوحيد الذي يحمل صيغة: استعاذة ثم بسملة كالآية الأولى، ولذلك هو الأطول (17.448 ثانية).
لا يوجد ملف 000 للفاتحة. الملفات 001002 إلى 001007 بلا أي صيغة.

المدد (النسختان): 001001 17.424 · 001002 11.424 · 001003 9.288 · 001004 9.144 · 001005 12.528 · 001006 12.024 · 001007 25.440 · المجموع 97.272 ثانية = 4053 إطاراً

001007 أطول من الآيات الست الأخرى لأن القطع عند مطلع بسملة البقرة (97.1 ثانية)، فصمت ختام الفاتحة باقٍ داخل السورة ولم يُحذف شيء.

## ما لم يُدرج
صدق الله العظيم لا يُدرج في أي ملف إلا في آخر آية من الناس.
البسملة لا تُدرج إلا في ملف 000 في رأس كل سورة، والفاتحة لا ملف 000 لها.

---

# فقرة 92 — عبد الباسط عبد الصمد، المصحف المجود (radio)

Source: misrquran.gov.eg, pioneerId 3c0fa7ff-f84f-4198-9c27-50a7677a7075, recitationId 2, ref 11149324.
Master: 2385.456 s, MP3 128 kbps, 48000 Hz, stereo.
Range: سورة ق من الآية 38 حتى سورة الطور الآية 49 (117 ayat).

## Files

Count: 119 = 117 ayah files + 051000 + 052000. Both editions carry the same names.
Editions: 128 kbps is a stream copy on the 24 ms frame grid; 64 kbps is encoded from the 128 kbps files.
Decoded sample count: 119 of 119 pairs equal.

## Coverage

91.6 percent (683 of 746 canon words matched at word level, VAD off, local whisper small int8). Above the 70 percent tripwire, so no hand anchoring.

## Removed, with spans

- استعاذة 0.000-6.000
- بسملة 9.000-15.000 (mid-surah فقرة head, so no 000 file at the head)
- صدق الله العظيم 2378.000-2385.456

## Seams

116 ayah boundaries plus the two 000 insertions. Labels: {'pause': 115, 'short_pause': 3, 'wasl': 0}. Strictly increasing. Minimum file 4.74 s.
Boundary rule (owner ruling, 03:57, replacing the midpoint and middle-third rules): every non-wasl file opens with 1.000 s of silence. The boundary is the next ayah first speech frame minus 1.000 s, which lies inside the measured pause whenever the pause is 1 s or longer. Where the pause is shorter than 1 s the boundary is the pause midpoint and the seam is labelled short_pause with its measured length. Wasl seams keep the read word boundary. Onset detector: master threshold 0.03 held fixed, 100 ms of sustain, scan bounded to the measured pause plus 0.30 s. Anchors kept at a median 8.4 dB below the ayah speech median, minimum 12.0 dB, so none of them is a breath.
Wasl seams: none. The six wasl labels carried over from the first map (51:8|51:9, 51:54|51:55, 51:59|51:60, 52:1|52:2, 52:2|52:3, 52:9|52:10) were re-derived with a bidirectional 25 s pause search. Every one of them sat inside or at the end of a real pause: 3.23, 2.10, 2.44, 1.54, 2.72 and 3.53 s. All six are now pause seams with 1.000 s heads, at 329.59, 1245.61, 1340.85, 1375.34, 1384.04 and 1455.78. The old labels came from a forward-only 3 s scan, which is exactly the failure the owner described.
Short pauses: 51:2|51:3 0.14 s, 51:3|51:4 0.44 s, 52:3|52:4 0.15 s - placed at the pause midpoint, length reported, not promoted.

Prelude check: the first file 050038 starts at 15.00, equal to the prelude end in the map (استعاذة 0-6, بسملة 9-15). Its head measures 5.79 s, the gap left by the removed prelude, and is the one file exempt from the 1.000 s shape.

## Gates on the written files

- Duration against boundary delta: 119 of 119 within 0.05 s (two frames).
- Head silence on the written files (master threshold 0.03 held fixed), 118 files below the head file: min 0.04, median 1.00, max 1.02 s. 112 of the 118 measure 1.00 to 1.02. The exceptions: 051000 0.83, 052000 0.84, 051056 0.93, plus the three short_pause files at 0.04-0.08 by design. The three are the only seams where the written file head reads under 1.00, which means the file head measurement caught a frame above 0.03 that the onset detector rejected for want of 100 ms of sustain; the boundary itself is 1.000 s before the sustained onset.
- Sample count 128k vs 64k: 0 mismatches.

## Defects found by read, and fixed

1. 51:50|51:51 was placed at 1158.08, inside the ayah first word: the read gives ولا at 1157.82. Under the 1.000 s rule the boundary now sits at 1157.37, one second before the ayah first speech frame.
2. A boundary at 242.92 was labelled 50:45|51:1 but sat inside the 051000 basmala, which would have split the basmala across two ayah files and put basmala at the head of 051001. 051000 is now 242.31-254.26 and 051001 starts at 254.26.
3. The boundary at 51:60|52:1, 1371.14, is really 052000|052001. 051060 now ends at 1360.56 where 052000 begins, and 052001 starts at 1370.60.

## Open items

- The wasl test is a threshold on the gap between the left ayah last speech frame and the right first speech frame, so it cannot separate a true wasl from a sub-threshold pause. The 6 wasl seams are labelled with their reads recorded: 3 verified on both sides, 2 with the right-side opening word only.

---

## فقرة 93 — النجم 1 حتى القمر 55 (117 آية)

المصدر: misrquran.gov.eg، pioneerId 3c0fa7ff-f84f-4198-9c27-50a7677a7075، recitationId 2، ref 11149366. المدة 2161.536 ثانية.
الملفات: 119 = 117 آية + 053000 + 054000. النسختان بنفس الأسماء.

الحدود: كل ملف يبدأ ثانية واحدة كاملة قبل أول إطار كلام لآيته. بقية الوقفة تبقى ذيلاً في الملف السابق. 118 وصلة: 118 pause، 0 short_pause، 0 wasl.
الاستثناءات المسماة:
- 053001: البداية 17.77، ضُبطت من قياس المدخل على الملف المكتوب (كان 18.68 على زمن الكلمة من التفريغ).
- 053054: البداية 971.10، كذلك من قياس المدخل (كانت 969.99 على قراءة الوقفة).
- 054036: 1804.12، وقفتان متجاورتان افترقتهما إطارة واحدة، فالوقفة الحقيقية 1801.36-1805.12.
- 053000: بسملة النجم وحدها 7.32-18.68؛ الاستعاذة مستبعدة 0.000-6.000.
- 054000: بسملة القمر وحدها 1098.04-1109.18.
- صدق الله العظيم مستبعدة 2153.96-2161.53، والملف الأخير 054055 ينتهي على مقتدر.

المداخل على الملفات المكتوبة (عتبة 0.03 ثابتة): أدنى 0.93، وسيط 1.00، أقصى 1.03 ثانية.
المدد مقابل فرق الحدود: 119 من 119 داخل 0.05 ثانية. عدد العينات بين النسختين: 0 اختلاف.
الإطارات: مجموع الملفات 103475353 عينة مقابل مدى 103402080، أي 0.54 إطار لكل وصلة من محاذاة -c copy، وهو نفسه في النسختين.
القراءات: 119 ملفاً قُرئت كاملة، الفتح والإغلاق يطابقان آياتها. لا وصلة تحت الثانية في هذه الفقرة.

سجل الدفع — فقرة 93: الأصل c57da16513d83bc8f6a1cb236ebe4bd463b2583d، والرأس c57da16513d83bc8f6a1cb236ebe4bd463b2583d، في النسختين (128k: aef899ab22acae9c0ded1eca54e14ceff499d7e0 · 64k: c57da16513d83bc8f6a1cb236ebe4bd463b2583d).

إصلاح فقرة 92 — اختبار الوصلات تحت الثانية: 051003 كانت 271.83 (مدخل 0.16) فأُعيدت إلى 270.15 (مدخل 1.01)، و052004 كانت 1396.85 (مدخل 0.15) فأُعيدت إلى 1394.38 (مدخل 1.01). كلتاهما وقفتان حقيقيتان 3.05 و2.87 ثانية، لا وقفتان قصيرتان. 051004 تبقى قصيرة مؤكدة: وقفة 0.2 ثانية، مدخل 0.20، والقراءة تُظهر فالمقسمات على رأس الملف. الملفات المُعاد قطعها: 051002 051003 052003 052004.
