**curl command to post to Venzee Core Jira project**
```
curl -D- -u usr:pwd -X POST --data "{\"fields\":{\"project\":{\"key\":\"VEN\"},\"summary\":\"No REST for the Wicked.\",\"description\":\"Creating of an issue using ids for projects and issue types using the REST API\",\"issuetype\":{\"id\":\"1\"}}}" -H "Content-Type: application/json" https://venzeedev.atlassian.net/rest/api/2/issue/
```

**curl to get an issue**
```
curl -D- -u msylvestre:Whisky13 -X GET -H "Content-Type: application/json" https://venzeedev.atlassian.net/rest/api/2/search?jql=id=VEN-4200
```
Note that the JQL can be used like jql=assignee=msylvestre&status=open