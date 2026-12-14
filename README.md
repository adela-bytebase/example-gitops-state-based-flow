# About

This repository demonstrates state-based (declarative) database schema management with Bytebase and GitHub Actions, on a code base following [GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow).

🔗 Tutorial: [State-based Schema Management with GitHub](https://docs.bytebase.com/tutorials/state-based-schema-management-github)

In the state-based workflow, the repository holds the desired end state of the schema. You edit the schema file, and Bytebase compares it with each target database, then generates and applies the changes needed to reach that state. There are no versioned migration files.

For the migration-based workflow, see [example-gitops-github-flow](https://github.com/adela-bytebase/example-gitops-github-flow).

## Repository layout

| Path | Purpose |
| --- | --- |
| [`schema/`](/schema) | Desired schema for the PostgreSQL databases |
| [`schema-mysql/`](/schema-mysql) | Desired schema for the MySQL databases |
| [`.bytebase/sql-review.md`](/.bytebase/sql-review.md) | Custom SQL review rules, written in natural language |
| [`.github/workflows/`](/.github/workflows) | SQL review and rollout workflows, one pair per engine |

## Workflows

| Workflow | Engine | Trigger |
| --- | --- | --- |
| [declarative-sql-review-action.yml](/.github/workflows/declarative-sql-review-action.yml) | PostgreSQL | Pull request to `main` that changes `schema/*.sql` or `.bytebase/sql-review.md` |
| [declarative-release-action.yml](/.github/workflows/declarative-release-action.yml) | PostgreSQL | Push to `main` that changes `schema/*.sql` |
| [declarative-sql-review-action-mysql.yml](/.github/workflows/declarative-sql-review-action-mysql.yml) | MySQL | Pull request to `main` that changes `schema-mysql/*.sql` or `.bytebase/sql-review.md` |
| [declarative-release-action-mysql.yml](/.github/workflows/declarative-release-action-mysql.yml) | MySQL | Push to `main` that changes `schema-mysql/*.sql` |

The SQL review workflows run `bytebase-action check --declarative` against the prod database and comment the result on the pull request.

The release workflows run `bytebase-action rollout --declarative`. They create one rollout plan for all targets, roll it out to the test environment automatically, and roll it out to the prod environment after approval, using [environments with protection rules](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-deployments/managing-environments-for-deployment#required-reviewers).

## Use bytebase/bytebase-action

The README of bytebase/bytebase-action can be found at [README](https://github.com/bytebase/bytebase/blob/main/action/README.md).

### How to configure the SQL review workflow

Copy [declarative-sql-review-action.yml](/.github/workflows/declarative-sql-review-action.yml) to your repository.

Modify the environment variables to match your setup.

```yml
    env:
      GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }} # the 'Check release' step needs it to comment the pull request with check results.
      BYTEBASE_URL: https://demo.bytebase.com
      BYTEBASE_SERVICE_ACCOUNT: api@service.bytebase.com
      BYTEBASE_SERVICE_ACCOUNT_SECRET: ${{ secrets.BYTEBASE_SERVICE_ACCOUNT_SECRET }}
      BYTEBASE_PROJECT: "projects/hr"
      BYTEBASE_TARGETS: "instances/prod-sample-instance/databases/hr_prod" # the database targets to check against.
      FILE_PATTERN: "schema/*.sql" # the glob pattern matching the schema files.
```

The workflow passes `.bytebase/sql-review.md` to the check with `--custom-rules`. Edit that file to change the rules, or remove the flag if you do not need custom rules.

Set your service account password in the repository secrets setting with the name `BYTEBASE_SERVICE_ACCOUNT_SECRET`.

### How to configure the release workflow

Copy [declarative-release-action.yml](/.github/workflows/declarative-release-action.yml) to your repository.

Modify the environment variables to match your setup.
You need to edit the `create-rollout`, `deploy-to-test` and `deploy-to-prod` jobs.

```yml
    env:
      BYTEBASE_URL: https://demo.bytebase.com
      BYTEBASE_SERVICE_ACCOUNT: api@service.bytebase.com
      BYTEBASE_SERVICE_ACCOUNT_SECRET: ${{ secrets.BYTEBASE_SERVICE_ACCOUNT_SECRET }}
      BYTEBASE_PROJECT: "projects/hr"
      # In the create-rollout job, set the database targets and file pattern
      BYTEBASE_TARGETS: "instances/test-sample-instance/databases/hr_test,instances/prod-sample-instance/databases/hr_prod"
      FILE_PATTERN: "schema/*.sql"
      # In deploy-to-test job:
      BYTEBASE_TARGET_STAGE: environments/test
      # In deploy-to-prod job:
      BYTEBASE_TARGET_STAGE: environments/prod
```

In the repository environments setting, create two environments: "test" and "prod". In the "prod" environment setting, configure "Deployment protection rules", check "Required reviewers" and add reviewers in order to rollout the "prod" environment after approval.

Set your service account password in the repository secrets setting with the name `BYTEBASE_SERVICE_ACCOUNT_SECRET`.

> [!IMPORTANT]
> You must export your initial schema files by clicking **Export Schema** in the database detail page on Bytebase and saving them to the `schema/` directory.

### MySQL

The `-mysql` workflows are configured the same way. They read the schema from `schema-mysql/` and target a MySQL project and its databases.
