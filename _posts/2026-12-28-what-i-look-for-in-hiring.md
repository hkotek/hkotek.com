---
title: Advice for linguistics departments, from someone who hires linguists
layout: post
permalink: /blog/advice-for-linguistics-departments/
categories:
  - altac
tags:
  - altac
  - prep  
  - jobs  
  - tech
  - academia
---

My recent post on [**what AI means for linguists looking for work**](https://hkotek.com/blog/what-ai-means-for-linguists-looking-for-work/) set off a few conversations with academic friends about how to bring its insights into their courses and discuss them with their students and colleagues. That fits with something I'm preparing for this week: a roundtable in January 2027 on "The Role of Departments and Programs in Preparing Students for Multiple Career Outcomes". The question I'm thinking about is **how can departments better prepare students for diverse career paths?** Here is my attempt at an answer, as someone who moved from academia into tech and now helps make hiring decisions. I'll cover what I look for, where I see gaps, and what I think departments could do about them without rebuilding their programs.

*My hiring experience is in Responsible AI evaluation and data roles. I've tried to keep the advice general, but some of it may not transfer to other parts of industry.*


## What I look for

1. **They can turn a judgment into a rule someone else can apply.**
Linguists are good at noticing that language is messy. They are trained to observe patterns in language data and develop explanations for both the patterns and the exceptions. In my work, one of the hardest skills is *operationalizing the mess*: writing down a definition clear enough that two people (or a person and a model) would apply it the same way, and noticing where it fails. A candidate who can turn "this response feels inappropriate" into a rubric with examples and edge cases is much more useful than one who can only describe the nuance.

2. **A technical baseline.**
You don't need to be an engineer. But I do expect candidates to be *comfortable with Python,[^2] basic statistics, and working with messy data*. I also expect them to know the vocabulary and basics of ML for data science, for example the difference between training data and a held-out evaluation set, what precision and recall are and when to optimize for each, and at least *roughly how transformers and LLMs work*. These are now table stakes for the roles I hire for.

3. **Fluency with AI coding tools.** 
Recently, AI coding tools have become so ubiquitous that the need to manually code a full project from scratch has significantly decreased. In a lot of roles, the emphasis has shifted from writing code to prompting an assistant or agent, then reading, verifying, and debugging the output.[^5] That fluency is now something I look for in candidates, and it would be key to success on my team.

4. **Evidence that they build things.**
A small corpus, an annotated dataset with design guidelines, an evaluation or an analysis with public code tells me more than a list of courses. It shows that the candidate can start from a question, make decisions, document them, and finish.

5. **Rigor and honesty about results.**
The best candidates sanity-check their own work. They ask "does this make sense?" before reporting a result, they check whether a statistical test's assumptions hold, and they say plainly what a small sample can and can't show. *A modest, well-scoped result with its limitations stated impresses me more than a confident claim.* In an industry setting, an overconfident claim isn't just an academic debate; it can derail a product launch or expose the company to risk. In a technical interview, asking questions about the data and inspecting it before diving in and computing whatever number I asked for is key---I don't want to hire someone who can generate a pretty report but doesn't question its quality.[^1] 

6. **Comfort with imperfect, fast-moving settings.**
Industry rarely offers a clean problem and unlimited time. I look for people who can make a reasonable decision with incomplete information, state their assumptions, and move on. I also need them to change course when new information arrives, and to accept pragmatic compromises: *rigor about what you know, pragmatism about what you ship*. [Sometimes a simple manual override is good enough](https://hkotek.com/blog/science-engineering-mindset/), as long as you know it's one and have documented it.

7. **Collaboration and team spirit.**
Academic training often rewards individual work and critique: you write your own papers, and as a reviewer you evaluate work you have no stake in, sometimes with finding fault as the main goal. In industry, you build on each other's work, you support each other, and the result belongs to the team. I look for people who make the people around them better: they share credit,[^7] give feedback that helps others improve, and pick up the unglamorous work when the team needs it. *I would never hire someone who'd be a liability to team spirit,[^9] no matter how brilliant.* A person who undermines the team costs more than their talent adds.

8. **The ability to explain their work to a non-specialist.**
In industry, the audience for your findings is often a product manager or an executive. They need to know what you found, how you know, and why it matters (the *what*, the *how*, and the *so what*). Candidates who can only describe their research in the terms of their subfield struggle here.


## What I see missing

### Awareness

- **Little exposure to non-academic work.** Many students (and some advisors) haven't met a linguist working in industry, so they don't know the titles, the vocabulary, or the day-to-day work.
- **Little professionalization for non-academic jobs.** Many departments prepare students for the academic job market with CV workshops, job talks, and mock interviews. Very few do the same for industry: resumes, LinkedIn, interview practice, supporting internships, and teaching how to network.
- **A vocabulary gap.** "*Computational/analytical linguist*" and "*language engineer*" are less common now. The same skills appear under evaluation, data quality, policy and compliance, conversation design, and speech roles, among others. Students who only search for "*linguist*" miss most of the openings.

### Skills

- **Operational thinking.** Many students are trained to define, measure, and document, especially in experimental subfields. But that work typically stays inside a paper. Students rarely package it as a standalone, reusable artifact (guidelines, a codebook, a documented dataset) that they can include in a website, portfolio, or GitHub repo. They often don't think of it as a skill at all.
- **Statistics and data skills.** Many students get little training in statistics. Those who do can often run a test but can't tell when it's the wrong one, or why. Sparse tables, missing data, and multiple categories cause trouble.
- **Coding and practical implementation.** Students are offered few opportunities to learn coding or apply it in practice. Projects focus on new research output and analysis, with less emphasis on implementation as an alternative or additional deliverable.
- **AI tooling fluency.** Students tend toward one of two extremes: relying on LLMs without verifying the output, or avoiding them entirely. Both are a liability in a role where these tools are part of the workflow.
- **Collaborative work.** Students spend most of their training on individual projects and on critique. They get little practice building on someone else's work, sharing a deliverable, or supporting teammates, which is most of what a job asks for.

### The market

- **A tough entry-level market.** Many simple tasks that used to be starting points are now automated. That makes preparation and visible experience matter more than they did a few years ago. This is an important conversation to have with students early and often, so they are aware and set their expectations and preparation accordingly.[^6] 


## What departments can do

Most of this doesn't require new faculty lines or a new curriculum. **If you do only one thing, do the first one.** *Everything else works better when students know their department sees non-academic careers as a worthwhile path.*

### Culture

1. **Normalize non-academic paths.** Students pick up quickly whether faculty see industry as a failure or as a [legitimate, successful career path](https://hkotek.com/blog/altac-get-started-exploring-options/).[^3] Faculty who can say "here's a person who did that, and here's what they do" make a difference. You don't need to have worked outside academia yourself, but you need to be able to talk about it without judgment.

2. **Bring practitioners in regularly.** Alumni panels and informational interviews cost almost nothing. Hearing "here is what I do all day" changes what students think is possible. Ask your alumni to come back. Build your *community* and maintain it after students graduate, even if they didn't go into an academic career. The *networking* opportunities it will open up for your students will be invaluable.

### Curriculum

3. **Make a data and methods baseline universal.** One course (or module) that covers Python or R, basic stats, messy data, version control, and checking the validity of their results would help students in any career, including academia. It could be built into a broader Research Methods course, and ideally would come early in the program and be required for all students.

4. **Teach AI literacy.** Whatever path students take, they will work alongside AI tools. They should understand, at a basic level, how language models work and what they can and can't do, and know how to use them well: asking good questions, checking the output, and knowing when not to trust it. Linguistic training is an advantage here, and it opens doors well beyond AI roles: it applies to teaching, research, writing, policy, and any job that involves language.

5. **Add a project, not just a paper.** Ask students to [*build something and document it*](https://hkotek.com/blog/altac-get-started-doing-prep/): a small annotated corpus with a design document or annotation guidelines, a policy or [taxonomy proposal](https://hkotek.com/blog/what-is-annotation-taxonomy/), a case study, an evaluation or analysis with public code, a dashboard. Let implementation count as a deliverable alongside, or instead of, a research output. Have them *publish the result in a portfolio, website, or GitHub repo* (minus any restricted data).[^8] It teaches measurement, documentation and (if done as part of a group project) collaboration, and it gives them something to show to potential employers.

6. **Make teamwork part of the training.** Include projects with a shared deliverable, where students depend on each other's code, data or annotations. Teach *constructive feedback*: how to critique work you want to improve, as opposed to work you're judging. Have students reflect on how the team worked, not just on what it produced.
{: start="3"} 

### Communication and framing

7. **Offer professionalization for non-academic jobs, not just academic ones.** Many departments run job-market workshops for the academic market (CVs, job talks, mock interviews), but very few do the same for industry. Offer the equivalent: [a resume](https://hkotek.com/blog/altac-transferable_skills/) and a LinkedIn profile, practice interviews (including technical and behavioral ones), and a session on [informational interviews](https://hkotek.com/blog/altac-informational-interview-questions/) and networking. Alumni who work in industry are a good source of volunteers for mock interviews and resume reviews.

8. **Teach the translation skill explicitly.** Have students present their work to a non-specialist in three minutes: what, how, so what. Repeat it. It helps in job interviews and in grant writing.

9. **Help students name their skills.** A short session on [describing a project as skills](https://hkotek.com/blog/translating-linguist-skills-to-tech-skills/) ("I designed an experiment, collected and analyzed data from 200 participants, and presented the results") is easy to add. Candidates are hired for the skills they bring more than for specific findings, but students often struggle to say what their training gave them.

10. **Incorporate job market prep all along the way.** Help students see how their work ties into their potential career after school, not just right before they graduate. What can they take from their project and put on their resume? What can they quantify? What jobs can it tie into? Have those conversations at the end of each course, and with advisees once or twice a year.
{: start="7"} 

### Experience

11. **Give credit for practical experience.** An internship or practicum (even a short one) for credit lets students try work outside the department and brings something back to it. In addition, or if that's not possible, talk to students about doing an internship over the summer break. If they bring it up themselves, support the initiative rather than redirecting them back to purely academic pursuits.
{: start="11"} 

## By level

- **BA:** breadth and a skills floor. Students should graduate able to work with data, explain what linguistics is for, and describe their skills outside the field.

- **MA:** the best place for applied tracks, capstone projects, and practicum placements. The shorter timeline makes career preparation a core part of the program.

- **PhD:** students need time and permission to explore careers while they're still funded. Offer practitioner contacts, opportunities to create deliverables that will translate well on a resume, and an advisor who takes non-academic options seriously. Develop a skills-first mindset and help students develop the vocabulary to translate their research experience into operational value.[^4]


## A caution

I'm describing what I look for, not a formula. Hiring depends on the team, the role, and the moment, and nobody can guarantee a student a job. What departments can do is make sure their graduates have skills they can demonstrate, a way to describe them, and some sense of where they could fit.


## Questions for faculty readers

- What is the lowest-cost change your department can make this year?
- How do we prepare students for a market where entry-level openings are fewer?
- How can faculty who haven't worked outside academia help students plan for those paths?
- What would employers need to say, or do, to help departments?

&nbsp;


*Note: this post reflects my own views, based on my experience leading a team and working with linguists and other social scientists in industry. They are not the views of my employer.*

&nbsp;

#### Notes

[^1]: The old saying holds: garbage in, garbage out. 
[^2]: R is a good alternative start, as it indicates coding ability and comfort with stats and data visualization. But our day to day happens in Python, not R. Whether a hiring manager has the time and inclination to hire a strong candidate who they know will need longer to onboard because they are less familiar with Python is a question of luck and team capacity. Not every hiring manager will allow a candidate to do the technical interview in R, and in a competitive market, there are plenty of candidates who won't require that extra onboarding time.
[^3]: I personally also absolutely notice when a faculty member has a "past students" page which *only* lists the ones they placed into academic careers, but not the rest. It sends a strong signal that those students "don't count", or aren't successful, often contrary to fact. I do realize it can be hard to keep track of where folks are employed in non-academic settings, but one can always list their first job or "as of [date]" note to account for such changes.
[^4]: Corollary: learn to see that value yourself.
[^5]: The prevalence of AI coding tools doesn't remove the need to know the language; you can't verify code you can't read. It does mean that you can go a lot farther a lot faster with even rudimentary skills. 
[^6]: This is as important as explicitly discussing the realities of the academic job market and its sparsity. It means, now more than ever, that students can't rely on industry as a 'fall back' in case their academic plans don't pan out. 
[^7]: In academia, sharing credit mostly takes the form of citations. I've seen junior academics avoid citing others to preserve a sense of "originality", without realizing that engaging with your research community is part of doing the work. It's a conversation worth having with students.
[^8]: Follow best practices for publishing data, and make sure students know any restrictions: dataset licenses, participant consent and privacy (including IRB or ethics approvals), and agreements with community members or native speakers about how data collected from them may be used. 
[^9]: Team spirit doesn't mean conformity or forced positivity. Good teammates disagree, push back, and raise problems. They do it constructively, they are respectful and easy to work with, they contribute to the shared mission, they credit and celebrate others, and they do their share of the unglamorous work, not just the most visible or impactful parts.