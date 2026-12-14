# text2datauri

![repo version](https://img.shields.io/github/package-json/v/mobilemind/text2datauri.svg)
 [![Latest version on npmjs.com][npm-image]][npm-url]
 [![Downloads from npmjs.com][npm-downloads]][npm-url]
 [![CodeQL](https://github.com/mobilemind/text2datauri/actions/workflows/codeql-analysis.yml/badge.svg)](https://github.com/mobilemind/text2datauri/actions/workflows/codeql-analysis.yml)
[![CI Tests](https://github.com/mobilemind/text2datauri/actions/workflows/ci.yml/badge.svg)](https://github.com/mobilemind/text2datauri/actions/workflows/ci.yml)
 [![Codacy Code Quality Rating][Codacy-image]][Codacy-dash]

Convert a _text_ _file_ to a file with a data URI in base64
or simple URI encoding. Works as a standalone CLI, a Node.js API, or a grunt
plugin.

Suitable to convert an HTML file to a `data:text/html;charset=utf-8;base64,...`
bookmark URI encoded in _base64_. Or use it to convert a CSV file to a
`data:text/csv;charset=utf-8,...` URI using basic `encodeURIComponent()`
encoding. It may also be useful for creating URLs to communicate between web
apps and iOS apps using URI protocol schemes.

For converting a `.js` file to a
`javascript:` URI, please see the [js2uri] grunt plugin.

## Examples

An HTML file containing:

```html
<!DOCTYPE HTML>
<html lang=en><head><title>sample</title><body>content</body><html>
```

might become

```url
data:text/html;charset=utf-8;base64,PCFET0NUWVBFIEhUTUw+CjxodG1sIGxhbmc9ZW4+PGhlYWQ+PHRpdGxlPnNhbXBsZTwvdGl0bGU+PGJvZHk+Y29udGVudDwvYm9keT48aHRtbD4=
```

A CSV file containing:

```csv
"Crosby, Stills, Nash & Young", "Déjà Vu"
```

might become

```url
data:text/csv;charset=utf-8,%22Crosby%2C%20Stills%2C%20Nash%20%26%20Young%22%2C%20%22D%C3%A9j%C3%A0%20Vu%22
```

## Getting Started

### Install

```sh
npm install text2datauri --save-dev
```

### CLI Usage

Convert a file and print to stdout:

```sh
npx text2datauri input.html
```

Convert a file and write to an output file:

```sh
npx text2datauri input.html output.uri
```

Options:

```text
--encoding <type>       Encoding type: base64 (default) or uri
--mime-type <type>      MIME type (default: text/html)
--protocol <proto>      URI protocol prefix (default: data:)
--source-charset <cs>   Source file charset (default: utf-8)
--target-charset <cs>   Target charset in URI (default: utf-8)
--version               Print version
--help                  Show help
```

### Node.js API

```javascript
const { text2data, text2dataPrefix } = require("text2datauri");

const opts = { encoding: "base64", mimeType: "text/html",
               protocol: "data:", targetCharset: "utf-8" };
const prefix = text2dataPrefix(opts);
// => 'data:text/html;charset=utf-8;base64,'

const data = text2data("<html></html>", "base64");
// => 'PGh0bWw+PC9odG1sPg=='

const dataURI = prefix + data;
// => 'data:text/html;charset=utf-8;base64,PGh0bWw+PC9odG1sPg=='
```

### Grunt Plugin

Add the following to the `grunt.initConfig` section of the project
`Gruntfile.js` file:

```javascript
"text2datauri": {
  "dist/outputFilename.uri": "dist/lintedAndMinifiedFile.js"
}
```

Edit the  values for the `dist/output...` (destination file) and the
`dist/lintedAndMinifiedFile.js` source) as appropriate. See
[Documentation](#documentation) below for details on additional `text2datauri`
options.

Below the `grunt.initConfig` section, load `text2datauri` as an external task
before using it.

```javascript
// load external task
grunt.loadNpmTasks("text2datauri");

// default task
grunt.registerTask("default", ["text2datauri"]);
```

## Documentation

The elaborated `Gruntfile.js` below shows options and defaults relating to
`text2datauri`.

```javascript
module.exports = function(grunt) {

  // Project configuration.
  grunt.initConfig({
    // eslint - Critical eslint rules to disable: no-void, no-script-url
    // Example .eslintrc.yml config file--
    // env:
    //   browser: true
    //   es6: true
    //   node: true
    // extends: eslint:recommended
    // rules:
    //   no-void: 0
    //   no-script-url: 0
    //
    // jshint - Critical jshint option: browser & scripturl (allow)
    // "jshint": {
    //   "options": {
    //     "browser": true,
    //     "scripturl": true
    //   }
    // },
    //
    // uglify-js - Note: you may need to 'tune' options for your source
    // "uglify": {
    //   "options": {
    //     "codegen": {"quote_keys": false}
    //     "mangle": {"toplevel": true},
    //     "squeeze": {"conditionals": false, "hoist_vars": true, "sequences": false},
    //   }
    // },
    //
    // ** text2datauri defaults are shown. Note the file spec uses compact form
    "text2datauri": {
      "options": {
        "encoding": "base64", // "base64" or "uri"; use "uri" for encodeURIComponent()
        "mimeType": "text/html", // any string;  this is not validated by text2datauri
        "protocol": "data:", // any string; this is not validated by text2datauri
        "sourceCharset": "utf-8", // "utf-8" or "ascii"; actual format not validated
        "targetCharset": "utf-8", // "utf-8" or ""; metadata output is always utf-8
      }
    }
  });

  // load external task ("text2datauri" plugin)
  grunt.loadNpmTasks("text2datauri");

  // default task
  grunt.registerTask("default", ["text2datauri"]);
};
```

## Contributing

In lieu of a formal style guide, take care to maintain the existing coding
style. Add unit tests for any new or changed functionality. Lint and test the
code using `eslint` (preferred) or `jshint`.

## Release History

1.13.6: no functional changes; update devDependencies & lockfile and add a
`katex` override to resolve security issues; CI pins GitHub Actions to commit
SHAs and fails on `npm audit` findings

1.13.5: peer dependency grunt now `>=1.6.3 <2`; require node >= 22.23.0;
update devDependencies & lockfile; CI tests node 22/24/26

1.13.4: update dependencies, require node >= 22.22.1

1.13.3: remove minimatch override, add smol-toml override; bump version

1.13.2: pin linters/devops devDependencies for consistency w/ SECURITY.md

1.13.1: update devDependencies for devops (linting); streamline GitHub Actions

1.13.0: add standalone CLI (`bin/text2datauri.js`), export helpers as `main`,
mark grunt as optional peerDependency, add npm overrides for minimatch 3.1.5
to fix ReDoS vulnerabilities

1.12.1: refined .npmrc & .npmignore, and reduced published package size

1.12.0: migrate to npm trusted publishing with OIDC authentication, require
npm >= 11.5.1 for OIDC support; update documentation to reflect OIDC publishing

1.11.0: radically reduce dependencies, drop grunt-contrib-nodeunit, drop
support for node < 22.12, streamline Gruntfile, update ci and build

1.10.4: no functional changes; update engine to node >=20.19.5 add node 25 t
workflow tests, drop node 23 tests, bump version, update lockfile, republish

1.10.3: no functional changes; update cspell dictionary, strictly enforce node
& npm requirements with .npmrc, bump version, update lockfile, republish

1.10.1: no functional change; integrate cspell for use with git pre-push hook,
fix typos, update lockfile

1.10.0: require node ≥ 20.18.0 (node 20 in maintenance mode), drop support for
node 18, bump version, update lockfile

1.9.9: require node >= 18.20.0 (node 18 in maintenance mode), bump version,
update lockfile

1.9.5: require node > 18.15.0

1.9.0: drop support for node < 18.13

1.8.0: drop support for node < 16.14

1.7.0: drop support for node < 16.8; update grunt & README

1.6.0: drop support for node 12, as 14 becomes node LTS

1.4.0: drop snyk as it doubled dependencies & increased build time; rely on
renovatebot

1.3.0: require node 10+

1.2.0: drop node 6 support; bump version

1.1.0: drop node 5; enhance eslint rule checks; bump version

1.0.2: updated package.json and .travis.tml to use `node` ">5.0.0" and `grunt`
">1.0.0"

1.0.1: update internals to use es6 let/const; update Travis CI `.travis.yml`
to improve build checks/process

1.0.0: update to current LTS versions of `node` (4.x, 5.x); update to use
`grunt-contrib-...` ">=1.0.0"

0.0.27: update package.json to work with `grunt-contrib-jshint` ">=0.11.0" to
allow use of 1.00 and beyond

## License

Copyright (c) 2012-2026 Tom King.
Licensed under the MIT license.

<!-- reference URLs -->

[npm-image]: https://img.shields.io/npm/v/text2datauri.svg

[npm-downloads]: https://img.shields.io/npm/dm/text2datauri.svg

[npm-url]: https://www.npmjs.com/package/text2datauri

[Codacy-image]: https://api.codacy.com/project/badge/Grade/7cb819760c274a2f898b9c19b2d2986a

[Codacy-dash]: https://www.codacy.com/app/mobilemind/text2datauri

[js2uri]: http://npmjs.org/package/js2uri
