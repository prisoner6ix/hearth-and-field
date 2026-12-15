# Hearth & Field

[Browse Reading & Comprehension practice](Reading-Practice.md) · [Parent edition](Hearth-Field-Reading-Practice.html) · [Project status](PROJECT_STATUS.md) · [Live schoolhouse](https://hearth-field-family-schoolhouse.humblegnome8.chatgpt.site)

## Try the reading curriculum

Open the [grade directory](Reading-Practice.md) to browse the skill groups and sample lessons on GitHub. To try the interactive parent edition, download the HTML file and open it in a browser. It works offline and keeps practice checks in the current browser when storage is available. Give children the printed worksheets. The parent edition includes answers.

**Version 114 is live.** In the parent view, open [Practice Corner](https://hearth-field-family-schoolhouse.humblegnome8.chatgpt.site/#practice-corner), choose **Reading & Comprehension** and select a grade. To try a lesson, choose Grade 4 and search for “Make an inference from two clues.”

## Restore the current source

Download this repository and extract the three version 111 archives into the same new folder. Extract the reading update last so its files replace the older versions in that folder. The update includes the calendar and fasting guide through version 113, the full reading rebuild, Practice Corner and tests.

```sh
shasum -a 256 -c SHA256SUMS.txt
mkdir hearth-field-source
for archive in Hearth-Field-v111-part-*.zip
do
  unzip -q "$archive" -d hearth-field-source
done
unzip -oq Hearth-Field-Reading-Update.zip -d hearth-field-source
cd hearth-field-source
node tests/classical-reading.mjs
node tests/reading-year.mjs
node tests/reading-practice.mjs
node scripts/dev-preview.mjs --port 5187
```

Use Node.js 24. Open http://localhost:5187 for the synthetic preview. Stop the preview with Ctrl+C. Curriculum planning references are in docs/curriculum. The app lives in public and server. Build with node scripts/build.mjs. The hosting manifest contains a placeholder. Configure a separate project ID and private storage before deployment. Keep live records and credentials out of Git.

## Add the next subject

Register a subject with `PracticeLibrary.register` in a parent-only module. Each grade defines labeled groups, stable identifiers for individual skills, a teaching move, an example and three questions with parent guidance. Save progress against the identifier so new display numbers do not erase earlier checks. Use the worksheet projection to keep keys out of learner records.

