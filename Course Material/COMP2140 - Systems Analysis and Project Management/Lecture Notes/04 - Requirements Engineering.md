A system requirement is a characteristic or feature that must be included in an information system to satisfy business requirements and be acceptable to users. System requirements serve as benchmarks to measure the overall acceptability of the finished system. Poor requirements engineering is a leading cause of failed projects.

Requirements engineering is composed of three main activities:

- Gathering requirements: understanding the problem
- Representing requirements: describing the problem
- Validating and verifying requirements: agreeing upon the problem

There are 4 types of requirements: Functional requirements describe system behaviour (what the system does). Non-functional requirements describe system qualities and constraints (how well the system does it). Requirements definitions communicate with users, while requirements specifications communicate with engineers.

- **Requirements definitions** (User Requirements):
    - Describe the system from the user's perspective.
    - Focus on what users need the system to do, not how it will be built.
    - Written in business-oriented language that users, managers, and stakeholders can understand.
    - Used to confirm that the system will meet organizational and user needs.
    - Often serve as the basis for discussions between users and developers.
    - Examples:
        - The system shall allow customers to place orders online.
        - Employees shall be able to view their schedules through a web portal.
        - Sales representatives shall receive daily reminders of upcoming customer follow-ups.
- **Requirements specifications** (System Requirements):
    - Describe the system from the engineering or technical perspective.
    - Provide detailed instructions for designers, developers, and testers.
    - Explain how the requirement will be implemented, measured, or verified.
    - More precise and detailed than requirements definitions.
    - Used as a blueprint for building and testing the system.
    - Examples:
        - User authentication shall use multi-factor authentication (MFA).
        - Customer data shall be stored in a relational database and backed up every 24 hours.
        - The system shall encrypt all transmitted data using industry-standard encryption protocols.
- **Functional requirements**:
    - Define the services, features, and behaviours the system must provide.
    - Describe what the system does in response to inputs or events.
    - Specify business processes, calculations, data processing, reporting, and user interactions.
    - Directly support users' tasks and organizational objectives.
    - Usually expressed as actions the system must perform.
    - Examples:
        - The system shall generate monthly sales reports.
        - The inventory system shall update stock levels after each sale.
        - The application shall allow users to search for products by name or category.
        - The system shall send email notifications when an order is shipped.
- **Non-functional requirement** (quality attributes):
    - Define the constraints and quality characteristics of the system.
    - Describe how well the system must perform rather than what it does.
    - Often relate to performance, reliability, usability, security, availability, maintainability, and portability.
    - Can be critical to system success even when all functional requirements are met.
    - Frequently involve measurable targets or standards.
    - Examples:
        - System response time shall not exceed 4 seconds.
        - The system shall support 25 concurrent users.
        - The application shall be available 24 hours a day, 7 days a week.
        - The system shall operate on both Windows and macOS platforms.
        - All customer data shall be protected from unauthorized access.

Three of the most important requirements challenges are:

- Imprecision: due to the use of natural language.
    - Natural language is expressive, but it is prone to misinterpretation.
- Agreement: getting everyone to agree on the exact meaning of the requirements statements.
    - Upon completion of the system, both the systems analyst and the client can agree on whether or not a specific requirement has been met.
    - A requirement is consistent if there are no conflicts or contradictions in the description of the system facilities.
- Creep: due to social and organizational factors that influence system requirements
    - Particularly challenging for projects that follow a traditional waterfall model of the SDLC.
    - Agile methods explicitly address changing requirements as part of the project’s management structure.

Other supplementary factors that affect the requirements and must be considered:

- Scalability: System’s ability to handle increased business volume and transactions in the future.
    - Forecasting and planning for future volume for all outputs, inputs, and processes.
- Security: A functional requirement and essential consideration for all systems development.
    - Security as a system requirement may conflict with other user requirements, such as ease of access and convenience.
- Total cost of ownership (TCO): Considering indirect costs of an information system.
    - Indirect costs examples: user support, downtime, productivity losses, maintenance, migration (from old systems or to new systems in the future, such as vendor lock-in).
    - Indirect costs are not always apparent.

# Team-Based Techniques

The IT department’s goal is to deliver the best possible information system, at the lowest possible cost, in the shortest possible time. Greater user involvement usually results in better communication, faster development times, and more satisfied users.

The traditional model for systems development was an IT department that used structured analysis and consulted users only when their input or approval was needed. Currently, IT managers invite system users to participate actively in various development tasks, while IT staff still retain the central role. The following are examples of team-based approaches:

## Joint application development (JAD)

Users are involved in requirements determination.

- JAD typically focuses only on fact-finding and requirements determination (the end product of JAD is a requirements model)
- A task force of users, managers, and IT professionals works together to gather information, discuss business needs, and define the new system requirements.
- It is not linked to a specific development methodology, so systems developers use JAD whenever group input and interaction are desired.
- The JAD team usually meets over a period of days or weeks to analyze the existing system, obtain user input and expectations, and document user requirements for the new system.
- A JAD group usually has a project leader, who needs strong interpersonal and organizational skills, and one or more members who document and record the results and decisions.
- Participants and roles are: A designated JAD project leader, top managers, managers, users, system analyst, IT staff, and recorder (to document results, work with system analyst to create models and develop CASE tool documentation)
- JAD Advantages:
    - Users are more likely to feel a sense of ownership in the results and support for the new system.
    - JAD can result in a more accurate statement of system requirements, a better understanding of common goals, and a stronger commitment to the success of the new system.
- JAD Disadvantages:
    - JAD is more expensive and can be cumbersome if the group is too large relative to the size of the project.

## Rapid application development (RAD)

Users are involved every step of the way.

- Resembles a condensed version of the entire SDLC (the end product of RAD is the new information system).
    - RAD methodology is a four-phase life cycle that parallels the traditional SDLC phases.
- RAD relies heavily on prototyping and user involvement.
    - The RAD process allows users to examine a working model (prototypes) as early as possible, determine if it meets their needs, and suggest necessary changes.
        - Prototypes are modified based on user input until the system development is completed.
        - The main objective of all RAD approaches is to cut development time and expense by involving users in every phase of systems development, to limit the cost of changes that typically occur in a long, drawn-out development schedule.
        - The project team uses CASE tools to build the prototypes and create a continuous stream of documentation.
- RAD Phases and Activities:
    - Requirements planning:
        - Combines elements of the systems planning and systems analysis phases of the SDLC.
        - The requirements planning phase ends when the team agrees on the key issues and obtains management authorization to continue.
    - User design:
        - Users interact with systems analysts and develop models and prototypes that represent all system processes, outputs, and inputs.
        - User design is a continuous, interactive process that allows users to understand, modify, and eventually approve a working model of the system that meets their needs.
    - Construction:
        - Focuses on program and application development tasks similar to the SDLC; however, in RAD, users continue to participate and can still suggest changes or improvements as actual screens or reports are developed.
    - Cutover:
        - Resembles the final tasks in the SDLC implementation phase, including data conversion, testing, changeover to the new system, and user training
- RAD Advantages:
    - Systems can be developed more quickly with significant cost savings.
- RAD Disadvantages:
    - RAD stresses the mechanics of the systems themselves and does not emphasize the company’s strategic business needs.
        - The risk is that a system might work well in the short term, but the corporate and long-term objectives for the system might not be met.
    - The accelerated time cycle might allow less time to develop quality, consistency, and design standards.

## Agile Methods

Attempt to develop a system incrementally by building a series of prototypes and constantly adjusting them to user requirements. As the agile process continues, developers revise, extend, and merge earlier versions into the final product.

- The agile strategy: simple, rapid, flexible, and user-oriented.
- An agile approach emphasizes continuous feedback, and each incremental step is affected by what was learned in the prior steps.
- Agile developers prefer not to use CASE tools; instead, they rely on whiteboard displays and arrangements of movable sticky notes.
- **Scrum** is an agile approach.
    - Comes from the rugby term, where team members lunge at each other to achieve their objectives.
    - Agile team members play specific roles, including colourful designations such as pigs or chickens.
    - Roles are based on the old joke about the pig and chicken who discuss a restaurant where ham and eggs are served. The pig declines because that role would require a total commitment, while for the chicken, it would only be a contribution of eggs.
    - The pigs include the product owner, the facilitator, and the development team.
    - The chickens include users, other stakeholders, and managers.
    - Scrum sessions have specific guidelines that emphasize time blocks, interaction, and team-based activities that result in deliverable software.
    - An agile team uses a series of scrums to pause the action and allow the players to reset the game plan, which remains in effect until the next scrum.
- Agile Methods Advantages:
    - Very flexible and efficient in dealing with change.
    - Popular because they stress team interaction and reflect a set of community-based values.
    - Frequent deliverables constantly validate the project and reduce risk.
- Agile Methods Disadvantages:
    - Team members need a high level of technical and interpersonal skills.
    - A lack of structure and documentation can introduce risk factors, such as blurring of roles and responsibilities, and loss of corporate knowledge.
    - The overall project may be subject to significant change in scope as user requirements continue to evolve during the project.

# Gathering Requirements

Gathering requirements is the first step in the requirements engineering process, also known as requirements elicitation or fact-finding. Various techniques are used by system analysts, including interviews, document review, observation, surveys and questionnaires, sampling, and research.

A system analyst must understand the current system and situation, in order to determine what must be done. Fact-finding starts by asking a series of questions, and each answer should be based on the 5 factors of who, what, where, when, and how:

- What business functions are supported by the current system?
- What strategic objectives and business requirements must be supported by the new system?
- What are the benefits and TCO of the proposed system?
- What transactions will the system process?
- What information do users and managers need from the system?
- Must the new system interface with legacy systems?
- What procedures could be eliminated by business process reengineering?
- What security issues exist?
- What risks are acceptable?
- What budget and timetable constraints will affect systems development?

The following table contains sample questions to assist in understanding the current system and situation and then shifting focus to understanding the new system and requirements.

| CURRENT SYSTEM | PROPOSED SYSTEM |
| --- | --- |
| Who does it? Why does this person do it? | Who should do it? |
| What is done? Why is it done? | What should be done? |
| Where is it done? Why is it done there? | Where should it be done? |
| When is it done? Why is it done then? | When should it be done? |
| How is it done? Why is it done this way? | How should it be done? |

# Gathering Requirements Through Interviews

An interview is a planned meeting during which the analyst obtains information from another person.

The interview process consists of seven steps:

1.  Determine the people to interview.
    - select the right people to interview and ask them the right questions
    - Preliminary investigation involves mainly middle managers or department heads
    - During the systems analysis phase, people from all levels of the organization should be interviewed.
    - it might be prudent to interview stakeholders that are not members of the organization.
    - Must also consider any informal structures that exist in the organization
        - Some people have more influence or knowledge than appears on the organization chart.
        - Informal structures usually are based on interpersonal relationships and can develop from previous work assignments, physical proximity, unofficial procedures, or personal relationships such as informal gatherings.
    - Group interviews can save time and provide an opportunity to observe interaction among the participants.
        - Potential problems with group interviews:
            - One person might dominate the conversation, even when questions are addressed specifically to others.
            - The presence of senior managers in an interview might prevent lower-level employees from expressing themselves candidly.
2.  Establish objectives for the interview.
    - Establish general areas to be discussed.
    - List the facts that should be gathered.
    - Objectives of an interview depend on the role of the person being interviewed.
3.  Develop interview questions.
    - A standard list of interview questions helps to keep the session on track and avoid unnecessary tangents.
    - A standard question list permits a comparison of answers between people who perform the same jobs.
    - If an answer to a question leads to another topic that warrants pursuing, that question or topic then should be included in a revised set of questions used to conduct future interviews.
        - If the question proves to be extremely important, it may be needed to return to a previous interviewee to query him or her on the topic.
    - Use several kinds of questions: open-ended, closed-ended, or questions with a range of responses.
        - Open-ended questions encourage spontaneous and unstructured responses.
        - Closed-ended questions limit or restrict the response.
        - Range-of-response questions are closed-ended questions that ask the person to evaluate something by providing limited answers to specific responses or on a numeric scale.
    - Avoid leading questions that suggest or favour a particular reply.
4.  Prepare for the interview.
    - An interview is an important meeting and not just a casual chat.
    - Etiquette:
        - When the interview is scheduled, suggest a specific day and time and let the interviewee know how long the meeting is expected to last.
        - Send an email or place a reminder call the day before the interview.
        - Since the interview is an interruption of the other person’s routine, it should be limited to no more than one hour.
        - Keep department managers informed of meetings with their staff members.
        - A list of topics should be sent to an interviewee several days before the meeting, especially when detailed information is needed, so the person can prepare for the interview and minimize the need for a follow-up meeting.
        - If there are questions about documents, ask the interviewee to have samples available at the meeting ahead of time.
5.  Conduct the interview.
    - Begin with introductions, describe the project, and explain the interview objectives.
    - Ask questions in the order in which they were prepared and give the interviewee sufficient time to provide thoughtful answers.
    - The analyst’s primary responsibility during an interview is to listen carefully to the answers, not just what they would like to hear.
    - Use the process of engaged listening to notice any nonverbal communication that takes place.
    - After all questions have been asked, summarize the main points covered in the interview and explain the next course of action.
    - Summarize the session and seek confirmation from the other person, so the interviewee can respond and provide corrections, if necessary.
    - Thank the person and encourage him or her to reach out with any questions or additional comments.
6.  Document the interview.
    - Write down a few notes to remember key points after the interview, but avoid writing down everything that is said.
    - Use the notes to record the facts immediately so they will not be forgotten
    - Record the information quickly; set aside time right after the meeting to record the facts and evaluate the information.
    - Portable recorders are effective tools for interviews, but some people are uncomfortable when they are used. Before using a recorder, discuss its use.
        - Assure the interviewee that the recording will be erased after its contents are transcribed into note form and that the interview can be stopped at any time at the interviewee’s request.
        - The recorder can be turned off during the interview, especially if sensitive information is being discussed.
        - Each recorded interview potentially takes twice the amount of time (or more), because the analyst must listen to or view the recorded meeting again after conducting the interview itself.
    - All participants should be aware that what they say is being recorded.
    - Send a memo after the meeting:
        - Express appreciation for their time and cooperation
        - Note the date, time, location, purpose of the interview, and the main points discussed
        - Provide the interviewee a written summary and can enable additions or corrections.
7.  Evaluate the interview.
    - Identify any possible biases. For example:
        - Interviewee who tries to protect his or her own area or function might give incomplete answers or refrain from volunteering information.
        - Interviewee with strong opinions about the current or future system might distort the facts.
        - Interviewees might answer questions in an attempt to be helpful even though they do not have the necessary experience to provide accurate information.
    - An unsuccessful interview can be due to:
        - The interviewer and the interviewee did not get along well.
        - Misunderstanding or personality conflict.
        - The interviewee might be afraid that the new system will eliminate or change his or her job.
        - The interviewee might give only short or incomplete responses to the open-ended questions.
    - If an interview is unsuccessful, end the interview.
        - The interviewee could be more cooperative later.
        - Analyst might find the information required elsewhere.
        - If failure to obtain specific information will jeopardize the success of the project, the supervisor should be informed, who can help decide what action to take, such as contacting other supervisors to find someone else with the information, or find other ways to get the required information.

# Gathering Requirements Using Other Techniques
- Document Review
    - How the current system is supposed to work.
    - Obtain copies of actual forms and operating documents currently in use, and review blank copies of forms, as well as samples of actual completed forms
    - If the system uses a software package, review the documentation for that software.
- Observation
    - Seeing the system in action provides additional perspective and a better understanding of system procedures.
    - Allows the analyst to verify information obtained from other sources, such as interviews, and to determine whether procedures really operate as they are described.
    - Provides the knowledge needed to test or install future changes.
    - Can help build relationships with the users who will work with the new system.
    - A primary goal should be to identify the methods of handling situations that are not covered by standard operating procedures.
    - **Hawthorne Effect**: productivity improves during observation, whether the working conditions were made better or worse. Productivity seems to improve whenever the workers knew they were being observed.
        - Observation can and does affect normal operations
- Questionnaires and Surveys
    - Anonymous or non-anonymous:
        - Does an analyst really need to know who the respondents are to match or correlate information?
        - Does the questionnaire include any sensitive or controversial topics? (“How well has your supervisor explained the system to you?”)
    - Make sure that questions collect the right data that supports the fact-finding effort.
    - Interviews Versus Questionnaires:
        - Depends on type of information, time constraints, and expense factors.
            - Interviews may be better if very detailed information is required.
            - Willingness to put critical or controversial comments in writing vs. talking more freely in person.
            - Interviews allow immediate follow-up to seek clarity or more information.
            - Questionnaires and surveys are less disruptive; anonymity may encourage candid responses
- Brainstorming
    - A small group discussion of a specific problem, opportunity, or issue.
    - Encourages new ideas, allows team participation, and enables participants to build on each other’s inputs and thoughts.
    - Structured brainstorming: each participant speaks when it is his or her turn or passes.
    - Unstructured brainstorming: anyone can speak at any time.
    - Results are recorded and made part of fact-finding.
- Sampling
    - Samples are examples of actual documents that are collected; they might include records, reports, operational logs, data entry documents, complaint summaries, work requests, and various types of forms.
    - The main objective of a sample is to ensure that it represents the overall population accurately.
    - The sample must be large enough to provide a fair representation of the overall data.
        - Systematic sampling: ex. select every tenth document for review.
        - Stratified sampling: ex. select five customers from each of the four postal codes, or select a certain percentage of transactions from each postal code.
        - Random sampling: ex. select any 20 customers at random
- Research
    - Note: The Internet is NOT a source for research. Credible content can be found on the internet, including official documentation, professionally produced articles, and user forums, blogs, discussions and other posts by professionals and experts. Google search and AI are not "sources".
    - Site visit: visiting another organization's site to view their operations, or observing a system in use elsewhere (for example when considering purchasing a system or solution).

# Gathering Requirements in Agile Projects
Agile methods are iterative in nature. Requirements are gathered and successively refined. They begin as features, which are then split into smaller user stories, which in turn are refined into scenarios.

- Features (epic): simple, high-level statement of a requirement.
    - Have a descriptive name, an estimate of their size in terms of derived requirements or user stories, and a priority.
    - Typically provided by the stakeholders through initial interviews with the systems analyst.
- User stories: represent more fine-grained requirements.
    - A set of user stories forms a feature.
    - Have a descriptive name, along with a simple sentence of the form “As a \[user role\], I want \[action\] so that \[goal\].”
        - User roles represent a category of stakeholder
        - Actions represent a particular effect
        - Goals represent an outcome
        - May include an optional condition of satisfaction, which can be used to determine if the requirement is satisfied by the product.
- Scenarios: real-world examples of how users will interact with the system.
    - Describes a particular set of steps taken or events that will occur while the system is used for a specific function.
    - Used to refine the system requirements to better reflect actual usage of the system.
- Storyboards: simple graphic organizer that helps systems analysts visualize the status of a project.
    - Storyboards can be as rudimentary as a wall with sticky notes.

# Representing Requirements
The requirements document is the official statement of what is required of the system by the users. Analysts should document their work according to the following principles:

- Record information as soon as it is obtained.
- Use the simplest recording method possible.
- Record findings in such a way that someone else can understand them.
- Organize documentation so related material is located easily.

## Language
The vast majority of requirements are represented using unstructured natural language, that is, plain English. Requirements represented as unstructured natural language can be stored in a simple file, in a database that may facilitate searching its contents, or in a spreadsheet.

Structured natural language can improve representation by using tags, such as index cards and XML format. This may facilitate automated processing of the requirement statements at the expense of user-friendliness.

Formal techniques include using VDM and Z languages to represent complex requirements. The advantage of this method is providing mathematical consistency; however, it requires knowledge and familiarity with these languages.

## Diagrams

Diagrams are an excellent choice to represent system requirements to help users, managers, and IT professionals understand the design of a system. Systems analysts use diagramming and fact-finding interactively by building fact-finding results into diagrams, then studying the diagrams to determine whether additional fact-finding is needed. The functional decomposition diagrams, business process diagrams, and data flow diagrams are types of diagrams used to understand system requirements.

- A functional decomposition diagram (FDD) is a top-down representation of a function or process. FDD is similar in shape to an organizational chart where business functions break down into lower-level functions and processes.
    
- A business process model (BPM) represents one or more business processes. The business process modelling  
    notation (BPMN) syntax is used during requirements engineering. BPMN terminology uses pools and swim lanes to describe the overall process and specific customer paths within the process.
    
- FDDs can be used to create data flow diagrams (DFDs) to show how the system stores, processes, and transforms data.
    

## Models
- The Unified Modelling Language (UML): a technique for visualizing and documenting software systems design.
    - UML uses object-oriented design.
    - SysML is a dialect of UML and has become the standard for Model-Based Systems Engineering (MBSE) applications.
    - UML provides various graphical tools, such as use case diagrams and sequence
    - diagrams.
- Use Case Diagrams: visually represent the interaction between users and the information system.
    - A user becomes an actor, with a specific role that describes how he or she interacts with the system.
- Sequence Diagram: shows the timing of interactions between objects as they occur.

# Validating and Verifying Requirements
Requirements validation and verification (V&V) is concerned with demonstrating that the requirements define the system that the customer really wants. It is many times more expensive to fix a system later in the SDLC than it is to fix it during requirements engineering. It focuses on answering the following two questions:

- Validation: Are the correct requirements stated?
- Verification: Are the requirements stated correctly?

To answer these questions, the following requirements attributes should be checked:  
- Validity: Does the system provide the functions that best support the customer’s needs?  
- Consistency: Are there conflicting requirements?  
- Completeness: Are all functions required by the customer included?  
- Realism: Can the requirements be implemented given available budget and technology?  
- Verifiability: Can the requirements be checked?  
- Comprehensibility: Is the requirement properly understood?  
- Traceability: Is the origin of the requirement clearly stated?  
- Adaptability: Can the requirement be changed without a large impact on other requirements?

To check these, the following techniques can be used:  
- Requirements reviews: Systematic manual analysis of the requirements.  
- Prototyping: Using an executable model of the system to check the requirements.  
- Test-case generation: Developing tests for requirements to check testability.
- Automated consistency analysis: Checking the consistency of structured or formal requirements descriptions.

# Tools
Personal information manager (PIM): Any tool that can assist in organizing day-to-day tasks and managing a large amount of information. The examples provided are Microsoft Outlook and note-taking apps such as OneNote. 
Use anything that meets your needs. Anything from office productivity software such as word processors and spreadsheets to database software. 
Note: My personal opinion is that you should consider portability of the stored information. I do not endorse any specific software or tools from any vendor or community. I would recommend that you avoid relying on proprietary tools and potential future vendor lock-in. I prefer open formats, such as plain text, Markdown for formatted text, and HTML in extreme cases. Use open formats for data storage, and possibly use open-source tools for better longevity and a better chance of future compatibility. Consider storing diagrams and images in open and free formats, unless there are absolutely no other options available. 

<sub>2026-11-28 v0.1</sub>