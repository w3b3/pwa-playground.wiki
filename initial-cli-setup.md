# Setup instructions
- Create a new project
    - Defines the official prefix ```-p calc```
    - Don't create tests ```--skip-tests```
    - Set styling to SCSS ```--style scss```
    - Adds Router with ```--routing```
    - Initially defines inline styling and markup with ```-t``` and ```-s```
    - Don't add another GIT repo (or remove it after being auto-generated)
        - Interesting: after installing the CLI was smart enough to notice git was present and didn't add another root
        - "Directory is already under version control. Skipping initialization of git."

Result ```ng new webapp -p calc --skip-tests --style scss --routing -t -s -d```
