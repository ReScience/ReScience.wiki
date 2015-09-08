---

**Journal now lives at** [rescience.github.io](http://rescience.github.io) !!!

---

The goal of a scientific editor is to manage a submission from end to end, from the initial acknowledgment request to the final DOI handling. As an editor, your goal is really to help authors improve their submission in  order to meet the journal quality standards and to ensure anyone can re-use the published code.

Depending on the specific domain, editor might request the article to follow some recommendation in the domain. For example, in computational neuroscience, it may be desirable models are formally described using the proposal of 
[Nordlie et al, 2009](http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1000456)

You can have a look at an example submission at https://github.com/ReScience/ReScience-submission/pull/3

###Current procedure

1. Each time a pull request has been assigned to you, you have to acknowledge the PR (as a comment
   in the PR discussion). Depending on your decision, you can either **reject** and close the PR
   (and motivate such decision) or **accept** it and assign one or two reviewers (depending if you
   intend to review the PR yourself or not) and alerting reviewers in the PR acknowledgment (use
   the @ alert syntax). If you think you cannot cope with a reasonable time, you have to re-assign
   the PR to some other editors after having agree with him or her.

1. You have to edit the initial PR text to add some information:
   ```
   **EDITOR**

   * [ ] Editor acknowledgment
   * [ ] Review 1 started
   * [ ] Review 2 started
   * [ ] Review 1 decision [accept/reject]
   * [ ] Review 2 decision [accept/reject]
   * [ ] Editor decision [accept/reject]
   ```

   You'll need to ask reviewers to add their github login after `review 1 started` or `review 2 started`.
   For example `review 1 started (@rougier)`


1. During the review, reviewers are free to interact with the authors in the PR to ask for
   clarification or change in the code, notes or article.

1. Don't forget to update PR labels according to the status of submission

1. The main criterion for acceptation is the actual replication of the research with a clear
   statement by the authors explaining why they think they have replicated the paper
   (same figures, same graphics, same behavior, etc.). However, keep in mind that the clarity
   of the code is an important criterion. Uncommented or obfuscated code is as bad as no code
   at all. A code without the accompanying article is also a criterion for rejection since
   we're not human compilers (well not all of us at least).

1. If both reviewers agree the paper can be accepted.

1. You have to **[import](https://import.github.com/)** the author repository into the ReScience
   archives (https://github.com/ReScience-Archives) using the name "AUTHORS-YEAR"
   and manually merge the submission branch into the master branch.  
   You can then lock and close the PR without merging it.

1. You will have to edit the `article/article.md` file in the repository and update:
    * Editor
    * Reviewer 1
    * Reviewer 2
    * Submission date
    * Accepted date
    * Publication date
    * Volume number
    * Issue number
    * Code repository URL
    * Data repository URL (if any)
    * Notebook URL (if any)

   Note that volume number is increased every 10 issues, issue number is increased every 10 articles.
   If you're in a doubt, just ask chief editors (Nicolas Rougier or Konrad Hinsen).

1. **Don't forget to regenerate the PDF using pandoc**

1. You then have to make a release with version number 1.0 and upload the zip file onto [Zenodo](https://zenodo.org/deposit/?c=rescience) and fill any relevant fields.

1. You have to update the [[current issue|Current-Issue]] using the new Zenodo DOI.