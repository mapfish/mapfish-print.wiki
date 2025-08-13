Task to do to create a new release (x.y):

* Create a new branch `x.y` from the `master` branch.
* On the master branch:
  * Add a new line n the `SECURITY.md` for the version `x.y`.
  * In the `.github/renovate.json5` add the new version in the `baseBranches`.