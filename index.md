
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

This level of randomization also creates a scale advantage. Instead of authoring large numbers of near-duplicate questions, instructors can invest in a smaller set of high-quality randomized question designs and use them repeatedly in homework, quizzes, and exams. Over time, this creates a reusable question library that gets better each semester as instructors refine existing questions rather than rebuilding from scratch.


#### Autograding and feedback

Autograding with a short feedback loop is important for learning because students can test their understanding while their reasoning is still fresh. Immediate, specific feedback helps students correct misconceptions quickly, try improved approaches, and build durable skills through iteration instead of waiting days for results.

PrairieLearn's autograder is especially powerful. Instructors can (1) define a correct solution directly, (2) define the correct solution as a function of randomized values generated in the question, and (3) write Python grading code to evaluate responses and provide targeted feedback even when there is no single right answer.

For example, this question has several possible correct answers:

<img src="images/autograding-example-3.png" alt="Autograding example 3" width="55%">

If a student's submission is not completely correct, we can offer immediate, high-quality feedback - including visualizations specific to their random variant and their submission - about what was wrong. For example, here we create a visualization of the student's incorrect submission to help them understand the problem:

<img src="images/autograding-example-2.png" alt="Autograding example 2" width="55%">

in addition to explaining what a correct answer for this random variant would look like:

<img src="images/autograding-example-1.png" alt="Autograding example 1" width="55%">

Then, the student can practice again with a new variant.

PrairieLearn also supports manual grading, as well as mixed grading workflows within the same question. For example, an instructor can assign 5 points to auto-graded components and 10 points to manually graded components, so routine checks are automated while open-ended reasoning is still graded by humans.

AI-assisted grading is currently in beta testing. In that workflow, the AI grader uses the same instructor-written instructions and rubrics that human graders use, so the students are shown the instructor-authored rubric comment, not open-ended AI-generated text. We will discuss this in more detail in the "Using AI" section.

#### Code autograding

For many courses, authentic assessment should include code. PrairieLearn supports code-based questions in a variety of formats:

* Students write code outside of PrairieLearn, and upload it to the PrairieLearn interface for grading. This approach is useful if the task requires access to data or hardware resources outside of PrairieLearn (e.g., code must run on a GPU).
* Students write code in text editor within the PrairieLearn interface. This approach is useful for simple tasks where students will not need to run/test their code independently before submitting to an autograder.
* Students write code in a PrairieLearn-hosted VSCode or Jupyter workspace that runs inside their browser. Instructors can configure the workspace to install software, add data files, and add source code template files. These items may also be randomized, e.g. students can get independent randomized datasets or course code templates with slightly different defaults for the same task.

Here is an example of a VSCode workspace with a pre-loaded source code template:

<img src="images/workspace-vscode.png" alt="Example of a coding question in VS Code workspace" width="55%">

Here is an example of a Jupyter workspace with a pre-loaded source code template and data:

<img src="images/workspace-jupyter.png" alt="Example of a coding question in Jupyter workspace" width="55%">

To grade a coding question, instructors can define test cases that will run against student code, and credit is assigned by accumulating credit on the test cases.

Test cases can:

* Run student code and check that it produces correct output for a given input.
* Parse student code as text and check that it satisfies specific style requirements ("Do not use any `for` loop", "Use `*` to access array values, not `[]`").
* Validate that students did not use disallowed library calls ("Implement this function from scratch, do not use the existing `numpy` implementation").
* Check for efficient computing patterns ("Carefully place function calls relative to the loops so that you do not call `transform()` more often than is strictly required by the task").
* Check for memory leaks.

#### Assessments

PrairieLearn supports multiple assessment formats, including homework, quizzes, and exams. Instructors may design assessments in two broad categories:

**Formative**: Students can submit answers, see feedback (for auto-graded questions), and re-submit as many times as they want. They earn credit for correct submissions, but there is no penalty for incorrect answers either before or after earning credit. This encourages repeated practice.

If the question is randomized, when a student submits a response, they will see the correct answer and explanation (if the instructor prepared one), and they will have a chance to try again with a new random variant. If the question is not randomized, then the student can re-attempt but will not see the correct answer between submissions.

In this problem set, the student attempted Question 4.1 twice, and earned question on the second try (which was a different random variant than the first!), so they are credited for the question. 

<img src="images/hw-attempts.png" alt="Example of a formative assessment." width="55%">

 Note that the student continued practicing Q4.4 (on new random variants) even after earning credit on the second attempt. Additional practice, whether before or after the for-credit submission deadline, will never decrease a student's score.

**Summative**: Students have one attempt per question by default; instructors can also configure multiple (finite) attempts on the same question variant with variable amounts of credit. This is especially useful for questions involving computation, where a student may submit, realize their error, and correct it for partial credit.

In this exam, a student whose answer to Question 2 is completely correct on the first try earns 10 points; but they can also attempt it again for up to 6 points on the second try, or 4 points on the third try, and so on. If the student earned partial credit on an earlier submission, they may increase their score on re-attempts but can not decrease it:

<img src="images/exam-variable-credit.png" alt="Example of a summative assessment." width="55%">


The platform also provides assessment-level controls for timing, access windows, attempts, and scoring behavior. 

Because assessments are built from reusable question assets and connected to PrairieLearn's grading and reporting workflows, they can be run consistently across terms while still improving over time.

#### Analytics

PrairieLearn provides detailed analytics about how students engage with questions and assessments. Instructors can see more than assessment-level scores: they can inspect attempt-level behavior, identify questions where students repeatedly struggle, and detect patterns that suggest confusion or misconceptions.

These analytics support continuous course improvement. Instructors can use question-level performance data to revise prompts, adjust difficulty, add targeted practice, and calibrate future assessments based on evidence from prior offerings.

For example, here the instructor can see that on average, students submitted Question 3 almost 8 times, suggesting that they may benefit from an in-class review:

<img src="images/question-stats.png" alt="Question statistics." width="55%">

Here, an instructor can see the average score on a particular question every time it was used in an exam setting, and use it to build calibrated exams across semesters:

<img src="images/exam-stats.png" alt="Question statistics." width="55%">


### Who uses PrairieLearn at NYU?

At NYU, PrairieLearn is already being used across several Electrical and Computer Engineering courses, especially where instructors need more practice opportunities, richer randomized questions, and scalable grading.

#### Introduction to Machine Learning

Fraida Fund uses PrairieLearn in Introduction to Machine Learning, a course where students benefit from access to a lot of practice problems. Over the last four years, she has built a machine learning question library with hundreds of questions, including practice with basic computation, machine learning concepts, and coding. A significant portion of these questions include meaningful randomization, so students can re-attempt the same question more than once without simply memorizing an answer.

PrairieLearn gives students more opportunities to practice, and the platform's detailed engagement statistics show that students in Introduction to Machine Learning often do more than the minimum required work. Even after they answer correctly and receive credit, students sometimes try a few more variants to build up their mental muscle.

It also gives the instructor much better visibility into where students are struggling. Because every attempt at every question is recorded, Professor Fund can identify areas of weakness and develop new material or practice questions that target them. For exams, question-level statistics also help her run well-calibrated exams, since she can see how students have performed on specific questions in previous exam settings. 

Finally, because most student work is auto-graded, course staff can spend more time giving meaningful feedback on work that is not auto-graded, such as open-ended responses.

#### Internet Architecture and Protocols

Shivendra Panwar uses PrairieLearn in Internet Architecture and Protocols, a computer networking course. In this course, other platforms are not capable of randomizing questions to a meaningful extent, because the questions involve complicated networking scenarios with random addresses and different outcomes based on those addresses - not just straightforward numeric values and generic computations.

PrairieLearn lets him ask rich questions involving randomly generated evidence from hypothetical network scenarios that students have to interpret. For example, a question can generate a network configuration, packet trace, or other scenario-specific detail, then grade the student's response based on that particular variant.

Professor Panwar started small: first by porting his existing PDF question bank to PrairieLearn, then by adding randomization where it was useful, and then by developing new questions. Since course assistants no longer have to grade most student work by hand, they have more time to help develop new question material.

#### Introduction to Programming in C

John Carter uses PrairieLearn in Introduction to Programming in C, where meaningful assessment requires students to write and test code on exams. His interest in PrairieLearn started with academic integrity: it is increasingly difficult to secure programming exams on students' own devices.

He uses PrairieLearn together with the closely related PrairieTest platform in the ECE department's computer-based testing facility, an instructional computer lab that is used for testing when it is not in use for teaching.

Although the instructor's main concern was exam integrity, students also benefit from the immediate feedback they get from the autograder. During an exam, they can use that feedback to fix code that does not yet meet the question requirements.

### Who might want to try PrairieLearn?

**PrairieLearn is a strong fit for instructors teaching medium-to-large courses who need scalable grading.** Auto-grading can handle a large portion of routine evaluation work, which reduces turnaround time for students and frees course staff to focus on higher-value support such as office hours, targeted intervention, and richer feedback on open-ended work.

**PrairieLearn is especially useful for courses where repeated practice matters.** Randomized variants let students retry the same core concept in new forms, so practice is meaningful rather than repetitive, and instructors can encourage more attempts without publishing large banks of near-duplicate questions.

**PrairieLearn helps when standard LMS quiz tools are too limited for technical content.** It supports richer quantitative, symbolic, and coding-oriented assessments, including custom interactive elements, so instructors can assess the actual skills students need rather than simplifying tasks to fit basic quiz formats.

**PrairieLearn is a good choice for instructors who want to improve assessment quality over time.** Because questions are reusable and data-rich, instructors can refine prompts, grading logic, and difficulty from one offering to the next, building a long-term question library that becomes more effective each semester.
