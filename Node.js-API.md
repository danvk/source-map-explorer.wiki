## `explore(bundlesAndFileTokens, [options])`
`bundlesAndFileTokens`:
* Glob: `dist/js/*.*`
* Filename: `dist/js/chunk.1.js`
* Bundle: `{ code: 'dist/js/chunk.1.js', map: 'dist/js/chunk.1.js.map' }` or `{ code: fs.readFileSync('dist/js/chunk.2.js') }`
* Array of globs, filenames and bundles:
   ```
   [
     'dist/js/chunk.2.*',
     'dist/js/chunk.1.js', 'dist/js/chunk.1.js.map',
     { code: 'dist/js/chunk.3.js', map: 'dist/js/chunk.3.js.map' }
   ]
   ```  
`options`:
* `onlyMapped`: boolean (default `false`) - Exclude "unmapped" bytes from the output. This will result in total counts less than the file size
* `excludeSourceMapComment`: [boolean] (default `false`) - Exclude source map comment size from output. This will result in total counts less than the file size
* `output`: Output result as a string options
    * `format`: string - Either `'json'`, `'tsv'` or `'html'`
    * `filename`: Filename to save output to
* `noRoot`: boolean (default `false`) - To simplify the visualization, source-map-explorer will remove any prefix shared by all sources. If you wish to disable this behaviour set `noRoot: true`
* `replaceMap`: { [from: string]: [string] } - The paths in source maps sometimes have artifacts that are difficult to get rid of. `replaceMap` let you do simple find & replaces on the paths (e.g. `replaceMap: { 'dist': 'src' }`). Be aware that the find/replace is done _after_ eliminating shared prefixes between paths. These are regular expressions.

Returns `Promise` that is resolved to an object with properties:
* `bundles`: array - List of bundle explore result objects
  * `bundleName`: string - Path associated with the bundle
  * `totalBytes`: number - Size of the provided file
  * `unmappedBytes`: number
  * `eolBytes`: number - Bytes taken by end of line characters
  * `sourceMapCommentBytes`: number - `sourceMappingURL` comment bytes
  * `files`: { [sourceFile: string]: number }[] - Map containing filenames from the source map and size in bytes they take inside of provided file. Additional key  `<unmapped>` is included if `options.onlyMapped` is `false`.
* `output`: string - Result as a string if `output.format` options specified. If `output='html'` it contains self-packed HTML that can be opened in the browser
* `errors`: array - List of bundle explore error objects
  * `bundleName`: string - Path associated with the bundle
  * `code`: string - Error code
  * `message`: string - User friendly message
  * `error`: Error
  * `isWarning`: boolean - Whether error isn't fatal

The promise is rejected when there is a fatal error or all bundles explore failed. Reject reason is either explore result object (the same one returned when promise resolved) or Error object with `code` property specified.

 Possible error codes are:
* `Unknown`
* `NoBundles` - Empty array is passed to `explore`
* `OneSourceSourceMap` - Bundle source map only contains one source
* `UnmappedBytes` (warning) - There are unmapped bytes
* `InvalidMappingLine` - Source map refers to the generated line beyond source last line
* `InvalidMappingColumn` - Source map refers to generated column beyond source last column at the line
* `CannotSaveFile` - Error saving HTML to file when `file` option specified
* `CannotCreateTempFile` - Temporary HTLM file with visualization cannot be created. Check temporary folder access. 
* `CannotOpenTempFile` - Temporary HTLM file cannot be opened. Check if default browser can openen html files.
* Node.js error code (e.g. 'ENOENT')

## Examples

## Full

```
explore('js/*.*', {
  file: './sme-results/2019-04-27.html',
  output: { 
    format: 'html',
    filename: './sme-result.html'
  },
  noRoot: true,
  onlyMapped: true,
  replaceMap: {
    dist: ''
  }
})
  .then((result: ExploreResult) => {
    result.errors.forEach((error: ExploreErrorResult) => {
      if (error.isWarning) {
        console.log(`Issue during '${error.bundleName}; explore`, error.message);
      } else {
        console.log(`Failed to explore '${error.bundleName}'`, error.message);
      }
    });

    result.bundles.forEach((bundle: ExploreBundleResult) => {
      console.log(bundle.bundleName);
      console.log(JSON.stringify(bundle.files));
    });
  })
  .catch(error => {
    console.log('Failed to explore');
    if (error.errors) {
      error.errors.forEach((exploreError: ExploreErrorResult) => {
        console.log(exploreError.bundleName);
        console.log(exploreError.message);
      });
    } else {
      console.log(error);
    }
  });
```

### Inline or referenced map
```
explore('with-inline-map.js');
```
### Separate map
```
explore(['foo.min.js', 'foo.min.js.map']);
```
### Glob pattern
```
explore('js/*.*');
```
### Multiple globs
```
explore(['js/foo.1*.js', 'js/foo.mi?.js']);
```
## Specify bundles explicitly
```
const bundle: Bundle = { code: 'foo.min.js', map: 'foo.min.js.map' };

explore(bundle);

explore([{ code: 'foo.min.js', map: 'foo.min.js.map' }, { code: 'with-inline-map.js' }]);
```
### Pass buffer
```
explore({ code: fs.readFileSync('js/foo.min.js'), map: fs.readFileSync('js/foo.min.js.map') });
```