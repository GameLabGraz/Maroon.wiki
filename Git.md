***

## Overview
* Protected branches: master, develop
* All commits must be made to a non-protected branch
* Separate branch for each task (action, feature, defect)

[[images/git_workflow.png | height = 200px ]]

## Procedure
1. Create new feature branch
  * `git checkout -b myFeature develop`
2. Commit your changes
  * `git commit -m "my changes"`
3. Amend your changes for a clean history
  * `git commit -amend`
4. Push your feature branch
  * `git push`
5. Create Pull Request

## Feature Branches
**Name:**
* feature/Maroon-< issue number >_< short issue description >

**Commit Message:**
* Maroon-< issue number >_< short issue description>
* Empty line
* < Description >

**Clean Commit History:**
* git commit -amend
* git squash

## Merge conflicts
 
    [mergetool "unityyamlmerge"]
    trustExitCode = false
    cmd = 'C:\Program Files\Unity\Editor\Data\Tools\UnityYAMLMerge.exe' merge -p "$BASE" "$REMOTE" "$LOCAL" "$MERGED"


## Pull Request
[Pull requests](https://help.github.com/articles/about-pull-requests/) let you tell others about changes you've pushed to the repository. Once a pull request is sent, interested parties can review the set of changes, discuss potential modifications, and even push follow-up commits if necessary.

If you want others to see your progress (this is encouraged) you can create a [Pull request draft](https://github.blog/2019-02-14-introducing-draft-pull-requests/). This indicates that you are still working on your changes but lets others see what parts of the project you are about to change. Ideally this prevents very similar or conflicting changes.

***