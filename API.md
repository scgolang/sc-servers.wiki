## Start new scsynth

### Request

```
/sc/server/start
```

### Reply

In the case that scsynth was started successfully:

```
/reply "/sc/server/start" s:host i:port
```

If there was an error:

```
/error "/sc/server/start" s:message
```