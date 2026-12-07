# Productboard Public API v2

OpenAPI specifications for the [Productboard Public API v2](https://developer.productboard.com/v2).

Use these specs to import the API into Postman or Insomnia, generate a client in your language, mock the API, or give an AI agent an accurate description of the endpoints. The same specs power the API reference on [developer.productboard.com](https://developer.productboard.com/v2).

## Download

The specs are published as a ZIP file attached to this repository's [Releases](https://github.com/productboard/pb-api/releases). They are not stored as files in the repository itself.

| What | Link |
|------|------|
| Latest specs (always current) | [productboard-api-v2-specs.zip](https://github.com/productboard/pb-api/releases/download/latest/productboard-api-v2-specs.zip) |
| A specific snapshot | `https://github.com/productboard/pb-api/releases/download/<YYYY-MM-DD>/productboard-api-v2-specs.zip` |
| All snapshots | [Releases](https://github.com/productboard/pb-api/releases) |

From the command line:

```bash
curl -L -o productboard-api-v2-specs.zip \
  https://github.com/productboard/pb-api/releases/download/latest/productboard-api-v2-specs.zip
unzip productboard-api-v2-specs.zip -d productboard-api-v2-specs
```

Or with the GitHub CLI:

```bash
gh release download latest --repo productboard/pb-api --pattern '*.zip'
```

## What's in the ZIP

One OpenAPI 3.1 file per API area. Each file is self-contained (no external `$ref`s), so you can use any of them on its own.

| File | Covers |
|------|--------|
| `entities.yaml` | Products, components, features, subfeatures, initiatives, objectives, key results, releases, release groups, users, companies and competitors, plus their fields and relationships |
| `notes.yaml` | Notes (customer feedback) and their links to entities, companies and users |
| `customer-scores.yaml` | Aggregated customer score of a product hierarchy entity (beta) |
| `members.yaml` | Workspace members and their team memberships |
| `teams.yaml` | Teams and team membership |
| `analytics.yaml` | Member activity data |
| `webhooks.yaml` | Webhook subscriptions for entity change events |
| `plugin-integrations.yaml` | Plugin integrations (push buttons on entities) and their connections |
| `jira-integrations.yaml` | Jira integrations and entity-to-issue connections |

All specs share the same base URL and authentication:

- **Server:** `https://api.productboard.com/v2`
- **Auth:** API token as a Bearer token (`Authorization: Bearer <token>`), or OAuth 2.0 authorization code flow (`https://app.productboard.com/oauth/authorize`, `https://app.productboard.com/oauth/token`)

See [Authentication](https://developer.productboard.com/v2/reference/authentication) and [How to generate an API token](https://developer.productboard.com/v2/reference/api-token) on the developer portal.

## Versioning and updates

- Specs are published automatically from the same source as the developer portal's API reference, every time that reference changes.
- Each publish creates a release tagged with the publish date (`YYYY-MM-DD`) and replaces the `latest` release. Use `latest` to always get the current API, or pin a dated release if you need a stable input for code generation.
- All specs are versioned `2.0.0`. Changes within v2 are announced in the [changelog](https://developer.productboard.com/v2/changelog).
- Endpoints marked **Beta** in their description can change or be removed without notice.

## Using the specs

**Postman:** follow [Explore with Postman](https://developer.productboard.com/v2/reference/explore-with-postman). Import the YAML files from the ZIP, then set `baseUrl` and `bearerToken` in an environment.

**Single spec by URL:** each spec is also served from the developer portal, for example `https://developer.productboard.com/v2/openapi/notes.yaml`. Replace `notes` with any file name from the table above. These URLs return the spec as JSON.

**Client generation:** use any generator that supports OpenAPI 3.1. For example:

```bash
npx @openapitools/openapi-generator-cli generate \
  -i productboard-api-v2-specs/notes.yaml \
  -g typescript-fetch \
  -o ./pb-notes-client
```

## Feedback and support

- API questions and problems: [Productboard Support](https://support.productboard.com) or support@productboard.com
- Documentation: [developer.productboard.com](https://developer.productboard.com/v2)

This repository is updated automatically and only hosts the published specs. To report a problem with a spec or the API, contact support.

## Legacy API v1

This repository covers API v2 only. The API v1 reference is on [developer.productboard.com](https://developer.productboard.com).
