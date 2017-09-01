### Prepare files for release

* Update `README.md` version reference in the new app script   
* Update `version.rb` 

### Tag for release

`git tag -a 'v2.2.1' -m 'Version 2.2.1 Release'`  
`git push origin refs/tags/v2.2.1`  

### Get changes between this release and previous release

`git log v2.2.0..v2.2.1 --pretty=oneline`  

Clean up the notes, open up the [release tags](https://github.com/katalyst/koi/tags) on Github and add your new notes 
