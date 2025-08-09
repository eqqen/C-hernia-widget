
# Cervical (C-spine) MRI Text Builder — Jotform iFrame Widget

Features:
- Trebuchet MS font to blend with Jotform.
- Mobile-friendly: horizontal swipe (`overflow-x:auto`).
- Row fields:
  1) Segments (C1-2 … Th1-2), multi-select via checkboxes; plural grammar.
  2) Type: диффузное выстояние (выбухание) / широкая протрузия / фокальная протрузия / экструзия / фиброзированная грыжа.
  3) Zone/Sector: multi-select checkboxes; plural grammar.
  4) Depth (mm) with step 0.5.
  5) Fibrous ring: без видимого повреждения / частичное повреждение / разрыв / фиброзирование.
  6) Migration: full set of options.
  7) Additional: checkbox list rendered as a second sentence.
- Italicize the first sentence if type = экструзия OR ring = частичное/разрыв.
- Output JSON: { rows[], paragraphs[], text }.

Usage:
- Host `index.html` (GitHub Pages is fine).
- Register as iFrame widget in Jotform and set Widget iFrame URL to your hosted page.
