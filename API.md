#Start new scsynth

## Request

```
/sc/server/start
```

## Reply

### Success

```
/reply "/sc/server/start" s:host i:port
```

#### Notes

* To start using the scsynth OSC api, send UDP traffic to `host:port`.

### Error

```
/error "/sc/server/start" s:host i:port s:message
```

# Stop scsynth

## Request

```
/sc/server/stop s:host i:port
```

## Reply

### Success

```
/reply "/sc/server/stop" s:host i:port
```

### Error

```
/error "/sc/server/stop" s:host i:port s:message
```