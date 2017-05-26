# **initial checkout**

Ribosensor_wrapper depends on ribotyper-v1, 16S_sensor, and epn-options, all of which are also at github. To clone a Ribosensor_wrapper repository for the first time, and get it set up:

```bash
   $ git clone https://github.com/nawrockie/ribosensor_wrapper.git
   $ git clone https://github.com/nawrockie/ribotyper-v1.git
   $ git clone https://github.com/aaschaffer/16S_sensor.git
   $ git clone https://github.com/nawrockie/epn-options.git
```

and to set up your environment:

Add the following lines to your .bashrc file, replacing PATH-TO-RIBOSENSOR-CLONE, PATH-TO-RIBOTYPER-CLONE, PATH-TO-SENSOR-CLONE and PATH-TO-EPN-OPTIONS-CLONE to the directories created by the git clone commands above:
```bash
export RIBOSENSORDIR="PATH-TO-RIBOSENSOR-CLONE"
export EPNOPTDIR="PATH-TO-EPN-OPTIONS-CLONE"
export RIBODIR="PATH-TO-RIBOTYPER-CLONE"
export SENSORDIR="PATH-TO-SENSOR-CLONE"
export PERL5LIB="$RIBODIR:$EPNOPTDIR:$PERL5LIB"
export PATH="$RIBOSENSORDIR:$PATH"
export BLASTDB="$SENSORDIR:$BLASTDB"
```
Or the following lines to your .cshrc file
```bash
setenv RIBOSENSORDIR "PATH-TO-RIBOSENSOR-CLONE"
setenv EPNOPTDIR "PATH-TO-EPN-OPTIONS-CLONE"
setenv RIBODIR "PATH-TO-RIBOTYPER-CLONE"
setenv SENSORDIR "PATH-TO-SENSOR-CLONE"
setenv PERL5LIB "$RIBODIR":"$EPNOPTDIR":"$PERL5LIB"
setenv PATH "$RIBOSENSORDIR":"$PATH"
setenv BLASTDB "$SENSORDIR":"$BLASTDB"
```

You're set up on the stable master branches for both packages. To do any development, you need to work on the `develop` branch(es), generally by creating and merging feature branches.

To switch to develop branches:
```bash
   $ cd ribosensor_wrapper
   $ git checkout develop
   $ cd ../ribotyper-v1
   $ git checkout develop
   $ cd ../16S_sensor
   $ git checkout develop
   $ cd ../epn-options
   $ git checkout develop
```   

For information about our git workflow, read on.

# **git workflow**

Ribosensor uses the popular git workflow that's often just called
"git flow". Go read the [2010 blog post by Vincent
Driessen](http://nvie.com/posts/a-successful-git-branching-model/)
that describes it. But we use it with the difference that 
we don't mind having feature branches on `origin`.

In what follows, first we'll give concise-ish examples of the flow for normal
development, making a release, and making a "hotfix". A summary of the
principles and rationale follows the examples. 

## **Normal development**

Generally, for any changes you make to our code, you will make on a
*feature* branch, off of `develop`. So first you create your branch:

```bash
   $ git checkout -b myfeature develop            
```

Now you work, for however long it takes. You can make commits on your
`myfeature` branch locally, and/or you can push your branch up to the
origin and commit there too, as you see fit.

When you're done, and you've tested your new feature, you merge it to
`develop` (using `--no-ff`, which makes sure a clean new commit object
gets created), and delete your feature branch:

```bash
   $ git checkout develop                     
   $ git merge --no-ff -m "Merges myfeature branch into develop" myfeature
   $ git branch -d myfeature
   $ git push origin --delete myfeature
   $ git push origin develop                  
```

### Small features: single commits can be made to `develop`

Alternatively, if you're sure your change is going to be a single
commit, you can work directly on the `develop` branch.

```bash
   $ git checkout develop                  
     # make your changes
   $ git commit
   $ git push origin develop               
```

### Big features: keeping up to date with `develop`

If your work on a feature is taking a long time (days, weeks...), and
if the `develop` trunk is accumulating changes you want, you might
want to periodically merge them in:

```bash 
   $ git checkout myfeature
   $ git merge --no-ff -m "Merges develop branch into myfeature branch" develop           
```

________________________________________________________________
## **Making a release**

To make a release, you're going to make a *release branch* of the
code, and of the ribotyper-v1, 16S_sensor and epn-options repos if you made changes there as well.
You assign appropriate version numbers to each, test and
stabilize. When everything is ready, you merge to `master` and tag
that commit with the version number; then you also merge back to
`develop`, and delete the release branch.

### Making a release when no dependencies have changed
For example, here's the git flow for a ribosensor_wrapper release, depending on
ribotyper-v1, 16S_sensor and epn-options. Suppose ribosensor is currently at 0.44, ribotyper-v1 is currently at 0.33, 16S_sensor is currently at 0.22 and epn-options is currently at 0.11. Suppose we decide this release will be ribosensor
0.5, and it does not depend on any new features in ribotyper-v1, 16S_sensor, or epn-options, so we can use the last stable releases of ribotyper-v1, 16S_sensor, and epn-options as they is (these will be the head of the master ribotyper-v1, 16S_sensor and epn-options git repos, which are what you should be using unless you made changes in those repos). To proceed we first go over ribotyper-v1 and just make a tag: 

```bash
   $ cd ribotyper-v1
   $ git checkout master
   $ git tag -a -m "Tags ribotyper 0.33 for ribosensor 0.44 release" ribosensor-0.44
   $ git push origin ribosensor-0.44
```
Then do the same thing for 16S_sensor and finally epn-options:

```bash
   $ cd 16S_sensor
   $ git checkout master
   $ git tag -a -m "Tags 16S_sensor 0.22 for ribosensor 0.44 release" ribosensor-0.44
   $ git push origin ribosensor-0.44
   $ cd epn-options
   $ git checkout master
   $ git tag -a -m "Tags epn-options 0.11 for ribosensor 0.44 release" ribosensor-0.44
   $ git push origin ribosensor-0.44
```

then go over and make a new release from ribosensor's `develop` branch:

```bash 
   $ cd ribosensor_wrapper
   $ git checkout develop # only necessary if you're not already on develop
   $ git checkout -b release-0.5 develop
     # change version numbers to 0.5; also dates, copyrights
     # version and date in ribosensor.pl, version and date in 00README.txt
     # Go through entire 00README.txt: rerun sample runs, update output files
     # that are included in the 00README.txt
   $ git commit -a -m "Version number bumped to 0.5"
     # do and commit any other work needed to test/stabilize ribosensor release.
```
When you're finished merge the ribosensor_wrapper release branch as follows:

```bash 
   $ git checkout master
   $ git merge --no-ff -m "Merges release-0.5 branch into master" release-0.5
   $ git tag -a -m "Tags 0.5 release" 0.5
   $ git push origin 0.5
      # Now merge release branch back to develop...
   $ git checkout develop
   $ git merge --no-ff -m "Merges release-0.5 branch into develop" release-0.5
   $ git push
   $ git branch -d release-0.5
   $ git push origin --delete release-0.5
```
### Making a release when one or more dependencies have changed
Alternatively, what if our new release depends on some new features in ribotyper, 16S_sensor and epn-options. In this case, we need to make new releases of each ribotyper (v0.34), 16S_sensor (v0.23) and epn-options (v0.12). ribotyper itself depends on epn-options, so we make the release for epn-options first, if necessary.

```bash
   $ cd epn-options
   $ git checkout develop # only necessary if you're not already on develop
   $ git checkout -b release-0.12 develop
     # change version number to 0.12 at one place at top of each README and 
     # epn-options.pm. Update date in README.
   $ git commit -a -m "Version number bumped to 0.12"
     # do and commit any other work needed to test/stabilize epn-options release
```
then go over and make the ribotyper 0.34 release:

```bash
   $ cd ribotyper-v1
   $ git checkout develop # only necessary if you're not already on develop
   $ git checkout -b release-0.34 develop
     # change version numbers to 0.34; also dates, copyrights
     # version and date in ribotyper.pl, version and date in 00README.txt
     # Go through entire 00README.txt: rerun sample runs, update output
     # update testfiles/test.ribotyper.long.out file and testfiles/test.ribotyper.short.out file
   $ git commit -a -m "Version number bumped to 0.34"
     # do and commit any other work needed to test/stabilize ribotyper release
```
Now, do the same for the 16S_sensor 0.23 release:
```
   $ cd 16S_sensor
   $ git checkout develop # only necessary if you're not already on develop
   $ git checkout -b release-0.23 develop
     # change version number to 0.23 at two places in the README (search for 'version'
     # and for 'Final output saved') and at the top of 16S_sensor_script
   $ git commit -a -m "Version number bumped to 0.23"
     # do and commit any other work needed to test/stabilize the release.
```
Next, go over and make the ribosensor_wrapper release as explained above in the example that bundled the stable ribotyper 0.33, 16S_sensor 0.22, and epn-options 0.11:
```
   $ cd ribosensor_wrapper
   $ git checkout develop # only necessary if you're not already on develop
   $ git checkout -b release-0.5 develop
     # change version numbers to 0.5; also dates, copyrights
     # version and date in ribosensor_wrapper.pl, version and date in 00README.txt
     # Go through entire 00README.txt: rerun sample runs, update output files
     # that are included in the 00README.txt
   $ git commit -a -m "Version number bumped to 0.5"
     # do and commit any other work needed to test/stabilize ribosensor release.
```
When all 4 releases are ready we need to merge the release branches, one by one, effectively creating the releases on the master branches, and create tags for the releases. 
 
First, for epn-options, and remember we need to tag it for *both* the ribotyper-0.34 and ribosensor_wrapper-0.5 releases:
```bash 
   $ cd epn-options
   $ git checkout master
   $ git merge --no-ff -m "Merges release-0.12 branch into master" release-0.12
   $ git tag -a -m "Tags epn-options 0.12 release" 0.12
   $ git push origin 0.12
   $ git tag -a -m "Tags epn-options 0.12 for ribotyper-0.34 release" ribotyper-0.34  # This records that ribotyper-0.34 depends on epn-options 0.12
   $ git push origin ribotyper-0.34
   $ git tag -a -m "Tags epn-options 0.12 for ribosensor_wrapper-0.5 release" ribosensor_wrapper-0.5  # This records that ribosensor_wrapper-0.5 depends on epn-options 0.12
   $ git push origin ribosensor_wrapper-0.5
     # Now merge release branch back to develop...
   $ git checkout develop
   $ git merge --no-ff -m "Merges release-0.12 branch into develop" release-0.12
   $ git push
   $ git branch -d release-0.12
   $ git push origin --delete release-0.12
```
Next, ribotyper-v1:
```
   $ cd ribotyper-v1
   $ git checkout master
   $ git merge --no-ff -m "Merges release-0.34 branch into master" release-0.34
   $ git tag -a -m "Tags ribotyper-v1 0.34 release" 0.34
   $ git push origin 0.34
   $ git tag -a -m "Tags ribotyper-v1 0.34 for ribosensor_wrapper-0.5 release" ribosensor_wrapper-0.5  # This records that ribosensor_wrapper-0.5 depends on ribotyper-v1 0.34
   $ git push origin ribosensor_wrapper-0.5
       # Now merge release branch back to develop...
   $ git checkout develop
   $ git merge --no-ff -m "Merges release-0.34 branch into develop" release-0.34
   $ git push
   $ git branch -d release-0.34
   $ git push origin --delete release-0.34
```
And then the same pattern that we did for ribotyper-v1 above for 16S_sensor and finally for ribosensor_wrapper.

There are other possible scenarios than the two listed above. For example, you could have made changes to only 1 dependency (e.g. 16S_sensor) instead of all 3. You only need to make new releases of the dependencies which you've made changes to.

Dependencies always have a tag for their own release (epn-options 0.11), and may have additional tags for packages that depend on them (ribosensor_wrapper 0.5 bundles epn-options 0.11, ribotyper-0.33 and 16S_sensor 0.22? Then there's a ribsensor_wrapper-0.5 tag pointing to those epn-options, ribotyper and 16S_sensor commit objects).
________________________________________________________________
## **Fixing bugs: "hotfix" branches**

If you need to fix a critical bug and make a new release immediately,
you create a `hotfix` release with an updated version number, and the
hotfix release is named accordingly: for example, if we screwed up
ribotyper 0.03, `hotfix-0.04` is the updated 0.04 release.

A hotfix branch comes off `master`, but otherwise is much like a
release branch.

```bash 
   $ cd ribosensor_wrapper
   $ git checkout -b hotfix-0.04 master                 
     # change version numbers to 0.5; also dates, copyrights
     # version and date in ribosensor.pl, version and date in 00README.txt
     # Go through entire 00README.txt: rerun sample runs, update output files
     # that are included in the 00README.txt
   $ git commit -a -m "Version number bumped to 0.04"
```

Now you fix the bug(s), in one or more commits. When you're done, the
finishing procedure is just like a release:

```bash 
    $ git checkout master              
    $ git merge --no-ff -m "Merges hotfix-0.04 branch into master" hotfix-0.04
    $ git push
    $ git tag -a -m "Tags 0.04 release" 0.04
    $ git push origin 0.04
    $ git checkout develop              
    $ git merge --no-ff -m "Merges hotfix-0.04 branch into develop" hotfix-0.04
    $ git push
    $ git branch -d hotfix-0.04
```

And make tags in ribotyper-v1, 16S_sensor, and epn-options. (Note: we only need to make one tag for epn-options because we are only creating a new release for ribosensor_wrapper, not for ribotyper-v1 too. If we did have to make changes in ribotyper-v1 for this hotfix, we would need to make a new release for ribotyper-v1 also, and then we'd have to tag epn-options twice, once for the new version of ribosensor_wrapper and once for the new version of ribotyper-v1.)

```bash
   $ cd ribotyper-v1
   $ git checkout master
   $ git tag -a -m "Tags ribotyper-0.03 for ribosensor_wrapper-0.04 release" ribosensor_wrapper-0.04
   $ git push origin ribosensor_wrapper-0.04
   $ cd 16S_sensor
   $ git checkout master
   $ git tag -a -m "Tags 16S_sensor-0.06 for ribosensor_wrapper-0.04 release" ribosensor_wrapper-0.04
   $ git push origin ribosensor_wrapper-0.04
   $ cd epn-options
   $ git checkout master
   $ git tag -a -m "Tags epn-options-0.02 for ribosensor_wrapper-0.04 release" ribosensor_wrapper-0.04
   $ git push origin ribosensor_wrapper-0.04
```
________________________________________________________________
________________________________________________________________
## **Summary of main principles**

There are two long-lived ribosensor_wrapper branches: `origin/master`, and `origin/develop`. All other branches
have limited lifetimes.

`master` is stable.  Every commit object on `master` is a tagged
release, and vice versa.

`develop` is for ongoing development destined to be in the next
release. `develop` should be in a _close-to-release_ state. Another
package may need to create a release of a downstream
dependency at short notice. Therefore, commit objects on
`develop` are either small features in a single commit, or a merge of
a finished feature branch.

We make a *feature branch* off `develop` for any nontrivial new work --
anything that you aren't sure will be a single commit on `develop`. A
feature branch:
 * comes from `develop`
 * is named anything informative (except `master`, `develop`, `hotfix-*` or `release-*`)
 * is merged back to `develop` (and deleted) when you're done
 * is deleted once merged

We make a *release branch* off `develop` when we're making a release.
A release branch:
 * comes from `develop`
 * is named `release-<version>`, such as `release-1.2`
 * first commit on the hotfix branch consists of bumping version/date/copyright
 * is merged to `master` when you're done, and that new commit gets
   tagged as a release
 * is then merged back to `develop` too
 * is deleted once merged

We make a *hotfix branch* off `master` for a critical immediate fix to
the current release. A hotfix branch:
 * comes from `master`
 * is named `hotfix-<version>`, such as `hotfix-1.2.1`
 * first commit on the hotfix branch consists of bumping version/date/copyright
 * is merged back to `master` when you're done, and that new commit
   object gets tagged as a release.
 * is then merged back to `develop` too
 * is deleted once merged


