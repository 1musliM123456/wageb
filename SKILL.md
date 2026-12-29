# Arabic Homework Grader PDF

Grade Arabic student homework photos against a provided model answer key and teacher instructions, then produce a clean Arabic RTL A4 PDF report that matches the reference example exactly: one homework page per PDF page, the annotated photo in a framed box, and a correction table directly underneath it. The reference example is a 4-page report (تصحيح واجب التربية الدينية الإسلامية — سلاح التلميذ، الصف الثاني الإعدادي) covering textbook pages ١٠٩، ١١٠، ١٢٢، ١٢٣ in that order.

## When to use

- The user uploads photos of a student's homework (book pages or handwritten notebook pages) and asks to grade or correct them (صحح الواجب، تصحيح واجب، صحح للبنت/للطالب، ملف تصحيح PDF).
- The user provides a model answer key (نموذج الإجابة) or textbook answer pages alongside student work.
- The user wants a visual PDF correction report with numbered boxes on the homework images and a structured correction table underneath each page.

## 1. Inventory every photo, then work out the page order yourself

Never trust upload order, filename order, or the order photos appear in the chat. Open and inspect every uploaded photo individually first, and for each one record:

- The printed textbook page number, wherever it sits (top or bottom corner, Arabic-Indic ١٠٩ or Western 109). Zoom/crop corners if it is small or faint.
- The lesson and unit title, and whether the page says «تابع الدرس…» (continuation), «تدريبات وأنشطة», «اختبار على الدرس», or «اختبر نفسك».
- The activity letters present on the page (نشاط أ، ب، ج، د، هـ، و، ز) and the question numbers inside each activity.
- Any handwritten markers (e.g. «واجب» written at the top) and which side of the open book the page is.

Then sort the student pages by these rules, in this priority:

1. Printed textbook page number, ascending. This is the primary key whenever it is readable.
2. If the page number is missing or unreadable: unit order, then lesson order (الدرس الثالث before الدرس الخامس), then the activity-letter sequence on the page (أ–ج before د–ز), then question numbers.
3. A «تابع» continuation page always comes immediately after the first page of the same lesson, and a lesson's «اختبار على الدرس» / «اختبر نفسك» page comes after that lesson's activity pages.
4. Content continuity breaks remaining ties: a page whose first activity continues the previous page's last activity, or whose questions continue the numbering, follows it.

Handle the edge cases explicitly:

- Gaps in page numbers are normal when only assigned lessons were solved (the reference jumps ١١٠ → ١٢٢ because only lessons three and five were homework). Do not report a gap as missing pages unless the teacher's assignment says those pages were required.
- Detect duplicates: the same textbook page photographed twice, or one page split across two overlapping photos. Grade it once, use the clearer photo, and say so in the delivery summary.
- Detect rotated or upside-down photos and straighten them before grading and annotation.
- Sort the model-answer pages the same way and map each answer page to its student page by page number / lesson / activity, not by upload order.
- If two pages genuinely conflict (same printed number, different lessons; or no number, no lesson title, no activity letters), state the order you assumed in the delivery summary instead of silently guessing.
- In the delivery summary, list the final order you used (e.g. ١٠٩ ← ١١٠ ← ١٢٢ ← ١٢٣) so the user can spot a wrong order at a glance.

## 2. Grade every question against the model answer key

- Read teacher instructions first (assigned lessons, excluded sections such as «اختبر نفسك») and note them for the report.
- Check every item sequentially against the supplied answer key. If handwriting or matching lines are small or faint, crop and zoom those regions (Pillow) and inspect the crop before deciding right or wrong; low-resolution WhatsApp photos blur small marks.
- Classify each issue into exactly one of three color categories:
  - Red (غلط / غلط في الحرف / غلط (تبديل)): wrong answer, wrong choice letter, swapped ordering, or wrong true/false mark.
  - Orange (مش كامل / صح (غير نموذجية)): incomplete written answer, or a factually correct answer that differs from the textbook's exact model wording.
  - Blue (خطأ إملائي): clear spelling error in an otherwise correct answer.
- Number the issues on each page in the order the questions appear on that page (activity order, then question order), never by severity. Numbering restarts at 1 on every homework page.
- If a page has zero errors, it gets no table: show the green confirmation banner instead (step 5).

## 3. Locate exact box coordinates with a grid

- Never guess pixel coordinates blindly. Build a reference grid image (normalized 0.1–0.9 coordinate lines over the photo) with Pillow and inspect it before placing boxes.
- Record exact normalized (x1, y1, x2, y2) bounding boxes around the exact wrong word or line — tight around the student's handwriting, not around the whole question — plus a badge position (bx, by) in nearby whitespace (left, right, or just above the box) so the badge never covers handwriting.
- Choose a clean crop rectangle that removes table/background clutter around the page while keeping the page edges and context. A hand holding the book at the edge is acceptable, as in the reference; do not over-crop into the printed content.

## 4. Annotate the homework photos

- Upscale small images (e.g. to width 900px with Lanczos) before drawing so borders and badge numbers stay sharp.
- Draw rounded rectangles with a thin colored outline and a very light tint of the same color (red #dc2626, orange #d97706, blue #0284c7), so the student's handwriting stays fully readable inside the box.
- Draw a matching filled circular badge with the issue number in white and a thin white outer ring, placed beside the box in whitespace.
- Crop each annotated image to the clean page bounds and keep the photo's natural portrait proportions; never stretch it.

## 5. Build the RTL HTML and compile to PDF — match the reference layout exactly

Build one HTML file (`<html lang="ar" dir="rtl">`, local Arabic fonts: Noto Kufi Arabic for headings, Noto Sans Arabic for body) and print it to A4 portrait PDF (headless Chrome `--print-to-pdf` or equivalent). Body text ~10.5pt, table text ~10pt. White background, comfortable side margins, generous white space at the bottom of each page — one homework page per PDF page even when its table is short; never pack the next homework page onto the same PDF page.

Page 1 header (first PDF page only):

- Right side: the report title in bold dark green (#14452f), large, e.g. «تصحيح واجب التربية الدينية الإسلامية (سلاح التلميذ)», with a smaller grey subtitle under it: grade, unit, the answer-key source, and the lessons covered, e.g. «الصف الثاني الإعدادي — الوحدة الثالثة (مُراجع وفق الإجابات النموذجية لسلاح التلميذ) — الدرس الثالث والخامس».
- Left side: the 3-row color legend as soft pill rows, right-aligned text: light pink «دائرة حمراء: غلط», light orange «دائرة برتقالية: مش كامل / غير نموذجية», light blue «دائرة زرقاء: خطأ إملائي», each in its category color.
- A dark green horizontal rule under the header.

Every homework page, in this order:

1. Section banner: soft green background (#eaf4ee), rounded corners, thick dark green border on the right (RTL start) edge, bold dark green text naming the textbook page, lesson, and activity range, e.g. «صفحة ١٠٩ — الدرس الثالث: من أحكام الصيام (نشاط أ–ج)», «صفحة ١١٠ — تابع الدرس الثالث: من أحكام الصيام (نشاط د–ز)», «صفحة ١٢٣ — اختبار على درس: السيدة أم سلمة رضي الله عنها (نشاط أ–ب)». Textbook page numbers in Arabic-Indic numerals.
2. Photo frame: a light grey rounded border box containing the annotated photo centered, portrait, roughly half the PDF page height.
3. Correction table directly under the photo, 4 columns in RTL order:
   - «رقم»: narrow column with the issue number as a filled colored circle (category color, white numeral), matching the badge on the photo.
   - «السؤال والحالة»: bold activity/question reference (e.g. «نشاط (ج) — س٧», «نشاط (هـ) — الترتيب») with the status as a small soft pill under it in the category color (غلط / غلط (تبديل) / مش كامل / صح (غير نموذجية) / خطأ إملائي).
   - «إجابة الطالبة» (or «إجابة الطالب»): what the student actually wrote, quoted, e.g. «كتبت: «الشك» في الفراغ الأول («يحرم على المسلم صيام يوم…»).»
   - «التصحيح / الإجابة النموذجية»: bold, starting with «الصواب:» for wrong answers, «الإجابة النموذجية:» for correct-but-non-model answers, or «التكملة:» for incomplete answers, plus one short clause of why when it matters (e.g. «لأن صيام يوم الشك مكروه لا محرّم»).
   - Table header row: dark green (#14452f) background, white bold text. Body rows white with light grey dividers.
4. Footnote in small grey text under the table, naming specifically which unmarked parts are correct, e.g. «باقي الأسئلة غير المشار إليها في هذه الصفحة (نشاط أ وب بالكامل) إجاباتها صحيحة.» — list the actual activities/questions, never a generic sentence.
5. Footer on every PDF page: bottom-right the report label («تصحيح واجب التربية الدينية — الصف الثاني الإعدادي (سلاح التلميذ)»), bottom-left «صفحة X من Y» in Western numerals, small grey text.

Zero-error page: no table. Under the photo, a soft green rounded banner with a green border and bold dark green centered text: «✓ جميع إجابات هذه الصفحة صحيحة تمامًا — أحسنت!», followed by a small grey note if relevant — especially when the student solved a section the teacher excluded, e.g. «(ملحوظة: المعلمة طلبت تدريبات الدرسين ما عدا «اختبر نفسك»، وقد حلّت الطالبة اختبار الدرس الخامس أيضًا بشكل صحيح كامل).» Still grade an excluded section accurately; never skip it silently.

## 6. Verify visually and deliver

- Render the finished PDF pages to images and inspect every page: page order matches the sorted order from step 1, every box lands on the intended answer, no badge covers handwriting, table rows match badge numbers and colors, each homework page fits on exactly one A4 page, header appears on page 1 only, footers show the right X من Y.
- Name the output PDF as requested (student name or number when given) and set the PDF title metadata to «تصحيح واجب <المادة> — <الطالبة/الطالب>».
- Delivery summary, short: the page order used, errors found per page by color, any duplicate/unclear photo, and any order you had to assume.

## Gotchas

- Verify faint handwriting before marking wrong: crop and inspect unclear areas first.
- Keep badges off the handwriting and boxes tight around the wrong word/line, not the whole question.
- Use clean Unicode symbols (✓, ✗) and Arabic-Indic numerals for textbook pages and question numbers (س٧), Western numerals for the PDF footer and badge/table numbers, exactly as the reference does.
- Respect teacher exclusions in the footnote, but still grade what the student solved.
- A correct answer in the student's own words is orange «صح (غير نموذجية)», not red — the reference marks «السفر والشيخوخة» orange because the model answer is «السفر والمرض».
- Never reorder pages by upload order, and never treat a page-number gap between assigned lessons as missing homework.
