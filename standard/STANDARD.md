# Synolia Sylius plugins — common standard

Every Synolia Sylius plugin is installed, tested and analysed the same way. The reference files
live next to this document: copy them as they are (byte-identical), or replace their
`__PLACEHOLDERS__` when they have some. Plugin-specific needs go through configuration
(test application config, env files, `phpstan.neon` ignores), never through new Makefile
targets or workflow steps.

## Supported versions

|                         | Supported                                                                     |
|:------------------------|:------------------------------------------------------------------------------|
| PHP                     | 8.3 → 8.6 (`^8.3`)                                                            |
| Sylius                  | 2.2, 2.3 (`^2.2`)                                                             |
| Symfony                 | 7.4, 8.x (`^7.4 \|\| ^8.0`); the CI tests 7.4, 8.1 and 8.2                   |
| Node (test application) | 22, 24, 26                                                                    |

Upstream constraints:
- Sylius 2.2: PHP `^8.2`, Symfony `^6.4.1 || ^7.4` (no Symfony 8).
- Sylius 2.3: PHP `^8.3`, Symfony `^6.4.1 || ^7.4 || ^8.0`.
- Symfony 8: PHP `>= 8.4`. Symfony 8.0 is not tested: it is end of life, and every 8.0 release is
  blocked by a security advisory, so Composer refuses to install it.
- Sylius 2.3 front-end: Node `^22.13 || >= 24`.

## README

Badges, at the top of the README (`<Plugin>`: GitHub repository name, `<package>`: Composer package name without `synolia/`):

```markdown
[![License](https://img.shields.io/packagist/l/synolia/<package>.svg)](https://github.com/synolia/<Plugin>/blob/main/LICENSE)
[![CI](https://github.com/synolia/<Plugin>/actions/workflows/ci.yaml/badge.svg?branch=main)](https://github.com/synolia/<Plugin>/actions/workflows/ci.yaml)
[![Version](https://img.shields.io/packagist/v/synolia/<package>.svg)](https://packagist.org/packages/synolia/<package>)
[![Total Downloads](https://img.shields.io/packagist/dt/synolia/<package>.svg)](https://packagist.org/packages/synolia/<package>)
```

"Requirements" table (plugin-specific rows, e.g. Akeneo PIM, go below):

|         | Version        |
|:--------|:---------------|
| PHP     | ^8.3           |
| Sylius  | ^2.2           |
| Symfony | ^7.4 \|\| ^8.0 |
| Node    | 22, 24 or 26   |

Screenshots show the Sylius 2 admin.

A `LICENSE` file holds the licence declared in `composer.json`.

## Continuous integration

`.github/workflows/ci.yaml` is the only workflow of a plugin: it calls the reusable workflows of
this repository (see the [README](../README.md) for what they run and what they expect from the plugin).

## Test application

Plugins are installed and tested with `sylius/test-application`.

- `Makefile`, `phpunit.xml.dist`: identical. The CI runs `make install SYLIUS_VERSION=… SYMFONY_VERSION=…`
  then `make phpunit`; without the variables, `make install` installs the latest versions allowed by
  `composer.json` (local development). The `frontend` and `database` targets run the
  `test-application:*` composer scripts.
- `.gitignore`: start from `.gitignore.dist`, keep plugin-specific lines only if really needed.
- `tests/TestApplication/.env`: DB name `<plugin_snake_case>_%kernel.environment%` (e.g. `synolia_gdpr_plugin`).
  The config and routes are imported through the bundle path
  (`@SynoliaSyliusXxxPlugin/tests/TestApplication/config/...`), never through `../../../../`: the bundle
  `getPath()` returns the plugin root (`\dirname(__DIR__)`), with the resources in `config/`,
  `templates/` and `translations/` at the root, not in `src/Resources/`.
  Plugin env vars (OAuth client ids, Akeneo mock server…) go here or in `.env.test`.
- `tests/TestApplication/.env.test`, `config/bundles.php`, `config/config.yaml`, `config/routes.yaml`:
  same structure, plugin-specific content.
- `tests/TestApplication/src/`: always present (with a `.gitkeep` when empty), for entity overrides or
  test services (namespace `Tests\Synolia\<Plugin>\TestApplication\…`).
- `tests/TestApplication/package.json`: only if the plugin needs extra front-end dependencies.
- `.gitattributes`: `export-ignore` the development files that exist (`.github`, `ruleset`, `tests`,
  `grumphp.yml`, `phpunit.xml.dist`…), never the files a project needs at runtime (e.g. Stimulus
  controllers in `assets/`).

README / CONTRIBUTING "Development" section:
```
make install    # optionally: make install SYLIUS_VERSION=2.3.0 SYMFONY_VERSION=8.1
make phpunit
make serve      # Symfony local web server on the test application
```
Yarn 1 (classic) is required. Without make: `composer install` then `composer test-application:install`.

## composer.json

- `require`: `php: ^8.3`, `sylius/sylius: ^2.2` (a higher patch minimum only when there is a reason,
  e.g. GDPR `^2.2.13`), every `symfony/*` constraint `^7.4 || ^8.0` (same ` || ` separator everywhere).
- `require-dev`: `composer.require-dev.json` exactly, plus only the plugin-specific runtime-test
  dependencies (e.g. Akeneo `donatj/mock-webserver`), pinned to an exact version too.
- `autoload-dev`: `"Tests\\Synolia\\<Plugin>\\TestApplication\\": "tests/TestApplication/src/"`, then
  `"Tests\\Synolia\\<Plugin>\\": "tests/"`.
- `scripts`: only the `test-application:*` scripts of `composer.scripts.json`, identical (no `post-*-cmd`).
  `assets:install` keeps its explicit target: without it, a `public/` folder at the plugin root would be used.
- `extra`: `"public-dir": "vendor/sylius/test-application/public"`; no `extra.symfony.require`
  (the Makefile sets it when `SYMFONY_VERSION` is given).
- `config.allow-plugins`: grumphp, phpstan/extension-installer, dealerdirect/phpcodesniffer-composer-installer,
  symfony/flex, symfony/runtime, php-http/discovery.

## Dev tools

- **Pinned versions**: the dev tools are pinned to exact versions, so that a new release of a tool never
  breaks an unrelated pull request; bump them in a dedicated pull request. Only the packages that follow
  the CI matrix keep a range (`sylius/test-application`, `symfony/*`).
- **ECS** with `sylius-labs/coding-standard` (`ruleset/ecs.php`, identical). The `{@inheritdoc}` inline
  tags are kept (`PhpdocTagTypeFixer` is skipped).
- **PHPStan** level `max` with the strict-rules, doctrine, phpunit and webmozart extensions.
  `ruleset/phpstan.neon` is identical except the plugin-specific `ignoreErrors` below the marker comment
  (each with a comment saying why) and plugin-specific `excludePaths` if really needed. Existing errors
  go to `ruleset/phpstan-baseline.neon`, generated, never hand-edited.
- **PHPMD 3** (`ruleset/.php_md.xml`), **PHP_CodeSniffer** (`ruleset/ruleset.xml`), **twigcs** on
  `templates/`, **phpmnd**: identical configuration, all run by GrumPHP (`grumphp.yml`, identical).
- **Rector** (`ruleset/rector.php`, identical): not run by the CI.
- **PHPUnit 12**: attributes, not annotations. PHPSpec is not used.

## Contributing

- Branch from `main`, one topic per pull request; stacked pull requests when a change depends on another one.
- Commit messages on one line, in English. Pull request title and description in English, short:
  what changes, why, what to look at.
- The CI must be green on every pull request.
