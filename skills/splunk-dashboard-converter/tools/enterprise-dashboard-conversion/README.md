# `enterprise-dashboard-conversion`

Parse and convert different versions of splunk dashboard definition.

## Usage

There are two available functions to convert SimpleXML to UDF. Both are async.

### Convert an entire dashboard

Converts SimpleXML dashboard to UDF dashboard.

```
import { convertDashboard } from '@splunk/enterprise-dashboard-conversion/simplexml-udf';
const { response } = await convertDashboard({ simpleXml: '<dashboard><label>Cool</label></dashboard>' });

// Successful response
{
      status: 'success',
      message: 'Successfully converted dashboard',
      response: { theme, definition, warnings, errors, assets },
}
```

### Convert a single visualization

Converts SimpleXML visualization to UDF visualization.

```
import { convertVisualization } from '@splunk/enterprise-dashboard-conversion/simplexml-udf';
const { status, response } = await convertVisualization('<chart></chart>');

// Successful response
{
      status: 'success',
      message: 'Successfully converted visualization',
      response: { definition },
}

// Failed response
{
     status: 'fail',
     message: 'Errors occurred during conversion',
     response: { errors },
}

```

`convertDashboard` also accepts `layout` (default `'absolute'`), `sourceApp`, `sourceDashboardId` and `fetchExternalResources` (default `true`).
Outside a browser, pass `sourceApp` and `sourceDashboardId` explicitly and set `fetchExternalResources: false`.

## Standalone use

Outside this repo the package is consumed as a single self-contained file, `converter.mjs`, with every dependency
inlined, so nothing needs to be installed and it runs under plain Node (20 or later):

```js
import { convertDashboard } from './converter.mjs';

const { status, response } = await convertDashboard({
    simpleXml: '<dashboard><label>Cool</label></dashboard>',
    sourceApp: 'search',
    sourceDashboardId: 'cool',
    fetchExternalResources: false,
});
```

It exports `convertDashboard`, `convertVisualization`, `isVisualization` and `isSupportedVizType`.
Build it with `BUNDLE_PACKAGES=true yarn build`, and check the result with
`node standalone-smoke-test.mjs <directory containing converter.mjs>`.

### Limitations in standalone mode

`<html>` panels are not converted. In this repo they become `splunk.markdown` visualizations, but that step needs a
browser DOM (`DOMParser` and DOMPurify), which plain Node does not have. In standalone mode each `<html>` panel is
dropped, and `convertDashboard` still returns `status: 'success'`. The loss is only visible in the conversion report,
as one `htmlToMarkdownError` entry per panel with the panel's line number:

```js
const { conversionErrors } = response.conversionReport.toJSON();
const droppedHtmlPanels = conversionErrors.filter(({ type }) => type === 'htmlToMarkdownError');
```

Charts, tables, single values, inputs and the rest of the dashboard convert normally.

## Development Setup

```
$ yarn dev  # start watching source code change
$ yarn test # run tests
```

This project is written in TypeScript, and the code is structured using Typescript Project References.

The source code is in `./src` folder, the output code is in root folder.
