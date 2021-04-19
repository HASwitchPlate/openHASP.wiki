Create a new Release:
- Create a new branch named `0.x.y`
- Create a new pre-release named `v0.x.y` from branch `0.x.y`
- Wait for the Action to compile and check for success
  - If it fails: delete the release by clicking on the main title
  - Fix the issue and push it back to 0.x.y branch
  - Recreate the release with the same tag
- Update hasp-lvgl master branch with next version number
- Archive hasp-docs branch with the old version number `v0.x.y`
- Update hasp-docs master with the new version numer `v0.x.y`
