There's difference between executing a curl command on windows and on Linux.

**Windows**
- You need to use the double-quote to pass your json paylod
- Then you need to escape all the double-quote _in_ your payload with a \
- Example :
```
curl -X POST https://push.geckoboard.com/v1/send/139717-5e43286e-3373-48d0-889a-318da998e716 -d "{\"api_key\":\"6b33160abb082f49ae239cbf2fd154e6\",\"data\":{\"item\":\"10\",\"min\":{\"value\":\"0\"},\"max\":{\"value\":\"30\"}}}" -H "Content-Type:application/json"
```