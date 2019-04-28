## Get help
```
source-map-explorer -h
```

```
Analyze and debug space usage through source maps.
Usage:
source-map-explorer script.js [script.js.map] [--json | --html | --tsv | --file map.html] [-m | --only-mapped] [--replace=BEFORE_1 BEFORE_2 --with=AFTER_1 AFTER_2] [--no-root] [--version] [--help | -h]

Output:
  --json  Output JSON (on stdout) instead of generating HTML and opening the browser.  [boolean]
  --tsv   Output TSV (on stdout) instead of generating HTML and opening the browser.  [boolean]
  --html  Output HTML (on stdout) rather than opening a browser.  [boolean]
  --file  Save HTML output to specified file.  [string]

Replace:
  --replace  Apply a simple find/replace on source file names. This can be used to fix some oddities with paths which appear in the source map generation process. Accepts regular expressions.  [array]
  --with     See --replace.  [array]

Options:
  --version          Show version number  [boolean]
  --only-mapped, -m  Exclude "unmapped" bytes from the output. This will result in total counts less than the file size  [boolean]
  --no-root          To simplify the visualization, source-map-explorer will remove any prefix shared by all sources. If you wish to disable this behavior, set --no-root.  [boolean]
  -h, --help         Show help  [boolean]

Examples:
  source-map-explorer script.js script.js.map  Explore bundle
  source-map-explorer script.js                Explore bundle with inline source map
  source-map-explorer dist/js/*.*              Explore all bundles inside dist/js folder
```

## Explore bundle and view result as an interactive map
```
source-map-explorer script.js script.js.map
```
Will open an HTML file containing explore result as a tree data map

![Result as HTML tree data map](https://raw.githubusercontent.com/danvk/source-map-explorer/master/screenshot.png)

## Explore and output result as JSON
```
source-map-explorer script.js script.js.map --json
```
```
{
  "results": [
    {
      "bundleName": "script.js",
      "files": {
        "node_modules/browserify/node_modules/browser-pack/_prelude.js": 463,
        "dist/bar.js": 2854,
        "dist/foo.js": 137,
        "<unmapped>": 0
      }
    }
  ]
}
```
## Explore and output result as TSV
```
source-map-explorer script1.js script2.js --tsv
```
```
Source  Size
463     node_modules/browserify/node_modules/browser-pack/_prelude.js
2854    dist/bar.js
137     dist/foo.js
0       <unmapped>

463     node_modules/browserify/node_modules/browser-pack/_prelude.js
97      dist/bar.js
137     dist/foo.js
0       <unmapped>
```
## Explore and output result as HTML
```
source-map-explorer script.js --html
```
```
<!doctype html>
<html lang="en">
<head>
...
  selectBundle(selectedBundle);
</script>
<html>
```
## Explore and save result as HTML file
```
source-map-explorer script.js --file ./sme/result.html
```
## Replace substring in filenames
```
source-map-explorer script.js --tsv --replace dist node_modules --with gist modules
```
```
Source  Size
463     modules/browserify/modules/browser-pack/_prelude.js
2854    gist/bar.js
137     gist/foo.js
0       <unmapped>
```

## Remove `<unmapped>` from result files
```
source-map-explorer script.js --tsv --only-mapped
```
```
Source  Size
463     node_modules/browserify/node_modules/browser-pack/_prelude.js
2854    dist/bar.js
137     dist/foo.js
```

## Do not remove common path prefix
```
source-map-explorer script.js --tsv --no-root
```

## On error
Errors will be displayed only if `--file` or no output flags specified
```
source-map-explore with-unmapped.js no-map.js
```
```
no-map.js
  Unable to find a source map.
  See https://github.com/danvk/source-map-explorer/blob/master/README.md#generating-source-maps
with-unmapped.js
  Unable to map 274/1335 bytes (20.52%)
```