# jermainewatkins.com

Static site: home page and the Gmail Triage privacy policy.

Hosting: private S3 bucket behind CloudFront (AWS), DNS in Route 53.
Deploys: every push to `main` runs `.github/workflows/deploy.yml` (S3 sync + CloudFront refresh),
using a GitHub OIDC role that can only write this site. Repo variables: `AWS_ROLE_ARN`,
`SITE_BUCKET`, `CF_DISTRIBUTION_ID`.
