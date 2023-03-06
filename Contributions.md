# Mustang Framework's Contribution Guide

## Bug Reports
To encourage active collaboration, Mustang strongly encourages pull requests, not just bug reports. Pull requests will only be reviewed when marked as "ready for review" (not in the "draft" state) and all tests for new features are passing. Lingering, non-active pull requests left in the "draft" state will be closed after a few days.

However, if you file a bug report, your issue should contain a title and a clear description of the issue. You should also include as much relevant information as possible and a code sample that demonstrates the issue. The goal of a bug report is to make it easy for yourself - and others - to replicate the bug and develop a fix.

Remember, bug reports are created in the hope that others with the same problem will be able to collaborate with you on solving it. Do not expect that the bug report will automatically see any activity or that others will jump to fix it. Creating a bug report serves to help yourself and others start on the path of fixing the problem. If you want to chip in, you can help out by fixing [any bugs listed in our issue trackers](https://github.com/issues?q=is%3Aopen+is%3Aissue+label%3Abug+user%3Amustang-framework). You must be authenticated with GitHub to view all of Mustang's issues.

If you notice improper DocBlock, PHPStan, or IDE warnings while using Mustang, do not create a GitHub issue. Instead, please submit a pull request to fix the problem.

## Which Branch?
All bug fixes should be sent to the latest version that supports bug fixes (currently [10.x](https://github.com/mustang-framework/mustang/tree/v10.0.0)). Bug fixes should never be sent to the **main** branch unless they fix features that exist only in the upcoming release.

## Coding Style
Laravel follows the [PSR-2](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md) coding standard and the [PSR-4](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-4-autoloader.md) autoloading standard.