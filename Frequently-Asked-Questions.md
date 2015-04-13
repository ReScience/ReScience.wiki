If your question is no answered below, you can join the Re**Science** [chat forum](https://gitter.im/ReScience/ReScience?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge) and ask your question.

---

1. **Can I submit a paper using proprietary tools such as Matlab ?**

   No. If we aim at reproducibility, we have to make sure the proposed implementation
   allows anyone to re-run and understand the code without any barriers. Proprietary
   software constitutes such a barrier because of their price and their closed nature.

1. **Can I submit the reproduction of my own research ?**

   No because you should have made some efforts in the first place to ensure your research
   was actually reproducible. But more importantly, we aim at the cross-fertilization of
   research and trying to reproduce the work of your peer might pave the way for a future
   collaboration or gives rise to new ideas once you fully understand the research.
   Note that this restriction also applies to the work of your closest collaborators
   (supervisor, students, lab members, etc.)
   
1. **If my submission is rejected, can I resubmit it ?**

  Yes and no. It depends on the reason your submission was rejected. If the original research
  you've reproduced was already reproducible in the first place or if it has been already
  reproduced in Re**Science**,  it is unlikely we'll reconsider it, even if you think your
  implementation is better. However, if your submission has ben rejected because reviewers
  cannot make it run, you're encouraged to re-submit later, once all the problems that have
  been identified have been solved.

1. **What if I do not manage to reproduce a research ?**

   From time to time, it may happen a given research is not reproducible at all and thus,
   you just cannot reproduce it. However, to declare a research non-reproducible, we need
   to take extra precaution. Reviewer will carefully read your submission and will
   challenge everyone (including original authors) to try to spot errors in your
   implementation using the issue tracking tools. If no errors have been found, your work
   will be accepted and the original research will be declared non-reproducible.

1. **What is the preferred implementation ?**

   We favor Python implementation because this language offers a [scientific stack](http://www.scipy.org)
   that can handle research in most domain of sciences (see for example [Scipy 2015](http://scipy2015.scipy.org)
   and [EuroScipy 2015](https://www.euroscipy.org/2015/) conferences) and is easier to use.
   Furthermore, using the Python language might allow us to use the
   [IPython](http://ipython.org) notebook and the upcoming [Jupyter](https://jupyter.org)
   environments. However, you're free to submit implementation using other languages or tools if they are
   mainstream in your domain of research.

1. **Are there any publication fees ?**

   No. Re**Science** promotes open access and relies on the benevolent work of editors and reviewers.

1. **I'm a student, can I submit ?**

   Yes ! Students are strongly encouraged to submit their work. Even if Re**Science**
   publishing model is a bit different from other academic journals, this will give
   you a first experience at peer-reviewed publishing where you have to use a rigorous
   approach and address reviewers' comments. Furthermore, such contribution can be a plus
   in your CV.

1. **How do I know if my implementation is successful ?**

   This depends mainly on the original paper introducing the research. Results might be
   presented in a qualitative or quantitative way and you'll to adapt your implementation
   to clearly state why you think your implementation is a faithful reproduction of the
   original paper.

1. **What kind of research can I reproduce ?**

   Any computational research in any domain of Science as long as their is an editor from
   the [[Editorial Board|Editorial-Board]] that can edit your proposal. The editorial board is slowly growing
   to address any proposals but if you think no editor is able to edit your proposal, you
   can also propose an external editor (who must have a github account).

1. **Do ReScience has a DOI (Digital Object Identifier) ?**
   
   Each published issue of Re**Science** will get a DOI thanks to
   [Zenodo](https://zenodo.org/about) service.

1. **What is the preferred format for the accompanying article ?**

    We use **exclusively** markdown language because the article will be later
    layouted using [pandoc](http://johnmacfarlane.net/pandoc/).
  