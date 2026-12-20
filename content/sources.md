# מקורות

כל טענה אנטומית, קלינית או היסטורית באתר צריכה מקור. הקובץ הזה מרכז אותם.

## אנטומיה וקליניקה — לכל העצבים

- StatPearls (NCBI Bookshelf, גישה חופשית) — הסדרה "Neuroanatomy, Cranial Nerve". פרק לכל עצב:
  - I: https://www.ncbi.nlm.nih.gov/books/NBK556066/
  - VII: https://www.ncbi.nlm.nih.gov/books/NBK526024/
  - X: https://www.ncbi.nlm.nih.gov/books/NBK537171/
  - שאר הפרקים: חיפוש "StatPearls Neuroanatomy Cranial Nerve" ב-NCBI Bookshelf.
- Wikipedia: Cranial nerves — https://en.wikipedia.org/wiki/Cranial_nerves (סקירה, טבלת פתחים, היסטוריה).

## טענות ספציפיות שכדאי לזכור את המקור שלהן

| טענה | איפה באתר | מקור |
|---|---|---|
| כ-80% מהסיבים בעצב התועה תחושתיים (הערכה מקובלת) | עצב X | StatPearls, Vagus |
| ~400 סוגי קולטני ריח פעילים באדם | עצב I | Wikipedia: Olfactory receptor |
| השבלול: 2.5–2.75 סיבובים, ~3 ס"מ באורך פרוש | עצב VIII | Wikipedia: Cochlea |
| עצב הריח: ~20 צרורות (fila olfactoria), מיליוני אקסונים; העצב הקצר ביותר | עצב I | Wikipedia: Olfactory nerve |
| עצב הראייה: 770 אלף עד 1.7 מיליון סיבים, ~53% חוצים | עצב II | Wikipedia: Optic nerve |
| עור זווית הלסת — C2–C3, לא העצב החמישי | עצב V | Wikipedia: Trigeminal nerve |
| שריר הארכוף — שריר השלד הקטן ביותר | עצב VII | Wikipedia: Stapedius muscle |
| התעלפות וזו-וגאלית: האטת הלב (עצב התועה) + נסיגת הטונוס הסימפתטי | עצב X | Wikipedia: Reflex syncope |
| עצב VI כ"סימן ממקם כוזב" בלחץ תוך-גולגולתי | עצב VI | StatPearls, Abducens |
| שיתוק מרכזי חוסך את המצח (עצבוב קורטיקלי דו-צדדי של החלק העליון) | עצב VII, המעבדה | StatPearls, Facial |
| סיבי האישון בהיקף עצב III — לחץ חיצוני פוגע באישון מוקדם | עצב III | StatPearls, Oculomotor |
| לולאת מאייר = רבע עליון; קרינה קודקודית = רבע תחתון; חסכון מקולרי בקליפה | מסלול הראייה | Wikipedia: Visual field; Meyer's loop |

## היסטוריה (ציר הזמן)

לכל אירוע ב-`content/timeline.js` יש שדה `source` עם קישור. השנים:
גלנוס (~170, 7 זוגות) · וזאליוס (1543) · וויליס (1664, Cerebri Anatome, 9 זוגות, איורי כריסטופר רן) ·
וויט (1751, רפלקס האישון) · זמרינג (1778, 12 זוגות) · בל (1821) · רינה (1855) · פריטש (1878, העצב הטרמינלי) ·
לוי (1921, Vagusstoff; נובל 1936) · FDA (1997, P970003 — גירוי עצב התועה לאפילפסיה) · קורונה ואנוסמיה (2020; Brann et al., Science Advances).

## איורים ומודלים

כל האיורים הדו-ממדיים צוירו לאתר עצמו ב-SVG (src/lib/brainstem.js ורכיבי המעבדה).

המודל התלת-ממדי (`public/models/brain-cn.glb`): Anderson M. Winkler, Brain for Blender, https://brainder.org/research/brain-for-blender/ — CC BY-SA 3.0, דרך nadaval56/brain (assets/brain.glb). הנגזרת שלנו (scripts/make-model.py) משותפת באותו רישיון. מסלולי העצבים על המודל צוירו באתר (src/lib/brain3d.js) לפי מקומות היציאה מגזע המוח במודל; הם מפושטים.
אם יתווספו תמונות — אותם כללי רישיון כמו באתר הרנטגן: CC BY / CC0 / נחלת הכלל בלבד, בלי NC, ND או SA.

## כללים קליניים — אימות (נובמבר 2026)

### חיסכון במצח בפגיעה מוחית (עצב VII)
- **התצפית הקלינית** (בפגיעה מעל הגרעין המצח נשמר; בפגיעה בעצב — כל חצי הפנים): מוסכמת. Radiopaedia, "Facial palsy":
  "in the former there is sparing of the ipsilateral forehead muscles ... This is due to bilateral innervation of the forehead muscles"
  https://radiopaedia.org/articles/facial-palsy
- **המנגנון:** ההסבר הקלאסי (עצבוב דו-צדדי של החלק העליון) נתמך במחקר מעקב-מסלולים בקופים:
  Morecraft RJ et al., Brain 2001;124(1):176-208, doi:10.1093/brain/124.1.176 —
  "M1, LPMCv, LPMCd and M4 projected primarily to the contralateral lateral subnucleus, which innervated the perioral musculature" ;
  "M3 projected bilaterally to the dorsal and intermediate subnuclei, which innervated the frontalis and orbicularis oculi" ;
  "Bilateral innervation of the upper face is supplied by M2 and M3."
  https://academic.oup.com/brain/article/124/1/176/309282
  כלומר: הקלט הדו-צדדי למצח מגיע בעיקר מאזורים מוטוריים בצד הפנימי של המוח (M2, M3 — כולל קליפת החגורה), ולכן נשמר גם כששבץ פוגע בקליפה המוטורית הצדדית.
- **הסתייגות:** Radiopaedia מציין שההסבר המסורתי "may not be supported by the literature", ומפנה ל-
  Mahadevappa K et al., "Facial paralysis: a critical review of accepted explanation", Med Hypotheses 2010;74(3):508-9.
  הניסוח באתר ("החלק בגרעין שמפעיל את המצח מקבל פקודות משני צדי המוח") הוא הפישוט המקובל, ונתמך ב-Morecraft 2001.

### כיוון הסטייה של הלשון והענבל (עצבים XII ו-X)
- לשון: בפגיעה בעצב XII היא סוטה לצד הפגוע (הגניוגלוסוס הבריא דוחף לבד). ענבל: נמשך לצד הבריא בפגיעה בעצב X.
  Radiopaedia: https://radiopaedia.org/articles/98541 ; Medbullets Step 1: https://step1.medbullets.com/testview?qid=108926 ;
  Deranged Physiology, CN IX–X: https://derangedphysiology.com/main/required-reading/neurological-intensive-care/Chapter-469/lesions-glossopharyngeal-and-vagus-nerves-cn-ix-and-x

## המפות האינטראקטיביות (src/lib/diagrams.js)
- אזורי העצב החמישי וזווית הלסת (C2–C3, great auricular): Wikipedia: Trigeminal nerve — https://en.wikipedia.org/wiki/Trigeminal_nerve
- עצבוב הלשון (טעם: VII קדמי, IX אחורי כולל הפטמות המוקפות, X בסיס ומכסה הגרון; מגע: V3 קדמי, IX אחורי; תנועה: XII חוץ מ-palatoglossus שמקבל X): Wikipedia: Tongue — https://en.wikipedia.org/wiki/Tongue ; TeachMeAnatomy: https://teachmeanatomy.info/head/organs/tongue/
- חמשת ענפי עצב הפנים והשרירים שלהם: TeachMeAnatomy — https://teachmeanatomy.info/head/cranial-nerves/facial-nerve/
- החלום של אוטו לוי (עצב X): הסיפור של לוי עצמו, מצוטט ב-British Pharmacological Society, Pharmacology Hall of Fame — https://www.bps.ac.uk/about/About-pharmacology/Pharmacology-Hall-of-Fame/Articles/otto-loewi ; ראו גם https://en.wikipedia.org/wiki/Otto_Loewi (בחלק מהמקורות השנה 1920 ובחלקם 1921; הניסוי עצמו נעשה באביב 1921 — לכן באתר לא נכתבה שנה לחלום).

## עצב 0 (nerve-zero.html)
- Wikipedia: Terminal nerve — https://en.wikipedia.org/wiki/Terminal_nerve : התגלה ב-1878 בכרישים (פריטש), נמצא באדם ב-1913; "first appears bilaterally as a microscopic plexus of unmyelinated peripheral nerve fibers in the subarachnoid space covering the straight gyrus"; "not connected to the olfactory bulb"; נקרע בקלות בהוצאת המוח; מופיע ב-TA2; השערות: פרומונים, רבייה (ניסוי באוגרים 1987); קשר אפשרי לתסמונת קלמן. השמות: nerve of Pinkus, CN XIII, zero nerve, nerve N.
- Wikipedia: Kallmann syndrome — https://en.wikipedia.org/wiki/Kallmann_syndrome : נדידת תאי GnRH מאזור האף להיפותלמוס, דרך הלוחית המנוקבת יחד עם סיבי עצב הריח.
- GnRH בסיבי העצב: סקירות 2019 — Zoological Letters, https://link.springer.com/doi/10.1186/s40851-019-0138-y ; Peña-Melián et al., Anat Rec 2019 (doi:10.1002/ar.23826). Bordoni & Zanier 2013, https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3601045/
- לא אומת ולכן לא נכתב באתר: מי מצא אותו באדם ב-1913; מסלול לתוך מחיצת האף; תפקיד בכלי הדם או בבלוטות של האף.

## תמונות היסטוריות (content/images.js)

כל הקבצים מוויקישיתוף. הרישיון נבדק בקוד של עמוד הקובץ עצמו (לא בתוצאות חיפוש), נובמבר 2026:

- איורי "האנטומיה של גריי", מהדורה 20 (1918) — Gray724, Gray772, Gray774, Gray777, Gray784, Gray790, Gray793, Gray795: `{{PD-scan|PD-old-100-1923}}` — נחלת הכלל.
- וזאליוס, Fabrica (1543), בסיס המוח: `{{PD-old}}`.
- וויליס, Cerebri anatome (1664), Wellcome L0032335: `{{cc-by-4.0}}` — Wellcome Collection.
- דיוקן צ'רלס בל, Wellcome L0011359: `{{cc-by-4.0}}`.
- אוטו לוי 1929: `{{Cc-by-4.0}}`.
- ראש אוגוסטוס בפרופיל, Getty Museum (78.AA.261), בסיס למפת ענפי עצב הפנים: `photo license = {{cc-zero}}`, היצירה מהמאה ה-1 לפני הספירה. [עמוד הקובץ](https://commons.wikimedia.org/wiki/File:Portrait_Head_of_Augustus,_left_profile_-_Getty_Museum_(78.AA.261).jpg).

טענות בכיתובים:
- בעצב התת-לשוני "נוסעים" סיבים מעצב הצוואר הראשון (C1), וחלקם יוצאים ממנו ב"ענף היורד" (descending hypoglossal / ansa cervicalis): [Wikipedia: Hypoglossal nerve](https://en.wikipedia.org/wiki/Hypoglossal_nerve), [Wikipedia: Ansa cervicalis](https://en.wikipedia.org/wiki/Ansa_cervicalis).
- העצבים IX, X ו-XI יוצאים יחד דרך הפתח הצווארי (Gray793, Gray791) — ראו foramina.js.

## מהמחקר החדש (content/research.js)

המאמרים נבחרים מ-PubMed (ספריית הרפואה הלאומית של ארה"ב) דרך E-utilities: https://www.ncbi.nlm.nih.gov/books/NBK25501/ . הכותרות בעברית הן תרגום שלנו לכותרת המקורית בלבד; לא סיכמנו ולא שפטנו את התוכן. הקישורים מובילים לעמוד המאמר ב-PubMed.

## בתקשורת (content/press.js)

### אברי גלעד ושיתוק בל (נובמבר 2026)
- הדיווחים: [ynet](https://www.ynet.co.il/entertainment/article/hyvg6qo6fe), [mako](https://www.mako.co.il/news-entertainment/2026_q4/Article-7ba45b6ab60b1a1027.htm), [ice](https://www.ice.co.il/media/news/article/1136603), [ice, למחרת](https://www.ice.co.il/media/news/article/1136632). ההשערה על המסטיק היא של גלעד; mako ציינו שאין לה ביסוס רפואי.
- עדכון ההחלמה (כ-85%, הטיפולים הנוספים וההסתייגות שלו מהם, דברי הרופאה על סטרואידים מוקדמים): [כיכר השבת, 30.11.2026](https://www.kikar.co.il/israel-news/bells-palsy-recovery-avri-gilad), לפי הראיון בתוכנית "אברי ושרקי" (קשת 12, 29.11).
- המחקר הישראלי על סוכרת ושיתוק בל: Boldes T et al., Bell's Palsy in 11,255 Cases: Cardiometabolic Associations in a Population-Based Healthcare Database, Otolaryngol Head Neck Surg 2026;175(6):1308-1317, [PubMed 42605940](https://pubmed.ncbi.nlm.nih.gov/42605940/). 5,489,298 מבוטחי כללית, 2005-2022; היארעות כ-18 ל-100 אלף בשנה; סוכרת 21% מול 6%, aOR 1.63.
- הסיבה לא ידועה, חשד להרפס: [סקירה ב-PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC3275144/), [patient.info](https://patient.info/health/bells-palsy).
- סטרואידים בתוך 72 שעות מקטינים החלמה חלקית: [NIHR](https://evidence.nihr.ac.uk/alert/corticosteroids-improve-recovery-rates-after-bells-palsy).
- רוב המטופלים מחלימים בתוך שבועות עד חודשים: patient.info; גם content/nerves.js (עצב הפנים).

### סיפורים נוספים (נבדקו בנובמבר 2026)
- מיכל אנסקי: [סרוגים 2019](https://www.srugim.co.il/329198-רפואה-שלמה-מיכל-אנסקי), [ice 2023](https://www.ice.co.il/tv/news/article/936448), [וואלה 2022](https://finance.walla.co.il/item/3541969), [ynet 2025](https://www.ynet.co.il/wellness/article/yokra14410195). סינקינזיס: [Wikipedia](https://en.wikipedia.org/wiki/Synkinesis).
- מיכל מרקס ו-BlinkER: [ynet לאשה](https://www.ynet.co.il/laisha/article/rj5kinqsze) (בעמוד אין תאריך; ינואר 2026 לפי נתיב התמונות), [NCT06069128](https://clinicaltrials.gov/study/NCT06069128). VII ו-VIII בתעלת השמע הפנימית: [Wikipedia](https://en.wikipedia.org/wiki/Internal_auditory_meatus).
- טיפול גנטי CLIC5: [אוניברסיטת תל אביב](https://english.tau.ac.il/research/gene-therapy-preserves-hearing), [Jerusalem Post](https://www.jpost.com/health-and-wellness/article-867493), המאמר [PMID 40859056](https://pubmed.ncbi.nlm.nih.gov/40859056/).
- דמעות ותוקפנות: [ice](https://www.ice.co.il/research/news/article/1001174), המאמר [PMID 38127837](https://pubmed.ncbi.nlm.nih.gov/38127837/).
- פגיעות שמיעה בלוחמים: [מעריב](https://www.maariv.co.il/news/military/Article-1064500).
- חלי ממן: [mako](https://www.mako.co.il/health-news/Article-9f73ae640e02e91027.htm), [וואלה](https://www.walla.co.il/healthy/health-news/3837756) (13 במאי 2026).

- משפט הזיכרון Standing Room Only לפתחי V1-V3: [Wikipedia: Trigeminal nerve](https://en.wikipedia.org/wiki/Trigeminal_nerve) (הפתחים); המשפט עצמו מקובל בהוראת אנטומיה.

## קליניקה (content/cases.js)

המקרים בדויים, ונבנו לפי התמונות הקליניות המקובלות. המקורות לכל מקרה (נבדק שהעמודים קיימים, נובמבר 2026):

- שיתוק בל, וחיסכון במצח בפגיעה מוחית: [Wikipedia: Bell's palsy](https://en.wikipedia.org/wiki/Bell%27s_palsy), [Wikipedia: Facial nerve paralysis](https://en.wikipedia.org/wiki/Facial_nerve_paralysis), [Wikipedia: Stroke](https://en.wikipedia.org/wiki/Stroke). ראו גם "חיסכון במצח" למעלה.
- עצב III: לחץ (מפרצת בעורק המקשר האחורי, אישון רחב) מול פגיעה באספקת הדם (סוכרת, אישון נשמר, "medical third" / "surgical third"): [Wikipedia: Oculomotor nerve palsy](https://en.wikipedia.org/wiki/Oculomotor_nerve_palsy), [Wikipedia: Posterior communicating artery](https://en.wikipedia.org/wiki/Posterior_communicating_artery).
- עצב VI ולחץ תוך-גולגולתי (סימן ממקם כוזב, בצקת בדיסקה): [Wikipedia: Sixth nerve palsy](https://en.wikipedia.org/wiki/Sixth_nerve_palsy), [Wikipedia: Idiopathic intracranial hypertension](https://en.wikipedia.org/wiki/Idiopathic_intracranial_hypertension).
- שוואנומה וסטיבולרית (ירידה בשמיעה באוזן אחת, טנטון; כשהגידול גדל, לחץ על העצב התלת-ראשי ועל עצב הפנים): [Wikipedia: Vestibular schwannoma](https://en.wikipedia.org/wiki/Vestibular_schwannoma).
- המיאנופסיה ביטמפורלית ובלוטת יותרת המוח: [Wikipedia: Bitemporal hemianopsia](https://en.wikipedia.org/wiki/Bitemporal_hemianopsia), [Wikipedia: Pituitary adenoma](https://en.wikipedia.org/wiki/Pituitary_adenoma), [Wikipedia: Optic chiasm](https://en.wikipedia.org/wiki/Optic_chiasm).
- הסינוס המערתי (III, IV, V1, V2, VI; V3 יוצא בחור הסגלגל): [Wikipedia: Cavernous sinus syndrome](https://en.wikipedia.org/wiki/Cavernous_sinus_syndrome), [Wikipedia: Cavernous sinus](https://en.wikipedia.org/wiki/Cavernous_sinus).
- החור הצווארי (IX, X, XI; הענבל לצד הבריא): [Wikipedia: Vernet's syndrome](https://en.wikipedia.org/wiki/Vernet%27s_syndrome), [Wikipedia: Jugular foramen](https://en.wikipedia.org/wiki/Jugular_foramen).
- עצב XII (הלשון לצד הפגוע, דלדול ורטטים בפגיעת נוירון תחתון): [Wikipedia: Hypoglossal nerve](https://en.wikipedia.org/wiki/Hypoglossal_nerve).
- תסמונת ובר (III באותו צד, חולשה בגוף בצד הנגדי): [Wikipedia: Weber's syndrome](https://en.wikipedia.org/wiki/Weber%27s_syndrome).
- תסמונת המוח המוארך הצדדית (וולנברג): [Wikipedia: Lateral medullary syndrome](https://en.wikipedia.org/wiki/Lateral_medullary_syndrome), [Wikipedia: Horner's syndrome](https://en.wikipedia.org/wiki/Horner%27s_syndrome).

## נושאים קליניים שנוספו (בצקת דיסקה, הורנר, מיאסתניה, INO)
- בצקת דיסקה (papilledema): [Wikipedia: Papilledema](https://en.wikipedia.org/wiki/Papilledema).
- תסמונת הורנר: עפעף צונח מעט ואישון קטן: [Wikipedia: Horner's syndrome](https://en.wikipedia.org/wiki/Horner%27s_syndrome).
- מיאסתניה גרביס: חולשה שמחמירה במאמץ, אישונים תקינים: [Wikipedia: Myasthenia gravis](https://en.wikipedia.org/wiki/Myasthenia_gravis).
- INO: [Wikipedia: Internuclear ophthalmoplegia](https://en.wikipedia.org/wiki/Internuclear_ophthalmoplegia).

## INO (מעבדת תנועות העיניים)

- [Wikipedia: Internuclear ophthalmoplegia](https://en.wikipedia.org/wiki/Internuclear_ophthalmoplegia): העין בצד הפגיעה לא מצליחה להתקרב לאף במבט לצד הנגדי, ניסטגמוס בעין המתרחקת, התכנסות לרוב שמורה, השם לפי צד הפגיעה, טרשת נפוצה אצל צעירים (לעיתים דו-צדדית) ושבץ אצל מבוגרים.
- [Wikipedia: Medial longitudinal fasciculus](https://en.wikipedia.org/wiki/Medial_longitudinal_fasciculus): המסילה שמחברת את גרעין VI לגרעין III הנגדי (תת-הגרעין של הישר הפנימי) למבט צדדי משותף.

## תסמונת הורנר (מעבדת האישונים)

- המסלול הסימפתטי של שלושה נוירונים (היפותלמוס, חוט השדרה בגובה T1, הגנגליון הצווארי העליון ולאורך עורק התרדמה), אישון קטן, צניחת עפעף קלה, חוסר הזעה לפעמים, הבדל בין האישונים שגדל בחושך ורפלקס לאור תקין: [Wikipedia: Horner's syndrome](https://en.wikipedia.org/wiki/Horner%27s_syndrome).
- ההשוואה לפגיעה בעצב III (אישון רחב, צניחה גדולה, עין למטה והחוצה): ראו content/nerves.js (העצב המניע את העין).
- גדלי האישונים בסימולטור משוערים, להמחשה.

## מעבדת מעגלי הרפלקס (lab-reflex.html)

- רפלקס הקרנית: V1 קולט, VII מבצע, תגובה ישירה ועקיפה: [Wikipedia: Corneal reflex](https://en.wikipedia.org/wiki/Corneal_reflex).
- רפלקס ההקאה: IX קולט, X מבצע; בפגיעה ב-X החך לא עולה בצד הפגוע והענבל נמשך לצד הבריא (כמו ב-content/nerves.js): [Wikipedia: Pharyngeal reflex](https://en.wikipedia.org/wiki/Pharyngeal_reflex), [Wikipedia: Vagus nerve](https://en.wikipedia.org/wiki/Vagus_nerve).
- רפלקס שריר הארכוף (acoustic reflex): VIII קולט, VII מבצע, התכווצות בשתי האוזניים גם כשהצליל באוזן אחת; בפגיעה ב-VII רגישות לרעשים חזקים: [Wikipedia: Acoustic reflex](https://en.wikipedia.org/wiki/Acoustic_reflex).
- רפלקס הלסת: V3 קולט ומבצע; אצל בריאים לרוב חלש או לא נראה; רפלקס ער מרמז על פגיעה בנוירון המוטורי העליון בשני הצדדים, מעל הגשר: [Wikipedia: Jaw jerk reflex](https://en.wikipedia.org/wiki/Jaw_jerk_reflex).
- המודל בסימולטור מפושט: הוא מציג קולט, מרכז בגזע המוח ומבצע לשני הצדדים, בלי הגרעינים הספציפיים.

## מעבדת הפה והצוואר (lab-mouth.html)

- פגיעה בעצב התועה (X) בצד אחד: החך הרך לא עולה בצד הפגוע, והענבל נמשך לצד הבריא: [Wikipedia: Vagus nerve, Clinical significance](https://en.wikipedia.org/wiki/Vagus_nerve#Clinical_significance), [Wikipedia: Palatine uvula](https://en.wikipedia.org/wiki/Palatine_uvula). ראו גם content/nerves.js (העצב התועה).
- פגיעה בעצב התת-לשוני (XII): הלשון סוטה לצד הפגוע בהוצאה, ועם הזמן מופיעות התנוונות ופסיקולציות באותו צד: [Wikipedia: Hypoglossal nerve, Clinical significance](https://en.wikipedia.org/wiki/Hypoglossal_nerve#Clinical_significance).
- העצב הנלווה (XI): השריר הטרפזי מרים את הכתף באותו צד; שריר ה-SCM מסובב את הסנטר לצד הנגדי, ולכן פגיעה בצד אחד מחלישה את הסיבוב לצד השני; בפגיעה הכתף שמוטה: [Wikipedia: Accessory nerve](https://en.wikipedia.org/wiki/Accessory_nerve), [Wikipedia: Sternocleidomastoid muscle](https://en.wikipedia.org/wiki/Sternocleidomastoid_muscle).
- רפלקס ההקאה: הצד הקולט הוא העצב הלשוני-לועי (IX), הצד המבצע הוא העצב התועה (X): [Wikipedia: Pharyngeal reflex](https://en.wikipedia.org/wiki/Pharyngeal_reflex).

## מצבים: שיתוק בל (content/conditions.js)
- הנחיות האיגוד האמריקאי לאף-אוזן-גרון (AAO-HNS): [Baugh et al. 2013, PMID 24189771](https://pubmed.ncbi.nlm.nih.gov/24189771/). אבחנה לפי סיפור ובדיקה; אין צורך שגרתי בבדיקות דם או בהדמיה; סטרואידים בבליעה בתוך 72 שעות; תרופות נגד נגיפים לא לבד, ואפשר בנוסף לסטרואידים; הגנה על העין; לא ממליצים על ניתוח שחרור באופן שגרתי.
- סטרואידים: [Madhok et al., Cochrane 2016, PMID 27428352](https://pubmed.ncbi.nlm.nih.gov/27428352/). החלמה חלקית אחרי 6 חודשים: 17% עם סטרואידים מול 28% בלי.
- תרופות נגד נגיפים: [Gagyor et al., Cochrane 2019, PMID 31486071](https://pubmed.ncbi.nlm.nih.gov/31486071/). השילוב עם סטרואידים: תועלת לא ודאית.
- [NHS: Bell's palsy](https://www.nhs.uk/conditions/bells-palsy/): טיפול מוקדם בתוך 72 שעות; סימני שבץ הם מצב חירום; רוב השיפור בתוך חודשים.
- [Wikipedia: Bell's palsy](https://en.wikipedia.org/wiki/Bell%27s_palsy): שכיחות 1–4 ל-10,000 בשנה; גורמי סיכון: סוכרת, הריון, זיהום בדרכי הנשימה העליונות; HSV-1 חשוד; תסמינים (טעם, כאב באוזן, היפראקוזיס); תחילת שיפור בתוך שלושה שבועות; סינקינזיס ודמעות תנין; אבחנה מבדלת (שבץ, רמזי האנט, ליים, גידול, סרקואידוזיס, חבלה).
- [Wikipedia: Ramsay Hunt syndrome type 2](https://en.wikipedia.org/wiki/Ramsay_Hunt_syndrome_type_2): שלפוחיות באוזן, כאב, ירידה בשמיעה וסחרחורת.

## מצבים: נוירלגיה טריגמינלית (condition-trigeminal-neuralgia.html)
- הגדרה, סוגים (קלסית, משנית, אידיופתית) ואבחנה: [Cruccu et al., Neurology 2016](https://pubmed.ncbi.nlm.nih.gov/27306631/).
- MRI לכל המאובחנים, קרבמזפין או אוקסקרבזפין כטיפול ראשון, ניתוח לשחרור לחץ כבחירה ראשונה בין הניתוחים כשיש לחץ של כלי דם, ופעולות דרך העור וקרינה ממוקדת כחלופות: [EAN guideline, Bendtsen et al. 2019](https://pubmed.ncbi.nlm.nih.gov/30860637/).
- שכיחות (כ-4 עד 13 ל-100,000 בשנה), גיל מעל 50, יותר נשים, העורק המוחוני העליון, טריגרים: [Wikipedia: Trigeminal neuralgia](https://en.wikipedia.org/wiki/Trigeminal_neuralgia), [NHS](https://www.nhs.uk/conditions/trigeminal-neuralgia/).
- ניתוח לשחרור לחץ: [Wikipedia: Microvascular decompression](https://en.wikipedia.org/wiki/Microvascular_decompression).

## מצבים: אובדן חוש הריח (condition-anosmia.html)
- הגדרות (אנוסמיה, היפוסמיה, פרוסמיה, פנטוסמיה), שכיחות (כחמישית עם ירידה, כ-5% אובדן מלא), גורמים, בדיקות מתוקפות, אימון ריח כהמלצה עיקרית אחרי זיהום נגיפי ופגיעת ראש, ומיעוט הראיות לתרופות: [Hummel et al. 2017](https://pubmed.ncbi.nlm.nih.gov/29528615/), [Whitcroft et al. 2023](https://pubmed.ncbi.nlm.nih.gov/37454287/).
- קורונה ותאים תומכים: [Brann et al. 2020](https://www.science.org/doi/10.1126/sciadv.abc5801).
- סקירה כללית, מחלות ניווניות, בטיחות: [Wikipedia: Anosmia](https://en.wikipedia.org/wiki/Anosmia), [Wikipedia: Olfactory training](https://en.wikipedia.org/wiki/Olfactory_training).

## מצבים: דלקת של עצב הראייה
- [Beck et al., NEJM 1992 (Optic Neuritis Treatment Trial)](https://pubmed.ncbi.nlm.nih.gov/1734247/): סטרואידים בעירוי זירזו את ההחלמה בלי לשנות את התוצאה הסופית; סטרואידים בבליעה לבדם נקשרו ליותר התקפים חוזרים.
- [Toosy et al., Lancet Neurology 2014](https://pubmed.ncbi.nlm.nih.gov/24331795/): גילאים, שכיחות בנשים, כאב בתנועת העין, הקשר לטרשת נפוצה, NMOSD ו-MOG, אבחנה מבדלת.
- [Wikipedia: Optic neuritis](https://en.wikipedia.org/wiki/Optic_neuritis).

## מצבים: שיתוק העצב השלישי
- [Fang et al., JAMA Ophthalmology 2017](https://pubmed.ncbi.nlm.nih.gov/27893002/): כ-4 מקרים ל-100,000 בשנה; פגיעה מיקרו-וסקולרית כסיבה השכיחה; מפרצת פחות שכיחה.
- [סקירה על שיתוק III ממפרצת של העורק המקשר האחורי (Revista de Neurologia)](https://pubmed.ncbi.nlm.nih.gov/41351389/).
- [Wikipedia: Oculomotor nerve palsy](https://en.wikipedia.org/wiki/Oculomotor_nerve_palsy), [Intracranial aneurysm](https://en.wikipedia.org/wiki/Intracranial_aneurysm): מעורבות האישון בלחץ מבחוץ, החלמה בתוך כ-3 חודשים בפגיעה מכלי דם קטנים, הרניאציה, הסינוס המערתי.

## מצבים: ירידת שמיעה פתאומית
- [Chandrasekhar et al., AAO-HNS 2019](https://pubmed.ncbi.nlm.nih.gov/31369359/) ו[סיכום בשפה פשוטה](https://pubmed.ncbi.nlm.nih.gov/31369348/): ההגדרה (30 דציבל, 3 תדרים, 72 שעות), 5 עד 27 ל-100,000, סיבה מזוהה רק בכ-10%, בלי בדיקות דם ו-CT שגרתיים, הערכה ל-MRI, סטרואידים בתוך שבועיים, הזרקה לאוזן התיכונה כטיפול נוסף בשבועות 2 עד 6, תא לחץ כאפשרות, החלמה ספונטנית ב-32% עד 65%.
- [Wikipedia: Sudden sensorineural hearing loss](https://en.wikipedia.org/wiki/Sudden_sensorineural_hearing_loss).

## מצבים: דלקת של עצב שיווי המשקל
- [Strupp et al., J Vestib Res 2022 (Bárány Society)](https://pubmed.ncbi.nlm.nih.gov/35723133/): ההגדרה והקריטריונים.
- [Kattah et al., Stroke 2009](https://pubmed.ncbi.nlm.nih.gov/19762709/): בדיקת HINTS רגישה יותר לשבץ מ-MRI מוקדם.
- [Fishman et al., Cochrane 2011](https://pubmed.ncbi.nlm.nih.gov/21563170/): אין מספיק ראיות לתועלת קלינית של סטרואידים.
- [Wikipedia: Vestibular neuritis](https://en.wikipedia.org/wiki/Vestibular_neuritis), [Labyrinthitis](https://en.wikipedia.org/wiki/Labyrinthitis).

## מצבים: שוואנומה וסטיבולרית
- [Goldbrunner et al., EANO guideline, Neuro-Oncology 2020](https://pubmed.ncbi.nlm.nih.gov/31504802/): מעקב, קרינה ממוקדת וניתוח; MRI עם גדוליניום.
- [NHS: Acoustic neuroma](https://www.nhs.uk/conditions/acoustic-neuroma/).
- [Wikipedia: Vestibular schwannoma](https://en.wikipedia.org/wiki/Vestibular_schwannoma), [Neurofibromatosis type II](https://en.wikipedia.org/wiki/Neurofibromatosis_type_II).

## מצבים: קבוצה שנייה (content/conditions.js)

### תסמונת רמזי האנט
- [Sweeney & Gilden 2001, PMID 11459884](https://pubmed.ncbi.nlm.nih.gov/11459884/); [Ananthapadmanabhan 2022, PMID 34687339](https://pubmed.ncbi.nlm.nih.gov/34687339/); [AAO-HNS Bell's palsy guideline 2013, PMID 24189771](https://pubmed.ncbi.nlm.nih.gov/24189771/); [Wikipedia: Ramsay Hunt syndrome type 2](https://en.wikipedia.org/wiki/Ramsay_Hunt_syndrome_type_2).

### עווית חצי-פנים
- [Chaudhry et al. 2015, PMID 26111430](https://pubmed.ncbi.nlm.nih.gov/26111430/); [Wikipedia: Hemifacial spasm](https://en.wikipedia.org/wiki/Hemifacial_spasm); [Wikipedia: Microvascular decompression](https://en.wikipedia.org/wiki/Microvascular_decompression).

### נוירלגיה של העצב הלשוני-לועי
- [Rohde et al. 2026, PMID 41793136](https://pubmed.ncbi.nlm.nih.gov/41793136/); [Hajikarimloo et al. 2026 (MVD), PMID 41428184](https://pubmed.ncbi.nlm.nih.gov/41428184/); [Hajikarimloo et al. 2025 (radiosurgery), PMID 40816446](https://pubmed.ncbi.nlm.nih.gov/40816446/); [Wikipedia: Glossopharyngeal neuralgia](https://en.wikipedia.org/wiki/Glossopharyngeal_neuralgia).

### שיתוק העצב השישי
- [Abducens nerve palsy consensus 2026, PMID 41794394](https://pubmed.ncbi.nlm.nih.gov/41794394/); [III, IV, VI real-world data 2026, PMID 42260440](https://pubmed.ncbi.nlm.nih.gov/42260440/); [Wikipedia: Sixth nerve palsy](https://en.wikipedia.org/wiki/Sixth_nerve_palsy).

### תסמונת הורנר
- [Kanagalingam & Miller 2015, PMID 28539793](https://pubmed.ncbi.nlm.nih.gov/28539793/); [Wikipedia: Horner's syndrome](https://en.wikipedia.org/wiki/Horner%27s_syndrome); [Wikipedia: Carotid artery dissection](https://en.wikipedia.org/wiki/Carotid_artery_dissection).

### גירוי העצב התועה
- [FDA P970003](https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfPMA/pma.cfm?id=P970003); [Panebianco et al., Cochrane 2022, PMID 35833911](https://pubmed.ncbi.nlm.nih.gov/35833911/); [Dawson et al., VNS-REHAB, Lancet 2021, PMID 33894832](https://pubmed.ncbi.nlm.nih.gov/33894832/); [Wikipedia: Vagus nerve stimulation](https://en.wikipedia.org/wiki/Vagus_nerve_stimulation).

## תמונות נוספות (נבדקו בנובמבר 2026)
הרישיון נבדק בקוד של עמוד הקובץ בוויקישיתוף:
- איורי גריי (1918), נחלת הכלל (`PD-scan|PD-old-100-1923`): Gray378 (שרירי הפנים), Gray839 (מערכת העצבים האוטונומית), Gray907 (האוזן בחתך), Gray920 (המבוך הגרמי), Gray925 (המבוך הקרומי), Gray928 (חתך השבלול), Gray994 (חתך האף, הפה, הלוע והגרון).
- גלנוס, ליתוגרפיה של P. R. Vignéron (Wellcome V0002113): `{{cc-by-2.0}}`.
- רוברט וויט (Wellcome L0008120): `{{cc-by-4.0}}`.
- זמרינג, ציור של Wendelin Moosbrugger (1813): `{{PD-art-old-100}}`.
- קולן על קופסת תהודה, Pearson Scott Foresman: `{{ScottForesman}}`, נחלת הכלל (Tuning Fork (PSF).png).
- כריש קטן (dogfish), Pearson Scott Foresman: `{{ScottForesman}}`, נחלת הכלל (Dogfish (PSF).png).
- המוח של כריש, גוסטב פריטש (1878): `{{PD-Art}}` (Fritsch dogfish shark brain.png). מקור לתיאור הראשון של עצב 0.
