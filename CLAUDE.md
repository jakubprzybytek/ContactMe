# ContactMe

Contact form on AWS (SST v4): a React site and one Lambda function that emails submissions with SES on prod. What it is and the layout: [README.md](README.md).

- Read [docs/development.md](docs/development.md) before running, testing or shipping anything: stages, configuration, commands and the deviations.
- Never submit the form on prod, from tests or by hand: it emails a real inbox. `dev` and `int` only log submissions.
- Ask before pushing anything that changes who receives the emails, the sender identity, the reCAPTCHA check or the CORS origins on prod.
