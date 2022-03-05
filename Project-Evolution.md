Initiation

The initial workflow for this process was as follows.

Start scraping back to 12/12/2019 to the beginning of the first reported COVID-19 Cases.
Identify self reporting Authors of submissions and comments. The assumptions here was that we trust the Author to self report properly.
Identify the first datetime stamp of a positive Author then scrape 12 month prior to that datetime stamp.
Identify all submissions and comments that contain provided symptom keywords.
Develop a timeline from self reporting to each symptom keyword.

![image](https://user-images.githubusercontent.com/70731985/156899227-b36a9637-c84f-4bef-8dbe-f72554bbb9e5.png)

Obstacles

The biggest obstacle for this project was hardware, my laptop is woefully under powered at 4 GB of RAM. On 02/22/22 I built a GCP environment with 8 vCPUs, 30 GB RAM with Vertex AI to help speed processing time.

Processing times for NLI appear to be long even when utilizing a more robust machine, current runtimes are 8-14 hours. The GCP dropped processing time from 24-30 hours.

Personal lack of exposure to NLP methodology, project design anf techniques.

Complexity of developing a model that is trained to met a specific need with limited data and time.

Change of project scope at 4 weeks cost some development.

On 02/25/22 (last Friday) PushShiftAPI went down, currently returning 521 error of web server is down.  

Adjustment

Due to processing times I had to only limit to comments for this portion, if there is a determination to continue, I will rerun the collection code to get submissions and comments.

I am delivering validated authors and comments that contain symptom keywords.

Swapped to a pretrained model.

I am on hold for any future runs of PushShift API until it is working again. This is the issue with using an API.


