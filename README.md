# Synolia Sylius plugin CI

Shared CI of the Synolia Sylius plugins, and the [standard](standard/STANDARD.md) they follow.

## Usage

Copy [`standard/.github/workflows/ci.yaml`](standard/.github/workflows/ci.yaml) to `.github/workflows/ci.yaml`
in the plugin; it is the plugin's only workflow. It calls two reusable workflows:

| Workflow | Jobs |
|:--|:--|
| [`analysis.yaml`](.github/workflows/analysis.yaml) | `composer validate`, ECS, PHPStan, PHPMD and GrumPHP on the lowest, an intermediate and the highest supported PHP / Symfony versions. ECS, PHPStan and PHPMD errors are shown as annotations in the pull request; the GrumPHP output is posted as a pull request comment, updated on each push. |
| [`sylius.yaml`](.github/workflows/sylius.yaml) | Installs the plugin in the Sylius Test Application and runs `doctrine:schema:validate`, `lint:container` and PHPUnit on every supported PHP / Sylius / Symfony / Node combination, with MariaDB. |

The supported versions are defined once, in these workflows: see [the standard](standard/STANDARD.md#supported-versions).

## What the plugin must provide

- `make install SYLIUS_VERSION=<x.y.z> SYMFONY_VERSION=<x.y>` and `make phpunit` (the standard `Makefile`).
- `vendor/bin/console` (provided by `sylius/test-application`), with a `DATABASE_URL` on `127.0.0.1:3306`, user `root`, no password.
- `grumphp.yml`, `ruleset/ecs.php`, `ruleset/phpstan.neon` and `ruleset/.php_md.xml` (the standard files), the PHP code in `src/`.
- In `ci.yaml`, the `pull-requests: write` permission for the `analysis` job (GrumPHP comment). Pull requests from forks get a read-only token: the GrumPHP report then stays in the job summary.

## Versions

Plugins use the `v1` tag, which follows the latest `v1.x.y` release. A change that requires a change in the
plugins (new Makefile target, new file…) is a new major version.

Releasing: tag `vX.Y.Z`, then move the major tag: `git tag -f v1 vX.Y.Z && git push -f origin v1`.

Before releasing a change, try it on a plugin pull request that calls the workflows from the branch
(`uses: synolia/sylius-plugin-ci/.github/workflows/analysis.yaml@<branch>`).
