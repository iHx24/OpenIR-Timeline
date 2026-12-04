# OpenIR-Timeline | التسلسل الزمني للحوادث

**v0.1.0 — Initial release** · MIT

Build an ordered incident log with elapsed time and evidence references. A lightweight, bilingual, independent tool for security and IT teams.

## Features

- Event time (local), Event category, Event summary, Evidence reference (optional).
- Interactive records, calculated summaries, fictional examples, removal and reset.
- Arabic (RTL) and English interfaces; switching language preserves data.
- JSON report export and browser print.
- No dependencies, accounts, analytics, or external services required.

## Getting started

Open `index.html` in a modern browser, or enable GitHub Pages from `main` / `(root)`. Select the language, add a record, and export before closing the page. Examples are fictional and replace existing records after confirmation.

## Method and limitations

Times are entered in your browser’s local time zone and stored in UTC. Elapsed minutes are measured from the earliest recorded event; this is not a forensic evidence system.

All records are in memory only. Do not enter customer data, secrets, logs or personal information. This is a planning aid, not a compliance audit, certification or professional assessment.

## العربية

أنشئ سجلًا زمنيًا للحوادث مع المدة المنقضية ومراجع الأدلة. الأداة مجانية وتعمل من المتصفح باللغتين العربية والإنجليزية، مع تصدير JSON وطباعة التقارير.

تُدخل الأوقات بالتوقيت المحلي للمتصفح وتُخزّن بتوقيت UTC. تُحسب الدقائق من أقدم حدث مسجل؛ الأداة ليست نظامًا لحفظ الأدلة الجنائية.

البيانات مؤقتة وتُفقد عند إغلاق الصفحة أو تحديثها. لا تدخل معلومات سرية.

## Contributing

Report a reproducible issue or propose an improvement via GitHub. Test both languages, input validation, example records, calculations and JSON export. No confidential information in issues or pull requests.

## Background reference

- [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) — general background; this tool is not an official implementation or endorsement.

## Project status

Initial release. Adoption and impact have not been measured. AI-assisted initial implementation; further human review, real-world testing and maintenance are encouraged.

## License

MIT — see LICENSE.
