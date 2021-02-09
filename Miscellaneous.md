# Table of Content
- [Bleu Score](#blue-score)
  * [Understand how the BLEU score works](#Understand-how-the-BLEU-score-works)
  * [Conclusion](#conclusion)

## Bleu Score 
One of the challenges of machine translation is that given a French :fr: sentence, there could be multiple English (:uk: :us:) translations that are equally good translation of that French :fr: sentence. 

So how do you evaluate a machine translation system if there're multiply equally good answers unlike image recognition where there is 1️⃣ right answer to measure the accuracy where as if you've multiple answers, how do you measure accuracy?

The way this is done conventionally is that there is some called the **BLEU (bilingual evaluation understudy) SCORE** is a **string-matching algorithm** for evaluating the quality of text which has been machine-translated from one natural language to another.. 

### Understand how the BLEU score works
> Let's understand few terms: 
> - **Reference** translation is Human translation (HT/RT)
> - **Candidate** translation is Machine translation (MT) 

Let's saying you're given a French sentence: 

**French**: Le chat est sur le tapis

And you're given a _**Reference**_; a human generated translated version of this French sentence: 

- **Reference 1 (Human 1 translated version)**: The cat is on the mat. 
- **Reference 2 (Human 2 translated version)**: There is a cat on the mat. 

They're both perfectly fine human translations of the French sentence.  

Now what the **BLEU** score does is given a machine generated translation, it computes a score to measure how good is that machine translation.

![blue score](https://github.com/barialim/architecture/blob/master/bue-score-chart.jpg) 

![blue score diagram](https://github.com/barialim/architecture/blob/master/blue-score-diagram.png)

### Conclusion:
BLEU algorithm measures the closeness of the machine translation to human reference translation taking translation length, word choice, and word order into consideration. It is used for machine translation, abstractive text summarization, image captioning and speech recognition