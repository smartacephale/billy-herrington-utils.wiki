# bhutils - A JavaScript Utility Library

`bhutils` is a comprehensive, lightweight JavaScript utility library for web development. It streamlines common tasks, from DOM manipulation and data handling to asynchronous operations. Built as a Universal Module Definition (UMD) module, it's versatile for use in various environments.

## Getting Started

You can use this script in a few ways:

### In a browser with a `<script>` tag

Simply download the `billy-herrington-utils.umd.js` file and include it in your HTML.

```html
<script src="path/to/billy-herrington-utils.umd.js"></script>
```

### With Node.js or a bundler

Import the script as a module in your project.

```javascript
// CommonJS
const bhutils = require('./billy-herrington-utils.umd.js');

// ES Modules
import * as bhutils from './billy-herrington-utils.umd.js';
```

-----



## Core Functionality

### 1\. Asynchronous Operations and Fetching

| Function | Description | Example Usage |
|---|---|---|
| **`fetchWith(url, options)`** | A flexible `fetch` wrapper. The `options` object allows for custom headers and automatic parsing. The `mobile` option sets a mobile `User-Agent` header. | `fetchWith('https://example.com/api', { html: true }).then(dom => ...);` |
| **`fetchHtml(url)`** | A shortcut for `fetchWith` that fetches content and parses it directly into a DOM element. | `const dom = await fetchHtml('https://example.com');` |
| **`fetchText(url)`** | A shortcut for `fetchWith` that fetches a resource and returns it as plain text. | `const text = await fetchText('https://example.com/data.txt');` |
| **`computeAsyncOneAtTime(iterable)`** | Executes a series of async functions one after another. Useful for rate-limiting. | `await computeAsyncOneAtTime([() => fetch('/a'), () => fetch('/b')]);` |
| **`wait(milliseconds)`** | Returns a Promise that resolves after a specified delay. | `await bhutils.wait(1000);` |
| **`AsyncPool`** | A class for managing a pool of concurrent async tasks. Prevents too many simultaneous network requests. | `const pool = new bhutils.AsyncPool(2); pool.push(() => fetch('a')); pool.push(() => fetch('b')); pool.run();` |

-----

### 2\. DOM Manipulation and Observation

| Function | Description | Example Usage |
|---|---|---|
| **`parseDom(html)`** | Converts an HTML string into a live DOM element. | `const newElement = bhutils.parseDom('<div>New content</div>');` |
| **`copyAttributes(target, source)`** | Copies all attributes from one DOM element to another. | `copyAttributes(targetDiv, sourceDiv);` |
| **`replaceElementTag(e, tagName)`** | Replaces an element's HTML tag while keeping its attributes and inner content. | `replaceElementTag(document.querySelector('div'), 'span');` |
| **`getAllUniqueParents(elements)`** | Returns an array of unique parent elements from a collection of child elements. | `getAllUniqueParents(document.querySelectorAll('.item'));` |
| **`findNextSibling(el)`** | Recursively finds the next sibling of an element, even if it's a sibling of an ancestor. | `findNextSibling(el);` |
| **`waitForElementExists(parent, selector, callback)`** | Polls the DOM for an element matching a selector and runs a callback once it appears. | `bhutils.waitForElementExists(document.body, '.ad', (el) => el.remove());` |
| **`watchElementChildrenCount(element, callback)`** | Observes an element for changes in its number of children and runs a callback. | `watchElementChildrenCount(container, (obs, count) => console.log(count));` |
| **`watchDomChangesWithThrottle(element, callback, throttle, times, options)`** | Watches for DOM changes with a throttle to prevent excessive callbacks. | `watchDomChangesWithThrottle(body, () => ..., 500);` |
| **`listenEvents(dom, events, callback)`** | Attaches multiple event listeners to a DOM element. | `listenEvents(button, ['click', 'mouseover'], handler);` |
| **`Observer`** | A wrapper for the native `IntersectionObserver` API. Used to detect when an element is in the viewport. | `const observer = new bhutils.Observer(target => console.log('Visible:', target));` |
| **`LazyImgLoader`** | A specialized class that uses `Observer` to lazy-load images. Improves page load performance by deferring image loading until they are visible. | `const loader = new bhutils.LazyImgLoader(); loader.lazify(null, myImg, 'src');` |

-----

### 3\. Data Parsing and Formatting

| Function | Description | Example Usage |
|---|---|---|
| **`stringToWords(s)`** | Splits a comma-separated string into an array of lowercase, trimmed words. | `stringToWords("Hello, world!, Test_String")` -\> `["hello", "world", "test_string"]` |
| **`sanitizeStr(s)`** | Normalizes strings by trimming whitespace, removing newlines, and converting to lowercase. | `sanitizeStr("  Hello  \nWorld  ")` -\> `'hello world'` |
| **`formatTimeToHHMMSS(timeString)`** | Formats a time string like "1h 30min 15sec" into "HH:MM:SS". | `formatTimeToHHMMSS("1h 2min")` -\> `"01:02:00"` |
| **`timeToSeconds(t)`** | Converts a time string (e.g., "1h 30min") or "HH:MM:SS" into total seconds. | `timeToSeconds("1h 2min 3sec")` -\> `3723` |
| **`parseIntegerOr(n, or)`** | Parses a string into an integer, returning a default value if parsing fails. | `parseIntegerOr("abc", 0)` -\> `0` |
| **`parseDataParams(str)`** | Extracts key-value pairs from a string formatted as `key:value;another:value`. | `parseDataParams('user:john; role:admin;');` -\> `{ user: 'john', role: 'admin' }` |
| **`parseCSSUrl(s)`** | Extracts the URL from a CSS `url()` string. | `parseCSSUrl('url("https://example.com/img.png")')` |
| **`objectToFormData(object)`** | Converts a plain JavaScript object into a `FormData` object. | `objectToFormData({ key: 'value' });` |
| **`chunks(arr, n)`** | Splits an array into chunks of a given size. | `chunks([1, 2, 3, 4, 5], 2)` -\> `[[1, 2], [3, 4], [5]]` |
| **`range(size, startAt, step)`** | Creates an array of numbers within a specified range. | `range(3, 2, 2)` -\> `[2, 4, 6]` |

-----

### 4\. Advanced Components

| Class/Constant | Description | Example Usage |
|---|---|---|
| **`DataManager`** | Manages, filters, and sorts large collections of data from a webpage. It can apply dynamic filters based on user-defined rules. | `const dm = new bhutils.DataManager(rules, state); dm.parseData(document);` |
| **`InfiniteScroller`** | A complete solution for infinite scrolling. It automatically fetches the next page of content when the user reaches the end of the current page. | `const scroller = new bhutils.InfiniteScroller({ ...rules });` |
| **`RulesHelper`** | Centralizes website-specific rules (e.g., selectors for video titles or pagination). This allows the core components to work on different sites by providing new rules. | `const rules = new bhutils.RulesHelper(siteSpecificOptions);` |
| **`downloader(options)`** | Creates a dynamic download button on a page that automatically finds and links to a video source. | `bhutils.downloader({ button: '<button>Download Video</button>', append: 'body' });` |
| **`exterminateVideo(video)`** | Removes a video element from the DOM and prevents it from playing or loading. | `exterminateVideo(document.querySelector('video'));` |
| **`Tick`** | A utility for creating timed intervals with start and stop functionality. | `const ticker = new bhutils.Tick(1000); ticker.start(() => console.log('tick'));` |
| **`isMob()`** | A simple utility to check if the user agent indicates a mobile device. | `if (bhutils.isMob()) { /* ... */ }` |
| **`MOBILE_UA`** | A constant string containing a common mobile user agent. Used by `fetchWith` for mobile-specific requests. | `console.log(bhutils.MOBILE_UA);` |
| **`DataFilter`** | An internal class used by `DataManager` to apply filtering rules. You won't typically instantiate this directly. | (Internal use) |


![](https://i.imgur.com/bGs8uXT.gif)