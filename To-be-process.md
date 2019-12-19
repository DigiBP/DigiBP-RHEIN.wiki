[To-be strategic process model](https://github.com/DigiBP/DigiBP-RHEIN/wiki/To-be-process#to-be-strategic-process-model)                
[How to post a new job in Trello](https://github.com/DigiBP/DigiBP-RHEIN/wiki/To-be-process#how-to-post-a-new-job-in-Trello)       
[Application process](https://github.com/DigiBP/DigiBP-RHEIN/wiki/To-be-process#how-to-post-a-new-job-in-Trello)               
[Managing applicants](https://github.com/DigiBP/DigiBP-RHEIN/wiki/To-be-process#managing-applicants)      
[Pre-interview](https://github.com/DigiBP/DigiBP-RHEIN/wiki/To-be-process#pre-interview)                
[Data flow job posting](https://github.com/DigiBP/DigiBP-RHEIN/wiki/To-be-process#data-flow-job-posting)        
[Data flow application process](https://github.com/DigiBP/DigiBP-RHEIN/wiki/To-be-process#data-flow-application-process)          
[Data consolidation](https://github.com/DigiBP/DigiBP-RHEIN/wiki/To-be-process#data-consolidation)            
[Prototype Access](https://github.com/DigiBP/DigiBP-RHEIN/wiki/To-be-process#prototype-access)       


### To-be strategic process model

The aim of the project is to improve the process by applying optimization methods and where deemed useful implementation of automated, digital processes.


![20191106_Business_Process_Model_ToBe](https://user-images.githubusercontent.com/56949532/69168873-b4847180-0af7-11ea-8477-a08704fe8d98.png)

Having analyzed the different process steps, the project team came to the conclusion as mentioned in [As-is process](https://github.com/DigiBP/DigiBP-RHEIN/wiki/As-is-process) to set the focus on digitalizing and automating one specific area of the process. 

<img width="897" alt="Bildschirmfoto 2019-12-18 um 22 30 00" src="https://user-images.githubusercontent.com/56949532/71124905-27ac0100-21e6-11ea-9f30-d4ba8c5241ca.png">

Please consult the Github repository Folder Assignment 2 for the modeling artifact.

### Inception of the process
One day in a department of worXart an employee has retired or quit the job and the position has to be filled with a new employee. Once a job vacancy was identified, the line manager can select the job requirements and skills needed from an already predefined template from a list of possible open positions. These options are found on a tool called Trello.


### How to post a new job in Trello
The premade template can be accessed from the list of open positions (marked by a red square in the picture below). 

<img width="305" alt="Bildschirmfoto 2019-12-19 um 02 05 37" src="https://user-images.githubusercontent.com/56949532/71136142-2093eb80-2204-11ea-86ae-56cbd064f801.png">

Once a new card has been created, the included checklist will take you through the needed steps. The job posting to be attached should be a single A4 page as defined by company CD to be posted to the worXart's social media accounts (not yet implemented). The due date (in our example January 31st, 2020), will define when applications are closed. Once the checklist is completed, the position is available in the job portal until the due date is reached. 
<img width="605" alt="Bildschirmfoto 2019-12-19 um 03 01 54" src="https://user-images.githubusercontent.com/56949532/71138472-f2b2a500-220b-11ea-8986-e09bba01a4d5.png">


### Application process
Since the checklist now is completed, the application is visible in the job portal as depicted below. The applicant has now the chance to apply for the position.
<img width="512" alt="Bildschirmfoto 2019-12-19 um 02 40 19" src="https://user-images.githubusercontent.com/56949532/71137558-eb3dcc80-2208-11ea-9273-6c8fc9443d2c.png">

The applicant is asked some more questions such as which position he is applying for,  
workload expectations, educational degrees, and he is asked to upload his cover letter. 

<img width="510" alt="Bildschirmfoto 2019-12-19 um 02 42 50" src="https://user-images.githubusercontent.com/56949532/71137735-74ed9a00-2209-11ea-9940-3cf3a7358706.png">

In the last step, the applicant is then asked to upload his CV and recommendation letter.

<img width="509" alt="Bildschirmfoto 2019-12-19 um 02 45 43" src="https://user-images.githubusercontent.com/56949532/71137829-b41beb00-2209-11ea-9bf7-273eb551db78.png">


### Managing applicants
When a new application is received, the HR and line managers defined in the job posting will receive a notification by mail.
All information provided by the applicant (job portal and chatbot) will be available in a new dashboard entry under “New Applicants”.
<img width="293" alt="Bildschirmfoto 2019-12-19 um 03 14 11" src="https://user-images.githubusercontent.com/56949532/71139228-e4fe1f00-220d-11ea-833d-2aac838149ec.png">

As an HR manager, you are expected to review the application within 2 weeks after submission and forward it to the line manager by dragging the Trello card to the “HR Screened” section.
<img width="291" alt="Bildschirmfoto 2019-12-19 um 03 14 32" src="https://user-images.githubusercontent.com/56949532/71139325-28588d80-220e-11ea-8221-009b7125db8f.png">

Once HR has screened an applicant, the prospective line manager will receive a notification by mail (not yet implemented). As a line manager, you are expected to review the application within a week after screening by HR.

### Pre-interview
When the applicant logs in to worXart's portal to fill out the application questionnaire, he will also have to chance to communicate with a chatbot. The chatbot serves as a first option, where a pre-interview can take place. The candidate will receive the following questions:

| Parameter| Entity| Question | 
| --- | --- |   --- |         
| `Job` | @Job | What type of job do you want? | 
| `Workload` | @Workload | Are you looking for part-time or full-time employment? | 
| `Education` | @Education| What is your highest level of education?  | 
| `Field of Study`| @FieldOfStudy| What is your field of study?  | 
| `Duration` | @Duration | How many years of experience do you have?  | 
| `Starting Month` | @sys.date | On which date could you start to work?  | 
| `Salary` |  @sys.number | What is your salary expectation?  | 
| `Skills` |  @sys.any | Can you list a skill you've been getting into? | 
| `Motivation` |  @sys.any | Why do you want to work for this organization? | 
| `Weakness` |  @sys.any | What is your most challenging weakness? | 
| `Strength` |  @sys.any | What is your greatest strength?  | 
| `Email` |  @sys.email | Can you provide the e-mail address with which you applied for this position? | 
| `Appointment` |  @sys.date-time | When would you be available for a first interview? | 


<img width="399" alt="Bildschirmfoto 2019-12-19 um 04 47 28" src="https://user-images.githubusercontent.com/56949532/71143395-b5a1df00-221a-11ea-9e92-720356e95b9e.png">

The above image shows the web interface of worXart's chatbot created on dialog flow, which will be as a next step integrated with the company's own website.

### Data flow job posting
<img width="781" alt="Bildschirmfoto 2019-12-19 um 03 24 59" src="https://user-images.githubusercontent.com/56949532/71139692-3064fd00-220f-11ea-9b29-2c5dfdc8153f.png">

- Integromat watches the “Job Posting” list for new job postings (11)        
- When a new job posting comes in, the submitted information is stored in the job database (12/13)     
- A script running within the job posting database updates the list of active job postings in the candidate portal (gForm) to exclude jobs where the application deadline has passed.             
- In a future version, the edited job posting (single page pdf) can be posted on social media accounts (output node of 13).  

### Data flow application process

<img width="441" alt="Bildschirmfoto 2019-12-19 um 03 28 52" src="https://user-images.githubusercontent.com/56949532/71139864-c4cf5f80-220f-11ea-9dca-e06bd5a0a01a.png"> 
 
- An applicant logs in to our portal (gForm) and fills out the application questionnaire, assisted by a chatbot(4/3).        
- The questionnaire includes upload prompts for the cover letter, cv and work reference.    
- All this information is stored in the database (gDrive).   

### Data consolidation

<img width="781" alt="Bildschirmfoto 2019-12-19 um 03 33 28" src="https://user-images.githubusercontent.com/56949532/71140067-6eaeec00-2210-11ea-89d3-a2e253f4a85c.png">

- Integromat watches the “Applicant” list for new entries (5)       
- A confirmation mail is sent to the applicant (16)      
- A new list entry for the applicant is created in Trello, including links to uploaded documents
(6)  

<img width="779" alt="Bildschirmfoto 2019-12-19 um 03 33 40" src="https://user-images.githubusercontent.com/56949532/71140200-d82efa80-2210-11ea-9f84-30d8f1143d8a.png">

- Integromat also notifies the HR manager of the new applicant (9)
- The applicant ID (mail address) is used to extract the chat logs (20) and attach them to the
applicant dossier in Trello (21)
 
         

### Prototype Access
For the current instance prototype, the following account information is provided:

- Application: Trello (trello.com)
- Application: Integromat (integromat.com)
- Application: Dialogflow (dialogflow.com)
- Application: Kommunicate (kommunicate.io)
- Application: Google Drive (drive.google.com)
- Account Name: digibprhein.gmail.com
- Password: 3ffing-password

All depending services/repositories can be accessed through the admin panel in Trello (purple band).

The prototype handbook is available [here](https://drive.google.com/file/d/1VGEypaoeDbE1ic0juV6k3Z_wnwJA9Bev/view?usp=sharing).

The automation overview is available [here](https://drive.google.com/file/d/1mQCaT5xv__uBswRsziFh3iNZvmjMQLQV/view?usp=sharing).