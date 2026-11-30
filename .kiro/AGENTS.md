# jitsi-video-hosting

- public half of a pair. nothing from `jitsi-video-hosting-ops` (config.json, domain, account detail, tfstate) may land in a commit here
- account 170473530355, us-west-2, profile `jitsi-video-hosting`. the backend was torn down to zero on 2026-08-31. idle cost baseline is $0.92 a month, active $32.82
- scripts are perl (`deploy-prod.pl`, `dynamic-deploy.pl`, `execute_scale_up.pl`, `fully-destroy.pl`) plus terraform from the ops repo. a scale-up needs a cost check first
- an orphan scan covers nlb, eip and fargate
- on 2026-07-25 a terraform apply revoked security group rules; apply only through the ops repo `scripts/safe-apply.sh`
- `CLAUDE.md` holds the project scope
