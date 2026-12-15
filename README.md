# WokeWorks Software Engineer Assignment

## Overview

This is the assignment for the WokeWorks software engineer role. You build an application for an education consultancy called Aldermoor Education.

The main part of the application is an assistant that answers prospective students' questions about courses, fees, intakes (the dates when new groups of students start a course) and entry requirements, and guides them toward applying. The application also has a student side, where students find and compare courses, and a staff side, where the consultancy's team follows up with them. About 70% of our assessment is the assistant. The Selection process section explains how we weigh each part.

Aldermoor Education helps working professionals enrol in online and hybrid degrees from UK universities, including MBAs, master's degrees, doctorates and top-up bachelor's degrees (the final year of a bachelor's degree, for people who already hold a diploma). Its students come from many countries, across Africa, Asia, Europe, the Middle East and North America.

You submit a GitHub repo, a README and a demo video. We review every submission and invite the strongest candidates to an interview.

The deadline is Friday 15 January 2027, 11:59 pm IST.

## Data

Create your own repo from this one with the **Use this template** button on GitHub. Your repo starts with the `data` and `evals` folders.

The pages come from a real consultancy's website, scraped in December 2025. We replaced the company's name, staff and contact details with fictional ones. The universities and course details are real.

- `data/pages/courses/` has one markdown file per course page, about 80 in all. Each file starts with the page's URL.
- `data/pages/company/` has the about, contact and global presence pages.

The pages are raw scrapes. They still contain navigation menus, image links and repeated headings. The same fee often appears more than once, and a few pages contradict themselves. Fees are in GBP, USD or AED (UAE dirhams), and some are marked TBC (to be confirmed). Entry requirements use UK terms, such as a 2:1 (an upper second-class honours degree) or an HND (a Higher National Diploma).

Because the data is from December 2025, your application and assistant should treat 15 December 2025 as today. The test cases assume that date. For example, a course with a January 2026 intake and an application deadline of 5 January 2026 is still open.

How you read, clean and store the data is up to you, and we assess it as part of the assistant. The same goes for choices such as how to compare fees in different currencies, how to handle qualifications from other countries, and what to do when a page contradicts itself. Explain these choices in your README.

## Requirements

The application has three kinds of users:

- **Prospective students** are working professionals choosing a degree. They want to find the right course, know its fee and next intake, and find out whether they qualify.
- **The admissions team** calls students who want to apply. Before the call, they need to know who the student is and what they discussed with the assistant. A student who has left their contact details is called a lead. The admissions team also keeps course details up to date.
- **The marketing team** wants to know which questions the assistant could not answer, so they can fill those gaps.

Everything in this section is required. Anything beyond it is optional.

### Assistant

The assistant is built on an LLM. It answers in plain language, including follow-up questions in the same conversation, and it answers only from the data, never from the model's general knowledge. A good assistant is:

- **Accurate.** Every fee, date, requirement and course name matches the data. When the data does not have the answer, the assistant says so and does not guess. Of these four qualities, accuracy matters most.
- **Clear and concise.** It answers the question asked, in the fewest words that answer it fully, and writes the way a good admissions advisor talks.
- **Fast.** Students wait for each reply, so keep response time low.
- **Good at moving the conversation forward.** It learns what the student needs, points them to the courses that fit, and invites them to apply or book a call when they are ready, without being pushy.

The model and provider behind the assistant must be easy to change, because in the interview you switch to a model we provide.

### Evals

`evals/golden.json` has 87 test cases. Each is a question a student might ask, with the answer a good assistant gives. The cases use these fields:

- `input` is the student's question.
- `messages` is the conversation before the question. Only the 20 cases that continue an earlier conversation have this field.
- `expectedOutput` is a correct answer.
- `facts` lists the 2 to 4 facts a correct answer must contain.
- `sources` lists the pages the answer comes from.

Write a script that runs every case through your assistant and checks each answer against its facts. A case passes when the answer contains every fact and contradicts none, and your score is the share of cases that pass. You can use an LLM to do the checking. Also record the time from sending each question to receiving the full answer. Commit the script and your latest results. You can add cases of your own.

Do not put the test cases or their answers into your prompts, data or retrieval index. Reading the failures to improve your assistant is fine.

### Student side

The student side must let a student:

- browse, filter and compare courses, for example by level, subject, university, fee, duration and study mode
- enter their background, such as qualifications, work experience and English test scores, and see which courses they qualify for
- talk to the assistant
- apply or book a call by leaving their name, email, phone number and the course they are interested in. A simple form is enough for both. Their conversation is saved with those details.

### Staff side

The staff side must include:

- a list of leads, each with the student's details, the courses they asked about and a short summary of their conversation
- the questions the assistant could not answer from the data. How you detect these is up to you.
- a way to edit a course's details, such as its fee or next intake. The assistant uses the new details from the next question onward.

A simple shared password for the staff side is enough. You can put it in your README.

### Emails

When a student applies or books a call, the application sends two emails:

- one to the admissions team, with the student's details, the courses they asked about, and the questions from their conversation that the assistant could not answer
- one to the student, with a summary of their conversation

Send the admissions email to your own inbox, using SMTP or a free email service. In your demo, use your own address as the student's.

## Submission

Submit through the application form before the deadline: https://docs.google.com/forms/d/e/1FAIpQLSepnso6UMGe5DhRhjiLymatjG7frW2Ma2O_rrwmuTKtemdE7Q/viewform

You need:

- **A public GitHub repo** created from this template. Commit as you go, because we read the commit history. You can keep the repo private while you work, but make it public before you submit. Do not commit API keys or passwords, apart from the demo staff password.
- **A README** that explains how you designed the assistant and why, how you handled the data, how to run the application, your eval score and response times, and the questions your assistant still gets wrong.
- **A demo video of 4 minutes or less, in your own voice.** Show the assistant, the student side, the staff side and the emails arriving in your inbox, then your README and eval results. Upload it to YouTube as unlisted, to Loom, or to Google Drive with link sharing on. We do not review videos longer than 4 minutes.
- **A live link** (optional), so we can try the application ourselves.

## Rules

- Work on your own.
- Use any language, framework or AI coding tool.
- For any paid service your application calls, such as an LLM API or an email service, use a free tier. Gemini and Groq, for example, have free tiers. Free tiers have daily limits, so plan your eval runs around them. Local models are fine too.
- The application's footer must say that it is a demo for a fictional company.
- Do not contact the universities about this assignment.

## Selection process

We watch every demo video and read every repo. We judge the assistant from your video, your eval results, your live link if you have one, and the interview. Across the whole submission, we also look at how clearly your README and video explain your decisions, and at your commit history.

About 70% of our assessment is the assistant: how you designed it, how you prepared the data for it, how accurate, clear and fast it is in a real conversation, and how well it moves the conversation forward. Your eval results, and how honestly you describe what still fails, are part of this.

The other 30% is the student and staff sides. We look at your frontend work and UI design, and at how you build ordinary software workflows such as lead handling, course editing and email.

We invite the strongest candidates to an interview. In the interview, you:

- switch your assistant to a model we provide through OpenCode, using an API key and model name we give you
- run your assistant on questions you have not seen before
- walk us through your code and the decisions behind it

Read OpenCode's documentation before the interview so you know how to call its models from your code.
