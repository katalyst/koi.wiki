**Ensure you make version releases as their own commits**. This prevents commits being pulled in to other branches adopting their version. 

### On-the-go draft release notes

If you are commiting to master but have not performed a release (or are not intending to release this single commit as a release), please add what you've done to the latest draft release. If there is no current draft release feel free to make one. 

### Prepare files for release

* Update `README.md` version reference in the new app script   
* Update `version.rb` 
* Create a new commit either "version bump" or "vX.Y.Z release"

### Tag for release

`git tag -a 'v2.2.1' -m 'Version 2.2.1 Release'`  
`git push origin refs/tags/v2.2.1`  

### Get changes between this release and previous release

If there are no current draft release notes you will need to identify which changes have been made between the last release and the new release. You can see the different commits with:

`git log v2.2.0..v2.2.1 --pretty=oneline`  

Clean up the notes, open up the [release tags](https://github.com/katalyst/koi/tags) on Github and add your new notes 
