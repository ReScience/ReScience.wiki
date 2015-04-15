The goal of a scientific editor is to manage a submission from end to end, from the initial acknowledgment request to the final merge of a pull request. As an editor, your goal is really to help authors improve their submission in  order to meet the journal quality standards and to ensure anyone can re-use the published code.

The current procedure is:

1. Each time a pull request has been assigned to you, you have to open a milestone with a due
   date two months starting from the date of submission of the PR (and not the reading date of
   the PR). If you think you cannot cope with the deadline, you have to re-assign the PR
   to some other editors after having agree with him or her.

2. You have to acknowledge the PR (as a comment in the PR discussion). Depending on your
   decision, you can either **reject** and close the PR (and motivate such decision) or **accept** it
   and assign one or two reviewers (depending if you intend to review the PR yourself or not)
   and alerting reviewers in the PR acknowledgment (use the @ alert syntax).

3. During the review, reviewers are free to interact with the authors in the PR to ask for
   clarification or change in the code, notes or article.

4. The main criterion for acceptation is the actual reproduction of the research with a clear
   statement by the authors explaining why they think they have reproduced the paper
   (same figures, same graphics, same behavior, etc.). However, keep in mind that the clarity
   of the code is an important criterion. Uncommented or obfuscated code is as bad as no code
   at all. A code without the accompanying article is also a criterion for rejection since
   we're not human compilers (well not all of us at least).

5. If both reviewers agree the paper can be accepted, the editor can merge the PR into the main
   ReScience repository (that corresponds to the current issue), close the milestone and update
   the [[current issue|Current-Issue]].