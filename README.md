# ansible-role-tpotce-filebeat

Ships [T-Pot](https://github.com/telekom-security/tpotce) honeypot logs with
Filebeat. Use it alongside
[honeynet/ansible-role-tpotce](https://github.com/honeynet/ansible-role-tpotce),
which starts the Filebeat container; add `filebeat` to that role's
`tpot_services` so the container is generated.

This role writes configuration only. It does not install or run Filebeat.

## What it configures

- `{{ filebeat_path }}/filebeat.yml` — the main configuration.
- `{{ filebeat_path }}/conf.d/<honeypot>.yml` — one input per entry in
  `honeypot_list`. Files for honeypots no longer selected are removed, because
  Filebeat globs the directory rather than reading `honeypot_list`.

The inputs mirror the input section of upstream's
`docker/elk/logstash/dist/logstash.conf` for T-Pot 24.04, so every log file
upstream reads directly is shipped here instead. Each input sets:

- `tags: ["<honeypot>"]` — what the Logstash filters key on.
- `type: <Type>` — the same capitalised type name upstream uses, carried as a
  root field so downstream configuration can match upstream's `[type]` tests.
- `t-pot_ip_ext`, `t-pot_ip_int`, `t-pot_hostname` from the container
  environment, replacing the `${MY_EXTIP}` interpolation upstream does inside
  Logstash.

## Requirements

Filebeat **9.x**. The inputs use the `filestream` type; the `log` input they
previously used was deprecated in 7.16 and removed in 9.0. The companion
image [honeynet/filebeat](https://github.com/honeynet/honeynet-filebeat) tracks
the Elasticsearch version pinned by upstream T-Pot.

## Role variables

| Variable | Default | Description |
| --- | --- | --- |
| `filebeat_path` | `/opt/filebeat/etc` | Where the configuration is written. Must match what the container mounts. |
| `logstash_servers` | `127.0.0.1:5044` | Where events are shipped. |
| `honeypot_list` | all 34 upstream sources | Honeypots to ship. Each entry needs a matching `files/conf.d/<name>.yml`; the role fails early if one is missing. |

## Example

```yaml
- hosts: sensors
  roles:
    - role: ansible-role-tpotce-filebeat
      vars:
        logstash_servers: "logstash.example.org:5044"
        honeypot_list: [cowrie, dionaea, heralding, suricata]
```

## Special Thanks

<p>This project is supported by:</p>
<p>
  <a href="https://www.digitalocean.com/">
    <img src="https://opensource.nyc3.cdn.digitaloceanspaces.com/attribution/assets/SVG/DO_Logo_horizontal_blue.svg" width="201px">
  </a>
</p>
