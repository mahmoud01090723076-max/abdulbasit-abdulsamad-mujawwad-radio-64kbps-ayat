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

## الإصدارات المنشورة (10 ديسمبر) — فقرات البقرة

| الفقرة | المدى | الملفات | 128k tip | 64k tip |
| --- | --- | --- | --- | --- |
| 1 (البقرة) | 2:1 - 2:53 وملف 002000 للبسملة | 54 | 586064e7 | 63a3e8b0 |
| 2 | 2:54 - 2:91 | 38 | eeb20b09 | 2bcd375e |
| 6 | 2:215 - 2:245 | 31 | 4010648f | d8eb84a7 |
| 7 | 2:246 - 2:271 | 26 | c8cb8aed | 09a61748 |

الإطارات (النسختان): فقرة 1: 89039 من 93174، والفرق 4135 إطاراً قبل البسملة وهي للفاتحة. فقرة 2: 89658 من 90600، والفرق 942 إطاراً مقدمة.
فقرة 6: 92291 من 93114، والفرق 823 إطاراً هي الاستعاذة 0.000-19.750 المحذوفة. فقرة 7: 94158 من 94855، والفرق 697 إطاراً مقدمة 0.000-16.740.
فحص المدة المفكوكة مقابل المدى المعلن لكل ملف وفي النسختين: صفر إخفاق، 111 ملفاً في نسختين.

### نسخة 64kbps
أُعيد ترميز نسخة 64k في 10 ديسمبر من قطع 128k إلى 22050 هرتز أحادي 64 كيلوبت، لأنها كانت مرمّزة 48 كيلوهرتز ستيريو.
الحدود لم تتغير. المدة المفكوكة لكل ملف تساوي أصلها في 128k في حدود إطار واحد عند 22050 هرتز (0.0261 ثانية).

### القياس
مدخل كل ملف يُقاس حتى أول إطار صوتي مصوّت، لا حتى أول إطار يتجاوز عتبة طاقة: المصدر يحمل نطاق نَفَس/هسيس
بين الآيات عند -33 إلى -28 دسيبل، وعتبة طاقة بسيطة تحسبه صوتاً. الفصل النظيف هو التسطّح الطيفي: صمت رقمي
عند -76 دسيبل بتسطّح 0.82، وصوت عند -29 دسيبل بتسطّح 0.18. استُخدم في حدّ 002062 حيث كان غلاف الطاقة يضع
المطلع قبل موضعه بتسع ثوانٍ، وكانت القراءة تتخطى الكلام نفسه.

### المقاطع المثبتة (من القراءة الكاملة لكل ملف)
فقرة 1: 002000 بسملة 99.23، 002046 1989.10 لأن فاتحة 2:46 كانت داخل 002045، 002049 2092.52 لأن فاتحة 2:49 كانت داخل 002048.
فقرة 2: 002062 601.32، 002075 1196.18، 002081 1485.18، 002090 2045.13، 002091 2117.55.
فقرة 6: 002215 19.750 والاستعاذة محذوفة 0.000-19.750، 002223 713.110 لأن 2:222 كانت تنتهي داخل 2:223، 002228 896.31، 002234 1596.75، 002236 1804.48، 002237 1862.83، 002244 2178.10.
فقرة 7: 002251 538.21، 002267 2004.71.

## فقرة 21 — المائدة 82 -> المائدة 115 (ref 11149406, master 2339.25 s, used 19.18-2335.30)
- Ref 11149406, 34 files, ayat 5:82-5:115. Both editions cut from the same master: 128 kbps byte-exact frame splice, 64 kbps re-encode from the same spans.
- Boundaries: 1.000 s of head before each ayah's first speech frame; the rest of the pause stays as the previous file's tail. Heads on the written files: min 1.00, median 1.01, max 1.04 s. Shortest pause at a boundary 5.65 s; no sub-second seam, 0 wasl.
- Excluded with spans recorded: isti'adha 0.00-4.45, basmala 8.85-12.35 (first file head start 19.18), tail end 2335.30, صدق الله العظيم 2335.38-2339.25.
- Tiling: 96,505 frames at 128 kbps, 96,539 at 64 kbps; largest gap between consecutive seams 0.0000 s.
- Read gate: all 34 files read at beam 5, each window anchored on the file's first or last speech frame. Every opening and closing matched its own ayah. Three files (5:91, 5:95, 5:106) fell under a 0.55 similarity ratio on whisper-small and were confirmed word-level on both sides of their seam.
- This فقرة does not complete any surah: المائدة 1-81 belongs to another lane.
- First and last word spans on the master: the first file opens at 19.180 and its first word (لتجدنهم, 5:82) runs 20.74-22.14, fully inside. The last file ends at 2335.300 and the last word of 5:115 (العالمين) ends at 2333.48, so the tail carries 1.82 s of silence and stops 0.08 s before صدق الله العظيم begins at 2335.38. Neither end cuts a word.
## فقرة 22 — المائدة 116 -> الأنعام 41 (ref 11149348, master 2296.90 s, used 24.02-2296.90)
- Ref 11149348, 47 files: 46 ayat 5:116-6:41 plus 006000, the بسملة that opens سورة الأنعام. Both editions cut from the same master: 128 kbps byte-exact frame splice, 64 kbps re-encode from the same spans.
- Boundaries: 1.000 s of head before each ayah's first speech frame; the rest of the pause stays as the previous file's tail. Heads on the written files: min 0.99, median 1.01, max 1.09 s.
- 006000 spans 369.92-382.68 and reads بسم الله الرحمن الرحيم; 5:120 ends at 369.92 and 6:1 opens at 382.68, its head reading الحمد لله الذي خلق السماوات والأرض.
- Six seams were placed by reading the words on both sides, because a pause is not a boundary in this recitation: he pauses inside ayat for 5 to 11 s. 5:117 -> 144.35 (the previous cut sat inside the word ربكم at 160.78-162.98); 6:2 -> 432.84; 6:6 -> 591.26 (both earlier values started the ayah at word nine); 6:26 -> 1537.06 (longest-silence pin); 6:31 -> 1742.62; 6:40 -> 2241.03 (the previous cut sliced مستقيم, which ends at 2237.56, with a 4.44 s pause after it). Each of those was a sub-second or mid-ayah waqf whose real inter-ayah pause sat 6 to 23 s away.
- Excluded with spans recorded: head 0.00-24.02, tail from 2296.90.
- Tiling: 94,703 frames in both editions against a 95,971-frame source, dropped head 1,001 frames and tail 267. Every seam is one number: the bounds carry one start per file and each file's end is the next file's start, asserted contiguous before the cut, so no seam is stored twice.
- Decoded-duration check on the written files: each file's decoded frame count equals its declared span exactly, max |difference| 0.000 frames, 0 failing rows in both editions.
- Read gate: all 46 ayat read at beam 5 with windows anchored on the file's first and last speech frame. Every file's opening scores higher against its own ayah's first words than against the previous ayah's last words (lowest own score 0.50 against 0.23 for the neighbour, 6:30). Three files fell under an absolute similarity ratio, 6:9 and 6:11 on the closing and 6:30 on the opening; each was settled by reading the words on both sides of its seam and each read shows its own ayah's words, so all three are mangled transcripts on correct cuts, not defects.
- This فقرة completes no surah on its own: المائدة 1-81 sits in another lane and الأنعام 42-165 continues in فقرات 23-26.

## فقرة 23 — الأنعام 42 -> الأنعام 82 (ref 11149363, master 2178.60 s, used 20.02-2178.60)
- Ref 11149363, 41 files, ayat 6:42-6:82. Both editions cut from the same master: 128 kbps byte-exact frame splice, 64 kbps re-encode from the same spans.
- Boundaries: 1.000 s of head before each ayah's first speech frame; the rest of the pause stays as the previous file's tail. Heads on the written files: min 1.00, median 1.01, max 1.10 s. No sub-second seam, no wasl.
- Excluded with spans recorded: isti'adha 0.00-5.44, basmala of the فقرة 8.68-14.48 (a mid-surah opening, so no 000 file), 6:42's first speech 21.02, tail from صدق الله العظيم 2178.72.
- Two seams were placed by reading the words on both sides rather than by a pause: 6:46 -> 204.42, where the old cut sat in continuous speech 11 s into the ayah and the real pause is 198.77-205.42; and 6:80 -> 1984.67, where the old cut used a 0.58 s waqf and the real pause is 1976.98-1985.67. Both are the same defect this recitation produces everywhere: he pauses inside ayat for 5 to 11 s.
- Tiling: 89,941 frames in both editions against a 91,034-frame source, dropped head 834 frames and tail 259. Every seam is one number: one start per file, each file's end is the next file's start, asserted contiguous before the cut.
- Decoded-duration check on the written files: each file's decoded frame count equals its declared span exactly, max |difference| 0.000 frames, 0 failing rows in both editions.
- Read gate: all 41 ayat read at beam 5 with windows anchored on each file's first and last speech frame. Every opening beats the previous ayah's ending in the comparison and every flagged closing was settled by reading the words.
- This فقرة completes no surah: الأنعام 1-41 sits in فقرة 22 and 83 onward continues in فقرة 24.

## فقرة 24 — الأنعام 83 -> الأنعام 124 (ref 11149389, master 2347.36 s, used 22.20-2347.36)
- Ref 11149389, 42 files, ayat 6:83-6:124. Both editions cut from the same master: 128 kbps byte-exact frame splice, 64 kbps re-encode from the same spans.
- Boundaries: 1.000 s of head before each ayah's first speech frame; the rest of the pause stays as the previous file's tail. Heads on the written files: min 1.00 except the two genuine short seams at 6:89 (0.14 s pause) and 6:90 (0.10 s pause), where the next file takes the whole pause and the previous file ends at speech. Median 1.00, max 1.09.
- Excluded with spans recorded: isti'adha 0.00-5.44, basmala of the فقرة 10.50-16.00 (mid-surah opening, no 000 file), 6:83's first speech 23.20, tail from صدق الله العظيم 2347.48.
- Every seam was read on both sides before it was accepted. Two of them were originally unresolved by the map (6:107, 6:113) and were placed from the reads: 6:107's cut at 1405.84 sits in a 4.67 s pause, 1.000 s before "ولو شاء الله ما أشركوا"; 6:113 at 1752.01 in a 4.95 s pause before "ولتصغى إليه أفئدة".
- Tiling: 96,882 frames in both editions against a 98,037-frame source, dropped head 925 frames and tail 230. One start per file, each end the next start, asserted contiguous before the cut.
- Decoded-duration check on the written files: decoded frame count equals the declared span exactly, max |difference| 0.000 frames, 0 failing rows in both editions.
- Read gate: all 42 ayat read at beam 5 with windows anchored on the first and last speech frame. Four rows flagged and each was settled by reading the words: 6:88 and 6:89 tails returned empty windows because their tails carry long pauses, and the wide seam reads show their own endings; 6:107's closing reads "أنت عليهم بوكيل" at the end of its ayah; 6:120's opening reads "وذروا ظاهر الإثم وباطنه" and wins its comparison.
- This فقرة completes no surah: الأنعام 1-82 sits in فقرات 22 and 23, and 125 onward continues in فقرة 25.
