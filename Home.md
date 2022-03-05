Welcome to the SARSCOV2 wiki!

Introduction

Using Reddit Scarping to preform analysis on SubReddit Groups for post SARS-CoV-2 related symptom language. The concept of this practicum was to web scrape submissions and comments from Reddit by focusing on particular SubReddit groups then identify self reporting positive authors and the date of their self reporting positive. After this we were to collect submissions and comments to look for project sponsor delivered symptom terms.


![image](https://user-images.githubusercontent.com/70731985/156898989-9d3de655-29c2-4a47-86c4-71e82493358a.png)
(Sindhu Seelam, 2021) 

How does cosine similarity work?

Cosine similarity measures the similarity between two vectors of an inner product space. So how does this work for a text string or a document? Cosine similarity is a measure of similarity that can be used to compare documents or, say, give a ranking of documents with respect to a given vectors of query words.

This means that word or series of words are given a known number value. Then the word or series of words are treated like an equation/plot.
(Han, Kamber, & Pei, 2012)

https://www.geeksforgeeks.org/cosine-similarity/ 
![image](https://user-images.githubusercontent.com/70731985/156899139-4446d4e0-54ad-4185-aec6-6a85a15f032f.png)

![image](https://user-images.githubusercontent.com/70731985/156899170-2f3e3f57-50fa-4d0e-b106-15548eb87f53.png)
![image](https://user-images.githubusercontent.com/70731985/156899176-ef61db4e-dc8c-42ce-81db-e37c5218ea12.png)

To visualize this process here are two (2) sentences where one is a self identify phrase and one (1) is a comment in a SubReddit chat. You can see where the words are tokenized and then how a vector is created (universal sentence encoder, USE) so that the sentences can be compared via Cosine. The model that is used requires a multitude of sample sentences to learn from, this is the main driver for using a pretrained model from Tensorflow-hub (tfhub).
Of note – extensive data cleanup is required before the model run.

![image](https://user-images.githubusercontent.com/70731985/156899182-cc55675e-7098-41b6-a24d-8572d0275dfe.png)



