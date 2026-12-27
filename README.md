# H01 — مكعب المليمتر / The Cubic Millimeter

محاكي تفاعلي لمليمتر مكعب واحد من قشرة المخ البشري، كما نُشر باسم **H01** في Science في 10 مايو 2024.
An interactive simulator of one cubic millimetre of human cortex, published as **H01** in Science on 10 May 2024.

![الرحلة — من الجسم إلى وصلة واحدة](screenshots/01-journey-body-ar.png)

---

## عربي

### الفكرة
رحلة تكبير متصلة من جسم إنسان إلى وصلة عصبية واحدة، بثماني محطات يقف عندها العرض، ومقياس على الشاشة يقول لك حجم اللي بتشوفه في كل محطة:

| المحطة | اللي بتشوفه | المقياس على الشاشة |
| --- | --- | --- |
| 1. الجسم | جسم 1.7 متر مع علامة على الرأس (رسم توضيحي) | 50 سم |
| 2. الرأس | رأس من الجانب (رسم توضيحي) | ~23 سم |
| 3. المخ | المخ من الجانب مع الفص الصدغي (رسم توضيحي) | ~15 سم |
| 4. القشرة | سطح القشرة وموضع العينة في الفص الصدغي | ~3 مم |
| 5. المكعب | مكعب 1 مم³ تدور فيه وتكبّر | 1 مم |
| 6. الخلايا | 56,502 خلية بنسب الورقة، بشبكة شجيرات متشابكة | ~50 ميكرومتر |
| 7. الوصلات | حقل الوصلات — 150 مليون وصلة | 1 ميكرومتر |
| 8. وصلة واحدة | مقطع في وصلة واحدة: نهاية محورية، حويصلات، شق 20 ن.م، مستقبلات | 100 نانومتر |

- زر **«شغّل الرحلة»** يعمل النزول كله بحركة واحدة، مع تحديث المقياس والتكبير والمحطة الحالية.
- نفس المسار ممكن تجره بعجلة الماوس أو بإصبعين على الموبايل، والعرض يستقر عند أقرب محطة.
- شريط تمرير + قائمة محطات للقفز المباشر، وأسهم الكيبورد للانتقال (← → و PageUp/PageDown)، ومسافة للتشغيل/الإيقاف.
- **أشكال الخلايا**: الخلايا القريبة من الكاميرا تُرسم بجسمها وشجيرتها المتفرعة ومحورها (وأشواك على الشجيرات)، والدبق بأشكاله: نجمية كثيفة التفرع، قليلة التغصن بأذرعها الممتدة على المحاور، دقيقة متفرعة. الوصلات تُرسم على هذه العمليات لا في الفراغ، وبتوزيع الورقة: 99.4% على الشجيرات، 0.394% على الأجسام، 0.197% على قطع المحور الأولي.
- **طبقة الإشارات الكهربية**: زر **«النبضات»** (أو مفتاح `s`) بيكتب حالته بالكلام — شغّالة أو متوقفة — وبيتعطّل مع سبب واضح في المحطات اللي مفيهاش محاور مرسومة (الجسم، الرأس، المخ، القشرة). يشغّل نبضات تمشي على المحاور، تلمع عند الوصلة، وتنتقل إلى الخلايا المتصلة بها. في لوحة تحكّم: تشغيل/إيقاف، سرعة، أثر متوهج، إيقاع تنبيه اختياري، وعدّاد نبضات. النبضات **محاكاة توضيحية** مش قياسات مسجّلة، ومكتوب ده على الشاشة.
- **التجوال بين الخلايا**: زر **«تنقل بين الخلايا»** ينقلك من المشاهدة إلى الحركة جوه النسيج نفسه: اسحب للنظر حواليك، `WASD` أو الأسهم للمشي، عجلة الماوس أو إصبعين للتقدّم والرجوع، شريط سرعة، وزر **«رجوع للمحطة»**. الكاميرا بتتحرك فعلًا جوه العينة، مش بتلف حولها بس.
- **ست طبقات قشرية L1–L6** (~2.6 مم) وبعدها المادة البيضاء، والكاميرا بتقول لك إنت في أنهي طبقة: شريط الطبقات على الجنب، اسم الطبقة والعمق فوق، وتنبيه لما تعبر حد بين طبقتين. شريحة العينة بسماكة 170 ميكرومتر مرسومة بإطار جوه النسيج.
- **اضغط على أي خلية** (أو المسها على الموبايل) تفتح بطاقة: نوعها، قطر جسمها، مدى شجيراتها المرسومة، عدد فئتها كما نشرتها الورقة، والطبقة والعمق — ومعاها زر **«تابع محوره»** يمشي مع المحور لثوانٍ. النبضات تفضل شغّالة وإنت بتتجول.
- **ست حقائق قابلة للنقر** تُبرز البنية المقصودة داخل المكعب: الدبق ضعف العصبونات، الخلايا قليلة التغصن أكثر الخلايا شيوعًا، مدخلات نادرة تصل إلى 50 وصلة، 230 مم أوعية، 150 مليون وصلة، أنواع العصبونات.
- **شاشة خطوات البناء الخمس**: العينة ← 5,019 شريحة بسماكة 33.9 نانومترًا ← تصوير 4×4 نانومتر² و1.4 بيتابايت ← تقسيم آلي ومراجعة بشرية ← النشر والبيانات المفتوحة.
- **جدول الأرقام** كامل مع مصدر كل رقم.
- **عربي وإنجليزي** مع لغة افتراضية تُحفظ على الجهاز (زر العربية/English في الأعلى).

### التشغيل
افتح `index.html` في أي متصفح حديث. ملف واحد، بدون إنترنت وبدون أي مكتبات خارجية.
- `?lang=en` يفتح بالإنجليزية، `?stop=3` يفتح على محطة معيّنة من الرحلة (0–7)، `?play=1` يبدأ الرحلة تلقائيًا.
- `?view=pipeline` أو `?view=numbers` يفتح على تبويب معيّن، و`?fact=oligo` يفتح مع حقيقة محددة، و`?act=1` يشغّل طبقة الإشارات.
- `?roam=1` يفتح على وضع التجوال مباشرة (ومعاه `rx`, `rd`, `rz`, `ryaw`, `rpitch` لموضع الكاميرا و`cell=N` لخلية محددة).
- الأسهم للتدوير، `+`/`-` للتكبير داخل المكعب، `1`–`6` للحقائق، `s` للإشارات، `R` لإعادة الضبط، وفي وضع التجوال: `WASD`/الأسهم للمشي و`Esc` للخروج.

### أمانة العرض
- **الأعداد والنسب** كلها من الورقة المنشورة. **مواضع الخلايا توضيحية** وليست إحداثيات H01 الأصلية، ومكتوب ده جوه البرنامج.
- **محطتا الجسم والقشرة رسم بالكود.** شكل المخ في محطة المخ هو رسم تشريحي من كتاب Gray's Anatomy (1918، fig. 726، ملكية عامة) بعد إزالة التسميات المطبوعة وتلوينه؛ العلامة والمكعب والأعداد من عندنا وهي توضيحية. الرأس يحيط بنفس الرسم. مكتوب ده على الشاشة عند المحطة.
- **أشكال الخلايا مُولَّدة إجرائيًا** بمقاسات منشورة (جسم 12–20 ميكرومترًا، شجيرة 80–150 ميكرومترًا)، مش إعادة بناء من إحداثيات H01. 175 خلية تُرسم بالتفصيل على الشاشة الكبيرة و70 على الموبايل، والباقي نقاط — ومكتوب كده في الواجهة.
- **صور H01 الأصلية مجهر إلكتروني رمادي**، مش الصورة الملوّنة المنتشرة. الألوان هنا للقراءة فقط.
- **تبويب الأرقام** فيه تحت الجدول أربع بطاقات «حدود البيانات»: ما هذه الأرقام بالضبط (مليمتر مكعب واحد، مريضة واحدة)، المقاس مقابل المقدَّر (أخطاء الكشف ونسب التصنيف الآلي)، التحقق اليدوي، وحدود النسيج — كلها مأخوذة من نص الورقة.
- **كل بطاقة حقيقة** بتحت صفحتها سطر «من الورقة: …» بيقول الرقم ده جه من أي قسم أو شكل في الورقة، مش رقم صفحة.
- **الوصلات**: الواجهة بتعرض رقمين — التصنيف الآلي (111,272,315 استثارية و38,599,354 مثبطة من 149,871,669 وصلة) وتقدير الورقة بعد المراجعة البشرية (111.6 مليون و70.7 مليون)، لأن المصنّف الآلي يقلّل عدد المثبطة. الرسم بيستخدم التصنيف الآلي عشان يطابق الأرقام المكتوبة جنبه.
- مجموع الفئات كما نشرتها الورقة (16,087 + 32,315 + 8,100 = 56,502) يقل عن الإجمالي المعلن (57,180) بـ678 خلية. نعرض الفئات كما نُشرت ولا نعيد توزيع الفرق.
- رسم الـ50 وصلة توضيحي (خط محور + تغصن + 50 نقطة)، وليس صورة من البيانات.
- حقل الوصلات مرسوم بـ14,000 علامة تمثّل 150 مليون وصلة، والعدد الحقيقي مكتوب في الواجهة.
- **محطة الوصلة الواحدة** رسم للميكانيزم: شكل الحويصلات وإطلاقها توضيحي، لكن المسافات صحيحة (شق 20 نانومترًا، حويصلة ~40 نانومترًا، مقياس 100 نانومتر على الشاشة)، ومكتوب على الشاشة إن الإطلاق توضيحي مش مُقاس.
- **النبضات الكهربية محاكاة** بسرعات وتوقيتات توضيحية، مش تسجيلات من H01، ومكتوب ده على الشاشة أثناء التشغيل.
- **سماكات الطبقات الستة في وضع التجوال توضيحية**: 200 / 180 / 520 / 260 / 520 / 920 ميكرومتر = 2.6 مم، نسب متعارف عليها عشان الفرق يبان، مش أرقام منشورة لكل طبقة. اللي منشور إن العينة بتغطي القشرة كلها من L1 لحد المادة البيضاء بسمك ~3 مم، وإن الشريحة نفسها 170 ميكرومتر. كثافة الخلايا وتوزيع الفئات على الطبقات كذلك توضيحية، مبنية على إن أكبر الأجسام وأكثف الخلايا في L5 وL3.
- **مواضع الخلايا وإحداثياتها في وضع التجوال مولَّدة**، مش إحداثيات H01 الأصلية؛ اللي منشور هو الأعداد والمقاسات فقط.
- **الإضاءة والحبيبات (bloom وvignette وgrain) شكل مش معلومة**: بتلمّع وتنعّم نور موجود في الرسم أصلًا ومش بتضيف أي تفاصيل. وتضاريس المخ في محطة المخ نمط مُولَّد إجرائيًا يمثّل التلافيف، مش سطح MRI متتبَّع.

### المصدر
Shapson-Coe A. et al., “A petavoxel fragment of human cerebral cortex reconstructed at nanoscale resolution”, *Science* 384, eadk4858 (10 May 2024). [doi:10.1126/science.adk4858](https://doi.org/10.1126/science.adk4858) — البيانات المفتوحة: <https://h01-release.storage.googleapis.com/landing.html>

---

## English

### The idea
One continuous zoom from a whole person down to a single synapse, with eight stops the view settles on and a scale bar that says how big the thing on screen really is:

| Stop | What you see | Scale on screen |
| --- | --- | --- |
| 1. Body | A 1.7 m figure with the head marked (schematic) | 50 cm |
| 2. Head | A head in profile (schematic) | ~23 cm |
| 3. Brain | The brain in profile with the temporal lobe (schematic) | ~15 cm |
| 4. Cortex | The cortical surface and the sample site in the temporal lobe | ~3 mm |
| 5. Cube | The 1 mm³ cube, rotate and zoom | 1 mm |
| 6. Cells | 56,502 cells at the paper's proportions, as a woven dendritic field | ~50 µm |
| 7. Synapses | The synapse field — 150 million synapses | 1 µm |
| 8. One synapse | A cross-section of one synapse: terminal, vesicles, 20 nm cleft, receptors | 100 nm |

- **Play the journey** runs the whole descent, updating the scale bar, the magnification and the current stop.
- The same path can be scrubbed with the wheel or a pinch and settles at the nearest stop.
- A slider and a stop list jump anywhere; arrow keys / PageUp-PageDown step between stops, space plays and pauses.
- **Cell shapes**: cells near the camera are drawn with a soma, a branching dendritic tree and one axon, with spines on the spiny dendrites; glia get their own shapes, bushy astrocytes, oligodendrocytes reaching along axons, ramified microglia. Synapses sit on those processes rather than in empty space, at the paper's distribution: 99.4% on dendrites, 0.394% on somata, 0.197% on axon initial segments.
- **A spike layer**: the **Spikes** button (or `s`) states its own condition in words, on or off, and is disabled with a visible reason on the stops that have no drawn axons (body, head, brain, cortex). It sends spikes travelling along axons, flashing at synapses and continuing into the cells they connect to. The panel has play/pause, speed, a glowing trail, an optional stimulus rhythm and a spike counter. The spikes are **illustrative, not measured**; the screen says so.
- **Roaming between cells**: the **Roam between cells** button leaves the guided view and puts you inside the tissue: drag to look around, `WASD` or the arrow keys to move, the mouse wheel or a pinch to go forward and back, a speed slider and a **Back to the stops** button. The camera moves through the sample instead of orbiting it.
- **Six cortical layers L1-L6** (~2.6 mm) and the white matter below them, with the current layer always on screen: a layer rail at the side, the layer name and depth at the top, and a short notice when you cross a boundary. The 170 um sample slab is drawn as an outline inside the tissue.
- **Click or tap any cell** for a card: its type, soma diameter, drawn arbor extent, the paper's count for that class, its layer and depth, plus a **Follow its axon** button that rides the axon for a few seconds. Spikes keep running while you roam.
- **Six clickable facts** highlight the matching structure in the cube: glia outnumber neurons 2 to 1, oligodendrocytes are the most common cell, rare inputs of up to 50 synapses, 230 mm of vessels, 150 million synapses, neuron classes.
- **The five build steps**: sample → 5,019 sections at 33.9 nm → 4 × 4 nm² imaging and 1.4 PB → automated segmentation plus human proofreading → publication and open data.
- **A full numbers table**, each row pointing at where it comes from in the paper.
- **Arabic and English**, with a default language remembered on the device.

### Running it
Open `index.html` in any modern browser. One file, offline, no external libraries.
- `?lang=en` starts in English; `?stop=3` opens at a given journey stop (0–7); `?play=1` starts the journey immediately.
- `?view=pipeline` / `?view=numbers` opens a tab; `?fact=oligo` opens with a fact selected; `?act=1` starts the spike layer.
- `?stop=2.5` opens mid-move between two stops, which is useful for checking the dive; `?perf=1` runs the whole journey once at a fixed step and prints the frame timings on screen, `?perf=2` the worst case (the cube redrawn and re-processed every frame), `?perf=3` the cube without post-processing.
- `?roam=1` opens straight into roam mode (with `rx`, `rd`, `rz`, `ryaw`, `rpitch` for the camera and `cell=N` to open one cell).
- Arrow keys rotate, `+`/`-` zoom inside the cube, `1`–`6` pick facts, `s` toggles spikes, `R` resets; in roam mode `WASD` or the arrows move and `Esc` leaves.

### Honesty notes
- **All counts and ratios come from the published paper.** **Cell positions are illustrative**, not H01's original coordinates; the app says so on screen.
- **The body and cortex stages are drawn in code.** The hemisphere at the brain stop is an anatomical drawing from Gray's Anatomy (1918, fig. 726, by H. V. Carter, public domain), recoloured with its printed labels removed; the sample marker, the 1 mm³ cube and every number are the app's own and schematic. The head stop frames the same drawing. The screen says so at the stop. The whole-body stop is an illustrative anatomical model: a translucent figure with a skeleton (skull, spine, ribcage, pelvis, limb bones) and hinted organs, a 1.7 m ruler and a 50 cm scale bar, with the sample site called out. The head stop puts the skull and the brain inside a face silhouette. The screen says all of this while you are there, and the numbers start at the cube.
- **The journey between stops is one continuous camera push**, not a cut: the drawing you leave grows about the point you are diving into while the next one arrives at the size its subject already had on screen. The entry sizes are hand-tuned to the drawings, so the move is an illustration of a zoom, not a camera solve.
- **Nothing animates on its own.** With the spike layer off the picture is still: no auto-rotation, no pulse. Two screenshots of the same stop taken seconds apart are identical.
- **The cell shapes are generated** at published cell dimensions (soma 12-20 µm, basal arbor 80-150 µm), not rebuilt from H01's coordinates. 175 cells are drawn in detail on a desktop screen and 70 on a phone; the rest are points, and the UI says so.
- **H01's own imagery is greyscale electron microscopy**, not the coloured fluorescent picture that circulates on social media. Colour here is only for reading the figure.
- **The Numbers tab** carries four "limits of the data" cards under the table: what the numbers are exactly (one cubic millimetre, one patient), measured vs estimated (detection and classifier error rates), manual proofreading, and the limits of the tissue. All of it is taken from the paper's own text.
- **Every fact card** prints a "From the paper: ..." line under its chips, naming the section or figure the number comes from (the paper is numbered by section and figure, not by page in its HTML edition).
- **Synapses are shown twice on purpose**: the automatic split (111,272,315 excitatory and 38,599,354 inhibitory of 149,871,669 detected) and the paper's proofread estimates (111.6M / 70.7M), because the classifier under-counts inhibitory synapses. The drawing uses the automatic split so it matches the numbers printed beside it.
- The paper's per-class counts (16,087 + 32,315 + 8,100 = 56,502) fall 678 short of its published total of 57,180. Classes are shown exactly as published; the gap is not redistributed.
- The 50-synapse drawing is a schematic (one axon, one dendrite, 50 contacts), not a rendering of the data.
- The synapse field is drawn with 14,000 marks standing in for 150 million; the real count is stated in the UI.
- **The one-synapse stop is a diagram of the mechanism**: vesicle shapes and release are drawn, not measured, while the geometry is to scale (20 nm cleft, ~40 nm vesicle, 100 nm bar on screen). The screen states that the release is an illustration.
- **The spikes are a simulation** with illustrative speeds and timing, not recordings from H01, and the screen says so while they run.
- **The six layer thicknesses in roam mode are illustrative**: 200 / 180 / 520 / 260 / 520 / 920 um = 2.6 mm, typical proportions so the difference is visible, not published per-layer numbers. What is published is that the sample spans all six layers from L1 to the white matter, about 3 mm, and that the slab is 170 um thick. Cell density and the class mix per layer are illustrative too, built on the paper's finding that the largest somata and the densest clustering are in L5 and L3.
- **Cell positions in roam mode are generated**, not H01's coordinates; only the counts and sizes are published.
- **The bloom, vignette and grain are a look, not information.** They brighten and soften light the drawing already has and add nothing to it; the brain's folded surface is a seeded procedural pattern standing in for gyri, not a traced MRI surface.

### Files
```
index.html                  the whole app (HTML + CSS + JS, no dependencies; the brain
                            drawing is embedded as a data URI, so it runs offline)
screenshots/                real running screenshots (Arabic and English, desktop and phone)
docs/SOURCES.md             every number with its source line in the paper, plus what is drawn vs measured
```

Screenshots: `01`–`08` are the eight journey stops in Arabic, `09` the one-synapse stop in English; `10` the spike layer mid-flight at the cell stop; `11`–`12` the build-steps and numbers screens; `13` a selected fact; `14`–`16` a phone at the body, one-synapse and cell stops; `17`–`18` the spikes toggle on and off; `19` mid-roam inside the tissue with spikes running, `20` a selected cell's card, `21` roam on a phone, `22` following one cell's axon across a layer boundary, `23`-`24` two shots of one stop seconds apart with spikes off (identical), `25` the anatomical body stop, `26` the same on a phone, `27`-`28` mid-dive from the body into the head and from the head into the brain, `29`-`30` the measured frame timings on desktop and phone, `31` the cube with depth fog and post-processing, `32` the cell stop after the fold and bloom pass, `33` the cube-under-drag timing overlay, `34`-`35` the brain stop (public-domain anatomical drawing) on desktop and phone, `36` the cube-under-drag timing on a phone, `37` the head stop with the same drawing inside the skull.

---

## التشغيل على لينكس · Running on Linux

```bash
./run.sh        # يقدّم الملف على http://localhost:8000 ويطبع الرابط
```
أو افتح `index.html` بالنقر المزدوج: نفس الملف يعمل بدون سيرفر وبدون إنترنت.
الخطوات على ويندوز فوق زي ما هي؛ لينكس محتاج بس `python3` (موجود في أي توزيعة).

![تشغيل المعمل على لينكس · the lab running on Linux](screenshot-linux.png)

### ما تم التحقق منه · What was verified

- بُني الملف واتفتح في Chrome (headless) على لينكس في ٢٧ ديسمبر ٢٠٢٦: الصفحة اترسمت، ومفيش أخطاء JavaScript في الـ console.
- `run.sh` اتجرّب على لينكس وقدّم الصفحة برد 200.
- الصورة أعلاه لقطة من التشغيل الفعلي، مش رسم توضيحي.
- لم يُجرَّب على ويندوز في الجولة دي؛ خطوات ويندوز فوق متوثّقة من قبل.

Verified on Linux on 27 December 2026: the file was built and opened in headless Chrome with no JavaScript
console errors, `run.sh` served the page over HTTP (200), and the screenshot above comes from that run. It was
not re-tested on Windows in this pass; the Windows steps above are the earlier documented ones.
