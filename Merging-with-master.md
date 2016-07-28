Most groups require a branch for every change; code in the branch and test, then issue a pull request into the master branch.

We also have a devel branch which represents candidates for the master branch.  Quick bug fixes and other changes can be pushed directly into the devel branch - no need to spend half your development time on branches and pull requests.  The cost of this simplicity is a slightly more complicated process when the time comes to merge a full-blown branch:  longer-term projects still need their own branches.

Here is how I merged climatology_bounds, and another branch, yesterday:  
git pull  
git checkout level  
git merge master   # should do nothing, but sometimes people put changes into master, bypassing level  
git push origin level  
git checkout climatology_bounds  
git merge level  
fix any conflicts, and commit  
git push origin climatology_bounds  
git checkout level  
git merge climatology_bounds    # There should be no conflicts.  Don't push yet.  
basic tests - run lotsa_diags.sh and generate some climatologies.  Look at the screen to make sure that there are no unusual errors.  Look at the output to make sure that it hasn't gone crazy.  
automated tests - I didn't do them, but this is the time for them.  What we are doing now is going to define the baseline for these tests, once they are moved from UV-CDAT to uvcmetrics.  
git push origin level  
On github, issue a pull request, climatology_bounds to master.  
Jim approved it.  I deleted the climatology_bounds branch (on github).
Note that the pull request steps are equivalent to simply merging devel into master, but this method documents it more clearly for the UV-CDAT folks.