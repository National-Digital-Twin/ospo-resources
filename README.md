![OSPO compliance](https://raw.githubusercontent.com/National-Digital-Twin/ndt-overwatch/sync/governance-badges/repositories/ospo-resources/ospo-compliance.svg) ![Days since last commit to develop branch](https://raw.githubusercontent.com/National-Digital-Twin/ndt-overwatch/sync/governance-badges/repositories/ospo-resources/develop-activity.svg) ![Last checked](https://raw.githubusercontent.com/National-Digital-Twin/ndt-overwatch/sync/governance-badges/repositories/ospo-resources/last-checked.svg)

[![SonarQube Cloud](https://sonarcloud.io/images/project_badges/sonarcloud-light.svg)](https://sonarcloud.io/summary/new_code?id=National-Digital-Twin_ospo-resources)

# README  

**Repository:** `ospo-resources`  
**Description:** `This repository contains technical resources created by the NDTP Open Source Program Office (OSPO) for contributors.`  
**SPDX-License-Identifier:** `Apache-2.0 AND OGL-UK-3.0`  

## Overview  

This repository contains technical resources produced by the NDTP Open Source Program Office (OSPO) for programme contributors. It includes reusable GitHub Actions workflows and other resources to support OSPO’s technical needs and ensure consistency across programme repositories.

## Prerequisites

The contents maintained in this repository are designed for use with GitHub.

### Notes for external use

If you wish to use these materials outside of the `National-Digital-Twin` organisation, please note that repository names used in the GitHub Actions files will require adjustment.

## Using the `synchronise-ospo-workflows` GitHub Action

To use the `synchronise-ospo-workflows` GitHub Action, a private GitHub application must be installed in your GitHub organisation. This is because the workflow requires `workflow:write` permissions to add content to the `.github/workflows` directory, which cannot currently be achieved using the [`GITHUB_TOKEN`](https://docs.github.com/en/actions/how-tos/writing-workflows/choosing-what-your-workflow-does/controlling-permissions-for-github_token) authorisation context.

Guidance on installing a GitHub application can be found here: [Installing your own GitHub App](https://docs.github.com/en/apps/using-github-apps/installing-your-own-github-app)

### Required GitHub App permissions

The GitHub application must have the following **repository permissions**:

1. `contents:read`  
2. `contents:write`  
3. `workflows:read`  
4. `workflows:write`

### Setting up secrets

Once your GitHub application has been created, the `synchronise-ospo-workflows` action must be able to assume the identity of the application. To do this, two repository secrets are required:

- `OSPO_WORKFLOW_APP_ID`  
- `OSPO_WORKFLOW_PRIVATE_KEY`

For ease of administration, these secrets can be set once as **organisation-level secrets**, with access delegated to trusted repositories, rather than adding them to each repository individually.

Guidance on managing organisation secrets is available here:  
[Creating and managing organisation secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets#creating-organization-secrets)

### Granting repository access

Assign repository access to your GitHub application for each trusted repository where you want to use the `synchronise-ospo-workflows` workflow.

### Organisational repository ruleset

To trigger the `synchronise-ospo-workflows` workflow when pull requests are made in repositories within your organisation, a [repository ruleset](https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-organization-settings/creating-rulesets-for-repositories-in-your-organization) must be created with the following settings enabled:

- **Require workflows to pass before merging**  
- **Do not require workflows on creation**

The workflow configuration section of the ruleset should reference the `synchronise-ospo-workflows` workflow found in the repository housing these assets.

Because the status check is marked as *required* at the organisation level, the workflow will be triggered automatically - unlike with standard repository rulesets.

## Pull Requests

Any proposed changes to the main branch must be navigated via a Pull Request, which has been enforced using branch protection policies. Pull requests must include the details in the [PULL_REQUEST_TEMPLATE.md](./.github/PULL_REQUEST_TEMPLATE.md) file.

## Features  

- **Workflow distribution solution**
    - [synchronise-ospo-workflows.yml](./.github/workflows/synchronise-ospo-workflows.yml) - this action can be used to distribute GitHub Actions across repositories in a GitHub organisation, using organisation-level repository rulesets.
- **Reusable GitHub Actions for utility tasks**
    - [gitflow-pr-target-check.yml](.github/workflows/gitflow-pr-target-check.yml) - this action checks target branches of pull requests align with conventions of the GitFlow branching strategy
    -  [publish-github-release.yml](.github/workflows/publish-github-release.yml) - this automatically generates a Software Bill of Materials (SBOM) and attaches it to a new GitHub release when a release/* branch gets merged to main.
- **Dependabot configuration helper** - creates draft groups for optimising dependabot configurations based on repository contents. Please see [dependabot-configuration-helper](./tools/dependabot-configuration-helper) for further details.
- **Dependabot PR reminders** - [stale-pr-alerts.yml](./.github/workflows/stale-pr-alerts.yml) reports and reminds maintainers about long-open Dependabot pull requests.
- **Policy as code** - [governance policies](./tools/policy-as-code) check Dependabot configuration and GitFlow repository branches as part of the OSS checker.
- **Delete merged branches** - the [administrative helper](./tools/delete-branch-on-merge) can enable automatic deletion of merged branches across an organisation; use its dry-run mode first.
- **Centralised Pull request labelling solution** - labels pull requests using the https://github.com/actions/labeler GitHub Action. A base configuration for use with GitFlow can be found at [labeler.yml](./.github/workflows/pull-request-labeler.yml).
- **SBOM aggregation tool** - an automation solution for generating and grouping Software Bill of Materials for all repositories in a GitHub organisation. Please see [sbom-aggregation](./tools/sbom-aggregation).

## Public Funding Acknowledgment  
This repository has been developed with public funding as part of the National Digital Twin Programme (NDTP), a UK Government initiative. NDTP, alongside its partners, has invested in this work to advance open, secure, and reusable digital twin technologies for any organisation, whether from the public or private sector, irrespective of size.  

## License  
This repository contains both source code and documentation, which are covered by different licenses:  
- **Code:** Originally developed by the National Digital Twin Programme Open-Source Program Office for the National Digital Twin Programme. Licensed under the [Apache License 2.0](./LICENSE.md).  
- **Documentation:** Licensed under the [Open Government Licence v3.0](./OGL_LICENSE.md).  
See `LICENSE.md`, `OGL_LICENSE.md`, and `NOTICE.md` for details.  

## Security and Responsible Disclosure  
We take security seriously. If you believe you have found a security vulnerability in this repository, please follow our responsible disclosure process outlined in [`SECURITY.md`](./SECURITY.md).  

## Contributing  
We welcome contributions that align with the Programme’s objectives. Please read our [`CONTRIBUTING.md`](./CONTRIBUTING.md) guidelines before submitting pull requests.  

## Acknowledgements  
This repository has benefited from collaboration with various organisations. For a list of acknowledgments, see [`ACKNOWLEDGEMENTS.md`](./ACKNOWLEDGEMENTS.md).  

## Support and Contact  
For questions or support, check our Issues or contact the NDTP team by emailing ndtp@businessandtrade.gov.uk.

**Maintained by the National Digital Twin Programme (NDTP).**  

© Crown Copyright 2026. This work has been developed by the National Digital Twin Programme and is legally attributed to the UK's Department for Business, Innovation, Science and Trade (BIST) as the governing entity.
