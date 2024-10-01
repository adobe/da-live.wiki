## Get a streaming list of pages under a path

### my-tree-block/my-tree-block.js
```js
import { crawl } from 'https://da.live/nx/public/utils/tree.js';

function callback(file) {
  document.body.insertAdjacentHTML('afterbegin', `<p>${file.path}</p>`);
}

export default async function decorate(el) {
  const path = '/da-sites/bacom';
  crawl({ path, callback, throttle: 10 });
}
```