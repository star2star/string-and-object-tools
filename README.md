# Star2Star Communications String and Object Tools

## Installation

```bash
npm install @star2star/string-and-object-tools --save
```

## Usage

```javascript
const stringTools = require("@star2star/string-and-object-tools");
```

or with ES modules:

```javascript
import stringTools from "@star2star/string-and-object-tools";
```

## Methods

- `getVariableSelectData(label, sampleData, sampleDataName)` — flattens a JSON object into `{ label, value }` pairs.
- `replaceVariableInput(incomingString, sampleData)` — replaces `+variable` tokens in a string using values from a JSON object.
- `getContentEditableData(sampleData)` — flattens a JSON object into a key/value map for contentEditable components.
- `getFlattenedObject(sampleData, name)` — flattens a JSON object into `{ name, type, defaultValue }` entries.
- `buildTreeFromObject(sampleData, prefixName, label)` — builds a tree structure from a JSON object.
- `objectHasOwnProperty(obj, dotNotation)` — synchronously checks whether a dot/bracket-notation path exists as an own property on `obj` using a validated `jsonata` AST.
- `buildTreeFromApplication(appObj, version)` — builds a tree structure from an application definition object.

[Please click here for our documentation pages.](https://star2star.github.io/string-and-object-tools/ "Star2Star Communications String and Object Tools Documentation")

## Development

```bash
npm install
npm test
npm run build
npm run doc
```

## Changes
* 0.0.1 - initial setup
* 0.0.2 - fixed issue with package.json main ... must be lib/index.js
* 0.0.3 - new method for contenteditible components
* 0.0.4 - missing stuff
* 0.0.5 - fixed and added new method called getFlattenedObject
* 0.0.6 - handle arrays as root element
* 0.0.7 - update bable
* 0.0.8 - fixed bug with flattened object with main object
* 0.0.9 - add more unit tests for error conditions
* 0.0.10 - buildTreeFromObject
* 0.0.11 - objectHasOwnProperty
* 0.0.12 - buildTreeFromApplication
* 0.0.13 - fix bug with versions 
* 0.0.14 - objectHasOwnProperty 
* 0.0.15 - null objects fix 
* 0.0.16 - fix to publish bad stuff 
* 0.0.17 - fix to null object take 2 
* 0.0.18 - fix issue with buildTreeFromApplication - defaultValue was object but string type 
* 0.0.19 - bug with buildTee from object missing prefixName 
* 0.0.20 - circular reference issue
* 0.0.21 - bug with buildTee from object label incorrect in some cases
* 0.0.22 - npm package updates
* 0.0.23 - variable replacement to empty string if it is defined that way
* 0.0.24 - object merge to merge-deep
* 0.0.25 - fixed merge import
* 0.0.26 - fixed merging arrays
* 0.0.27 - update jsonata version to 1.8.7
* 0.1.0 - update all dependencies (Babel 8, Mocha 12, jsonata 2.3.3, documentation 14, lodash 4.18.1, assert 2.1.0) and harden synchronous `objectHasOwnProperty` via `jsonata` AST validation