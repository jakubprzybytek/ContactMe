# ContactMe

A tiny AWS-hosted React app with a single feature: people can contact me through a form at https://contactme.albedoonline.com. Built with [SST v4](https://sst.dev).

## How it works

| Piece | Implementation |
| --- | --- |
| Frontend | React + Vite SPA (`packages/web`) deployed as an `sst.aws.StaticSite` (S3 + CloudFront) |
| API | Lambda function URL behind an `sst.aws.Router` custom domain, `POST` only |
| Spam protection | Google reCAPTCHA v3, verified server side |
| Email delivery | Amazon SES v2 (`SendEmail`), reply-to set to the sender's address when provided |
| Infrastructure | `sst.config.ts` |
| Delivery | [Continuous Delivery](.github/workflows/continuous-delivery.yaml): `int`, tests, release tag, `prod` ([docs/development.md](docs/development.md)) |

The form has three fields: **subject** (optional), **message** (required) and
**email** (optional, used as the `Reply-To` address).

Off prod nothing is emailed and reCAPTCHA is off: the function only logs the submission's lengths ([docs/development.md](docs/development.md#stages)).

- The function URL is exposed through a CloudFront router on the API custom
   domain. CORS only allows the corresponding web custom domain (plus localhost off prod).
   On prod submissions are gated by reCAPTCHA and validated server side (length limits, email format,
   header-injection stripping).
- Emails are sent as plain text so that submitted content cannot inject HTML into
  the mailbox.

## Layout

| Folder | What it holds |
|---|---|
| `packages/web` | The form: React + Vite |
| `packages/functions` | The API function: validation, reCAPTCHA, SES |
| `tests/` | Integration and E2E tests |
| `infra/`, `sst.config.ts` | The SST stack (`infra/github/`: the deploy role) |

## Documentation

- [docs/development.md](docs/development.md): one-time setup, configuration, stages, running locally, tests, delivery, deviations
- [infra/github/README.md](infra/github/README.md): the deploy role and its policies

## Status

Live at https://contactme.albedoonline.com; every push to `main` goes through `int` to `prod`. No open items.
