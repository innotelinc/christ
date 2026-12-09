# CHRIST on Coolify

The voice stack runs as one Coolify application on the i2 host. This is what
was moved, where it now lives, and how to roll it back.

## What moved

The hand-run compose project at `/opt/christ` (project `christ-agents`) ran three
containers: `christ-merged` (front door, console, telno, switch, gateway),
`christ-n8n` and `christ-grist`. All three are Coolify applications on the same
host now, and the old containers have been removed. `/opt/christ/compose.yml` is
kept as a record of the old layout only - it carries a RETIRED header, and running
`docker compose up` there would collide with the Coolify copies on 8201/8002/8090/
8484/5678.

## Where it lives

| Thing | Value |
| --- | --- |
| Coolify panel | https://coolify.innotel.tech (i5) |
| Project / env | PBX / production |
| Server | `i2-local` - `1giu6igaquvsrkjdfftfgxem` (added on 2026-12-08, SSH key `i2-local`) |
| Application `christ-merged` | `jnjnauacztpuvmmpzhy2hq9f` - `registry.innotel.tech/christ-merged:2026-12-08` |
| Application `christ-n8n` | `7bbpy53xaapdwaequi2yhema` - `n8nio/n8n:2.43.5` |
| Application `christ-grist` | `tgaawj87sjzruwqjmhmqjshv` - `gristlabs/grist:latest` |

n8n stays on the pinned `2.43.5` for the reason the compose file gave: that image
carries the migrations for the database it was holding. grist still floats on
`latest` exactly as it did before.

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

`christ-n8n` publishes `5678:5678` (public at https://n8n.innotel.site) and
`christ-grist` publishes `8484:8484` (public at https://grist.innotel.site).

## State

The container's state lives in Coolify-managed volumes, seeded once from the
old paths so accounts and routes survived the move:

| Volume | Mount | Seeded from |
| --- | --- | --- |
| `jnjnauacztpuvmmpzhy2hq9f-data` | `/data` | `/opt/christ-merged/data` (+ `gateway/` from `state/gateway`) |
| `jnjnauacztpuvmmpzhy2hq9f-cantus` | `/etc/cantus` | `/opt/christ-merged/cantus` |
| `jnjnauacztpuvmmpzhy2hq9f-estate` | `/estate` | `/opt/christ-merged/state/estate` |
| `7bbpy53xaapdwaequi2yhema-n8n-data` | `/home/node/.n8n` | volume `christ_n8n-data` |
| `tgaawj87sjzruwqjmhmqjshv-grist-data` | `/persist` | volume `christ_grist-data` |

The two old volumes `christ_n8n-data` and `christ_grist-data` were left in place as
the rollback copy, alongside tarballs of both in `/root/backups/` on i2
(`christ_n8n-data-20261209T004211Z.tar.gz` 605K, `christ_grist-data-20261209T004211Z.tar.gz` 2.0M).
They carry the n8n `database.sqlite` (workflow `Interview Grader`) and grist's
`home.sqlite3` plus its one document.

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

The old containers are gone (`docker rm christ-merged christ-n8n christ-grist` on
2026-12-09), so a rollback means bringing them back from the compose file rather
than restarting them:

```
cd /opt/christ
docker compose up -d merged                     # or n8n / grist
```

Stop the Coolify application first - both publish the same ports. The data is
still there: the old volumes were never deleted, and the merged app's host paths
under `/opt/christ-merged` were left untouched. The old supervisord copy is at
`/opt/christ-merged/supervisord.conf` (the live one it ran with is
`supervisord.conf.live`).
