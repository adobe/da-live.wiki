## Get a streaming list of pages under a path
### my-tree-block/my-tree-block.js

```js
import { crawl } from 'https://da.live/nx/public/utils/tree.js';

function callback(file) {
  document.body.insertAdjacentHTML('afterbegin', `<p>${file.path}</p>`);
}

(async function init() {
  const path = '/da-sites/bacom';
  const { results, getDuration, cancelCrawl } = crawl({ path, callback, throttle: 10 });
  const finished = await results;
  document.body.insertAdjacentHTML('afterbegin', `<p>${finished.length} - ${getDuration}</p>`);
}());
```