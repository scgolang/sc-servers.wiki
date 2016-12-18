## Start new scsynth

### Request

```
/sc/server/start s:ulid
```

#### Notes

* Clients should generate a unique identifier for the new scsynth instance. The rest of the API depends on this. If you don't provide this expect an error response. [ulid](https://github.com/alizain/ulid#implementations-in-other-languages) libraries exist for many different programming languages and provide an easy way to generate universally unique identifiers.

### Reply

In the case that scsynth was started successfully:

```
/reply "/sc/server/start" s:ulid s:host i:port
```

#### Notes

* Argument 2 is a [unique identifer](https://github.com/alizain/ulid) used in requests to stop the server.
* To start using the scsynth OSC api, send UDP traffic to `host:port`.

If there was an error:

```
/error "/sc/server/start" s:message
```

## Stop scsynth

### Request

```
/sc/server/stop s:ulid
```

### Reply

In the case that scsynth was started successfully:

```
/reply "/sc/server/stop" s:ulid
```

If there was an error:

```
/error "/sc/server/stop" s:ulid s:message
```