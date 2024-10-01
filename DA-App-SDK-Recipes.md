import { crawl } from 'https://da.live/nx/public/utils/tree.js';

function callback(file) {
  document.body.insertAdjacentHTML('afterbegin', `<p>${file.path}</p>`);
}

(async function init() {
  const path = '/da-sites/bacom';
  const { results, getDuration, cancelCrawl } = crawl({ path, callback, throttle: 10 });
  await results;
  document.body.insertAdjacentHTML('afterbegin', getDuration());
}());
