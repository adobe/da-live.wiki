## Get a streaming list of pages under a path

### my-tree-block/my-tree-block.js
```js
import { crawl } from 'https://da.live/nx/public/utils/tree.js';

export default function decorate(el) {
  const getCrawled = crawl('/aemsites/da-block-collection');
  const report = setInterval(() => {
    const { files, complete } = getCrawled();
    if (files.length > 0) {
      files.forEach((file) => {
        el.insertAdjacentHTML('afterbegin', file.path);
      });
    }
    if (complete) clearInterval(report);
  }, 200);
}
```