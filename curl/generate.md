# Nano Banana 2 cURL Examples

Use these requests to submit a Nano Banana 2 task and poll for the result.

## Generate

```bash
export POYO_API_KEY="YOUR_POYO_API_KEY_HERE"
export POYO_BASE_URL="https://api.poyo.ai"

curl --fail-with-body --request POST \
  --url "$POYO_BASE_URL/api/generate/submit" \
  --header "Authorization: Bearer $POYO_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{
    "model": "nano-banana-2",
    "input": {
      "prompt": "A clean studio product image of a compact travel camera on a white table, soft daylight, realistic reflections, readable label area, premium ecommerce style",
      "size": "1:1",
      "resolution": "2K",
      "n": 1
    }
  }'
```

Store the returned `data.task_id`, then poll:

```bash
curl --fail-with-body --request GET \
  --url "$POYO_BASE_URL/api/generate/status/task-unified-example" \
  --header "Authorization: Bearer $POYO_API_KEY"
```

## Image Edit Request

Use `nano-banana-2-edit` when the request includes one or more source images.

```bash
curl --fail-with-body --request POST \
  --url "$POYO_BASE_URL/api/generate/submit" \
  --header "Authorization: Bearer $POYO_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{
    "model": "nano-banana-2-edit",
    "callback_url": "https://example.com/api/poyo/webhook",
    "input": {
      "prompt": "Preserve the source subject, improve the scene composition, and keep the result realistic and production-ready",
      "size": "1:1",
      "resolution": "2K",
      "n": 1,
      "image_urls": [
        "https://example.com/source-product.png"
      ]
    }
  }'
```

## Expected Submit Response

```json
{
  "code": 200,
  "data": {
    "task_id": "task-unified-example",
    "status": "not_started",
    "created_time": "2026-05-23T08:00:00"
  }
}
```

## Expected Status Response

```json
{
  "code": 200,
  "data": {
    "task_id": "task-unified-example",
    "status": "finished",
    "progress": 100,
    "files": [
      {
        "file_url": "https://storage.poyo.ai/generated/image.png",
        "file_type": "image"
      }
    ],
    "error_message": null
  }
}
```
