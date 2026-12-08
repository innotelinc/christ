# CHRIST on Coolify

The voice stack runs as one Coolify application on the i2 host. This is what
was moved, where it now lives, and how to roll it back.

## What moved

The hand-run compose project at `/opt/christ` (project `christ-agents`) ran one
container, `christ-merged`, from a locally built image `christ-merged:source`.
That container is now a Coolify application on the same host. `n8n` and `grist`
were in the same compose file and were deliberately **not** moved - they still
run from `/opt/christ`.

## Where it lives

| Thing | Value |
| --- | --- |
| Coolify panel | https://coolify.innotel.tech (i5) |
| Project / env | PBX / production |
| Server | `i2-local` - `1giu6igaquvsrkjdfftfgxem` (added on 2026-12-08, SSH key `i2-local`) |
| Application | `christ-merged` - `jnjnauacztpuvmmpzhy2hq9f` |
| Image | `registry.innotel.tech/christ-merged:2026-12-08` (627 MB, pushed from i2) |

## Ports

The app publishes the same host ports the hand-run container did, so the edge's
proxy needs no change:

```
8201:8001    front door / board
8002:8002    estate console
8090:8090    telno
8288:8088    cantus-switch (http)
7454:7454    cantus-gateway (control)
5062:5060/udp  fax / T.38
7443:7443/udp 7444:7444/udp  Cantus signal + relay
41000-41063:41000-41063/udp  RTP
```

## State

The container's state lives in Coolify-managed volumes, seeded once from the
old paths so accounts and routes survived the move:

| Volume | Mount | Seeded from |
| --- | --- | --- |
| `jnjnauacztpuvmmpzhy2hq9f-data` | `/data` | `/opt/christ-merged/data` (+ `gateway/` from `state/gateway`) |
| `jnjnauacztpuvmmpzhy2hq9f-cantus` | `/etc/cantus` | `/opt/christ-merged/cantus` |
| `jnjnauacztpuvmmpzhy2hq9f-estate` | `/estate` | `/opt/christ-merged/state/estate` |

Environment comes from the app's variables in Coolify (24 of them, copied from
`/opt/christ-merged/christ.env`), plus the two the board needs to see its
siblings: `ESTATE_URL=http://127.0.0.1:8002` (the console listens there inside
the image, not on 8000) and `DOGRAH_URL=http://192.168.1.53:8000`.

## Redeploy

```
curl -X POST -H "Authorization: Bearer $COOLIFY_TOKEN" \
  "https://coolify.innotel.tech/api/v1/deploy?uuid=jnjnauacztpuvmmpzhy2hq9f&force=true"
```

Deployments are also tracked under PBX > christ-merged in the panel, where the
log is readable while it runs.

## Rollback

The old container was stopped, not removed, and still has the volumes it had:

```
docker start christ-merged                      # on i2
```

Stop the Coolify container first - both publish the same ports. The old
supervisord copy is at `/opt/christ-merged/supervisord.conf` (the live one it
ran with is `supervisord.conf.live`).
