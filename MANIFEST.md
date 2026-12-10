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

## فقرة 42 — يوسف 68 -> الرعد 3 (ref 11149383, master 2254.68 s, used 19.85-2263.06)

## Boundaries
rule: every file starts 1.000 s before its ayah's first speech frame; the rest of the pause stays on the previous file's tail. Sub-second pauses would be labelled; none remain.

| file | ayah | start (s) | end (s) | dur (s) | pause before (s) |
|---|---|---|---|---|---|
| 012068.mp3 | 12:68 | 19.848 | 95.376 | 75.528 | 5.95 |
| 012069.mp3 | 12:69 | 95.376 | 145.368 | 49.992 | 3.90 |
| 012070.mp3 | 12:70 | 145.368 | 198.792 | 53.424 | 9.65 |
| 012071.mp3 | 12:71 | 198.792 | 223.320 | 24.528 | 7.68 |
| 012072.mp3 | 12:72 | 223.320 | 254.424 | 31.104 | 11.04 |
| 012073.mp3 | 12:73 | 254.424 | 281.640 | 27.216 | 9.08 |
| 012074.mp3 | 12:74 | 281.640 | 304.656 | 23.016 | 4.63 |
| 012075.mp3 | 12:75 | 304.656 | 340.848 | 36.192 | 7.68 |
| 012076.mp3 | 12:76 | 340.848 | 449.928 | 109.080 | 7.64 |
| 012077.mp3 | 12:77 | 449.928 | 515.064 | 65.136 | 10.71 |
| 012078.mp3 | 12:78 | 515.064 | 558.792 | 43.728 | 9.73 |
| 012079.mp3 | 12:79 | 558.792 | 595.752 | 36.960 | 9.75 |
| 012080.mp3 | 12:80 | 595.752 | 681.360 | 85.608 | 8.59 |
| 012081.mp3 | 12:81 | 681.360 | 728.496 | 47.136 | 4.63 |
| 012082.mp3 | 12:82 | 728.496 | 762.120 | 33.624 | 10.60 |
| 012083.mp3 | 12:83 | 762.120 | 826.608 | 64.488 | 8.89 |
| 012084.mp3 | 12:84 | 826.608 | 859.128 | 32.520 | 7.66 |
| 012085.mp3 | 12:85 | 859.128 | 888.408 | 29.280 | 7.35 |
| 012086.mp3 | 12:86 | 888.408 | 921.360 | 32.952 | 7.00 |
| 012087.mp3 | 12:87 | 921.360 | 975.624 | 54.264 | 8.24 |
| 012088.mp3 | 12:88 | 975.624 | 1039.536 | 63.912 | 9.57 |
| 012089.mp3 | 12:89 | 1039.536 | 1068.168 | 28.632 | 7.59 |
| 012090.mp3 | 12:90 | 1068.168 | 1131.792 | 63.624 | 8.05 |
| 012091.mp3 | 12:91 | 1131.792 | 1162.392 | 30.600 | 9.50 |
| 012092.mp3 | 12:92 | 1162.392 | 1189.488 | 27.096 | 11.21 |
| 012093.mp3 | 12:93 | 1189.488 | 1221.744 | 32.256 | 6.62 |
| 012094.mp3 | 12:94 | 1221.744 | 1255.632 | 33.888 | 6.28 |
| 012095.mp3 | 12:95 | 1255.632 | 1272.912 | 17.280 | 7.79 |
| 012096.mp3 | 12:96 | 1272.912 | 1327.464 | 54.552 | 4.21 |
| 012097.mp3 | 12:97 | 1327.464 | 1358.304 | 30.840 | 8.67 |
| 012098.mp3 | 12:98 | 1358.304 | 1388.544 | 30.240 | 9.24 |
| 012099.mp3 | 12:99 | 1388.544 | 1425.048 | 36.504 | 11.23 |
| 012100.mp3 | 12:100 | 1425.048 | 1542.384 | 117.336 | 8.25 |
| 012101.mp3 | 12:101 | 1542.384 | 1607.232 | 64.848 | 6.14 |
| 012102.mp3 | 12:102 | 1607.232 | 1640.592 | 33.360 | 8.09 |
| 012103.mp3 | 12:103 | 1640.592 | 1659.432 | 18.840 | 4.15 |
| 012104.mp3 | 12:104 | 1659.432 | 1684.656 | 25.224 | 5.08 |
| 012105.mp3 | 12:105 | 1684.656 | 1717.152 | 32.496 | 4.90 |
| 012106.mp3 | 12:106 | 1717.152 | 1740.120 | 22.968 | 8.87 |
| 012107.mp3 | 12:107 | 1740.120 | 1776.696 | 36.576 | 7.02 |
| 012108.mp3 | 12:108 | 1776.696 | 1825.920 | 49.224 | 7.46 |
| 012109.mp3 | 12:109 | 1825.920 | 1906.896 | 80.976 | 10.70 |
| 012110.mp3 | 12:110 | 1906.896 | 1965.576 | 58.680 | 7.67 |
| 012111.mp3 | 12:111 | 1965.576 | 2040.048 | 74.472 | 10.25 |
| 013000.mp3 | 13:0 | 2040.048 | 2050.992 | 10.944 | 8.07 |
| 013001.mp3 | 13:1 | 2050.992 | 2109.768 | 58.776 | 4.42 |
| 013002.mp3 | 13:2 | 2109.768 | 2190.432 | 80.664 | 7.57 |
| 013003.mp3 | 13:3 | 2190.432 | 2243.885 | 53.453 | 7.26 |

## Excluded spans
- prelude (استعاذة + بسملة) 0.40-14.90 — dropped; فقرة opens mid-surah
- صدق الله العظيم 2244.26-2254.00 — dropped
- leading 0.00-19.85 and trailing 2243.885-2254.68 — not recitation files

## Pinned read-corrected seams
`start` is the shipped file start (what the cut used). The measured master onset is recorded separately; do not mix the two columns.

| ayah | start (shipped) | master onset | reason |
|---|---|---|---|
| 12:101 | 1542.384 | 1543.390 | read: ayah 100 tail was on the wrong side at 1528.08 |
| 12:85 | 859.128 | 860.120 | read: 842.66 was a mid-ayah waqf; real pause 852.77-860.12 |
| 12:106 | 1717.152 | 1718.150 | read: 1705.38 was mid-ayah-105; real pause 1709.28-1718.15 |

## Gates measured on the written files (re-cut 2026-12-10 04:54, beam 5)
- Duration fix applied: every file cut with `-t (declared - 0.024)` because a `-c copy` cut out of the master gains one encoder frame. Before the fix all 48 files measured +24 ms, a duplicated frame at every seam; after it 47 of 48 rows equal their declared span to within 1 ms.
- Named exception: 013003.mp3, declared span 53.453 s = 2227.21 frames. Its end came from the tail cut, not the seam grid, so it cannot be a whole number of frames and measures 5 ms short. Not a defect.
- head: first speech frame 1.00 s in all 48 files (fixed master threshold -53.3 dB, 100 ms frames); no file opens on speech.
- seams: 0.000 s gaps, each seam stored once, prev end == next start.
- both editions decode to identical sample counts, 48/48 files. Decoded sample count is authoritative; the 64k container duration reads ~16 ms short per file and that is metadata only.
- edge reads: 48/48 openings and 48/48 closings read on their own ayah at beam 5, small int8, windows anchored on each file's first and last speech frame. 012080 and 013001 are below a strict similarity threshold but are legible reads of the right words ("فلما استيأسوا منه خلصوا" and "المر").
- transcript word times are for content and ayah identity only, never a cut point. A read's word times ran 0.9 s early on another فقرة.

Restored 10 December 2026 after MANIFEST.md was replaced wholesale: the four sections below are
the owner's own blocks for فقرات 69-72, appended unchanged.

## 028 Al-Qasas 43-88 — فقرة 69 (2026-12-10)

64 kbps edition: these files were republished on 10 December 2026. They had been published at
128 kbps (mp3, 48000 Hz, stereo, 128000 bps) and now carry the edition's profile: mp3, 22050 Hz,
mono, 64000 bps. Boundaries and declared spans are unchanged.

Master parts_abd/abd69.mp3, 2364.504 s, mp3 128 kbps 48 kHz. 46 files 028043-028088, flat at the
repo root, no 000 prelude (the فقرة starts mid-surah). Cut on the 1152-sample grid: a cut is a byte
range, ends are derived from the next file's start, so the seam walk is exact by construction.

| edition | tip | parent | paths |
|---|---|---|---|
| 128k | cfaafb86 | 4010648f (769) | 815 |
| 64k | 81947c57 | 20d0d2cd (769) | 815 |

Placement: boundary = (end of the chosen silence run) - 1.000 s, so every file opens with 1.000 s of
silence and the rest of the pause stays as the previous file's tail. Defining pause = the longest
run inside the bracket between the left ayah's last word and the right ayah's first; where the ASR
bracket collapses, the run ending within 2 s of the alignment boundary. 17 seams by the bracket, 28
by that fallback. Pause lengths min 2.30 s, median 11.36 s, max 17.06 s. Sub-second seams: 0.

Instrument fact: the cutter carries a fixed encoder/decoder delay of +0.04 s. Measured heads on the
written files came out at a median of 1.040 (26 of 46 at exactly 1.04) on the first pass. Every
boundary was then shifted by (measured - 1.000) and the files re-cut. Heads now min 0.980, median
1.000, max 1.020, i.e. flat within one frame (0.024 s). The correction is applied as a measured
constant, never by eye.

Defects found by the whole-file read gate and fixed (46 of 46 files read, head 12 s from the file's
first above-threshold frame and tail 14 s ending at its last, beam 5, per file):
- 028046: head measured 4.14 s. The chosen run was a blip 3.1 s before the ayah's real onset (master
  onset 182.760). Start 178.620 -> 181.760.
- 028048: 028047 ended on "رسولا", a mid-ayah phrase the reciter repeated, and 028048 opened on
  47's words. True boundary after "ونكون من المؤمنين", pause 318.46-322.48. Start 291.300 ->
  321.480. 47 now ends on its own last words and 48 opens on "فلما جاءهم الحق من عندنا".

Tiling: 45 seams, every next start equals the previous end, largest gap 0.000 s. Frame total 97369 =
2336.856 s against the span 2336.860 s, delta 0.004 s (one sixth of a frame).

Edges: first file starts 21.840 with a 1.00 head; its first word ولقد begins 22.840; the prelude
(استعاذة 0.00-3.40, بسملة 9.98-13.5) is not the binding constraint. Last file ends 2358.700, after
the final word ترجعون ends at 2357.10 and before صدق الله begins at 2358.70, so no mid-word end.

Scope: القصص 43-88 only. 1-42 is فقرة 68 in another lane, so this فقرة does not complete the surah.

## 029 Al-Ankabut 1-49 — فقرة 70 (2026-12-10)

64 kbps edition: these files were republished on 10 December 2026. They had been published at
128 kbps (mp3, 48000 Hz, stereo, 128000 bps) and now carry the edition's profile: mp3, 22050 Hz,
mono, 64000 bps. Boundaries and declared spans are unchanged.

Master parts_abd/abd70.mp3, 2419.909 s. 50 files: 029000 (the basmala alone) plus 029001-029049, flat
at the repo root. Frame-exact cut on the 1152-sample grid; every seam is one number, the previous
file's end being derived from the next file's start, so no seam can hold two values.

| edition | tip | parent | paths |
|---|---|---|---|
| 128k | ac231a51 | c8cb8aed (841) | 891 |
| 64k | 93a1b971 | 4fc9e326 (841) | 891 |

Prelude and basmala, measured on this master (not borrowed): استعاذة last voiced frame 4.98
(frame 249, -34.6 dB); بسملة first voiced 10.12 (frame 506), last voiced 14.58 (frame 729, -37.8 dB);
الم first voiced 20.30 (frame 1015, -31.3 dB), read at beam 5 over 14.5-26.5 and confirmed as the
letters. 029000 runs 9.160-19.340 and 029001 opens at 19.340: the 5.72 s pause between بسملة and الم
is split as 4.72 s of tail on 029000 and 1.000 s of head on 029001.

Tail: الظالمون last voiced frame 2411.96 (frame 120598, -39.6 dB); صدق first voiced 2413.66 (frame
120683, -26.8 dB); 029049 ends at 2413.640, the frame before صدق, so no part of the formula is carried.

Placement: 24 seams by the bracket, 23 by the 2 s fallback, 1 first-file, 1 read-placed (029034:
read "إننا منزلون" and the envelope's first voiced frame 1634.08, boundary 1633.080 after the
calibration shift). Pause lengths min 2.54 s, median 11.04 s, max 15.86 s. Sub-second seams: 0.
Four DP onsets were refused and read: 6 190.12 -> 187.78, 16 707.38 -> 717.94 (a 10.6 s move; both
sides read, 015's tail "…آية للعالمين" ends about 701 and 016 opens "وإبراهيم إذ قال لقومه" at
717.94), 34 1636.22 -> 1634.08, 48 2343.74 -> 2349.20.

Whole-file gate: 50 of 50 read, head 12 s from each file's first above-threshold frame and tail 14 s
ending at its last, beam 5, per file. No defect: every file opens on its own ayah's first words and
closes on its own last words. Because the gate reads both edges of every file, both sides of all 49
seams are read.

Calibration: first pass heads median 1.040 (the cutter's fixed +0.04 s encoder/decoder delay). Every
boundary shifted by (measured - 1.000) and re-cut; heads now min 0.980, median 1.000, max 1.020,
flat within one frame.

Tiling: 49 seams, every next start equals the previous end exactly, no gap. Frame total 100186 =
2404.464 s against the span 2404.480 s, delta 0.016 s (two thirds of a frame).

Scope: العنكبوت 1-49 only. 50-69 is فقرة 71, so this فقرة does not complete the surah.

## 029 Al-Ankabut 50-69 + 030 Ar-Rum 1-35 — فقرة 71 (2026-12-10)

64 kbps edition: these files were republished on 10 December 2026. They had been published at
128 kbps (mp3, 48000 Hz, stereo, 128000 bps) and now carry the edition's profile: mp3, 22050 Hz,
mono, 64000 bps. Boundaries and declared spans are unchanged.

Master parts_abd/abd71.mp3, 2259.109 s. 56 files: 029050-029069, 030000 (the basmala of Ar-Rum alone)
and 030001-030035, flat at the repo root.

| edition | tip | parent | paths | added |
|---|---|---|---|---|
| 128k | bd8c8bf1 | 1091 | 1147 | 56 |
| 64k | 953f430d | 1091 | 1147 | 56 |

Correction carried in this commit: فقرة 70's frame total is 100186 frames = 2404.464 s against a span
of 2404.464 s, delta 0.000, not the 2404.480 and 0.016 stated in that section. The re-cut after the
duration check (029048 was one frame short) fixed it.

Placement: 24 seams by the bracket, 29 by the 2 s fallback, 1 first-file, 2 read-placed. Pause
lengths min 2.44 s, median 8.4 s, max 14.2 s. Sub-second seams: 0.

Surah boundary: 029069 ends 864.900 and 030000 runs 864.900-876.500. Measured on this master: the
basmala's first voiced frame 865.90, its last voiced 872.30, الم's first voiced 877.50, so 030000 is
1.000 s before the basmala and ends 1.000 s before الم, and 030001 opens at 876.500. The basmala is
continuous with the words after it, which is why the bracket rule refused this seam and it was placed
from the frames.

Reads: three DP onsets refused and read at beam 5, all corrected: 29:67 735.17 -> 739.70 (the read
gives "أولم يروا أنا جعلنا حرما آمنا"), 30:1 864.78 -> 872.00 -> settled at 877.50 from the envelope
after the read showed the basmala running into it, 30:34 2212.89 -> 2205.68 (read "ليكفروا بما آتيناهم").

Tail: 030035's last voiced frame 2250.02; صدق first voiced 2252.92; the file ends 2252.900, the frame
before صدق, carrying none of the formula.

Whole-file gate: 56 of 56 read, head 12 s from each file's first above-threshold frame and tail 14 s
ending at its last, beam 5, local faster-whisper, per file. No defect: every file opens on its own
ayah's first words and closes on its own last words, allowing mangled consonants (030001 reads the
letters as "أنا فلا ميم", 030002 as "غليبا ترام").

Calibration: first pass heads median 1.040, the cutter's fixed +0.04 s delay; every boundary shifted
by (measured - 1.000) and re-cut. Heads now min 0.980, median 1.000, max 1.000. Map values are
frame-quantised: every declared start and end is a frame boundary, so each file's decoded duration
equals its declared span; 0 of 56 fail that check.

Tiling: 55 seams, every next start equals the previous end exactly, no gap. Frame total 92914 =
2229.936 s against the span 2229.936 s, delta 0.000.

Scope: العنكبوت is 50-69 here only (1-49 is فقرة 70), and الروم is 1-35 only (36-51 is فقرة 72), so
neither surah is complete and neither is reported as complete.

## 030 Ar-Rum 36-60 + 031 Luqman 1-28 — فقرة 72 (2026-12-10)

Files: 54. 030036-030060 (30:36-60), 031000 (the basmala of Luqman), 031001-031028 (31:1-28).

Frames: 98742 = 2369.808 s against a declared span of 2369.808 s (first shipped start 23.264,
last shipped end 2393.064), delta 0.000. Tiling: 53 seams, every next start equals the previous
end exactly. Every shipped start and end is a frame boundary on the 1152-sample grid.

Placement: 22 bracket (longest pause run between the left ayah's last word and the right ayah's
first), 29 fallback (run ending within 2 s of the alignment boundary), 1 first-file, 1
basmala-split, 0 refused, 0 sub-second spans.

Surah head (031), as numbers:
- pause before the basmala ends 1197.16; basmala voiced 1203.36-1209.60 (6.24 s); pause after it
  1209.60-1215.18 (5.58 s); الم first voiced 1215.18.
- 030051 shipped end 1202.36: it carries 4.58 s of the pause before the basmala.
- 031000 shipped 1202.36-1214.18 (11.82 s): the basmala and no other speech.
- 031001 shipped start 1214.18: strictly after the basmala's last voiced frame 1209.60, by 4.58 s.

Boundaries moved by a read: 31:1 1202.20 -> 1215.18 (the read showed the ayah opening on the
basmala); 31:4 1254.67 -> 1260.66.

Calibration: first pass heads median 1.040, the cutter's fixed +0.04 s delay; every boundary
shifted by (measured - 1.000) and re-cut. Heads now min 0.980, median 1.000, max 1.000 (one frame
= 0.024 s). 0 of 54 files fail decoded duration == declared span.

Whole-file gate: 54 of 54 read, head 12 s from each file's first above-threshold frame and tail
14 s ending at its last, beam 5, local faster-whisper, per file. No defect: every file opens on
its own ayah's first words and closes on its own last words, allowing mangled consonants.

Fallback seams: all 29 read on the master, a 20 s window centred on the published seam. 26
cleared directly, the left ayah's last word ending before the seam and the right ayah's first
word beginning after it. 3 (30:43 at 354.960, 31:27 at 2307.048, 31:28 at 2364.528) returned no
words from the window read; each sits inside a measured pause (envelope -60 dB) with speech
resuming 1.000 s after the seam, and both own-file reads are correct.

Tail: 31:28's last voiced frame is 2393.064, and that is where 031028 ends. صدق الله العظيم is
voiced 2393.94-2397.5 and is EXCLUDED from the file, together with the room tone to the end of the
master at 2401.48; nothing was removed from the ayah itself. The formula closes the radio segment,
not the surah, which is why Luqman continuing at 29 in فقرة 73 is correct.

Re-cut on 10 December 2026 to remove that formula. Old end 2401.416, new end 2393.064 (8.352 s
shorter); frame total 99090 -> 98742, declared span 2378.160 -> 2369.808. The first 53 files were
byte-identical before and after the re-cut; only 031028 changed.

Scope: Ar-Rum is 36-60 here only (1-35 is فقرة 71) and Luqman is 1-28 here only (29-34 is
فقرة 73), so neither surah is complete.

64 kbps edition: these files were republished on 10 December 2026. They had been published at
128 kbps (mp3, 48000 Hz, stereo, 128000 bps) and now carry the edition's profile: mp3, 22050 Hz,
mono, 64000 bps. Boundaries and declared spans are unchanged.

## فقرة 61 - النور 1-34 (both editions)
- Files: 35. 024000 carries the بسملة alone (8.040-19.070). 024001-024034 are the ayat.
- Master: 2100.864 s. Files span 8.040-2093.060. Excluded prelude 0.000-8.040 (استعاذة and its silence), excluded tail 2093.060-2100.864 (صدق الله العظيم and its silence). Sum of files 2085.02 s.
- Boundaries: 1.000 s before each ayah's first sustained speech frame; the rest of the pause is the previous file's tail. No sub-second seam survives: the one candidate (a 0.47 s run at 742.29) was a mid-ayah waqf inside 24:16, and the seam moved to the real pause 721.69-737.22.
- Seams fixed by read: 22|23 at 1086.39, 28|29 at 1391.99, 15|16 at 736.22, plus a 0.13 s nudge at 27|28 to 1331.40.
- Heads: measured on the written mp3 against a fixed threshold taken from the master (-47.0 dB). 128 kbps reads 1.00 s on all 35 files. 64 kbps reads 1.00 except 024002 at 0.98, which is the encoder ramp on the same written boundary, not missing silence. The encoder adds a few ms of ramp at every splice, so a 0.96-0.98 reading is an instrument artifact.
- Tiling: files were cut from one decoded PCM of the master on sample boundaries, so next start equals previous end to the sample, no gap and no overlap.
- Read gate: all 35 heads and tails read at beam 5 on speech-anchored windows. The tail read caught 024034 clipping للمتقين (the word runs 2088.34-2093.04; the span had ended at 2090.000), fixed by extending the span to 2093.060 before the push.
- Pushed: 128 kbps commit edb1d5735359ddfc2bde4555ee1f3c10f8cb573a, 64 kbps commit 28b0ffccb4e9589221c629b7b3caeb8197e82254.
- Renamed to .mp3 in a later commit, same blob shas, no re-encode: 128 kbps 386dd49a28f198a3293c45bde575b48937d96733, 64 kbps f2b1085f5da49e5a4324fdde01758ebf04f25635. All 35 files end .mp3 in both editions.

## فقرة 62 - النور 35-64 (both editions)
- Files: 30. 024035-024064 are the ayat. No 000 file: the فقرة opens mid-surah, so its بسملة belongs to the dropped prelude.
- Master: 2221.453 s (ref 11149380). Files span 20.640-2212.990. Excluded prelude 0.000-20.640 (استعاذة 0.00-5.11 and بسملة 11.41-16.25, with their silence), excluded tail 2212.990-2221.453 (صدق الله العظيم). Sum of files 2192.350 s.
- Boundaries: 1.000 s before each ayah's first sustained speech frame; the rest of the pause is the previous file's tail. Each seam is a single number: the previous file's end equals the next file's start exactly at all 29.
- Seams read: 17 of 29 read on both sides at beam 5 and confirmed. 12 exempted by the edge test: both edge words matched exactly, the chosen run was the longest in its bracket, and the bracket held no other run of 3 s or more.
- Heads: measured on the written mp3 against a fixed threshold taken from the master (-50.15 dB). 1.00 s on all 30 files in both editions. Seam 43|44 was moved from 733.700 to 733.500 after 024044 measured 0.80 s in both editions: a real 0.2 s deficit inside the 725.20-734.70 run, not an encoder ramp.
- Duration check: decoded mp3 duration equals the declared span within one frame (0.0261 s) on all 30 files in both editions. No holes, no overlaps.
- Tiling: cut from one decoded PCM of the master on sample boundaries, no gap and no overlap.
- Read gate: all 30 heads and tails read in both editions (local faster-whisper small, beam 5, tail windows anchored on the file's last speech frame). Eight empty first-pass windows each resolved on a widened re-read. The last file 024064 ends on the last speech frame of عليم at 2212.990.
- Pushed: 128 kbps audio 028fdb670f3efe98ed668af9534fb93be6ee2657, manifest 0ebbe0646f7ba44ebfd0de2b1517561a1eadb580; 64 kbps audio 8b5012861682f20628250e576352edd5d480390a, manifest ad712f2e7e01705a6b1acb92e8ba588ba8913a2b.
