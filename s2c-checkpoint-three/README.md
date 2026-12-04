# AfterFeeling

### Application Premise and Major Features -
The application is centred around physical/visual interpretations of human emotions, providing users with a picture/sculpture to represent a sensation they've described.

Each user will be presented with a comprehensive, almost 'ritualistic' questionnaire inquiring into the nature of a memory/feeling/dream they've experienced recently. The responses to these questionnaires will then be quantified (i.e. percentages along a slider, options to choose from, possibly some additionally complicated semantics with word analysis and meaning) and translated into a series of variables that will dictate the shape and appearance of a final art piece that they receive to 'represent' the sensation they described. The art piece will then be saved to a gallery to view again.

The intended audience isn't necessarily concrete. There isn't a particular group of people in which the application is more accessible... I suppose my answer to this question would be 'humans'; if I need to be more specific, then 'humans that want to talk about their feelings'.

### Tech Stack -
In short, the app will be created with a combination of Svelte and Supabase.

p5.js will be responsible for the generation and creation of art pieces, with a finite set of variables within each sketch handling the interpretation of questionnaire responses. I will also most likely use CSS for elements such as background, UI components and palette, though these roles will also go to p5 where appropriate or necessary. To avoid generation of each art piece time and time again on gallery view - or to prevent the same answers producing different results - each set of results will have it's own 'seed' (unique generation identifier) which will allow them to be individually accessed directly. 

I have used (heavily supervised) generative AI in the development of these art pieces and their p5 code, though I do understand all that has been produced. If this is an issue, let me know and I will rework it.

The frontend of the application will be programmed in Svelte.

Supabase will be responsible for the backend. PostgreSQL is included, providing a relational database which can store responses, their related variables, seeds etc. I am uncertain as to the nature of Supabase's authentication system (i.e. user login, password etc) as I haven't gotten this far in the development process yet, though I know it does have one. This will be implemented in order to ensure user's can access their own personal art pieces in a gallery. Similarly, I am currently unfamiliar with Supabase's in-built asset saving features, though I am aware of their existence. I will use them if necessary (i.e. I want users to be able to save their art pieces as sketches/images) though the aforementioned 'seed' approach may nullify the need for this.

No user data will be exposed internet-side.

### UI/UX -

As mentioned previously, I want the questionnaire experience to feel ethereal and ritualistic, almost like a 'higher being' who can interpret those inaccessible thoughts and sensations and turn them into something else.

The user will be spoken to directly, with 'you, you'd and your's', asked deep and personal questions about their experience in order to create a certain intimacy/individuality to the application. All aspects of the application will share this vague/spiritual atmosphere (e.g. the question "Have you been here before?" prompting the user to login/create an account).

The art pieces are abstract, organic and cosmic-looking, again pushing the 'otherworldly' atmosphere; they move gradually and fluctuate - like breathing. The background and assets will all be created with dark, starry colours and design to create a sealed, focused and calm space to disclose feelings.

Visuals will be a very important factor in the polish and effectiveness of this application.

### Anticipated Challenges -
I have never used Supabase - or any relational database - before, and therefore imagine that this will be a steep learning curve. I will need to grow accustomed to new technologies in this respect, with their own jargon and functions. Though ultimately I can't imagine it having much distance from backend work I've done previously. 

The application is going to be big and comprehensive, and the sculptures will need a degree of complexity to be unique enough to make the experience feel authentic and rewarding. I will need to mitigate lag in this respect, which I have already begun to do by limiting framerates and pixel density on the p5 animations.

### Experiments and Learning Points -
After several drafts, reworkings, 2D generation, 3D generations, tweaks and direction-changes, I've finally developed a draft of the art piece sketch that I am happy with. It is aesthetically pretty, suiting the desired atmosphere, greatly varied, responds to a set amount of variables, and subtly animated. This greatly improved my knowledge of p5 and it's capabilities/limitations.

I have also read up on Supabase and it's capabilities, comparing it to other backend services to increase my knowledge of well-received, popular technologies and cementing it as the one I want to use for this project.