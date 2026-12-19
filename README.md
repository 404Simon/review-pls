# review-pls

Web app for human review of OpenAuditOwl and AuditOwl findings. It reads review data from a read-only mount and stores accounts and decisions in SQLite.

## Deploy

```bash
mkdir -p data && sudo chown -R 1000:1000 data
pnpm review-data:prepare --source /path/to/analysis --auditowl /path/to/auditowl --batch r16fix5 --out ./review-data
pnpm review-data:check --root ./review-data --batch r16fix5
chmod -R a+rX ./review-data
cp deploy.env.example deploy.env && chmod 600 deploy.env   # fill in
docker compose pull && docker compose up -d
```

The container runs migrations on start and listens on `127.0.0.1:3000`. Put a TLS reverse proxy in front. `ADMIN_EMAILS` promotes registered accounts to admin on each start. It never demotes.

## Exports

Admins download exports from `/admin`. The CLI runs on the host:

```bash
pnpm review:export --batch r16fix5 --type both --out ./exports --root ./review-data --database ./data/review.db
```

Set `EXPORT_DIR` to make the server write both exports every hour.

## License

[MIT](LICENSE). Cite it with [CITATION.cff](CITATION.cff).
