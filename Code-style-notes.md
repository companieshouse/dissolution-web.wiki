# Commit message format

## Describe what you did in detail.

Avoid "Code review" or "Code review comments" in commit messages, as they tell nothing to a person who revisits the changes via 'git log later on'

## Use imperative mode, as if you were telling 'git' to do what you ask.

* Fixes tests - _wrong_
* Fixed tests - _wrong_
* Fixing tests - _wrong_

* Fix tests - **correct**

"_Git, fix those tests!_"


# Nunjucks component formatting
    {{
      govukButton({
        text: 'Continue',
        attributes: {
          id: 'submit'
        }
      })
    }}

wrong

***

    {{ govukButton({
      text: 'Continue',
      attributes: {
        id: 'submit'
      }
    }) }}

correct