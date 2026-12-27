# LAB 40 — مختبر هندسة التعدين ومعالجة المعادن | Mining Engineering & Mineral Processing Lab

مختبر جامعي تفاعلي ضمن **MURTAZA ENGINEERING & TECHNOLOGY LABS** — حسابات حقيقية في المتصفح، ثنائي اللغة عربي RTL/إنجليزي، مع مساعد صابونة AI ولوحة تحكم بـ18 مؤشراً حياً.

An interactive university lab in **MURTAZA ENGINEERING & TECHNOLOGY LABS** — real in-browser calculations, bilingual Arabic RTL/English, with Sabouna AI assistant and an 18-indicator live dashboard.

**المطور مرتضى / Developer Mortada** · Developer: MURTAZA

- 🔗 المعاينة Live preview: https://murtaza-omr.github.io/lab-mining-mineral-processing/
- 📦 المستودع Repository: https://github.com/Murtaza-omr/lab-mining-mineral-processing
- 🏛️ المنصة الموحدة Unified labs: https://murtaza-omr.github.io/murtaza-engineering-labs/
- 🌐 منصة المطور مرتضى Mortada Platform: https://murtaza-omr.github.io/

> ⚠ تعليمي فقط: ليس بيان موارد/احتياطي (ليس NI 43-101 ولا JORC)، ولا تصميم منجم أو تفجير أو تهوية للإنتاج، ولا تقييم سلامة، ولا مطابقة أي كود. قسم التفجير صيغ كتب جامعية قياسية للتعليم فقط.
> ⚠ Educational only: not a mineral resource/reserve statement (not NI 43-101 or JORC), not production mine, blast or ventilation design, not a safety assessment, and not compliance with any code. The blasting section uses standard textbook formulas for education only.

## الوحدات | Modules

1. **جسم الخام ودرجة القطع** — حمولة موضعية/معدّنة/مخففة (حجم×كثافة×استخلاص تعدين×(1+تخفيف)، تخفيف بدرجة صفر)، معدن محتوى ومسترجع، درجة قطع `g_cut=100·C/(P·R_proc)`، إيراد وهامش لكل طن، NPV-lite مبسّط موسوم (قبل الضريبة، تدفق سنوي ثابت، بلا رأس مال مستدام/إغلاق) وحساسية الهامش مقابل درجة الرأس مع خط قطع مكافئ لدرجة الرأس = g_cut×(1+تخفيف) (الهامش محسوب من الدرجة المخففة). ليس بيان احتياطي NI 43-101/JORC.
2. **ميكانيكا الصخور** — قص Mohr–Coulomb `τ=c+σn·tanφ` وσ1، Hoek–Brown معمّم مبسّط موسوم (mb/s/a من GSI/mi/D)، RMR89 مجموع تقييمات مدخلة مع صنف تقريبي، قوة عمود Bieniawski تجريبية موسومة وحمل مساحة تابعة وعامل أمان.
3. **حفر وتفجير (تعليمي)** — عبء Konya مبسّط موسوم وتباعد/حشو/حفر سفلي، تركيز شحنة وشحنة/ثقب، عامل مسحوق kg/t، Kuz–Ram x50 تجريبي موسوم، PPV بمسافة مقيّسة تجريبي موسوم يعتمد على الموقع K/β، وملاحظة airblast بلا صيغة مدّعاة.
4. **تهوية المنجم** — Atkinson `p=RQ²` وقدرة هواء/عمود مروحة وسرعة مجرى، تدفق تخفيف ميثان بخلط كامل وتركيز عند Q الحالي، ارتفاع حرارة محسوسة مبسّط موسوم.
5. **النقل والتحميل** — زمن دورة شاحنة حتمي بمكوّناته، رحلات/ساعة وإنتاج أسطول محصور بسعة المحمّلة (الاستخدام × min(معدل الأسطول الإجمالي، سعة المحمّلة الإجمالية))، عامل مطابقة MF، وقود/CO₂ تقدير موسوم بعامل انبعاث مدخل وCO₂/طن من الإنتاج المحصور.
6. **التكسير والطحن والتصنيف** — طاقة Bond `E=10Wi(1/√P80−1/√F80)` وقدرة مطحنة/دخل ونسبة تخفيض، حجم قطع سيكلون d50 تحجيم مبسّط موسوم من نقطة مرجعية (ليس Plitt)، حمل دائر بموازنة كتلة نسب مرور الحجم.
7. **التعويم والاسترجاع وCSV صارم** — حركية درجة أولى دفعية/تدفق سدادي (batch/plug-flow، ليست خلية خلط كامل CSTR) `R=Rinf(1−e^(−kt))` وزمن 90% من Rinf، معادلة منتجين (استرجاع/سحب كتلة/إغناء/معدلات)، CSV صارم بترويسة دقيقة `time_min,recovery_pct` أو `feed_pct,conc_pct,tails_pct` مع أخطاء تحقق مفصلة وملاءمة k بتحويل ln(1−R/Rinf) على الصفوف الصالحة فقط (R≥Rinf مستبعدة ومعدودة) أو متوسط استرجاع تحاليل. العيّنة الافتراضية اصطناعية موسومة مولّدة من R=92(1−e^(−0.8t)) وقيمها مقرّبة لثلاث خانات عشرية.

تصدير CSV/JSON من لوحة التحكم: مدخلات ونتائج وصفوف CSV مع مصدر بيانات موسوم وحدود نماذج وعلم صحة لكل قسم، وتحصين ضد حقن الصيغ في الخلايا النصية. القيم الظاهرة عند فتح الصفحة أمثلة تعليمية موسومة. رسم canvas حي لكل وحدة من الوحدات السبع، وسجل أحداث، ومساعد صابونة AI يجيب محلياً من البيانات الحية والأسئلة العامة عبر نقطة صابونة (بلا حقل مفتاح API أبداً).

**Modules (English):**

1. **Orebody & cutoff grade** — in-situ/mined/diluted tonnes (volume×density×mining recovery×(1+dilution), zero-grade dilution), contained/recovered metal, cutoff `g_cut=100·C/(P·R_proc)`, revenue and margin per tonne, labelled simplified pre-tax NPV-lite (constant annual cash flow, no sustaining capital/closure) and margin-versus-head-grade sensitivity with a head-equivalent cutoff line = g_cut×(1+dilution) (margin is computed from diluted grade). Not an NI 43-101/JORC reserve statement.
2. **Rock mechanics** — Mohr–Coulomb shear `τ=c+σn·tanφ` and σ1, labelled simplified generalised Hoek–Brown (mb/s/a from GSI/mi/D), RMR89 sum of entered ratings with approximate class, labelled empirical Bieniawski pillar strength, tributary-area load and safety factor.
3. **Drill & blast (educational)** — labelled simplified Konya-like burden with spacing/stemming/subdrill, charge concentration and charge per hole, powder factor kg/t, labelled empirical Kuz–Ram x50, labelled empirical site-specific scaled-distance PPV (K/β), airblast note with no claimed formula.
4. **Mine ventilation** — Atkinson `p=RQ²`, air/fan shaft power, airway velocity, complete-mixing methane dilution airflow (q≪Q approximation) and concentration at current Q, labelled simplified sensible-heat rise.
5. **Haulage & loading** — deterministic truck cycle with components, trips/hour, loader-capped fleet production (utilisation × min(gross fleet rate, gross loader capacity)), match factor MF, labelled fuel/CO₂ estimate with entered emission factor and CO₂ per tonne from capped production.
6. **Comminution & classification** — Bond energy `E=10Wi(1/√P80−1/√F80)`, mill/input power, reduction ratio, labelled simplified cyclone d50 scaling from a reference point (not Plitt), circulating-load mass balance from % passing fractions.
7. **Flotation, recovery & strict CSV** — first-order batch/plug-flow kinetics (not a perfectly mixed CSTR) `R=Rinf(1−e^(−kt))`, time to 90% of Rinf, two-product formula (recovery/mass pull/enrichment/rates), strict CSV with exact header `time_min,recovery_pct` or `feed_pct,conc_pct,tails_pct`, detailed validation errors and k fitting by the ln(1−R/Rinf) transform on valid rows only (R≥Rinf excluded and counted) or mean assay recovery. The default sample is labelled synthetic, generated from R=92(1−e^(−0.8t)) rounded to three decimal places.

CSV/JSON export from the dashboard: inputs, results with units and per-section valid/error flags, and CSV rows with labelled data source and model limits, hardened against spreadsheet formula injection. Values on open are labelled educational examples. A live canvas chart per module, an event log, and Sabouna AI answering locally from live data and general questions via the Sabouna endpoint (never an API-key field).

## الوثائق | Documentation

- [ملاحظات النماذج | Model notes](docs/MODEL_NOTES.md)
- [المراجع | References](docs/REFERENCES.md)

## طريقة الاستخدام | How to use

1. افتح رابط المعاينة — لوحة التحكم (18 مؤشراً) والعيّنة الاصطناعية الموسومة تعمل فوراً. / Open the preview — the dashboard (18 indicators) and labelled synthetic sample work immediately.
2. غيّر أي قيمة في الأقسام السبعة — النتائج والرسوم واللوحة تتحدث فوراً، والقيم عند الفتح أمثلة تعليمية عدّلها لبياناتك. / Change any value in the seven sections — results, charts and dashboard update instantly; values on open are educational examples to edit to your data.
3. اقرأ حدود النموذج داخل كل قسم قبل تفسير أي رقم؛ النماذج المبسّطة/التجريبية موسومة صراحة. / Read each section's model limits before interpreting any number; simplified/empirical models are explicitly labelled.
4. الصق CSV تعويم بالترويسة الدقيقة أو ارفع ملفاً (≤1MB) ثم «تحليل CSV» — الأخطاء تُعرض سطراً سطراً ولا ملاءمة على بيانات غير صالحة. / Paste flotation CSV with the exact header or upload a file (≤1MB), then “Analyse CSV” — errors are shown line by line and invalid data is never fitted.
5. صدّر النتائج CSV/JSON من أعلى اللوحة. / Export results as CSV/JSON from the top of the dashboard.
6. بدّل اللغة عربي/English من الشريط العلوي، واسأل صابونة AI (الكرة الحمراء) عن أي قسم أو سؤال عام. / Toggle Arabic/English from the top bar, and ask Sabouna AI (red ball) about any section or any general question.

## التواصل | Contact

Instagram [@hd34](https://instagram.com/hd34) · [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المطور مرتضى / Developer Mortada** — MURTAZA ENGINEERING & TECHNOLOGY LABS · MIT License
