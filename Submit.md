### How to submit an article ?

1. Create a [github](https://github.com) account

2. [Fork](https://help.github.com/articles/fork-a-repo/) the [ReScience submission](https://github.com/ReScience/ReScience-submission) repository

3. Clone this new repository into your desktop environment

   ```
   $ git clone https://github.com/YOUR-USERNAME/ReScience-submission
   ```

4. Create a branch (the branch name should be author names separated with dashes)

   ```
   $ git checkout -b AUTHOR1-AUTHOR2
   ```


5. Add your code & article (see [author guidelines](https://github.com/ReScience/ReScience/wiki/Author-Guidelines)) and commit your changes:

   ```
   $ git commit -a -m "Some comment"
   ```

6. Tell git where to push

    ```
   $ git --set-upstream origin AUTHOR1-AUTHOR2
   ```


7. [Push this to github](https://help.github.com/articles/pushing-to-a-remote/)

   ```
   $ git push
   ```

8. Issue a [pull request](https://help.github.com/articles/using-pull-requests/) (PR) to Re**Science** with title "Review Request" and insert the followin text in the description:

  ```
  **AUTHOR**

  Dear @ReScience/editors,

  I request a review for the reproduction of the following paper:

  * References of the paper holding results you're replicating

  I believed the original results have been faithfully reproduced as explained in the accompanying article.
  ```

9. Assign the PR to an editor from the [editorial board](https://github.com/ReScience/ReScience/wiki/Board)

10. Answer questions and requests made in the PR conversation page.

