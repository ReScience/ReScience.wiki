### How to submit an article ?

1. Create a [github](https://github.com) account

#. [Fork](https://help.github.com/articles/fork-a-repo/) the [ReScience submission](https://github.com/ReScience/ReScience-submission) repository

#. Clone this new repository into your desktop environment

   ```
   $ git clone https://github.com/YOUR-USERNAME/ReScience-submission
   ```

#. Add your code & article (see [author guidelines](https://github.com/ReScience/ReScience/wiki/Author-Guidelines)) and commit your changes:

   ```
   $ git commit -a -m "Some comment"
   ```

#. [Push this to github](https://help.github.com/articles/pushing-to-a-remote/)

   ```
   $ git push
   ```

#. Issue a [pull request](https://help.github.com/articles/using-pull-requests/) (PR) to Re**Science** with title "Review Request" and insert the followin text in the description:

  ```
  **AUTHOR**

  Dear @ReScience/editors,

  I request a review for the reproduction of the following paper:

  * References of the paper holding results you're replicating

  I believed the original results have been faithfully reproduced as explained in the accompanying article.
  ```

#. Assign the PR to an editor from the [editorial board](https://github.com/ReScience/ReScience/wiki/Board)

#. Answer questions and requests made in the PR conversation page.


### How to submit several articles ?

If you intend to submit several articles, you'll need to create a dedicated
branch for each submission in your forked repository. The procedure is almost the same as the one described above but as soon as you've cloned the repository on your desktop, you'll have to create a local branch to work on your submission

   ```
   $ git checkout -b BRANCH-NAME
   ```

The branch name should author names separated with `-`.  
For example `author1-author2-author3`.

To push this branch on github

   ```
   $ git push origin --set-upstream origin BRANCH-NAME
   ```

You can then issue a pull request from this branch on the github interface
(just select the branch). If you want to submit another article, just create a
new branch from the master branch:

   ```
   $ git checkout master
   $ git checkout -b OTHER-BRANCH-NAME
   ```