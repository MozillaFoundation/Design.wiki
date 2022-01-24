# Process

Design at the Mozilla Foundation is process oriented. We create living documents and tools that respond to the needs of our users at the present moment in time. We follow agile processes and use Airtable, Github and Zenhub to organize our work. Key elements of the process are outlined below. While this is not a fixed, linear process, all projects should touch on the elements below. Iteration allows us to circle through them.

Each stage of our process supports the following goals: 
 - Understand what people need
 - Address the whole experience, from start to finish
 - Make it simple and intuitive
 - Design using iterative practices
 - Add a dash of levity or even whimsy to provoke interest

Credit: The first four principles are lifted from the [U.S. Digital Services Playbook](https://playbook.cio.gov/). 


## Stakeholder Interview & Project Brief

Design begins with a problem. The problem should be clearly defined before any work begins so that we can develop a hypothesis for a solution. Big problems should be broken into smaller problems so that we can iterate more easily toward the solutions.

We squeeze as much insight as possible from the engineers and stakeholders to set ourselves up for success.

**Goals:** Define the problem, audience, key stakeholders, goals, metrics, timeline, scope, and deliverables.

**Process:** For features relevant to the entire org, a TypeForm survey can be shared and followed by more in depth interviews with key stakeholders. Once we have a sense of the problem we will create a brief which must be signed off on by all stakeholders, design, and engineering.

**Possible tools:** Airtable, TypeForm, Google docs, Email, Slack, & Zoom, Github


## Landscape Analysis & Benchmarking

Are there existing theories on what might solve the problem? Find out. Are there technical challenges that might limit the design? Does the scope feel too large or the problem too vague? Push back. Are there people outside of the team you might consult for inspiration? 

We research benchmarks and precedents to make our work efficient and effective. Don't rebuild the wheel. We carve our own path, but do it informed by the state of the art. 

Examples could range from entire website layouts, to specific functionality, UI animations, to icons or visual concepts. 

**Goals:** Examples of how others have solved similar problems. Highlighting why the benchmark worked and assessing if it could help solve our problem.

**Process:** Gather and curate examples from across design, engineering, and stakeholders. Share for feedback and input. 

**Possible tools:** Google Slides, Pinterest, Figma

## Concepting, Brainstorming, Ideating, & Check-ins

Solving a problem begins with ideation. Ideation usually happens best with low-fidelity sketches. Ideation is often successful when we bounce between working with a group and working quietly alone. Time spent on ideas is a luxury and a necessity. We carve out space for it accordingly.

**Goals:** An agreed upon approach/concept to solve the problem. 

**Process:** Create multiple solutions that solve the problem in different ways. Check-in with stakeholders, users, and devs to make sure ideas are shared, expectations are met, and the best solutions to the problem are being explored. 

**Possible tools:** Paper & pencil, Google slides, Miro, Figma, Redpen

## Wireframes, Design Comps/Mockups, & Prototypes
User Experience, User Interface, Interaction Design (UX, UI, IxD)
Design will cycle from idea, to UX, to UI and IxD prototype. These categories are interdependent and often overlap. 

Ideas are often best expressed as prototypes, or clickable mockups that don’t require code (usually made in Figma). Prototypes allow us to examine and feel out an idea to see where it succeeds and where it breaks. Prototypes should be iterative, and only include the level of fidelity required to test the idea. 

In later iterations, high fidelity, pixel-perfect mockups are a chance to test whether the original idea is expressed in alignment with the main project's voice and brand before we move to production.

Content and design should work together to iterate and shape the post effective flow.

**Goals:** Agreed upon approach to hi-fidelity mockups.

**Process:** Create multiple wireframes/prototypes that show different solutions. Advance the selected direction to hi-fidelity mock-ups. Share, gather feedback, and iterate based on feedback from design, engineering, and stakeholders.

**Possible tools:** Figma, InVision, Redpen

## User Research & Testing

Time permitting, we can test the designs with real users by defining the goals of the test, writing a script, running the test, and compiling a summary report of the test. Testing can be done before designing to understand the problem and pain points, in the middle of designing to validate multiple solutions, or after completion to gauge impact. Tests can be difficult, but their value is immeasurable. 

Quantitative tests are great at revealing whether or not something works. We use Google Analytics to understand our visitors and their behavior, and to identify parts of their experience that are broken or hugely successful. This is important because patterns that align with our assumption can accidentally lead to conclusions that are simply not true. Analysis can remove coincidence and noise.

Qualitative tests are great at revealing why something does or doesn't work. We run these tests with a small pool of individuals between iterations to watch them in action and hear their observations. These tests can be done in person or remotely on Usertesting.com. We test with people in our community and outside of it.

Other Tests: A/B test, click tests, surveys and many other methods can also help test a theory. Choose the right test for the job.

**Possible tools:** In person, Google Analytics, usertesting.com 

## Gathering Feedback

**Get feedback:** Designers should not work in a bubble. We gather feedback early and often to gain insight on your design. We enable the best feedback by clearly framing our prototypes. What problem are we trying to solve? What research have we considered? What's the scope of the project? What's the status of your iteration? We answer these questions to help avoid uninformed and inefficient feedback. Show your process to demonstrate things you have considered, but found to be ineffective.

**Give feedback:** We give feedback on each other's work to support everyone's projects and develop our own skills.
* We are kind, but not shy about giving negative, constructive feedback.
* We are timely and informed of the context so we do not disrupt the process.
* We are mindful to distinguish our personal taste from our evaluation of quality.
* We recognize the importance of sharing positive feedback to identify the often elusive qualities that make a design good.

## Design Review
On our team, we look to each other to provide perspective on our work, to make sure we stay aligned with the principles. This is formal feedback. Is our work accessible? Does it support our brand? We review each other's work during weekly critiques, in Slack, in project meetings, in Redpen, and in Github issues. We request feedback early and often. In Github, @mention someone to formally request a review. Sometimes, we receive a deluge of feedback from people across the organization and beyond. We must accept and filter the feedback to maintain quality and coherence.

## Development 
Good design leads to great products when engineers are involved throughout the lifecycle of the project. They are in the loop and have opportunities to give their input and feedback from the very beginning of the project. We communicate in “principles not pixels.”

Engineers are looped in via kick-off meetings, check-ins with stakeholders, progress shared in Slack and Githubs tickets. As design wraps up and dev begins, a “design to dev” handoff meeting must occur. During this meeting, designers will walk through the details of the designs, devs will list the tasks, devs will open GitHub tickets for the tasks. Tasks will be assigned and estimated during their sprint planning rituals.  

Elements to consider:
* We involve the engineer early and often so that our ideas don't lead to surprising blockers during implementation.
* We make their job easier by sharing files in Google Drive linked in Github (source, final artwork, logos, fonts, etc).
* We share mockups or comps in Github that include highly visible notes that cover: responsive behavior, gestures, interactions, animations, states (hover, active, loading, error, ...), details (font-size, margins, etc)
* Our comments in Github include lists with checkboxes for important details.
* We do not rely on Redpen comments, email, slack, or other channels to communicate nitty-gritty details to an engineer.
* We flag our designs for tech review with a Github label 
* Engineers should continue the conversation. They flag staged builds for design review and flag designers when tech limitations emerge during a build so we can redesign to achieve highest quality within limitations share UX ideas for discussion

## Design Quality Assurance

A designer must approve all Pull Requests in Github from engineers when the code affects the front-end. Design will also review updates on our staging site and then also on the production site. The designer or engineer will open a Github ticket if any updates are needed. For larger projects, a “bug bash” might be warranted where all designers, developers, and stakeholders collectively QA the site at once and document and triage any issues. 

## Asset Management

Some projects yield assets that will be useful in future projects. We collect these on Google Drive. These files should be prepared for reuse by others. 

## Share Out & Retrospective

We hold retro with design and engineering at the end of every two-week sprint; however, larger projects warrant a project-specific retro. 

A share out from all parties involved, including but not limited to: product lead, design, engineering, content, marketing, social, email and email. Followed by the actual retro.

In the spirit of always iterating and improving, retros allow us to reflect on how the project went and what we should change or keep doing for the next project. We achieve this with a mix of silent reflection in a Google doc, Miro or MetroRetro followed by a discussion.

Rules of engagement during a retro are:
1. Don’t make it personal, don’t take it personally
2. Listen with an open mind
3. Everyone’s experience is valid

## Iterate & Impact Metrics

Continuously check-in on and track key metrics and action accordingly.

Our design process is iterative. We iterate as we move from idea to production. We continue to iterate afterward, as the things we make prove to work well (or not) with users.