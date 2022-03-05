Acquire Comments

The first step of the process is to utilize PushShift API to scrape all entries against known SubReddit groups. 

https://psaw.readthedocs.io/en/latest/ this API allows the us to research all public data and if registered to a SubReddit group that group also.

Of note, this code can be used for submissions as well as comments. Please see commented out call.

SubReddit Groups:
1. IsItBecauseOfCovid
2. CoronaPositive
3. COVIDSupportGroup
4. Covidhealthcare
5. COVID19_support
6. COVID19positive

Code Example:
![image](https://user-images.githubusercontent.com/70731985/156899303-3bbba797-0843-4ac3-8a88-42fddaba0fb8.png)

Author Validation

The process of validating the Authors is one that employees Cosine Similarity via sklearn. Before the process is run we clean and sanitize the data to make accuracy better. Self identifying phrases like “I have Covid” are used to self identify.

This is an area for discussion though as there is room for improvement here based on SubReddit groups, phrase for identification used and 
cosine result to show Positive (currently >= 0.08).

![image](https://user-images.githubusercontent.com/70731985/156899333-e2ffc367-a00c-4acd-8b5a-25d6af867b42.png)

Symptom Validation

Symptom terms are used in the same way as the self identifying phrases to recognize possible similarities.

Again, this is an area for discussion though as there is room for improvement here based on SubReddit groups, phrase for 
identification used and cosine result to show Positive (currently >= 0.08).

![image](https://user-images.githubusercontent.com/70731985/156899349-c2b463b2-84ab-4aae-b304-a45c50e88c3c.png)




