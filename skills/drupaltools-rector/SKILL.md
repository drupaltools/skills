---
name: drupaltools-rector
description: Run Rector with the Drupal rule set (palantirnet/drupal-rector) on a Drupal 10+ project to find and fix deprecated Drupal API usage, then review and verify the changes. Use this skill whenever the user asks to run rector, fix Drupal deprecations, prepare a Drupal 10 to 11 upgrade, clean up deprecated code, or says things like "run rector on my module" or "fix the deprecated calls".
---

# Rector - Fix Drupal Deprecations

Run Rector with the Drupal rules in a Drupal 10+ project, review the diff, and verify the result.

## When to Use

- "Run rector"
- "Fix the Drupal deprecations in my custom module"
- "Prepare this site for Drupal 11"
- "Clean up deprecated code with rector"
- "Run rector dry-run on web/modules/custom"

## Scope

- Drupal 10 or higher only. Drupal 8 and 9 rules are legacy and are not covered here.
- Default target is the project's own code (`web/modules/custom`, `web/themes/custom`). Do not run on `web/modules/contrib` or `web/core` unless the user explicitly asks. Those paths are third-party code and changes there are lost on the next `composer update`.
- Do not run `HookConvertRector` (procedural hooks to `src/Hook` classes) unless the user asks for it. It moves code into new files and changes the module layout.

## Step 1 - Detect DDEV

Make sure you are at the project root (the folder containing `composer.json` and `vendor/`), then check:

```bash
[ -f .ddev/config.yaml ] && echo "uses_ddev" || echo "no_ddev"
```

- If `uses_ddev`, prefix every command in this skill with `ddev exec`.
- If `no_ddev`, run every command directly with no prefix.

## Step 2 - Confirm Drupal core and PHP versions

Check that the project is Drupal 10 or higher and note the PHP version:

```bash
grep -E '"drupal/core(-recommended)?"' composer.json
grep -E '"php"' composer.json
```

If the project is on Drupal 9 or lower, stop and tell the user this skill targets Drupal 10+.

## Step 3 - Install Drupal Rector

If `vendor/palantirnet/drupal-rector` is missing, install it as a dev dependency:

```bash
composer require --dev palantirnet/drupal-rector
```

If `vendor/bin/rector` is missing, the package will pull `rector/rector` in. The composer-based set below needs `rector/rector` 2.8.4 or newer. Check the installed version with `vendor/bin/rector --version`.

If Composer reports a conflict with `phpstan/phpstan` or `mglaman/phpstan-drupal` (PHPStan 1 pinned), stop. The package README describes a standalone-runner setup in `docs/running-against-drupal-10.md`. Report the conflict to the user before changing other dependencies.

## Step 4 - Create or check rector.php

Rector reads `rector.php` from the project root, next to the web root (`web/`, `docroot/`, or `html/`).

If `rector.php` does not exist, copy the package template:

```bash
cp vendor/palantirnet/drupal-rector/rector.php rector.php
```

If it exists, do not overwrite it. Read it and make sure it has the composer-based set and the paths you need. Minimal working config:

```php
<?php

use Rector\Config\RectorConfig;

return RectorConfig::configure()
    ->withPaths([
        __DIR__ . '/web/modules/custom',
        __DIR__ . '/web/themes/custom',
    ])
    ->withComposerBased(drupal: true);
```

Notes:
- `withComposerBased(drupal: true)` fixes only what is deprecated on the installed `drupal/core`. Use it for sites.
- Adjust the paths to the real web root and custom directories. Only include directories that exist.
- Do not use `rector.contrib.php` for a site. It is for contrib modules that must support several Drupal versions.

## Step 5 - Preview changes (dry run)

Always preview first. Run:

```bash
vendor/bin/rector process --dry-run
```

Read the diff. Check:
- Each change matches a real deprecation (not style churn).
- No change touches files outside the intended paths.
- No change breaks a `\Drupal::` static call pattern that the code depends on in a way Rector cannot see.

If the dry run is noisy or unexpected, narrow the paths or stop and ask the user before applying.

To run one custom module only:

```bash
vendor/bin/rector process web/modules/custom/MODULE_NAME --dry-run
```

## Step 6 - Apply changes

Only after the dry run looks right:

```bash
vendor/bin/rector process
```

Rector edits files in place. Do not commit. Leave the changes for the user to review.

## Step 7 - Check the result

Rector output can break code style and tests, so run the other skills on the changed code:

- Coding standards: use the `drupaltools-phpcs` skill. Rector may leave lines or imports that PHPCS flags.
- Tests: use the `drupaltools-phpunit` skill on the custom test suite.
- Static analysis, if the project has PHPStan: run `vendor/bin/phpstan analyze` on the changed paths.

If a test fails, check whether a Rector change caused it before editing the test. Fix the cause in the code.

## Known Limitations

Rector and drupal-rector do not handle these cases. Report them to the user instead of hand-editing silently:

- Static service calls such as `\Drupal::service('x')->method()` are not always rewritten to injected services.
- Optional arguments passed as variables may be skipped.
- Doc comments can lose spacing or empty lines.
- `use` statement placement can change.

## Step 8 - Report

Finish with a short summary:
- Drupal core version and PHP version detected
- Paths processed
- Number of files changed
- Deprecations fixed (grouped by type if the output allows)
- Checks run (phpcs, phpunit, phpstan) and their results
- Items skipped or needing manual work, with file paths relative to the project root
