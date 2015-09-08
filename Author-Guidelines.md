---

**Journal now lives at** [rescience.github.io](http://rescience.github.io) !!!

---

[About Re**Science**]               (#about-rescience)  
[Open Access]                       (#open-access)  
[Criteria for Publication]          (#criteria-for-publication)  
[Overview of the Editorial Process] (#overview-of-the-editorial-process)  
[Presubmission Inquiries]           (#presubmission-inquiries)  
[Preparation of the material]       (#preparation-of-the-material)  

----

#### About Re**Science**

Re**Science** is a peer-reviewed journal that targets computational research and encourages the explicit replication of already published research, promoting new and open-source implementations in order to ensure that the original research is replicable. To achieve such a goal, the whole editing chain is radically different from any other traditional scientific journal. Re**Science** lives on github where each new implementation is made available together with comments, explanations and tests. Each submission takes the form of a pull request that is publicly reviewed and tested in order to guarantee any researcher can re-use it. If you ever replicated a computational result from the literature in your research, Re**Science** is the perfect place to publish this new implementation.

#### Open Access

Re**Science** applies the Creative Commons Attribution (CC BY) license to all works we publish. Under the CC BY license, authors retain ownership of the copyright for their article, but authors allow anyone to download, reuse, reprint, modify, distribute, and/or copy articles in Re**Science** journal, so long as the original authors and source are cited. No permission is required from the authors or the publishers.

#### Criteria for Publication

To be considered for publication in Re**Science**, any given submission must satisfy the following criteria:

* Replicability 
* Rigorous methodology
* Original source code
* Substantial evidence for replication of the original results

Furthermore, you cannot submit the replication of your own research (because you should have made it replicable in the first place), nor the research of your close collaborators. We believe such restrictions will favor the cross-fertilization of research and the spread of knowledge.


#### Overview of the Editorial Process

The Re**Science** editorial board is made of people who are committed to the open source community and are both experienced developpers and strongly familiar with the GitHub ecosystem. Each editorial board member is specialised in a specific domain of science and is proficient in several programming languages and/or environments. Our aim is to provide all authors with an efficient, constructive and public editorial process.

Submitted manuscripts (PR) are first considered by a member of the editorial board, who may decide to reject the submission (mainly because it has been already replicated and is publicly available), or assign it to two reviewers for further review and tests. The reviewers evaluate the code and the accompanying material in continuous interaction with the authors through the PR discussion section. If both reviewers managed to run the code and obtain the same results as the ones advertised in the accompanying material, the submission is accepted. If any of the two reviewers cannot replicate the results before the deadline, the submission is rejected and authors are encouraged to resubmit an improved version later.

#### Presubmission Inquiries

When authors are unsure whether their work satisfies the basic requirements for publication in Re**Science**, we are happy to consider presubmission inquiries. To do so, authors have to open an issue with the "Presubmission inquiry" tag and give the full reference (with a link to the pdf) to the work they're interested in replicating. The main reason for rejection is that the research has already been replicated successfully (in Re**Science** or elsewhere).

#### Preparation of the material

The structure of a submission is:

```
+ README.md
+ article
|  | article.md
|  | article.bib
|  | ...
|  + ...
+ code
|  | README.md
|  | ...
|  + ...
+ data
|  | README.md
|  | ...
|  + ...
+ notebook
   | REAMDE.md
   |
   + ...
```


* A top `README.md` file that will be displayed when a reader enters your submission directory (once published)
* An `article.md` file that introduces the original paper, explains the technical details of the replication and gives the evidence for the replication of the original results.
* A `code` directory that contains the **commented** code for the replication.
* A `data` directory that contains any data necessary to run the code.
* A `notebook` directory that may contain notebooks if relevant.
