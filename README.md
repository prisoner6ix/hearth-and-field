# Hearth & Field

[Current project status](PROJECT_STATUS.md) · [Live schoolhouse](https://hearth-field-family-schoolhouse.humblegnome8.chatgpt.site)

## Restore the v111 source

Download the repository and unpack the GitHub download. The source is in separate ZIP files to fit GitHub’s browser upload limits. Each contains a different set of files with paths relative to the same project root. Extract all of them into one new directory.

On macOS or Linux with unzip and shasum installed, run the following from this directory.

```sh
shasum -a 256 -c SHA256SUMS.txt
mkdir hearth-field-source
for archive in Hearth-Field-v111-part-*.zip
do
  unzip -q "$archive" -d hearth-field-source
done
cd hearth-field-source
node tests/classical-reading.mjs
node scripts/dev-preview.mjs --port 5187
```

Use Node.js 24. Open http://localhost:5187 for the synthetic preview. Stop the preview with Ctrl+C. Curriculum planning references are in docs/curriculum. The app lives in public and server. Build with node scripts/build.mjs. The hosting manifest contains a placeholder. Configure a separate project ID and private storage before deployment. Keep live records and credentials out of Git.
