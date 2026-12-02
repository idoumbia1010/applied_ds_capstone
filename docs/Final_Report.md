# How Has Collaboration in Scientific Research Changed Across arXiv Fields Over Time?

## Abstract

This project investigates how scientific collaboration has changed across arXiv fields over time. Are researchers collaborating with people from different research areas more than they used to? We will look at whether research teams are becoming larger and whether researchers are increasingly working with people from different research areas. Using author information, paper categories, titles, abstracts, and document embeddings. We look at three sub questions: How has collaboration in scientific research changed across arXiv fields over time? Has the average size of research teams changed over time across different arXiv fields? Are researchers increasingly collaborating with authors whose research interests are different from their own? We use Sentence-BERT (SBERT) text embeddings to help answer those questions. The results show that in 2025, papers have the average(mean) of 7.13 authors and the median of 3, which means at least half of the papers had 3 authors or fewer. Among papers with similar backgrounds authors, in 2011, 12.62% had at least two authors who had previously worked in different fields with no overlap and it went up to 16.08% by 2025.

## 1. Introduction


Our main question is How has collaboration in scientific research changed across arXiv fields over time? With three subquestions:
1. Has the average size of research teams changed over time across different arXiv fields?
2. Has the amount of cross-field research increased over time?
3. Are researchers increasingly collaborating with authors whose previous research fields differ from their own?

These questions help us understand how researchers work together and work across fields. We want to know if research teams are getting bigger and if more researchers from different fields are working together by using the arXiv dataset to count authors for each paper, find papers listed in more than one field, and see which fields authors worked in before. We then use SBERT to compare and group papers by topic. On average, teams got bigger in several fields. Whether work across fields became more common depends on what we count and which years we compare.

## 2. Background

- The arXiv dataset we use includes the paper’s ID, title, abstract, authors, submission date, and subject categories. The author list tells us who worked on a paper, but it does not show how much each person contributed.
- We group categories by the text before a dot ex: cs.AI and cs.LG to just cs. Otherwise, they stay the same.
- We measure collaboration with the following subquestions:
1. How many authors are listed on the paper? (team size)
2. Is the paper listed in more than one field group? (paper categories)
3. Does the paper have at least two authors whose earlier papers we can find and whose past field groups have no overlap? (past work.)
- We use SBERT to convert text into numerical vectors (embeddings) then combine a paper’s title and abstract to represent its content, then find cosine similarity scores. The higher similarity,the more similar the topics.

## 3. Methods


## 4. Results



## 5. Discussion


## 6. Conclusions



## Statement on AI Usage

- We use ChatGPT to help with the coding and explain parts of the analysis. 
- AI helped express technical ideas into an easier to understand language. It helped on how I should implement SBERT to my codes. AI helps writing out ideas to codes in shorter period of time. It helps debuging the code, and find where to implement. Without the AI, this project might take more than a semester to complete.
- Ethical concerns might be that it can make mistakes or overstate findings. That's why our group need to double check before submitting.


