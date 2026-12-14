# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a GitOps demonstration repository for state-based (declarative) database schema management using Bytebase and GitHub Actions with GitHub Flow. The repository holds the desired end state of the schema; Bytebase computes and applies the difference.

The migration-based counterpart lives in `adela-bytebase/example-gitops-github-flow`. Do not add versioned migration files here.

## Repository Structure

- `schema/`: Desired schema for the PostgreSQL databases
- `schema-mysql/`: Desired schema for the MySQL databases
- `.bytebase/sql-review.md`: Custom SQL review rules in natural language, passed to `bytebase-action check --custom-rules`
- `.github/workflows/`: GitHub Actions workflows, one SQL review and one release workflow per engine

## Making a Schema Change

Edit the schema file to describe the end state. Do not write `ALTER` statements: to add a column, add it to the `CREATE TABLE` statement; to drop a table, delete its `CREATE TABLE` statement.

## GitHub Actions Workflows

### SQL Review (`declarative-sql-review-action.yml`, `declarative-sql-review-action-mysql.yml`)
- Triggers on pull requests to `main` when the engine's schema files or `.bytebase/sql-review.md` change
- Runs `bytebase-action check --declarative` against the prod database
- Comments the result on the pull request

### Release (`declarative-release-action.yml`, `declarative-release-action-mysql.yml`)
- Triggers on push to `main` when the engine's schema files change
- Jobs:
  1. `build`: Mock application build step
  2. `create-rollout`: Runs `bytebase-action rollout --declarative` to create one plan for the test and prod databases
  3. `deploy-to-test`: Rolls out to the test environment automatically
  4. `deploy-to-prod`: Rolls out to prod (requires manual approval via GitHub environment protection)

## Environment Configuration

- `BYTEBASE_URL`: Bytebase instance URL
- `BYTEBASE_SERVICE_ACCOUNT`: Service account email
- `BYTEBASE_SERVICE_ACCOUNT_SECRET`: Service account password (stored in GitHub secrets)
- `BYTEBASE_PROJECT`: Target Bytebase project
- `BYTEBASE_TARGETS`: Comma-separated list of database targets
- `FILE_PATTERN`: Glob pattern for schema files (`schema/*.sql` or `schema-mysql/*.sql`)
