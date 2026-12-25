# ReproNote

A local-first workbench for turning observations into a clear, checkable bug report. It helps a human structure reproduction steps, review reminders, and export Markdown. It does not reproduce, verify, or submit a report for you.

## Status

Early prototype, now publicly available but not validated with users. No claim is made that it reduces maintainer workload or improves report quality. Licensing has not been finalized; see License below.

## Run and use

Open index.html in a modern browser with JavaScript enabled. There is no build step or account. Enter observed facts and reproduction steps, review the checklist and live preview, then export Markdown. Export or import JSON drafts for backup or continued work.

## Privacy and limitations

The app makes no network requests. Drafts are stored in the browser on this device when storage is available. Browser settings, private browsing, clearing site data, or switching devices can affect persistence; keep a JSON backup if needed.

The checklist and privacy cues are reminders, not verification or a security scan. Do not paste credentials. Review exported files for sensitive information and accuracy before sharing. Exports are stored wherever the browser saves downloads.

## Manual smoke test

Enter a sample report and check the preview and step numbering. Reload to check draft and checklist persistence, export and import JSON, download and inspect Markdown, then clear the sample draft. These flows were exercised manually in the initial prototype; broader browser and accessibility testing remains.

## Motivation and next steps

Research on open-source bug reporting highlights reproducibility, verification, and accountability: https://arxiv.org/abs/2611.25605. It motivates the problem area, not demand for this product. Next: gather feedback from reporters and maintainers, test accessibility and browser behavior, and add repeatable regression tests.

## License

LICENSE.draft records that MIT is under consideration and links to a template. It is not a final license; rights and licensing remain to be clarified before treating the project as licensed open source.
