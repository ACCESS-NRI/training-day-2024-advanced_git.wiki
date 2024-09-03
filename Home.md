Script to generate the repository:

```bash
#!/bin/bash

######### Create repo #########
git init
git remote add origin git@github.com:ACCESS-NRI/training-day-2024-advanced_git.git
git branch -m main


######### Initial commit #########
cat <<EOF >> README.md
# Advanced Git and GitHub best practices for software developers
S
EOF

git add README.md
git commit -m "Initial commit: adding a README file."
sleep 1s

######### Feature 1 #########
git checkout -b improve_readme
cat <<EOF >> README.md
## Exercises

1. The Git DAG:
  - a)  Inspect the DAG. Can you identify the existing branches and tags? How many merge commits are there?
  - b)  Compare the last commit in branch \`undo\` with the parent of the last commit in branch \`update_maintainers\`. How do they differ? (Hint: use \`git show\^ to display the commit metadata)
2. Merges
  - a) Do a \`git diff\` of branches \`main\` and \`update_maintainers\` and verify that the \`package.py\` file differs by two lines.
  - b) Now merge \`update_maintainers\` into \`main\`. Can you explain why there is a conflict in one of the lines, but not the other?
  - c) Resolve the conflict keeping the version from \`main\` and finish the merge.
  - d) Look at the DAG again. Can you tell if merging branch \`undo\` into \`main\` will be a fast-forward merge?
EOF
git commit README.md -m "Add exercises to README."
sleep 1s
cat <<EOF >> README.md
3. Rebases
  - a) Rebase branch \`undo\` onto \`main\`. Verify that after the rebase it is possible to fast-forward merge \`undo\` into \`main\`.
  - b) Rebase branch  \`change_version\` from \`update_maintainers\` onto \`main\` (hint: you need to use the \`--onto\` option). What happens if you don't specify \`update_maintainers\` when doing the rebase?
4. Fixing mistakes
  - a) The changes from the last commit in branch \`mistake\` are wrong (version should be \`1.0.0\`, not \`1.1.0\`). Try to fix the error using:
    - \`git commit  --amend\`
    - \`git reset\`
  - b) Which of the above methods rewrite the history?
  - c) Is \`git revert\` appropriate for fixing the above mistake?
EOF
git commit README.md -m "Add more exercises to README."
sleep 1s


######### Add py source #########
git checkout main
cat <<EOF >> package.py
# Copyright 2013-2023 Lawrence Livermore National Security, LLC and other
# Spack Project Developers. See the top-level COPYRIGHT file for details.
#
# Copyright 2023 ACCESS-NRI
#
# SPDX-License-Identifier: (Apache-2.0 OR MIT)

from spack.package import *

class AccessOm2(BundlePackage):
    """ACCESS-OM2 bundle contains the coupled CICE5 and MOM5 models."""

    homepage = "https://www.access-nri.org.au"

    git = "https://github.com/ACCESS-NRI/ACCESS-OM2.git"

    maintainers = ["harshula"]

    version("latest")

    variant("deterministic", default=False, description="Deterministic build.")

    depends_on("libaccessom2+deterministic", when="+deterministic", type="run")
    depends_on("libaccessom2~deterministic", when="~deterministic", type="run")
    depends_on("cice5+deterministic", when="+deterministic", type="run")
    depends_on("cice5~deterministic", when="~deterministic", type="run")
    depends_on("mom5+deterministic", when="+deterministic", type="run")
    depends_on("mom5~deterministic", when="~deterministic", type="run")

    # There is no need for install() since there is no code.
EOF
git add package.py
git commit -m "Added Spack package file."
sleep 1s

######### Feature 2 #########
git checkout -b update_maintainers
sed -i '$ d' package.py
git commit package.py -m "Remove unnecessary comment."
sleep 1s

sed -i 's/maintainers = \["harshula"\]/maintainers("micael")/' package.py
git commit package.py -m "Use maintainers function instead of list. Update maintainer."
sleep 1s

######### Feature 3 #########
git checkout -b change_version
sed -i 's/"latest")/("1.0.0")/' package.py
git commit package.py -m "Update version."
sleep 1s

######### Fix bug in main #########
git checkout main
sed -i 's/maintainers = \["harshula"\]/maintainers("harshula")/' package.py
git commit package.py -m "Use maintainers function instead of list."
sleep 1s

######### Feature 3 #########
git checkout -b undo
sed -i '$ d' package.py
sed -i 's/maintainers("harshula")/maintainers = \["harshula"\]/' package.py
git commit package.py -m "Use maintainers list instead of function. Remove unnecessary comment."
sleep 1s

######### Merge feature 1 and create tag #########
git checkout main
git merge improve_readme --no-edit
git tag v1.0
git branch -d improve_readme

######### Create branch with mistake #########
git checkout -b mistake
sed -i 's/"latest")/("1.1.0")/' package.py
git commit package.py -m "Update version."
sleep 1s

######### Go back to main #########
git checkout main
```