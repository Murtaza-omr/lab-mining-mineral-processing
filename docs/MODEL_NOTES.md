# ملاحظات النماذج | Model notes — LAB 40 مختبر هندسة التعدين ومعالجة المعادن | Mining Engineering & Mineral Processing Lab

ملاحظات نماذج موسومة لكل وحدة. كل القيم عند فتح الصفحة أمثلة تعليمية، والعيّنة الوحيدة اصطناعية موسومة في قسم CSV.
Labelled model notes per module. Values on open are educational examples; the only sample is the labelled synthetic CSV sample.

## 1 جسم الخام ودرجة القطع | Orebody & cutoff
ملخص عربي: حجم×كثافة منتظم بلا نموذج كتلي ولا جيوإحصاء، تخفيف بدرجة صفر، وNPV-lite مبسّط موسوم قبل الضريبة بلا رأس مال مستدام أو إغلاق. رسم الهامش مقابل درجة الرأس وخط القطع فيه مكافئ لدرجة الرأس = g_cut×(1+dil) لأن الهامش محسوب من الدرجة المخففة. ليس بيان موارد/احتياطي وليس NI 43-101/JORC ولا دراسة جدوى.
Uniform volume×density, zero-grade dilution, no block model/geostatistics. NPV-lite is labelled simplified: pre-tax, constant annual cash flow = margin×annual diluted tonnes, no sustaining capital, closure, royalties or price escalation. **Not a resource/reserve statement, not NI 43-101/JORC, not a feasibility study.**

## 2 ميكانيكا الصخور | Rock mechanics
ملخص عربي: Mohr–Coulomb خطي بقيم c/φ مدخلة، وHoek–Brown معمّم مبسّط موسوم من GSI/mi/D، وRMR مجموع تقييمات مدخلة بصنف تقريبي، وقوة عمود Bieniawski تجريبية موسومة أصلها أعمدة فحم — ليست تصميم دعامات ولا تقييم سلامة، مع تحذير خارج w/h بين 0.5 و5.
Linear Mohr–Coulomb with entered c/φ. Generalised Hoek–Brown labelled simplified (mb/s/a from entered GSI/mi/D). RMR is the sum of entered RMR89 ratings plus orientation adjustment; class is approximate. Bieniawski pillar strength is labelled empirical (coal-pillar origin) with uniform tributary-area load — not support design or a safety assessment; warning when w/h is outside 0.5–5 (extrapolation). Entered c/φ may represent rock mass rather than intact rock; RMR orientation adjustment depends on excavation type (tunnel/foundation/slope). RMR is clamped at ≥0 and classified on the rounded integer.

## 3 حفر وتفجير (تعليمي فقط) | Drill & blast (educational only)
ملخص عربي: صيغ كتب جامعية للتعليم فقط — عبء Konya مبسّط موسوم، وKuz–Ram x50 تجريبي موسوم، وPPV بمسافة مقيّسة تجريبي موسوم يعتمد على الموقع، وairblast ملاحظة بلا صيغة. ليس تصميم تفجير للإنتاج ولا تعليمات تنفيذ.
Standard textbook formulas only: Konya-like labelled simplified burden, charge concentration from entered explosive density, Kuz–Ram x50 labelled empirical, scaled-distance PPV labelled empirical and site-specific (entered K/β). Airblast is a note only, no formula claimed. Not production blast design or execution instructions; real blasting requires licensed engineers, permits and a site study.

## 4 تهوية المنجم | Mine ventilation
ملخص عربي: Atkinson لمجرى/شبكة مكافئة واحدة بمقاومة مدخلة، وتخفيف ميثان بخلط كامل وتقريب q≪Q مع تنبيه عند تركيز >100%، وارتفاع حرارة محسوسة مبسّط موسوم بلا رطوبة أو تبخر. حدود الغاز القانونية تختلف بالبلد والهدف مدخل من المستخدم.
Atkinson p=RQ² for one equivalent airway/network with entered R (real networks need Hardy–Cross/simulation). Methane dilution assumes complete mixing with the q≪Q approximation; computed concentration >100% is flagged as physically impossible. Sensible-heat rise is labelled simplified (no humidity, evaporation or autocompression). Legal gas limits vary by country; the target is a user input.

## 5 النقل والتحميل | Haulage & loading
ملخص عربي: زمن دورة حتمي بسرعات متوسطة ثابتة، وعامل مطابقة تقليدي، وإنتاج محصور بسعة المحمّلة (الاستخدام × الأصغر من معدل الأسطول الإجمالي وسعة المحمّلة الإجمالية)، ووقود/CO₂ تقدير موسوم بعامل انبعاث مدخل.
Deterministic cycle at constant average speeds (no rimpull curves, rolling resistance or stochastic queueing). Conventional match factor MF=(N·t_load)/t_cycle. Fuel/CO₂ is a labelled estimate with an entered emission factor (default 2.68 kg CO₂/L diesel, labelled approximation); production is loader-capped: effective production = utilisation × min(gross fleet rate, gross loader capacity = payload×60/loading time), utilisation applied once to the capped rate and to total fleet fuel; CO₂ per tonne uses capped production.

## 6 التكسير والطحن والتصنيف | Comminution & classification
ملخص عربي: طاقة Bond بمؤشر Wi مدخل بلا تصحيحات Rowland، وحجم قطع سيكلون d50 تحجيم مبسّط موسوم من نقطة مرجعية (ليس Plitt ولا قياساً)، وحمل دائر موازنة كتلة بنسب مرور حجم مدخلة بلا ماء أو كثافة لب.
Bond specific energy with entered Wi (ore/stage dependent in reality; no Rowland corrections). Cyclone d50 is labelled simplified scaling d50=d50_ref·√(Q_ref/Q) from an entered reference point — not the Plitt model and not a measurement. Circulating load is a mass balance on entered % passing fractions, without water/pulp-density effects.

## 7 التعويم وCSV صارم | Flotation & strict CSV
ملخص عربي: حركية درجة أولى دفعية/تدفق سدادي (ليست CSTR خلط كامل)، ومعادلة منتجين موازنة كتلة بصيغة مقيّسة تتجنب انهيار الأعداد متناهية الصغر، وCSV صارم بترويسة دقيقة وحدود صفوف/أحرف، وملاءمة k بتحويل ln على الصفوف الصالحة فقط مع استبعاد R≥Rinf وعدّها. العيّنة الافتراضية اصطناعية موسومة.
First-order batch/plug-flow kinetics with entered Rinf/k — not a perfectly mixed CSTR cell (that would be R=Rinf·kτ/(1+kτ)); reality: k distribution, particle size, selectivity. Two-product formula is an exact mass balance given representative steady-state assays. Strict CSV: exact header `time_min,recovery_pct` (≥4 rows, increasing time, no duplicates) or `feed_pct,conc_pct,tails_pct` (≥3 rows, 0≤tails<feed<conc≤100); no quotes/extra columns/inner spaces/non-finite values. k fitted by ln(1−R/Rinf) least squares on valid rows only; R≥Rinf rows excluded and counted. Default sample is labelled synthetic, generated from R=92(1−e^(−0.8t)) with values rounded to three decimal places. Strict CSV caps: ≤5000 data rows, ≤200000 characters, time ≤1e6 min; invalid Rinf gives an explicit no-fit error (no silent fallback).

Developer: MURTAZA — المطور مرتضى / Developer Mortada · MURTAZA ENGINEERING & TECHNOLOGY LABS
Contact: Instagram @hd34 · +17633422732 · +447576061496
