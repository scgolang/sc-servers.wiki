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

#### Notes

* To start using the scsynth OSC api, send UDP traffic to `host:port`.

If there was an error:

```
/error "/sc/server/start" s:host i:port s:message
```

## Stop scsynth

### Request

```
/sc/server/stop s:host i:port
```

### Reply

In the case that scsynth was stopped successfully:

```
/reply "/sc/server/stop" s:host i:port
```

If there was an error:

```
/error "/sc/server/stop" s:host i:port s:message
```