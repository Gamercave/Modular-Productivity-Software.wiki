## June 2023
1 diary To populate Here - needs anonymising
## July 2023
### 23-07-06
The meeting started with an affirmation of recording being a good choice as well as noting that the recording default disappears over 30 days. The fact no meetings with project supervisor are in person necessarily is a good contributor to this arrangement.

We then moved onto language choice with the end result being that we both agree my decision on Java is a good one, although swift has its advantages, mostly making device interoperability much easier and a multitude of apples api's being potentially useful the fact of testing came to be key and as i do not have a high enough quantity of apple devices to truly tell what the UX will be this is ultimately what ruled in Java favour, with its other benefits mostly coming to prior experience.

We then moved onto discussion of what an MVP looks like, this was already clearly stated in an email I had sent to my Tutor as the following: 'a text editor which is modular in UI layout and ***accessible*** in some way.'. with accessible being the focus as it is not a clearly defined term in a scientific sense, instead is the result of social sciences. this gave the clear path of research to go down. this convocation then went down the route of defining 'accessible' and what that term means. With a clear decision that a major component, a 1000 words or more, should be defining what accessible means as the point for success criteria. 

Research was clearly the next path to go down, there were multiple avenues I wanted to go down in order to define 'accessible'. This mainly focussed around forming groups of individuals with accessibility needs to act as a quasi client. My Tutor pointed out how important secondary sources to back up my data is and therefore talked through the research process. via using Google Scholar and iteratively revising search term whilst keeping documentation of search terms, which will be noted in [[Google Scholar Search Terms and results|this document]], I can essentially gather a big list of papers and then read the most relevant ones. which helps support my claims and will give context to what i am saying for any 2nd marker.


we then dealt with ethics applications which is essentially going to be long and drawn out revisions to try and get it to a point where it will be accepted but there shouldn't be too much of an issue as long as risks such as power dynamics are considered, it should also be speedy if I'm able to apply on the first day of term as many others will only just be looking at ethics applications if looking at all. However, this process does need to be started sooner rather than later as UX testing will also be a major point and will cover the majority of my testing.

**upon discussing this whole point we said how hard accessibility will be to define and the fact that 1000 words is rather efficient to define accessibility which again made me point out modularity as a key part of the application, it diversifies the bases it covers. and this is key and My Tutor said ensure to make a note of this**

ultimately when defining accessibility i want someone who both agrees and disagrees with my perspective and end up somewhere in the middle or turn around and say its more complex than what they are letting on

the choice of GITHUB cant be questioned there arnt really any alternatives on the point of marks i should get marks for producing the wiki in both the professionalism and the deliverable section due to how key it is. 
we also discussed the downside of this being a bcs as if it were a masters my research could be much more extensive.

we also discussed writing tests first therefore [[Intro To Test Driven Development]] needs to be reviewed and requirements need to be developed 

recommendation of InteliJ was also given as an IDE
### 23-09-18
#### Plan
The plan for today is to do a large amount of fyp work including:
 - drafting and refining a definition of accessibility through reading research papers
 - Creating a module page for FYP -  one of my blackboard esc local obsidian pages
 -  having a thorough read through of the FYP blackboard page and populating the obsidian page \ calendar with anything I need to 
#### Problem Faced
So i ran into an issue whilst reading through ethics guidelines of ethics where it explicitly states 
**We are not approving any undergraduate projects which involve any of the following**:
- vulnerable groups – individuals with physical disabilities, mental health disabilities/ill health, individuals with learning difficulties, prisoners/detained persons, people over 65 years of age, and/or pregnant women;

My tutor is currently dealing with this and has told me to continue, and we may have to revise the plan somewhat, this may help in the long run as it lets me focus on modularity and open source ness rather than disability. This will probably somewhat alter my definition of accessibility to focus less on disability and more on usability.
#### Rudimentary Accessibility Draft
##### First Draft of accessibility Definition 
Accessibility refers to someone's ability to use a piece of software or other utility without being hindered by any disability or distinct lack of usability awareness from the software developer 

##### 2nd draft
Accessibility is providing usability for a user with a need usually related to disability however it also usually helps the non disabled community 
### 23-09-21
So i started a look into how to make a basic text editor in java and it basically just isn't an issue to make the text editor so the difficulty is going to come from laying it out and adding modules 

#### Issue i have noticed
Spell check will be a pain in the ass - do I add curse words, do i include international languages, adding to dictionary vs ignore - usually i find this experience to be difficult why ? 
#### Issues / Possible features
- Feature Request - code Editor - syntax highlighting use of MD? 
- MD vs Plain text consideration for making things like lists and bold text might be easier ? but basically depends on how MD rendering works
- Plain text argument obsidian uses could also be good here from a maintenance standpoint 
- Security? What information is stored within a note taking app / file should it be encrypted - business / personal data

### Tutor Meeting Email sent on 23-09-26

I thought id send my ideas for Friday's meeting to allow you to prepare if you so wish, however half an hour may not be enough to comprehensively cover everything below if you feel like we need to extend or reschedule that should be fine for me. 

Secondly I'm going to format this email as bullet pointed and new line per new point just to make it easier for myself to read, I hope it's helpful for you too.

I also was hoping that Friday's meeting could be in person - just allows for a bit more flow in collaboration rather than having to worry about sharing screens - and i should be on campus anyway

This email has been redrafted a few times, so apologies for grammatical mistakes and repeats if there are any, as It's also been used to planning and organisation exercise.

#### Some Good News

(2 HCI MODULES) have allowed the people on the waiting list onto the module therefore that content should help a lot with my FYP

#### Important Things
This is mostly listed in order of importance, however all of which are what i consider to be fairly urgent issues

#### Ethics Approval

As you're aware the aim was to be applying for an ethics application in the first week however due to the issues we've run into I dare say that is no longer possible as I now need to rethink my research methodology. the urgency on this is the speed at which i probably need to apply ideally i want to have a definitive plan of what i'm applying for by the end of the meeting as a number one concern. 

From what I am gathering from your email, the university's concern is the targeting of individuals with disabilities for research due to potential damage, my question then is the following:

If I were to restructure the research approach to be one of a general survey of many people, (relative to the amount of time I have) and then form a focus group of people with specific issues in the productivity and word processing space, from that survey and do not focus on any disability they may have but instead their issues with word processing and productivity software this would be fine ?

This is a thought I had as i sort of jumped the gun assuming it's the disabled community with these issues, but there are probably more issues in the wider user-base.

I gather this would have to be really well documented on the selection of focus group participants, but in all the approach should be fine unless i'm explicitly required to ensure participants do not fall into the groups that are not allowed 

#### Project Definition forum

The form is going to require me to develop a list of rudimentary requirements from my understanding right now and present that as my objectives, these currently exist as:
- Produce a productivity suite within a single application
- an incredibly high degree of customisability 
- ensure that the UI is simple and accessible 
- produce open source documentation to allow people to produce their own modules to increase accessibility and usability. 
These will obviously break down into some rather detailed goals, im un sure as to how much detail is going to be expected here.

A worry i have is the phrasing of the deliverable as a productivity suite when MVP is a word processor, and I dare say this is going to be a tough goal given the others are so theoretically dense. 

Project originality to me is the fact that its not new its just not been done right, the originality comes from building it to be accessible and taking into account all the things we have learned in the past 30 years rather than being concerned with backwards compatibility - sort of take the apple approach, i think this topic on its own can be a long form discussion in the actual report and im unsure of how to write it for a definition form

in terms of a timetable i have decided to use an iterative approach with 
- phase 1 being producing a text editor with space for modules 
- phase 2 being producing some modules and the editable functionality 
- phase 3 being a repeating phase of adding functionality
Phase 3 will essentially be a pre deployment maintenance phase to act as a proof for the maintenance plan and also allows me to work on the plan - part of this will be producing the rest of productivity suite modules 

with the report and research being done continuously throughout i want to run this as a development department where i am doing every job including design ect so at no one point will it really ever be considered done

#### Research discussion
I am struggling to find recent relevant papers most recent papers focus on E learning and therefore are only relevant in small parts, the papers i'm finding to be the most cited and relevant appear to be from the late 90s where physical access needed were considered without considering learning disabilities heavily if at all.

A bit of good news is that all the papers i have read basically conclude that any accessibility help is good for everyone as many tools we use day to day were originally created to help disabled individuals this may help me switch angles to focus less on disabled people and into general usability - and makes me think this may also be the better approach 


#### Autoethnography Discussion research then populate this 

#### Less Urgent stuff
##### Java Accessibility turns out to have been the correct choice 
Upon researching i discovered a rather large paper by sun micro systems which discusses how good Java has been in the accessibility space and have produced a module the documentation i have listed below in case you're interested 

https://docs.oracle.com/en/java/javase/20/access/java-accessibility-overview.html#GUID-17F9FD40-E191-41CE-BCF9-D956F1EF5111

##### Multiple courses, one application
I'm fairly certain this will be a no however i thought it was worth raising. The short of it is can I submit a Java application built for CS3MD for CS3FYP / use work from either to help the other if the brief for CS3MD fits, I'm fairly sure the university considers this self plagiarism but i'm sure you have the knowledge to give this a quick answer rather than me chasing it.

#####  CS3SPM Ideas
Within the first lecture there were a number of ideas.  a large focus was placed on awareness and review. This has made me decide to produce a monthly review of progress on the software to be used as pointers for the report or just to be self-aware. taking place after the last Friday meeting of each month - so this meeting will be one of them and i dare say the length of this email and our former emails has done a lot of that for me. 

##### Review Diary work
I'd appreciate you taking a look at the current diary-ing work for this project and giving any tips you have to make them more useful 

##### Some feature requests / considerations i would like your input on
 - Feature Request - code Editor - syntax highlighting  
- Plain text argument - (paragraph at the bottom to not interrupt the flow of this list )
- Security? What information is stored within a note taking app / file should it be encrypted - business / personal data 
- implementing spell check in such a way where it is customisable and also language supportive ?

So plain text is ideal to reduce maintenance issues as if the application becomes untenable to maintain users do not loose information / data merely have to migrate it, which given the depth of information users may store in the application this is probably a really important consideration to have, however when it comes to implementing other productivity suite options i think this may cause problems which is were the use of mark down may peak my interest as mark down could be used to render the same plain text as different things contextually but all you're ever looking at is a plain text document, which would allow for a very easy embedding of content within documents, however it also makes the accessibility angle harder  

### 23-09-29 Tutor Meeting Notes
In order of Email sent

Modules are brilliant that im on they do a lot of the educational work for me.

#### Ethics Aproval
The method described in The email sent for the 23-09-29 meeting works well and if anything may be better than  auto-ethnography as it enables a wider range of people, however auto-ethnography would leader to a wider depth of knowledge into why the issue is needed. I'm undecided on which method to take, auto-ethnography seems promising from a workload balance as the head of ethics has stated no ethics application would be needed. On top of this with the aim of ultimate customisability individual input 'Shouldn't' matter[1], However the proof of market space for the 'product' would also be invaluable i believe doing some sort of market testing would also be key on top of research to prove the products relevancy, although development for an individual – in this case myself - is not invalid it definitively goes against the ethos of the project.

#### Project Definition form
The only issue that was present here is describing time table due to development methodology, it is fundamentally an agile approach and has to remain so, therefore writing deadlines will be difficult as the project is not only likely to but should evolve, Therefore describing the development methodology in some depth here with some loose deadlines should suffice. In terms of requirements they are rather fundamental and will need to evolve as the idea becomes more concrete. in terms of scope the modularity and word processing is more than enough scope and phrasing it as a productivity suite / system is more suitable as the main crux of the project is producing the system and not any particular module. 

#### Research
The hunt for relevant papers has been difficult and if anything this serves me well as it clearly outlines a gap in the 'Market'. My tutor is going to take a look for some papers and ensure that this is the case and that i'm not just missing them.
#### Java Accessibility
looks useful however further reading into needed no concrete information yet.

#### Multiple Modules one application
Not addressed in meeting however was addressed by relevant module tutor in her lecture this is not feasible and would be penalised 

#### Project Management Ideas
This section on its own is a whole lot of work that needs to be written, this document is part of that however management process needs to be incredibly well documented due to the style of the project therefore it is my intent to start a GIT page in the next week containing a number of living documents including management ethos and requirements. This allows for a change log and for it to be reviewed later on by staff[2]

#### Code Editor
on its own this was considered complex however upon mentioning the fact it works for me to be able to test the product via use it became more appealing and its merits were seen, this is a firm on the fence aspect however i believe this comes down to me actively using the product rather than it having a code editor and other methods could be used to achieve this, eg writing the report – as long as back-ups are incredibly well-kept – this probably means spamming my tutors email.

#### Plain Text Argument
Maintainability is key, this is a piece of software on which people may become dependant and therefore decides that the output should for all intents and purposes be plain text[3]

#### Security
This is a large spanning issue which includes work load issues as well as security liability and user best practices and the user not always doing that, this is an issue i am firmly entrenched in the fact some approach has to be taken however im not sure what approach should be[4]

#### Spell check
Agreed that it is almost univesally done poorly and a better job could be done and should definitely be on the road map some where 


[1]: this is a dangerous thought process, there is every possibility that i take this approach and then in usability evaluation someone un earths some massive customisability option that i have just missed.
[2]: I have yet to decide if this should be a separate repository from the project itself as the development process is intrinsic to the product itself however ultimately serves the purpose of university course work
[3]: this is counteracted a bit by security however im sure a method can be found.
[4]: this could be discussed with another member of unviersity staff more familiar with security measures 