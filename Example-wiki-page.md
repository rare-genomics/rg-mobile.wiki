Bea, 
I don't have any invite for that meeting on 02/28. Only for 02/27 (Monday) with PMO team at 9 PM. 

About send the model to David, it is a great idea. I think we can send the currently model, once it represent the most data we will work on. 

Thiago, 
I updated our model, as below. The others information we have on Medical_Records table. 
 


Best, 




On Tue, Feb 21, 2017 at 5:45 PM, Beatriz Jones <beatriz.jones@raregenomics.org> wrote:
Thank you Diane,

The objective of next meeting about Data privacy on the 2/28, is for us ( MApp Data core team ): 

1) Present all the data we are going to collect from the App. ( in phase I and future versions ) i.e DB Design Physical Layer. 

@Eric and @Vidhan we need your contribution, to make sure we have the ERD ready for the 2/27. ( 1 day for final review ) 

2) identify if possible previous to the 2/28 meeting, which one is susceptible for being storage on a separate server with higher security measurements. ( If this is ready on the 2/27 - I can add the color coded denomination. 

I would suggest to send 1) to David before and let him analyse what would be considered critical data to be protected.

He has expertise on HIPAA patient privacy compliance, and can help us to determine which protocol should we follow and the security requirements our DB server should comply with.

Thank you all 

Beatriz 



On Tue, Feb 21, 2017 at 15:50 Diane Oliveira <diane.oliveira@raregenomics.org> wrote:
Hey guys, 

Here is the model after our meeting today.  

@Vidhan and @Eric, your inputs is very important, please feel free to share with us your ideas, missing fields, etc ! 

Some points: 
- I assumed that the alarm function for medication (Group C) will be stored in the client-end (according slack conversation). @Thiago, could you send me the model for it? I will draw it, just to keep our documentation updated. 

- There are some features that we need to go deep as emails/social network (Group B and D, device and agenda (GROUP C). I didn't have enough time to do it. Not sure if I can make it till next meeting 02/27. Should someone assume it?  

-  Color coded identifiable variables, which are susceptible for the highest privacy and security protocols: Can we do it after next Monday meeting? When we get clearly which fields should be protected? 

Attached is the design in pdf format.

Cheers, 

Diane Oliveira, PMP
Agile Project Manager - MApp Project 
Rare Genomics Institute
diane.oliveira@raregenomics.org
+1 202.340.2008

www.raregenomics.org
www.rareshare.org
RG Twitter
RG Facebook
RG LinkedIn


On Mon, Feb 20, 2017 at 9:23 PM, Beatriz Jones <beatriz.jones@raregenomics.org> wrote:
Thank you Diane, it looks great.

Some additional info:

1. Condition.

There are 7.000 rare genetic conditions categorized. Every now and then a researcher idebtify a new rare genetic condition that was not known till this moment. 

We will need a pull down menu, so the Patient select from there.

Some of the patients are not diagnosed, and they might not know which condition they  might have.

An additional empty text field "other" should be added - in case the Patient need to add a new name which was not existent.

2. please change the variable " pronostic " for Diagnosis. 

3. Please add " prescribed by " so they can add the name of the doctor who gave the prescription.

We need to clearly color coded identifiable variables, which are susceptible for the highest privacy and security protocols.

Best,

Beatriz


On Mon, Feb 20, 2017 at 16:27 Diane Oliveira <diane.oliveira@raregenomics.org> wrote:
Hey everyone, 

Hope you guys had a great weekend! 

I finished my part on the database (Group A) and advanced in others parts, but not finished. 
I didn't add the foreign key yet, because I want to check if it is necessary or not. I'm waiting for Ajish reply. 

@Thiago and @James, I need you check if this model match with you are thinking about our back-end. I would like to have a meeting to talk in detail about this model. 

https://www.lucidchart.com/documents/edit/2c00570b-e6aa-41bd-bf82-b082d171dd75

Username: Beatriz.Sanz@iese.net
Password: Rare1234

Can we have a meeting tomorrow about 12 PM ET? 

Best, 



On Fri, Feb 17, 2017 at 4:17 PM, Diane Oliveira <diane.oliveira@raregenomics.org> wrote:
Guys, 

I started to play around with Lucidchart. It is very simple and easy. 

https://www.lucidchart.com/documents#docs?folder_id=home&browser=icon&sort=saved-desc

Some considerations: 
- This version has limitation... We can create 3 documents and it controls the complexity model. 
Right now I'm in 37 of 60. I think maybe it isn't a problem. Lets keep eyes on it. 

About the model: I need to go deep in each entities add fields and add others entities. 
I didn't add the foreign key yet, because I want to check if it is necessary or not. I will talk to Ajish about it. 

If I crossed the tables in the Groups C, D... please forgive me. I got involved with it. I really enjoy doing it. Remembered me some years ago :) 

Feel free to add fields and make comments/suggestion. I only ask you don't change the relationship between them. If you don't agree, lets talk about. I do have questions about some of the relationship. I just want to see the whole pictures before start questioning. 

Best,  


On Thu, Feb 9, 2017 at 3:45 PM, Diane Oliveira <diane.oliveira@raregenomics.org> wrote:
Eric, 

Thank you so much for trying to come up with a better graph for us. We really appreciate it. 
Avoiding your double effort doing the same design in different tools, I would suggest you do the work only in Visio. As our database probably will be Postgres and we wont take advantages in the MySQL' script. 

Let me know about your free time on Saturday afternoon. 

Best, 

On Wed, Feb 8, 2017 at 8:45 PM, Frederick Zoreta <frederick.zoreta@raregenomics.org> wrote:
Hello Diane and Beatriz,


 I have attached a very basic Powerpoint version of the tables/entities. I purposefully did not include the specific relationships/ connections among them yet so that anyone can suggest / edit the specific relationships. 

@Diane, I have tried a lot of times to "print" the ERD from my MySQL workbench and it seems to always give the same size and version of what I have given to you all. I woudl try to do the exact ERD with complete relationships using MS Visio by Friday. 


Also, I would update you by tomorrow night if I can make it for 3pm on Saturday. My schedule is a bit shaky for the afternoons this week end.

Have a nice day.



-- 
Frederick Zoreta 

UX Designer for MApp-UX Team 
 Rare Genomics Institute