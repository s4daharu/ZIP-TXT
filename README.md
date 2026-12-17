# ZIP-TXT

ZIP-TXT, shown as **File Combiner Pro** in the browser, combines text and code
files into a single downloadable TXT file. Use it to bundle selected source
files, notes, or logs into a document you can review or share.

## Run locally

No package install or build step is required. Clone or download this repository,
then run this from the project folder with Python 3:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://localhost:8000) in a modern browser. The page loads
UI libraries and fonts from public CDNs, so the default setup requires an
internet connection for those assets.

## Combine files

1. Drop text files onto the page or use the picker to select a folder.
2. Review the file list. Under **Options & Configuration**, choose a structure
   summary, customize the file headers and footers, or add exclusion patterns.
3. Select **Combine**, then download the TXT or copy the result.

The output includes a file manifest. Common formats include TXT, Markdown,
JavaScript, Python, JSON, YAML, and logs. Exclusions accept simple patterns
such as `*.log`; they are not a full gitignore implementation.

Despite the ZIP label in the picker, the current version does not process ZIP
archives. Extract them locally first, then select the text files you want.

## Privacy

File contents are read and combined in your browser; the app has no upload
workflow. Configuration and theme preferences are saved in browser storage.
Review the selected files before sharing the output, especially when a
folder includes configuration files, credentials, or private logs.
