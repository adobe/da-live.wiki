There are times you may want to restore your content from `aem.page` or `aem.live`. If you have a list of pages you want to restore, you can simply plug them into DA's import app. If you want a more substantial restore, you can use AEM Admin APIs to get a list of your live content.

## Steps
1. Get the list of content from AEM
2. Import the list of pages into DA.
3. Validate.

## 1. Get the list of content from AEM
```bash
curl  -X POST \
  'https://admin.hlx.page/status/geometrixx/outdoors/main/index' \
  --header 'Accept: */*' \
  --header 'X-Auth-Token: {{YOUR_AEM_ADMIN_API_TOKEN}}' \
  --header 'Content-Type: application/json' \
  --data-raw '{
    "pathsOnly": true,
    "select": [
      "preview"
    ],
    "paths": [
      "/*"
    ]
}'
```
This will return a response with a "details" property:
```json

```




## 2. 
