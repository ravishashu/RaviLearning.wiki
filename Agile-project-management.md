## Agile project management

### Phases of development

1. requirement analysis: gather requirements can convert them into user stories0
2. Planning:
    1. Create a technical document which gives a route map
    2. acquire resources for development
    3. acquire required software and infrastructure.
3. development: allocate developers and testers and plan for the development and testing and highlight the spikes
4. Deployment: after UAT tests plan for the deployment and prepare release document
5. BAU: conduct knowledge transfer to application support

### Breaking down project

Epic: epic is a complete project (example a shopping site)

Features: functions split to complete the product into deliverables(user validation, product catalogue, order process, delivery management, billing and administration)

Backlogs, bugs : features are broken down into smaller sections to deliverer product in Sprint.

Tasks: each block broken down into tasks to deliver in a Sprint.

### Sprint planning

Black backlogs are prioritised by product owner.

We plan an estimate time required to develop.

Contact regular scrum to monitor the progress and identify the blockers.

Demo section where people present the development during the Sprint

Retrospective do identify the challenges during the Sprint and understand what went well

## Estimating

1. Developers used poker cards to estimate the complexity using Fibonacci series. One story point can be one day, two points means 2 days .
2. Velocity: speed at which we are delivering story points. For giving project we try to calculate how many story points are there and identify speed at which developers are delivering the story points which will give us a rough idea when we can complete the project.
3. Burn down chart: show straight at which development is done.

## Being an effective scrum master

Add all the tasks to Azure DevOps

Prioritise backlogs

Challenge the developers and testers on estimates (do you have everything you need to complete)

Check if acceptance criteria is clear, description in the backlog is clear

Make sure everyone attends the scrum

Connect the developers with the required sources to answer their questions

Conduct 1-2-1 to help the developers and testers, lunch and learn improved knowledge of the product and business requirements,

Reporting to the management on the blockers, spikes an velocity.

## User stories

A good _User Story_ should:

- Deliver a demonstrable piece of functionality
- Have testable acceptance criteria

and be

- **I**ndependent
- **N**egotiable
- **V**aluable
- **E**stimatible
- **S**mall
- **T**estable

### Story Format

A good User Story should describe the **Who** (&lt;actor&gt;), **What** (&lt;feature&gt;) and **Why** (&lt;benefit&gt;).

As an &lt;actor&gt;

I want a &lt;feature&gt;

So that &lt;benefit&gt;

Example:

As an mobile bank customer

I want to see balance on my accounts

So that I can make better informed decisions about my spending

### Acceptance Criteria using Cucumber language

Acceptance Criteria are conditions that a (software) product must satisfy to be accepted by a user, customer or other stakeholder.

These are best written using the Cucumber language and [Gherkin syntax](https://cucumber.io/docs/gherkin/).

Feature: Some important feature

Scenario: Get something

Given I have something

When I do something

Then I get something else

Scenario: Get something different

Given I have something

And I have also some other thing

When I do something different

Then I get something different

… etc., with more scenarios as required.

Example:

Feature: Some important feature

Scenario: Do not show balance if not logged in

Given I am not logged on to the mobile banking app

When I open the mobile banking app

Then I can see a login page

And I do not see account balance

Scenario: Show balance on the accounts page after logging in

Given I have just logged on to the mobile banking app

When I load the accounts page

Then I can see account balance for each of my accounts

## Principles
The Agile principles are a set of guiding concepts that support the Agile methodology for software development. These principles are part of the Agile Manifesto, which was created by a group of software developers in 2001. The Agile Manifesto consists of four values and twelve principles. Here are the twelve Agile principles:

1. **Customer Satisfaction**:
   - **Principle**: "Our highest priority is to satisfy the customer through early and continuous delivery of valuable software."
   - **Explanation**: Delivering working software frequently, with a preference to the shorter timescale, ensures customers see progress and get their requirements met.

2. **Welcome Change**:
   - **Principle**: "Welcome changing requirements, even late in development. Agile processes harness change for the customer's competitive advantage."
   - **Explanation**: Agile methodologies are flexible and accommodate changes even at later stages of development.

3. **Frequent Delivery**:
   - **Principle**: "Deliver working software frequently, from a couple of weeks to a couple of months, with a preference to the shorter timescale."
   - **Explanation**: Regularly delivering small, incremental releases of the software keeps the team focused on delivering value and provides regular feedback opportunities.

4. **Collaboration**:
   - **Principle**: "Business people and developers must work together daily throughout the project."
   - **Explanation**: Close collaboration between developers and business stakeholders ensures that the product meets business needs and can adapt to changing requirements.

5. **Motivated Individuals**:
   - **Principle**: "Build projects around motivated individuals. Give them the environment and support they need, and trust them to get the job done."
   - **Explanation**: Teams perform best when they are self-organizing and trusted to do their work.

6. **Face-to-Face Communication**:
   - **Principle**: "The most efficient and effective method of conveying information to and within a development team is face-to-face conversation."
   - **Explanation**: Direct communication minimizes misunderstandings and speeds up problem resolution.

7. **Working Software**:
   - **Principle**: "Working software is the primary measure of progress."
   - **Explanation**: Actual working software is more important than detailed documentation or perfect planning.

8. **Sustainable Development**:
   - **Principle**: "Agile processes promote sustainable development. The sponsors, developers, and users should be able to maintain a constant pace indefinitely."
   - **Explanation**: The team should be able to work at a steady, sustainable pace without burning out.

9. **Technical Excellence**:
   - **Principle**: "Continuous attention to technical excellence and good design enhances agility."
   - **Explanation**: High-quality code and good design practices improve the flexibility and maintainability of the software.

10. **Simplicity**:
    - **Principle**: "Simplicity—the art of maximizing the amount of work not done—is essential."
    - **Explanation**: Focus on what is necessary and avoid unnecessary work to deliver value quickly.

11. **Self-Organizing Teams**:
    - **Principle**: "The best architectures, requirements, and designs emerge from self-organizing teams."
    - **Explanation**: Teams that organize themselves are more likely to produce innovative and effective solutions.

12. **Regular Reflection**:
    - **Principle**: "At regular intervals, the team reflects on how to become more effective, then tunes and adjusts its behavior accordingly."
    - **Explanation**: Continuous improvement through regular retrospectives helps the team to adapt and improve their processes.

These principles form the foundation of Agile methodologies such as Scrum, Kanban, and Extreme Programming (XP), guiding teams in delivering high-quality software efficiently and effectively while remaining adaptable to change.