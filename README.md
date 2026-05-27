# sem-conf-registry

Community sidecar registry for [sem-conf](https://github.com/drobertson123/sem-conf) — pre-annotated configuration files for well-known tools.

## Using the registry

```bash
sem-conf registry search redis
sem-conf registry pull redis --out redis.conf.sem.yaml
```

Or let `sem-conf init` use registry sidecars automatically:

```bash
sem-conf init redis.conf   # tries registry first, falls back to scaffold
sem-conf init redis.conf --no-registry  # skip registry lookup
```

## Contributing

1. Generate a sidecar: `sem-conf init --research myconfig.conf`
2. Add provenance header: `sem-conf registry publish myconfig.conf.sem.yaml`
3. Fork this repo and open a PR adding the file to `registry/<tool>/<version>/<filename>`
4. Update `registry/index.json` with the new entry

## Registry layout

```
registry/
  index.json                              ← tool index (name, versions, filename)
  redis/7.x/redis.conf.sem.yaml
  nginx/1.x/nginx.conf.sem.yaml
  prometheus/2.x/prometheus.yml.sem.yaml
```

## Provenance

Every entry must carry a provenance comment block as its first lines:

```yaml
# registry: sem-conf-registry
# tool: <name> <version>
# source: community
# generated-by: <model or "human">
# reviewed: <YYYY-MM-DD>
```
