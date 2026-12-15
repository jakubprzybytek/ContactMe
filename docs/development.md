# Development

This app is developed and delivered per the [delivery standard](https://github.com/jakubprzybytek/agent-playbook/blob/main/standards/delivery.md): develop on `dev`, every push to `main` goes through `int` to `prod`. This file holds what is specific to this app.

## Stages

| Stage | Site | API | Notes |
|---|---|---|---|
| `dev` | https://dev.contactme.albedoonline.com | https://api.dev.contactme.albedoonline.com | messages logged, not emailed |
| `int` | https://int.contactme.albedoonline.com | https://api.int.contactme.albedoonline.com | the pipeline's tests; messages logged, not emailed |
| `prod` | https://contactme.albedoonline.com | https://api.contactme.albedoonline.com | live: reCAPTCHA checked, messages emailed with SES |

What differs per stage is decided in one place, `isProd` in `sst.config.ts`. Off prod the function runs with `DELIVERY=log`: no reCAPTCHA check, no email, no SES permission; it logs the submission's lengths and answers `{ ok: true, delivered: false }`. The page doesn't load reCAPTCHA there (no site key). So `dev` and `int` need no secrets or email settings.

prod needs, at deploy time, the GitHub variables `CONTACT_EMAIL`, `SENDER_EMAIL`, `RECAPTCHA_SITE_KEY` and the SST secret `RecaptchaSecretKey`, which the pipeline sets from the GitHub secret `RECAPTCHA_SECRET_KEY` before deploying.

## One-time setup

1. **Amazon SES** — verify the sender identity (`SenderEmail`) in the deployment
   region. While the account is in the SES sandbox the recipient (`ContactEmail`)
   must be verified too; request production access to lift that restriction.
2. **Google reCAPTCHA v3** — register the site at
   <https://www.google.com/recaptcha/admin> and note the site key and secret key.
   Add `contactme.albedoonline.com` (prod) to the reCAPTCHA domain allowlist; `dev` and
   `int` don't use reCAPTCHA.
3. **Amazon Route 53** — create a public hosted zone for `albedoonline.com` in
   the deployment AWS account and point the domain's nameservers at that zone.
   SST creates the DNS validation records, a shared ACM certificate for the web
   and API domains, and their aliases.
4. **AWS credentials** for local development and for GitHub Actions.

## Configuration

| Name | Kind | Purpose | Needed by |
|---|---|---|---|
| `RecaptchaSecretKey` | SST secret | reCAPTCHA server-side key | prod (the pipeline sets it from the GitHub secret `RECAPTCHA_SECRET_KEY`) |
| `CONTACT_EMAIL` | GitHub variable, env at deploy | Mailbox that receives submissions | prod |
| `SENDER_EMAIL` | GitHub variable, env at deploy | SES verified identity used as the `From` address | prod |
| `RECAPTCHA_SITE_KEY` | GitHub variable, env at deploy | Public reCAPTCHA key injected into the frontend build | prod |
| `AWS_REGION` | GitHub variable | AWS region; defaults to `eu-west-1` | every deploy |
| `AWS_ACCOUNT_ID` | GitHub secret | Builds the deploy role's ARN ([infra/github/README.md](../infra/github/README.md)) | every deploy |

A prod deploy by hand would need the three variables exported and the secret set:

```sh
npx sst secret set RecaptchaSecretKey ... --stage prod
export CONTACT_EMAIL=... SENDER_EMAIL=... RECAPTCHA_SITE_KEY=...
```

## Run locally

```sh
npm run deploy -- --stage dev     # full deployment to dev
npm run dev -- --stage dev        # sst dev: the function on your machine, the site on http://localhost:5173
```

## Tests

| Kind | Command |
|---|---|
| Type check, unit | `npm run typecheck`, `npm test` |
| Integration (API) | `npx sst shell --stage dev -- npm run test:integration` |
| E2E | `npx sst shell --stage dev -- npm run test:e2e` |

The email path (reCAPTCHA verification, SES) is covered by unit tests with both mocked; it runs for real only on prod.

## Delivery

`.github/workflows/continuous-delivery.yaml`, per the standard. Releases: tags `vM.N`, one per release, only going forward, starting at `v0.1`; shown below the form. After the prod deploy the pipeline only checks that the site and the API answer (no submission: it would email a real inbox). Rollback: run Continuous Delivery manually from the release tag ("Use workflow from"; `gh workflow run continuous-delivery.yaml --ref vM.N`).

Ask before pushing the changes listed in the [approvals standard](https://github.com/jakubprzybytek/agent-playbook/blob/main/standards/approvals.md#pushing-a-change). Here also: anything that changes who receives the emails, the sender identity, the reCAPTCHA check or the CORS origins on prod.

Dependencies: Dependabot per the [dependencies standard](https://github.com/jakubprzybytek/agent-playbook/blob/main/standards/dependencies.md); pull requests run `.github/workflows/pull-request-checks.yaml`.

## Deviations

- **No test user:** the app has no login.
- **The pipeline doesn't send a real message:** emailing and reCAPTCHA are off on `dev` and `int`, and nothing is submitted on prod. Unit tests cover that path with mocks.
- **An app secret comes from a GitHub secret:** `RECAPTCHA_SECRET_KEY` is copied into the SST secret of prod on every prod deploy. It's the app's own key, not a test password; it could instead be set once with `sst secret set --stage prod` and the GitHub secret deleted.
