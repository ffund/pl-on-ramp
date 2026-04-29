
# Case study: Computer-based testing with PrairieLearn and PrairieTest

PrairieLearn can also be used in combination with a companion service called PrairieTest to admininster and manage exams, especially in the context of a computer-based testing facility.

This section describes a case study of deploying computer-based testing in several Electrical and Computer Engineering courses at Tandon.

## Why use a computer-based testing facility?

Computer-based exams can support more authentic technical question types at scale, especially in courses where students need to write and test code. At the same time, it is increasingly difficult to secure exams on students' own computers, even with live in-person proctors and even with lock-down software such as Respondus. In practice, these approaches can be stressful and intrusive for honest students, while determined cheaters may still find workarounds.

Administering exams on a device that is *not* owned by the students removes many of the potential opportunities and temptations to cheat, without unduly burdening honest students. It also substantially simplifies the operational burden of exam adminstration.

## Why PrairieTest?

PrairieTest complements existing PrairieLearn usage while addressing the operational side of exam delivery. It integrates directly with PrairieLearn, which was already in use for problem sets and low-stakes quizzes, and it supports management of a shared exam space, including shared sessions across classes and student selection of exam sessions.

## Initial opportunity

The initial opportunity came from a 25-seat instructional computer lab in the Electrical and Computer Engineering department, with some free time slots during final exam week. 

<img src="images/computer-lab.jpg" alt="Computer lab used as a testing facility." width="55%">

The lab needed to remain dual-use, so the solution had to be temporary and minimally invasive, and there was no time to involve central IT because the effort moved from plan to reality in under one month. Even with those constraints, a lightweight setup was deployed on all 25 lab PCs within two weeks. 

Each machine was configured with a shortcut to toggle the exam environment; in exam mode a network proxy enforced whitelist-only access, and outside exam mode, PrairieTest access rules ensured there was no access to the exam.

The access model is as follows:

| Mode | Unrestricted network access | Access to exam |
| --- | --- | --- |
| Regular instructional use | Yes | No |
| Exam use | No | Yes |

## Pilot run

In fall 2025, two ECE instructors used the space for a pilot during final exams. Both instructors had previously used Bring Your Own Device exams on PrairieLearn, where students took exams on their own devices with an in-person proctor. That model was becoming increasingly difficult to secure.

Shivendra Panwar administered an ECE-GY 6353 Internet Architecture and Protocols exam with 9 students in an online section that held in-person exams for local students. Fraida Fund administered a ECE-GY 6143 Introduction to Machine Learning final exam to 77 students, including several students taking the exam in the Moses Center, with an exam format that included multiple-choice, numeric-response, and coding questions.

The two instructors pooled their course staff to proctor one or more sessions, and then pooled those sessions so that students from both courses could place themselves into sessions that are compatible with their schedule.

Center administration view showing pooled sessions accommodating exams from multiple courses:

<img src="images/pt-shared-sessions.png" alt="Pooled sessions with students from multiple courses." width="55%">

Student view of reserving an exam session from among several options:

<img src="images/pt-student-select.png" alt="Students place themselves into exam sessions." width="55%">

This makes scheduling feasible, even though exams are not necessarily held during the same time as the regular class meetings (because the lab may already be reserved for instructional use at that time, or because the lab cannot accommodate the entire class at once). 

Note that instructor can control which sessions their students are permitted to sign up for. Instructors who are still building up their question bank may prefer to adminster all exams on the same day, to avoid leaking information about the exam between sessions. However, this is less of a concern for instructors with a large randomized question bank, where exams will be sufficiently different between students to mitigate this concern.

In Spring 2026, the pilot expanded to include two additional instructors and two additional courses, including two undergraduate courses. Shivendra Panwar used the model in ECE-UY 3613 Communication Networks, and John Zhao used it in ECE-GY 6353 Internet Architecture and Protocols; both courses used multiple-choice and numeric-response exam formats. Fraida Fund continued using the model in ECE-GY 6143 Introduction to Machine Learning with multiple-choice, numeric-response, and coding questions, and John Carter used it in CS-UY 2163 Introduction to Programming in C with numeric-response and coding questions. 

Cumulatively, **XXX** exams were administered in the space in the Spring 2026 semester, across 17 sessions.
