## Get help
```
source-map-explorer -h
```

```
Analyze and debug space usage through source maps.
Usage:
source-map-explorer script.js [script.js.map] [--json [result.json] | --html [result.html] | --tsv [result.csv]] [-m | --only-mapped] [--exclude-source-map] [--replace=BEFORE_1 BEFORE_2 --with=AFTER_1 AFTER_2] [--no-root] [--version] [--help | -h]

Output:
  --json  If filename specified save output as JSON to specified file otherwise output to stdout.  [string]
  --tsv   If filename specified save output as TSV to specified file otherwise output to stdout.  [string]
  --html  If filename specified save output as HTML to specified file otherwise output to stdout rather than opening a browser.  [string]

Replace:
  --replace  Apply a simple find/replace on source file names. This can be used to fix some oddities with paths that appear in the source map generation process. Accepts regular expressions.  [array]
  --with     See --replace.  [array]

Options:
  --version             Show version number  [boolean]
  --only-mapped, -m     Exclude "unmapped" bytes from the output. This will result in total counts less than the file size  [boolean]
  --exclude-source-map  Exclude source map comment size from output  [boolean]
  --no-root             To simplify the visualization, source-map-explorer will remove any prefix shared by all sources. If you wish to disable this behavior, set --no-root.  [boolean]
  -h, --help            Show help  [boolean]

Examples:
  source-map-explorer script.js script.js.map       Explore bundle
  source-map-explorer script.js                     Explore bundle with inline source map
  source-map-explorer dist/js/*.*                   Explore all bundles inside dist/js folder
  source-map-explorer script.js --tsv               Explore and output result as TSV to stdout
  source-map-explorer script.js --json result.json  Explore and save result as JSON to the file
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
      "totalBytes": 718,                              
      "unmappedBytes": 1,                             
      "eolBytes": 1,                                  
      "sourceMapCommentBytes": 35,                    
      "files": {                                      
        "node_modules/browser-pack/_prelude.js": 480, 
        "src/bar.js": 104,                            
        "src/foo.js": 97,                             
        "[sourceMappingURL]": 35,                     
        "[unmapped]": 1                               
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
node_modules/browser-pack/_prelude.js   480
src/bar.js      104
src/foo.js      97
[sourceMappingURL]      35
[unmapped]      1

[sourceMappingURL]      2308
node_modules/browser-pack/_prelude.js   480
src/bar.js      104
src/foo.js      97
[unmapped]      1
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
source-map-explorer script.js --html ./sme/result.html
```
## Replace substring in filenames
```
source-map-explorer script.js --tsv --replace dist node_modules --with gist modules
```
```
Source  Size
gist/bar.js     2854
modules/browserify/modules/browser-pack/_prelude.js     463
gist/foo.js     137
[unmapped]      0  
```

## Remove `[unmapped]` from result files
```
source-map-explorer script.js --tsv --only-mapped
```
```
Source  Size
[sourceMappingURL]      2308
node_modules/browser-pack/_prelude.js   480
src/bar.js      104
src/foo.js      97  
```

## Remove `[sourceMappingURL]` from result files
```
source-map-explorer script.js --tsv --exclude-source-map
```
```
Source  Size
node_modules/browser-pack/_prelude.js   480
src/bar.js      104
src/foo.js      97
[unmapped]      1
```

## Do not remove common path prefix
```
source-map-explorer script.js --tsv --no-root
```

## On error
Errors will be displayed only if no output flags specified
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