There's difference between executing a curl command on windows and on Linux.

**Windows**
- You need to use the double-quote to pass your json paylod
- Then you need to escape all the double-quote _in_ your payload with a \
- Example :
```
curl -X POST https://push.geckoboard.com/v1/send/123widget-key456 -d "{\"api_key\":\"123api-key456\",\"data\":{\"item\":10,\"min\":{\"value\":0},\"max\":{\"value\":30}}}" -H "Content-Type:application/json"
```

**Linux**
- Here's the same command using the single-quote to avoid the escaping all the double-quote
```
curl -X POST https://push.geckoboard.com/v1/send/123widget-key456 -d '{"api_key":"123api-key456","data":{"item":23,"min":{"value":0}, "max":{"value":30}}}' -H "Content-Type:application/json"
```