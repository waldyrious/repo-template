<!-- Title of the project. For example: -->

# repo-template

<!-- One or two sentences on what the project is and what its goal is. For example: -->

A template for new repositories under my account,
providing a baseline setup for open collaboration,
as described in the shared [governance principles].

## How it works

<!-- A short explanation of the approach and the main technologies,
     accessible to newcomers to the project. For example: -->

When a GitHub repository is [created from a template][template-docs] like this one,
the template's files are copied into it as a single initial commit
(without the template's history).
From then on, the new repository evolves on its own:
later changes to the template don't reach the repositories already created from it.

To avoid content drift, the parts that should stay the same across repositories
aren't included here to be copied onto new repositories,
but instead are referenced from [waldyrious/.github](https://github.com/waldyrious/.github):
the contribution guidelines, the governance principles,
the scripts behind the community automation, and the shared Renovate settings.
This template only holds the files that each repository needs to keep as an independent copy.

[template-docs]: https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template

### Repository structure

<!-- An overview of the files and directories, grouped by purpose. For example: -->

* `.github/settings.yml`: repository settings, applied by the [Repository Settings app]
* `.github/CODEOWNERS`: required reviewers for changes to the repository settings
* `.github/workflows/`: GitHub Actions workflows for automated checks and community automation
* `.renovaterc.json5`: automated dependency updates, based on a [shared configuration][renovate-preset]
* `LICENSE.md`: ISC license text

[Repository Settings app]: https://github.com/apps/settings
[renovate-preset]: https://github.com/waldyrious/.github/blob/main/renovate-preset.json5

## Contributing

Contributions are welcome!
See the [contribution guidelines] and the [governance principles] for how the project works,
and how to propose improvements.

[contribution guidelines]: https://github.com/waldyrious/.github/blob/main/CONTRIBUTING.md
[governance principles]: https://github.com/waldyrious/.github/blob/main/GOVERNANCE.md

<!-- Add project-specific notes below: development principles, how to run the project locally, etc. -->

## License

This project is licensed under the [ISC License](LICENSE.md).
