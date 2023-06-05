# Pull requests

Pull request titles have to follow the format '\<type>: \<description>'. The types are the same ones as for the commits

# Division of pull requests in commits

One goal per request. If there are changes unrelated to the request, you'll be asked to remove them. You may move those changes to a new request or to a related existing request. This applies even to minor changes such as whitespace removal

There is no limit on the number of commits. If in doubt, opt for splitting changes into multiple commits

# Commit messages

Commit messages have to follow [Conventional Commits v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) format:

`<type>[optional scope]: <description>`

` `

`[optional body]`

` `

`[optional footer(s)]`

If you don't, the Continuous Integration service will bark at you :)

## Types
* 'fix' : fixes a problem
* 'feat' : adds features
* 'refactor' : changes files but does the same thing
* 'docs' : changes documentation
* 'build' : changes build system
* 'ci' : changes continuous integration service configuration
* 'test' : changes code tests
* 'style' : code style changes
* 'revert' : reverts commits

If your commit needs more than one of these types, you should split your commit

If there's a type you want that isn't listed, do ask in the [Software Development Forum](https://github.com/clynbu/clynbu/discussions/categories/software-development).

In particular, coz doesn't like the 'chore' type some other projects have because it doesn't seems well defined
 