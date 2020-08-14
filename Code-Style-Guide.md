This Code Style Guide is loosely based on:
* [Google's Java Style Guide](https://google.github.io/styleguide/javaguide.html)
* [Chris Beams's "How to Write a Git Commit Message"](https://chris.beams.io/posts/git-commit/)

***

## Source File Structure
### Import statements
#### No wildcard imports.
Wildcard imports, static or otherwise, should not be used.

To disable automatic wildcard imports in [IntelliJ IDEA](https://www.jetbrains.com/idea/), follow these steps: https://www.jetbrains.com/help/idea/creating-and-optimizing-imports.html#disable-wildcards-for-class
> Why - we should only import classes that we actually use

## Git Commits
### Commit message format
#### Describe what you did in detail. Avoid "Code review" or "Code review comments" in commit messages.
> Why - they tell nothing to a person who revisits the changes later, e.g. via 'git log'  
> Why - code history is easy to navigate when commit messages are precise

#### Use imperative mode, as if you were telling 'git' to do what you ask.
> Why - this way we follow Git built-in conventions - note that git built-in messages use imperative mode (revert, merge)

* Fixes tests - _wrong_
* Fixed tests - _wrong_
* Fixing tests - _wrong_

* Fix tests - **correct**

"_Git, fix those tests!_"

## Nunjucks
### Nunjucks Formatting
#### Make sure to follow Nunjucks component formatting:
> Why - consistency  
> Why - auto-formatters use that format

wrong:

    {{
      govukButton({
        text: 'Continue',
        attributes: {
          id: 'submit'
        }
      })
    }}

correct:

    {{ govukButton({
      text: 'Continue',
      attributes: {
        id: 'submit'
      }
    }) }}