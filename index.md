
# PrairieLearn on-ramp

PrairieLearn is a platform for building and delivering assessments, and especially auto-graded assessments. This guide is a practical on-ramp for instructors and other course staff who want to move from "What is this?" to "I can run my course with this."

## What is PrairieLearn?

PrairieLearn is an assessment platform designed for frequent practice, scalable grading, and rich question types. You can author questions that generate randomized variants, combine auto-grading with manual feedback, and publish work in homework, quizzes, or exams.

### How does it compare to other tools?

Compared with other teaching and assessment tools, PrairieLearn is strongest for technical and quantitative content with randomized variants and scalable auto-grading.

| Feature | PrairieLearn | Brightspace Quizzes | Gradescope | Edstem Lessons |
| --- | --- | --- | --- | --- |
| Variety of question types | ★★★ | ★★ | ★ |  |
| Randomized questions | ★★★ | ★ | - |  |
| Autograding and feedback | ★★★ | ★ | ★ |  |
| Code autograding | ★★★ | - | ★★★ |  |
| Assessment control | ★★★ | ★ | ★ |  |

PrairieLearn often complements Brightspace rather than replacing it: Brightspace remains the course hub, while PrairieLearn handles interactive assessment. Instructors can add "deep links" to PrairieLearn assessments in their Brightspace course sites.


#### Variety of question types

PrairieLearn is unique in the variety of question types it supports. It includes standard auto-graded formats that are also offered by other platforms, such as numeric input, text input, multiple choice, checkbox, matching, and symbolic input. 

<img src="images/symbolic-input-example.png" alt="Symbolic input example" width="55%">

It also supports richer interactions like auto-gradable drawings and drag-and-drop blocks (for example, in Parsons-style problems). 

<img src="images/graded-drawing-example.png" alt="Auto-gradable drawing example" width="55%">

<img src="images/order-blocks-example.png" alt="Order blocks example" width="55%">

But in addition to these, PrairieLearn supports user-defined elements, so instructors can write Python code to create custom question types. The example below is from Professor Fraida Fund, who developed a custom "breadboard" question type for an undergraduate computer engineering course.

<img src="images/user-defined-breadboard-example.png" alt="User-defined breadboard question type example" width="55%">

#### Randomized questions

Question randomization is powerful because it improves learning and assessment quality at the same time. Students can get multiple meaningful practice attempts without memorizing fixed answers, instructors can reduce answer sharing, and course staff can reuse the same core question design across semesters (or even across problem sets and exams within the same semester) while still presenting fresh versions.

The example below is a problem set from Introduction to Machine Learning. It shows that a student repeated some problems more than once, even after earning full credit.

<img src="images/iml-repeat-practice-example.png" alt="Introduction to Machine Learning problem set showing repeated practice after full credit" width="75%">

PrairieLearn supports much richer randomization than most platforms. It is not limited to swapping one number for another: you can randomize images shown to students, datasets used in coding questions, hypothetical scenario text blocks, and essentially any other question content or logic.

For example, this question used for a computer networks course generates a new graph with new numeric values each time a student starts a new question.

<img src="images/randomized-graph-example.png" alt="Randomized graph example" width="55%">


#### Autograding and feedback

Autograding with a short feedback loop is important for learning because students can test their understanding while their reasoning is still fresh. Immediate, specific feedback helps students correct misconceptions quickly, try improved approaches, and build durable skills through iteration instead of waiting days for results.

PrairieLearn's autograder is especially powerful. Instructors can (1) define a correct solution directly, (2) define the correct solution as a function of randomized values generated in the question, and (3) write Python grading code to evaluate responses and provide targeted feedback even when there is no single right answer.

For example, this question has several possible correct answers:

<img src="images/autograding-example-3.png" alt="Autograding example 3" width="55%">

If a student's submission is not completely correct, we can offer immediate, high-quality feedback - including visualizations specific to their random variant and their submission - about what was wrong:

<img src="images/autograding-example-2.png" alt="Autograding example 2" width="55%">

in addition to explaining what a correct answer for this random variant would look like:

<img src="images/autograding-example-1.png" alt="Autograding example 1" width="55%">

Then, the student can practice again with a new variant.

#### Code autograding

TODO


#### Assessments


TODO 

### Who uses PrairieLearn at NYU?

TODO

### Who might want to try PrairieLearn?

TODO

<!-- 
You should consider PrairieLearn if you:

- Teach medium-to-large courses and want faster grading workflows
- Want students to practice with randomized question variants
- Need stronger technical question types than standard LMS quizzes offer
- Want to iterate on question quality over multiple semesters

-->

## Getting started with PrairieLearn

If you're new, start small: create one course, build one question, and run one low-stakes assessment. Once that works, scaling up is much easier.

### Signing in

NYU course staff and students access PrairieLearn by using the "Google" option, then signing in with an NYU Google account.

### Requesting a course

TODO


### Creating a new question

Begin with a simple question type (for example, a numeric or short-answer prompt), then add randomization and richer grading logic once the core flow works.

TODO

### Importing questions from Brightspace

TODO

### Creating questions as an advanced user

TODO

### Creating an assessment

TODO

### Inviting students

TODO

### Getting help

TODO

### Getting started screenshots (to organize)

<img src="images/getting-started.png" alt="PrairieLearn getting started page" width="75%">

<img src="images/add-question.png" alt="Add question button" width="75%">

<img src="images/new-question-dialog.png" alt="New question dialog" width="75%">

<img src="images/ai-question-gen.png" alt="AI question generation" width="75%">

<img src="images/add-question-with-ai.png" alt="Add question with AI" width="75%">
