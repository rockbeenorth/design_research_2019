# Scientific Hiring: How Hiring Managers Review Portfolios, Resumes, and Choose Candidates

**Research on Job Applications for Digital Product Designer Positions (Fall 2019)**

*Ivan Vasilev*

---

## Abstract

As a former design manager who managed a team of 35+ product designers and hired them personally, I was looking for a quantifiable and scientific way of determining what makes a good application. Over the years, I helped several companies with their hiring efforts. I've heard all kinds of opinions and discussions on the matter, but there was never any data to back up the claims people made. I decided to do some research and designed an experiment so that there would be a quantifiable result.

I gathered applications from **243 real designers** actively looking for jobs and enlisted the help of **16 hiring managers** who agreed to rate applications for interview suitability. At least seven hiring managers evaluated each application. I timed the evaluation of **1,700+ reviews** and found that it takes less than one minute for a hiring manager to make a decision about an application and portfolio.

The research was conducted from September to November 2019.

---

## Table of Contents

1. [Results Summary](#results-summary)
2. [Methodology](#methodology)
3. [Overview & Statistics](#overview--statistics)
4. [Expert Interviews](#expert-interviews)
5. [Appendix: Job Descriptions Analysis](#appendix-job-descriptions-analysis)
6. [Dataset Documentation](#dataset-documentation)
7. [Conclusions](#conclusions)

---

# Results Summary

## Key Findings

We wanted to determine the impact of a cover letter on application success. **The impact is enormous.** More than 60% of applications will end up rejected by most experts, and some will even be marked as spam.

The main factors that influence cover letter success are:
- **Verified facts about professional achievements**
- **Understanding of daily designer routines in a team environment**
- **Knowledge and application of development technologies**
- **Precision and clarity of presentation**

### The 50-Second Rule

**Your application has 50 seconds.** This is not a typo: seconds.

The most difficult decision for experts is rejection. If an application is too complex and creates cognitive load, it's easier to send it to spam (which happened several times in the study).

Letter length does not affect decision speed—what matters is the presentation quality. Among the "Extra" group (top performers), the shortest application was 107 words, the longest was 538 words. If the narrative is engaging, interesting, yet clear and simple, more time will be devoted to it—at least out of curiosity.

**This 50 seconds includes reviewing the portfolio, if one exists.**

The general recommendation: proofread your application and understand what you want to convey to the hiring party in 30-50 seconds. Common mistakes include links to long-form stories (e.g., blog posts) and explanations of basic concepts (like how to work with Figma components or what Jobs to be Done means).

Some may find it offensive that decisions are made so quickly, but the invited experts have vast experience and trained eyes. Notably, some experts with the highest accuracy had the fastest evaluation times.

![Application Review Timeline](images/ratings_log_timeline.svg)

### Interest in Job Postings Fades Quickly

Interest in job postings gradually fades (as seen in the graph). During the experiment, we used three candidate attraction sources and in two cases saw increased traffic with gradual decline.

Interest in a job posting needs constant maintenance, and the quality of each channel's audience should be monitored.

This factor is important for the hiring side: as we learned later, experts don't have time to review incoming streams even when they urgently need people. Due to the large gap between applications arriving and evaluation, candidates lose interest or find other opportunities.

![Application Arrival Timeline](images/responses_log_timeline.svg)

### Experts Don't Have Time

As the evaluation graphs show, the vast majority of experts have only small windows of time to review applications.

Only one expert managed to consistently review candidates daily (only one expert surpassed the algorithm and evaluated 100% of applications).

### Evaluating Applications Is Exhausting

Five experts explicitly stated that reviewing large numbers of applications is exhausting work.

Implicitly, this manifested as avoidance: from the speed and distribution of ratings, it's evident that some experts rate applications in small batches within a single session. Apparently, reviewing a series of applications requires physical effort to overcome.

This relates to two factors:
- Low quality of applications (stream of consciousness, narrative rambling)
- The necessity of making decisions affecting another person's life, even in a simple yes/no format

### Candidates Focus on Themselves, Not Professional Achievements

Among applications with negative ratings, there's a prevailing trend of self-narration about skills without factual backing. If candidates discuss projects, their role in projects, achievements (or failures—the meaningfulness of the story matters), their chances increase.

### Portfolio Recommendations

**Ranking of portfolio formats (best to worst):**
1. A concise personal website with work examples
2. Behance profile
3. No portfolio at all

**Important findings:**
- Behance is impossible to view on mobile devices, and several experts reviewed applications from phones
- Cloud storage folders are a questionable solution, especially if you move files or your paid account expires and work becomes inaccessible
- Links to agency websites are a poor solution; links to specific works in a studio/company/agency portfolio are more acceptable
- App Store links without commentary are not ideal: few people will install an app and figure it out
- Dribbble wasn't part of the analysis and wasn't mentioned by experts

**Critical insight:** Cover letters will most likely be opened on a phone. If it's immediately clear that the person is suitable, chances increase. If the letter needs to be opened on a work computer, searched for, portfolio reviewed, and conclusions drawn, timelines stretch and chances decrease.

In 2019, Mobile First should already dominate, and the best designers understand this.

Three experts explicitly provided feedback about portfolio inaccessibility on phones—impossible to view.

### Experience Doesn't Guarantee Success

**Years of experience don't guarantee positive evaluation.**

Recent graduates and people with 10+ years of experience both made it into the top application group.

Long tenure negatively impacts evaluation if the letter lacks mentions/evidence of current projects and achievements from the last three years.

### What Experts Are Looking For

Despite a general understanding of the product designer role and work composition, expert needs may differ slightly: some need employees with 3D skills and interface animation, others need people with development or analytics skills.

That's why the "Probably Yes" group is quite large—applications where one or two of seven experts rejected them: either because the candidate focused on one additional skill, or because of the absence (in their narrative) of a specific skill the expert was hunting for.

**Don't invent non-existent skills**—if they're listed without supporting evidence, such lists work against you. The beauty of this research is that real people rated applications, not algorithms, and people quickly filter out fabrications or poor presentation.

Different experts seek different candidates, so if an application scores above 60%, the profile is good but doesn't fit one specific person, and chances of finding good work elsewhere are quite high.

### One Expert's Opinion Is Not Enough

As we observed, expert opinions can differ, so the ideal model for the hiring side is anonymous application review within a team.

**Example process:**
1. New application arrives
2. At least three experts independently give their ratings (no one knows how others voted)
3. Average rating is discussed as a fact

Anonymity is crucial because it excludes one team member's influence on others.

The anonymity factor removes biases. I felt this even when analyzing expert ratings: the moment I renamed real people to flower names, my attitude toward application ratings became completely unbiased.

### What Makes a Good Application

**Common features of successful applications (Extra and Definitely Yes groups):**

- Links to work or personal website
- Usually recent experience (within 1.5 years)
- Clearly expressed achievements: facts about launched projects and completed tasks instead of lists of skills and diplomas
- Context shows the person practices what they discuss (even unsuccessful projects)
- Visible experience working in a product team
- Phrasings like "I did," "I launched" instead of "My tasks included..." or "We did..."

**Warning:** If a candidate writes about tenure ("10+ years of experience") but doesn't support it with projects/facts, the tenure *hurts* them. The same applies to listing skills and tools.

### Hiring Manager Accuracy

Once all groups were calculated, I averaged all application ratings to a binary option: votes with ratings of 4 out of 7 and above were marked as YES, the rest as NO.

I compared each manager's ratings against the weighted application ratings. Each coinciding instance was counted to get ratios. If the manager's rating aligned with the majority vote, that rating was considered accurate.

**Key findings:**
- Most accurate manager: **84% accuracy**
- Least accurate manager: **62% accuracy**
- Average accuracy: **75%**

This leaves room for mistakes. By using a standardized evaluation process and involving multiple hiring managers, companies can make more informed decisions, identify the fittest candidates, and reduce possible mistakes.

![Expert Accuracy Comparison](images/accuracy_visualization-2.svg)

**Why accuracy matters:** Depending on hiring policy and processes, it's important to consider whether one person or a team performs initial filtering. We can extrapolate from the experiment that, on average, there's a **25% probability of filtering out good candidates or letting less fit ones through.**

---

# Methodology

## Experiment Design

### The Top of the Hiring Funnel

The research focused on the top of the hiring funnel, examining:

1. **Job description** — Accessibility: how easy it is to find; Quality: clear working conditions and task descriptions
2. **Accessibility of employer contact** — Candidate knows where to send application, feedback form exists
3. **Application processing technology** — Manual processing (messengers, email) or systematic work using ATS (Applicant Tracking System)
4. **Decision speed** — With high demand for employees, it's logical to expect in-demand specialists to quickly leave the hiring market
5. **Qualification and expertise of the receiving side** — Important to select the maximum number of suitable applications

### Study Parameters

| Parameter | Value |
|-----------|-------|
| Number of hiring managers | 16 |
| Total applications analyzed | 243 |
| Looking for work | 228 |
| Participated out of curiosity | 15 |
| Minimum votes per application | 7 |
| Maximum votes per application | 8 |
| Evaluation period | September-November 2019 |

### Participating Companies

Experts came from leading product companies:
- **Yandex** — Art Director, B2C Services
- **Mail.ru Group** — Design Director, Head of Service Design, Head of UX Research
- **Sberbank** — UX Research Team Lead
- **Intercom** — Design Manager (Dublin)
- **Miro** — Product Design Manager (Perm, Amsterdam, San Francisco)
- **Revolut** — Senior Product Owner (London)
- **Alfa-Bank** — Head of Product Design
- **Russian Post** — Design Director
- **MTS** — Design Director
- **QIWI** — Head of Designers
- **Acronis** — Senior Director of Design (Singapore)
- **TRA Robotics** — Design Director (London)
- **CreativePeople** — Design Director

### Expert Selection Criteria

1. **Primary criterion:** The person must have made hiring decisions for product team designers within the last six months
2. **Secondary criterion:** Gender-balanced expert team (8 male, 8 female)

This condition was supported by the evaluation algorithm: each application received at least two ratings from female experts, two from male experts, then control votes without considering expert gender: at least one but no more than three. In total, a maximum of seven votes, though in practice sometimes eight if experts saw an application at approximately the same time.

### Rating System

**Voting methodology:**
- Each application was shown to experts in random order
- Equal distribution of first four votes between male and female experts, then three votes from any gender (optional)
- After seven votes, application was removed from the rating pool
- Experts had three buttons: **Yes**, **No**, **Spam**
- Experts answered the question: "Advance this candidate to the next stage?" — Yes/No
- "Spam" was intended for marking applications not meeting job requirements (from expert's perspective)

**Vote weighting:**
- Yes = +1
- No = -1
- Spam = -10

**Spam correction:** If one expert marked an application as spam but others gave positive or negative ratings, that specific rating transforms to rejection ("No" with weight -1). Absolute spam includes only applications marked as spam by all experts.

![Counting Application Weight](images/fig_01.svg)

### Application Form Fields

- Email for feedback (confirmation required for participation)
- Looking for work (yes/no)
- Cover letter text without length limits but without special formatting; file attachments prohibited

**Experts only saw the application text** without explicit indication of whether the author was job-seeking. Applications could be fictional, which hypothetically could work as an anonymization method (one could present as another person and see the rating of a fictional character).

### Inbox Emulator Interface

Hiring managers saw a feed with applications. They could tap on the portfolio link (if available), see the preview of an application, and vote. Managers were assigned to applications randomly.

**Design choice:** Hiring managers could see five applications at a given moment. After rating a batch of five, they could proceed to the next five. This was a deliberate design choice to ensure all applications were rated. In reality, managers might look at a wall of applications and filter through them (e.g., only those with portfolios). The goal was to learn what makes a good application, so the UI was a limiting factor.

---

# Overview & Statistics

## Application Distribution

![Groups Distribution](images/groups%20distribution.svg)

### Six Result Groups

| Group | Count | Percentage | Description |
|-------|-------|------------|-------------|
| **Extra** | 8 | 3.3% | *All* experts would advance to the next stage |
| **Definitely Yes** | 20 | 8.2% | More than 80% positive votes |
| **Probably Yes** | 62 | 25.5% | 50% to 80% positive votes |
| **Probably No** | 52 | 21.5% | 30% to 50% positive votes |
| **Reject** | 97 | 39.9% | Less than 30% positive votes |
| **Spam** | 4 | 1.6% | All experts marked as spam |

### Detailed Group Statistics

#### Extra Group (8 applications, 3.3%)
These candidates have the best chance of finding work: all experts who saw their applications unanimously would advance them. Interestingly, both a well-known design manager and a recent graduate made this group.

| Metric | Value |
|--------|-------|
| Looking for work | 7 of 8 |
| Average review time | 63.9 seconds |
| Min/Max time | 22.2 / 158.8 seconds |
| Average word count | 276 words |
| Word count range | 107-538 words |

#### Definitely Yes Group (20 applications, 8.2%)
This small group of candidates would definitely be invited to an interview.

| Metric | Value |
|--------|-------|
| Looking for work | 18 of 20 |
| Average review time | 54.6 seconds |
| Min/Max time | 26.1 / 100.6 seconds |
| Average word count | 262 words |
| Word count range | 74-795 words |

#### Probably Yes Group (62 applications, 25.5%)

| Metric | Value |
|--------|-------|
| Looking for work | 58 of 62 |
| Average review time | 59.8 seconds |
| Min/Max time | 18.3 / 134.1 seconds |
| Average word count | 197 words |
| Word count range | 44-800 words |

#### Probably No Group (52 applications, 21.4%)

| Metric | Value |
|--------|-------|
| Looking for work | 48 of 52 |
| Average review time | 54.2 seconds |
| Min/Max time | 19.4 / 141.7 seconds |
| Average word count | 220 words |
| Word count range | 2-671 words |

#### Reject Group (97 applications, 39.9%)

| Metric | Value |
|--------|-------|
| Looking for work | 93 of 97 |
| Average review time | 59.6 seconds |
| Min/Max time | 18.8 / 153.1 seconds |
| Average word count | 163 words |
| Word count range | 4-713 words |

#### Spam Group (4 applications, 1.6%)

| Metric | Value |
|--------|-------|
| Average review time | 45.3 seconds |
| Min/Max time | 31.1 / 59.4 seconds |
| Average word count | 184 words |
| Word count range | 1-715 words |

## Expert Voting Patterns

### Rating Timeline

- Access to applications granted: October 7, 2019
- First vote: October 7, 2019
- Last vote: November 10, 2019

![Rating Timeline by Gender](images/ratings_log_timeline_by_gender.svg)

The graph shows experts found it most convenient to review applications in large batches, especially toward the end of the experiment.

During these weeks, experts managed to go on business trips and vacations, launch several educational programs (courses and corporate schools), speak at conferences, get sick, change jobs, and move to other countries. For almost everyone, this activity supplemented their work (except vacations and those officially unemployed at the time). In other words, application review was as close to real conditions as observed in other companies under real circumstances. Some did review applications daily as they arrived.

While average decision speed (including time for reviewing letters and links) usually stays within one minute, the process requires significant emotional involvement (feeling of great responsibility, even within an experiment).

### Understanding Expert Accuracy

Given the distribution into groups and expert votes, we can understand how "accurately" experts guessed application groups. Here, experts needed to balance between votes for and against. The higher the share of votes for groups 1-3 (Extra, Definitely Yes, Probably Yes), the more accurately the expert works.

**To exclude personal brand influence on rating perception, I replaced real names with flower names.**

![Expert Accuracy Visualization](images/accuracy_visualization.svg)

**Important context:** All experts have their own approach to hiring: some will let more people through the first stage to increase flow (e.g., hiring for multiple teams simultaneously), others will reject the majority because they're seeking a specific candidate. Therefore, accuracy is more an indicator of hiring approach than a definition of expert skill.

### Individual Expert Statistics

*(Experts are anonymized using flower names)*

| Expert | Total Votes | Accuracy Highlights |
|--------|-------------|---------------------|
| Crocus | 243 | Evaluated 100% of applications |
| Daisy | 229 | High volume, mixed precision |
| Tulip | 223 | Consistent evaluation pattern |
| Iris | 220 | Balanced approach |
| Mint | 216 | High engagement |
| Buttercup | 115 | Moderate volume |
| Gladiolus | 85 | Selective evaluation |
| Rose | 46 | Focused approach |
| Poppy | 45 | Lower volume |
| Chamomile | 45 | High Extra group hits |
| Peony | 40 | Moderate participation |
| Hyacinth | 38 | Selective |
| Violet | 36 | High precision rate |
| Fern | 29 | Limited participation |
| Cactus | 27 | Minimal evaluation |
| Petunia | 8 | Lowest participation |

### Expert Evaluation Conclusions

Despite distribution into groups, many experts would advance applications that other experts would send to spam. This can be explained by differing requirements and expectations, so even applications in the "Probably No" group have chances—someone somewhere will advance such an application to the next funnel stage.

It's known that some experts contacted candidates during the evaluation process. The time factor can have a decisive influence on candidate availability: whoever contacts faster will likely gain an advantage in negotiations and subsequent employment.

---

# Expert Interviews

## Survey Questions

All experts were asked standard questions during application collection:

1. How many product designer positions are usually open?
2. What drives growth or constantly open positions?
3. What products do you work on?
4. Who uses the results of your company's designers' work, and where?
5. What does a product designer influence in your team/product/company?
6. What should someone do to work with you?

---

### Kostya Gorsky — Design Manager, Intercom (Dublin, Ireland)

**How many product designer positions are usually open?**

Right now we're looking for a product designer and content designer in Dublin, plus a design manager in San Francisco. There are almost always some open roles.

**What drives growth?**

The company is growing quite rapidly!

**What products do you work on?**

We're reinventing how businesses communicate with people. We want any company to be able to quickly and humanly chat via messenger, making communication personal. So we're building a messenger for businesses, plus products that allow companies to communicate with people at scale through it—team inbox, bots, marketing automation, etc.

**Who uses your designers' work?**

Tens of thousands of businesses from various industries worldwide—from startups to airlines—and millions of their users!

**What does a product designer influence?**

- Which tasks we'll solve next and why
- What the solution will be—the actual product design
- In what form we'll ship it and how we'll announce it
- What we'll do with it afterward

**What should someone do to work with you?**

Send a portfolio link with several strong product cases in response to one of the vacancies posted at the bottom of intercom.design.

---

### Vladimir Zimin — Design Director, Russian Post (Moscow)

**How many positions are open?**

I currently have 5 or 6 open positions. These are B2B products, the Post website, marketplace, internal products, and mobile app. I think 1-2 positions will always be open, but first we need to staff the necessary minimum.

**What drives the need?**

The main reason for hiring now is forming the Post's IT division called "Postal Technologies." Some competencies are just appearing at the Post, some are being reimagined, and my current goal is to assemble a core designer team that will determine the development direction of our digital products for the next several years.

**What products do you work on?**

We have several product directions. Of course, these are services for all Russian residents—the mobile app and Post website. Through them, you can track shipments, process and pay for packages, receive government mail, and so on. Plus we're constantly inventing something new.

The second direction is working with legal entities. The Post not only integrates with major internet platforms like Ozon, IKEA, eBay, Tmall but also gives small and medium businesses tools for sending orders to customers even in the most remote and inaccessible corners of our country. We're actively learning to work with foreign clients and developing courier delivery.

Another huge direction is internal systems. We have a vast pool of software products for logistics, sorting, warehouse inventory management, plus super-important programs for branch operators and mail carriers. All this wealth requires careful handling and maintenance.

**Who uses your designers' work?**

It's no exaggeration to say our target audience is the entire country. Some figures: about 13 million mobile app downloads, daily website audience of about 1 million, about 10 million shipments pass through our B2B service monthly, and the combined audience of our internal applications is about 350,000 people.

**What does a product designer influence?**

A lot depends on the specific designer. I try to invite people who are ready to look at the product more broadly than as a set of forms and screens, who are ready to dig deeper and change company processes, conduct research and share results.

Not everything works yet, but we're not giving up and staying optimistic. It helps that there are many caring people around, ready for change.

**What should someone do to work with you?**

I don't have a universal answer. Talk to me, show your interest in the work, convince me you're ready to take responsibility for the product. At least that's a start.

---

### Anastasia Popova — Head of Product Design, Alfa-Bank (Moscow)

**How many positions are open?**

We currently have 37 product designers, but by mid-2020 we plan to grow to 45. Some positions are already posted as open vacancies, some are only planned for hiring. In large companies, opening positions relates to budget formation periods and happens several times a year. Passive search runs constantly to have a list of candidates ready to work with us for quick hiring. When a designer enters active job search, the time from market signal to new company selection can shrink to a couple of weeks, and a large company might simply not keep up.

**What drives growth?**

Part of this impression comes from passive search. Digital business at the bank doesn't stand still. Directions related to new products, communication, and technology trends are developing. Accordingly, teams form and resources are sought. New positions appear at the intersection of disciplines. For example, CX-designer who connects customer experience across different channels (website, internet bank, mobile apps, branch, courier, etc.) with functional capabilities, looking for pain points and new needs.

Sometimes people leave—that happens too—but we have a strong "alumni" community. We stay connected and meet periodically.

**What products do you work on?**

We're a bank with many business products: basic financial products and services (daily banking), investments and financial planning, R&D experimental directions. The market most notices Alfa Mobile for individuals, and for legal entities both channels are relevant: Alfa Business Mobile and internet bank. For 2020+ we have big plans for personalization, developing customer understanding and communication.

**Who uses your designers' work?**

Mobile applications are most popular among our clients. For example, Alfa Mobile on iOS and Android serves a combined 5 million ordinary people for bill payments and transfers, savings and investments. About 650,000 clients actively use the website for the same operations. 1.25 million companies use our business products across channels.

**What does a product designer influence?**

In our worldview, a designer is a co-product person. They don't calculate business cases, but understand for whom, what, and why they're doing something, how it might work, and what needs to be done to test their hypotheses. This affects both relationships within the development team, where designers can work with analytics, justify the need for research and go to the field or watch "behind the glass" of the testing lab, and cross-team interaction: workshops, design system development, and community.

Business is ready to drive ideas, as long as they're justified and bring practical benefit. For example, design sprints appeared about 2 months ago on the initiative of mobile designers. Our Alfa Mobile platform lead designer Slava Kirzhaev dove into the methodology on his own initiative, ran a pilot and refinements. Now we understand specifics, applicability to regular work, and are scaling to other product directions.

**What should someone do to work with you?**

Don't be afraid to experiment, try new things, and show potential. And at minimum, write to me!

---

### Vlad Zelinsky — Product Design Manager, Miro (Perm, Amsterdam, San Francisco)

**How many positions are open?**

In product, at least one position is always open, and currently three, plus two more in marketing. Total 5, some in Russia, some in Netherlands.

**What drives growth?**

The company grows x3 every year, in people about x1.5—new teams form, new directions and offices open. Now we're assembling the first product team in Amsterdam to work on Enterprise plus expanding in Perm.

**What products do you work on?**

Miro is a platform for collaborative work. We have 3,000,000 users worldwide, including from top companies like Netflix, Spotify, IKEA, etc. This is very inspiring: you help great people invent new significant things by creating the best tool for collaborative work—that's our mission.

Also, Miro is an international company not only in terms of market and clients but also team. Perm, Amsterdam, San Francisco, and Los Angeles—it's an interesting experience, given that we invest heavily in culture, so people are maximally close in values regardless of location, making interaction comfortable.

**What does a product designer influence?**

A designer influences everything a person interacts with—from a button and flow to a new initiative at the company level, if they understand what effects or problems we're solving, how results are measured, and why this is a higher priority than everything else. Someone might be surprised: "What about product manager work?" It's all one thing: we make a product that people use, not knowing who made which decisions. So the focus of attention and effort application depends on the level at which the designer is ready to work. What remains invariably in the product designer's responsibility is the experience people get from interacting with the product.

The result of a product designer's work is in production.

**What should someone do to work with you?**

Know what you want, be able to honestly and directly voice it, understand what value you can bring to the team and product. If we match—it will be interesting and challenging.

---

### Alexey Chupin — Design Director, MTS (Moscow)

**How many positions are open?**

In the last six months, we've never had fewer than 2 constantly open positions. Now there are 7.

**What drives this?**

Few people in the market understand why a telecom operator needs designers at all, and even less why there are already a hundred working.

The thing is, MTS telecom today is one of nine business directions—MTS Mobile. We also have a bank, digital products for life, home services, services for large and medium business, IoT for business, services for small entrepreneurs, MTS TV/Media content production and delivery, and Cashback loyalty program.

We're building product ecosystems in three large segments. There are already over 200 products. That's two products per designer. Plus, there are 60 developers per designer. So we're far from the hiring limit.

**What products do you work on?**

For example, we're creating a product ecosystem for small business. We identified this segment's needs and are creating products for those needs. Making small entrepreneurs' lives more convenient, simplifying their daily operations, helping them get on their feet is a great task and responsibility.

Or, creating a telemedicine service, giving patients from regions access to second opinions from highly qualified capital doctors and avoiding medical errors when there are doubts about diagnosis.

Or helping people save on trainers and exercise with a virtual trainer that analyzes exercise correctness via camera.

Or making communication services transparent and honest, creating clear functionality in the My MTS self-service app for MTS Mobile subscribers.

Or helping people save on purchases, creating a convenient MTS Cashback product.

**Who uses your designers' work?**

These products are used by tens of millions of people across Russia. Both clients from 78 million MTS Mobile subscribers and clients of other Russian cellular operators. MTS is gradually opening its products, making them available without MTS Mobile binding.

My MTS in 2018 had an audience of 26 million users and entered the top 10 popular apps in the Russian AppStore. This became possible thanks to the efforts of a strong product team that makes the product based on extensive research and analytics.

**What does a product designer influence?**

The designer's role in MTS product teams has grown to the product manager level. Today MTS designers are ambassadors who translate the company's design strategy within the team, the main postulate of which can be described as: design products based on research and analytics data.

Thanks to designers, the company got its own UX laboratory, and the combined efforts of the product culture development center and design center increased the number of conducted research by 5x over the past year.

The increased role of design was reflected in the company structure—a Design Center appeared and the position of its head, responsible for this expertise, was made directly subordinate to the First Vice President of Customer Experience and Marketing.

MTS top management chose a course toward detoxifying the operator business, building an ecosystem of convenient telecom and non-telecom services. With design expertise, this goal becomes more achievable.

**What should someone do to work with you?**

To work as a designer on the MTS team, you need a portfolio of cases that tell how the candidate finds and solves user problems. How they build the user journey, choose some interface elements over others, how well they understand product marketing and unit economics, how systematically they think, and finally, how well developed their emotional intelligence and user emotion design skills are.

This portfolio is reviewed by Art Directors of business directions who invite candidates for in-person or Skype interviews. If there's chemistry, if the candidate fits the checklist, they're invited to work at the company.

---

### Denis Kortunov — Senior Director of Design, Acronis (Singapore)

**How many positions are open?**

We don't have constantly open positions, but we quite often look for new designers. Currently our design team is 25 people in Moscow, Sofia, and Singapore. But you can join us without a vacancy. You need to be great and want to join us.

**What drives growth?**

Acronis is growing quite actively but is still fairly small—1,500 people worldwide. We have new products and new tasks, so we need product designers. Plus, there's transformation happening: the company is transitioning from data protection to cyber protection.

**What products do you work on?**

Large and complex data protection products. You need to be an engineer and understand computers, networks, mathematics, and so on fairly well. We have real techno-hardcore! Often the interfaces we work on have no competitor analogues and everything needs to be invented from scratch. You can't just look at "how others solve this problem."

**Who uses your designers' work?**

5 million home users worldwide + 500 thousand businesses. 80% of Fortune 500 companies use our products. Main markets: Western Europe, USA, Asia.

**What does a product designer influence?**

We're a small company, so you can influence a lot. Designers are involved from the earliest stages of product creation. Together with product managers, they can make decisions about what the product will be.

**What should someone do to work with you?**

Write me an email at denis.kortunov@acronis.com. Though right now we can only offer positions in Sofia and Singapore.

---

### Sasha Ermolenko — Head of Service Design, Mail.ru Group (Moscow)

**How many positions are open?**

My team currently has 2 open positions: a product designer and a communications designer, whom we want to grow into a product designer.

**What drives growth?**

The product designer position relates to growth—we're mastering new projects and directions. The communications designer position relates to team changes—we need someone who will purposefully develop visual language while diving into products and their communication.

**What products do you work on?**

My team currently works on Mail, Cloud, Calendar, Media, business products, and the Paradigm Design System. All our products have long histories and all basic audience needs are already covered, so we always face non-standard tasks that are interesting to solve. Inventing what the digital life of millions will be and making it great and technological—that's what drives me and my team.

**Who uses your designers' work?**

Millions of people across Russia use our product interfaces, including people with disabilities and vision problems, whose needs we also consider in our work.

**What does a product designer influence?**

A designer is an important participant in product work. They create a coherent, quality user experience from scattered, sometimes contradictory requirements, helping users solve their tasks and businesses achieve their goals.

In the product, there's no strict division of responsibility—there are certain roles, but anyone can propose solutions. That's what I love about working here. It doesn't matter what expertise and tools you work with; if you can effectively apply them and it makes our shared result better—you'll be heard.

**What should someone do to work with you?**

I value product thinking and holistic approach to user experience. Understanding that a product in the user's mind is always something indivisible into UI/UX, backend or frontend. I value visual cultivation and good taste, because these qualities are hardest to develop and form over years. I value high standards in work and self-attitude. Courage in striving to go your own way and absence of barriers in explaining your actions and their goals to others. I value active civic and social position, ability to subtly sense changes in the world around.

In other words, I look for people close to me in spirit, and portfolio, resume, and interview either confirm this or not.

---

### Yulia Urasova — Head of Designers, QIWI (Moscow)

**How many positions are open?**

Almost always 1-2 positions are open. We hire about 2-3 designers per year.

**What drives this?**

We publish vacancies in several cases:
- A new direction appeared in the product. We're building a new team and looking for a designer.
- A new role and responsibility appeared that didn't exist before. That's how we got a designer responsible for visual style consistency across all QIWI products and design system creation.
- A new project or product appeared. Recently we decided to make a new CRM for the call center.
- Previous designer changed their role. For example, became a designer manager, like me.
- An employee left. That happens.

**What products do you work on?**

QIWI has 3 big directions: B2C, B2B, and Sovest.

B2C includes QIWI Wallet for payments, QIWI Terminals for cash payments, QIWI Bonus for purchases with cashback, QIWI Piggy Bank for convenient money collection, QIWI Donate for streamer donations, QIWI Teamplay for esports tournaments.

B2B is a set of payment services for business. We provide acquiring, API, and create custom services for companies of any level: from travel agencies to large banks.

Sovest is the first installment card in Russia. Its business model differs from credit cards and other installment plans. Creating a new financial product and changing the market is a challenge.

**Who uses your designers' work?**

Our products are used across Russia and Kazakhstan. QIWI Wallet alone has 20 million users. These are ordinary people from all over Russia. Through our website and apps, they pay loans, top up their Steam accounts, pay for webmaster services, top up their balance for betting on their favorite football team. Wallet is like a large platform for making payments. Each segment uses it differently. Creating such a product is incredibly difficult but very interesting.

**What does a product designer influence?**

QIWI has a peculiarity—you can do anything here. Really anything. The office environment is very open and friendly. A designer can talk to any company top manager, ask about strategy, and suggest an idea.

At the product level, you can see how one designer researches a new user segment with product managers, formulates hypotheses, and tests them. There's a designer who created a design system from scratch and convinced all developers to adopt it. At our company, a designer is responsible for user experience. If that requires changing a call center script, they can do that too.

Within the team, a designer like everyone else works on processes, efficiency, and team awareness. This week all designers have a shared activity—we're describing our role in the company, what we're responsible for, and what results our work produces.

**What should someone do to work with you?**

At QIWI we expect proactive and independent people. A designer must have empathy and the ability to organize people around them. It's important that uncertainty doesn't scare them but causes a desire to figure things out. I pay attention to how well a designer understands business and product components, how they make decisions and explain them. We're close to those who hear others and know how to work in a team.

---

### Nikolay Berezovsky — Senior Product Owner, Revolut for Business (London)

**How many positions are open?**

About 20 designers for different products. From marketing teams to internal systems.

**What drives growth?**

Explosive product and company growth. Until some point, the team stayed around 10-15 designers, illustrators. Revolut is quite unique in its growth example.

**What products do you work on?**

International challenge, products used by millions of people every day. Finance, personal and corporate, is a sphere where the need is clear and competition is about how well this or that company helps solve user problems.

**Who uses your designers' work?**

Europe, Australia, with plans for States, Canada, Singapore, Hong Kong, Japan.

**What does a product designer influence?**

Each team member is considered a product owner. Regardless of how long you've worked at the company, your age, career list or industry experience, your idea equals others'. Of course, there's a set of parameters by which teams validate them. Testing each one is an expensive pleasure.

**What should someone do to work with you?**

Technically—know English and apply at revolut.com/careers with a note "Nik B is calling" (that makes it easier for me to find you). And for us to like each other: be very logical, be able to break down any story into pieces, be hungry for bigger challenges, not afraid to look wider, care for those around you, take more responsibility, and finish work to completion.

---

### Yuri Vetrov — Design Director, Mail.ru Group (Moscow)

**How many positions are open?**

2-4 simultaneously across different company divisions.

**What drives growth?**

In my team, 1-2 people changed per year for various reasons (more often relocation, because we worked closely on designer development and had many growth points inside). New positions come from launching new products or expanding work on current ones. Less often—new competencies (for example, we started doing more illustrations internally).

**What products do you work on?**

My team was responsible for ~25 products: main page, Mail, Cloud, Calendar, 14 media projects, Answers, Marusia, Search, browser, Mail.ru for business, plus cross-portal rules and part of My.com.

There's a classic book by Victor Papanek "Design for the Real World" about making ordinary people's lives better. The company's products are used by tens of millions of people and their daily lives will become simpler through improving these products. For me, this is a worthy task and challenge.

**Who uses your designers' work?**

Users work with the results of the entire product team, not just designers. Total audience of Mail.ru Group products is about 150 million people monthly.

**What does a product designer influence?**

Here we can rather highlight different phases of product work and designer involvement in them. A strong product designer understands in which phases problems with designing and implementing good design can arise, will get involved, and solve them.

**What should someone do to work with you?**

Respond to a vacancy, have a good portfolio and at least somewhat relevant work experience, adequately complete a test assignment, and reason thoughtfully during the interview.

---

### Alina Ermakova — UX Research Team Lead, Sberbank Online (Moscow)

**How many positions are open?**

More than 30.

**What drives growth?**

Many processes are being transferred to digital, new business directions are opening, companies are being bought from the market into the ecosystem, new innovative competency directions are opening.

**What products do you work on?**

Sberbank Online. Why it's cool: now SBOL is already an ecosystem including about a hundred different processes and products. SBOL is a platform where all cutting-edge bank products and services and its subsidiaries are launched. There are many experiments and trends for design and user experience development in SBOL. We have a great team, determination, and ambition. We set design trends in the Bank.

**Who uses your designers' work?**

SBOL has 50 million clients, plus there are websites, ATMs, terminals, and new secret products on voice/AR/robotics, etc. Sberbank's audience is 90 million. There are also internal systems and services for 250,000 employees.

**What does a product designer influence?**

Task setting, research, design, development, product development, new production launches, redesigns.

**What should someone do to work with you?**

Learn UX basics, sometimes UI skills are also useful, be a usability expert or facilitator. Want to lead people, develop a lot, always know that other points of view exist, and never stop researching everything around you.

---

# Appendix: Job Descriptions Analysis

## Common Candidate Requirements

These requirements were compiled from real published vacancies: we selected frequently occurring themes/requirements/wishes, grouped them, and organized them. We analyzed eight vacancies from companies with in-house product development. Original descriptions were taken from open sources—official company websites and verified social media profiles.

### Experience Requirements

**Optimal experience: 3 years.** Experience in product teams and startups is a plus.

### Portfolio Requirements

**Portfolio:** web, mobile, preferably launched/real projects. Depth/quality of launched project development is more important than quantity.

### Tools & Technologies

*Listed alphabetically:* "graphics tools," Abstract, Adobe XD, Excel, Figma, Framer, Principle, Sketch, Zeplin.

### Design Skills

**Typography and attention to detail** are considered manifestations of attentiveness.

### Soft Skills & Teamwork

The most frequently stated candidate requirements:

- Independence
- Accepting criticism
- Evidence-based decision making (numbers, research, logical conclusions)
- Presenting solutions to team/stakeholders
- Training/engaging team around CJM development, etc.
- Agile methodologies
- Testing skills, including target audience interviews
- Understanding metrics: from definition to tracking and action correction based on results
- Web technologies (HTML, CSS, JS, React) and mobile platforms (Android and iOS)

### Rare but Interesting Requirements

- Write grammatically correct Russian
- Ability to find, locate, and read necessary information in English

---

# Dataset Documentation

**Anonymous data** in the form of numbers and statistics is published for everyone.

It would be great if someone wanted to verify our calculations.

**Important notes:**
1. **Spam:** The number of votes and applications differs. If an expert sent an application to spam in frustration, but other experts gave either "yes" or "no," the rating transforms to "no." Absolute spam includes only applications marked as spam by all experts.
2. All experts are named after flowers instead of real names. I believe it's not important who voted how: in a real hiring situation, you'll most likely never know who in the company actually voted for your application.

## Data Files

### Expert Statistics — `experts_stats.csv`

| Field | Description |
|-------|-------------|
| `expert_id` | Unique expert identifier |
| `nickname` | Expert pseudonym (flower name) |
| `gender` | Expert gender (`male`/`female`) |
| `spams` | Number of applications marked as spam |
| `nays` | Number of applications marked as "no" |
| `yays` | Number of applications marked as "yes" |
| `votes_sum` | Sum of all votes |
| `negative` | Sum of negative votes (no + spam) |
| `spam_time` | Average time spent on "spam" rating |
| `nay_time` | Average time spent on "no" rating |
| `yay_time` | Average time spent on "yes" rating |

### Application Statistics — `responses_stats.csv`

| Field | Description |
|-------|-------------|
| `response_id` | Unique application identifier |
| `group` | Which group the application landed in: |
| | `0`: Extra (x = 100%) |
| | `1`: Definitely Yes (x > 80%) |
| | `2`: Probably Yes (50% < x < 80%) |
| | `3`: Probably No (30% < x < 50%) |
| | `4`: Reject (x < 30%) |
| | `5`: Spam (all spams) |
| `spams` | Number of "spam" votes (sum of all expert ratings) |
| `nays` | Number of "no" votes (sum of all expert ratings) |
| `yays` | Number of "yes" votes (sum of all expert ratings) |
| `votes_sum` | Number of votes (ratings) for the application |
| `score` | Rating score |
| `mean_time_sec` | Average time experts spent on the application decision |
| `word_count` | Approximate word count in application (link addresses included, punctuation excluded) |
| `need_reply` | `True` if user indicated they're looking for work, `False` if participated out of curiosity or forgot to select option |
| `updated` | Last record change date: either email confirmation or application save during creation |

### Vote Distribution by Days — `votes_by_days.csv`

| Field | Description |
|-------|-------------|
| `expert_id` | Unique expert identifier |
| `gender` | Expert gender (`male`/`female`) |
| `vote_date` | Voting date |
| `spams` | Number of applications marked as spam |
| `nays` | Number of applications marked as "no" |
| `yays` | Number of applications marked as "yes" |

### Vote Sequence and Rating Weights — `votes_log.csv`

| Field | Description |
|-------|-------------|
| `response_id` | Unique application identifier |
| `expert_id` | Unique expert identifier |
| `gender` | Expert gender (`male`/`female`) |
| `vote_weight` | Vote weight: `-10`: spam, `-1`: no, `1`: yes |
| `time_voted` | Application rating time |

---

# Conclusions

Of course, the experiment doesn't reflect the full picture of the hiring process and is far from real actions. Nevertheless, unlike surveys and opinions, we researched real data from real people and objective *actions* of experts.

That is, here one had to read, understand, follow links, look, and make decisions.

**Actions speak for themselves and better than words.**

---

## Additional Insights

At the moment of sending results to participants, we launched a new experiment—we invited candidates to rate each other, and more than half of participants supported the idea in the first days after the mailing.

Some applications have 20-30 ratings, and at such quantities one can confidently speak of statistics: such a rating will likely be close to expert. We plan to verify this.

---

The exercise of rating other applications gives candidates a huge amount of ideas and understanding of how the incoming stream is seen from the employer's side.

It becomes an ideal training simulator for candidates: while rating other candidates, you train to recognize negative patterns (what not to do) and form your future self-narrative.

---

We believe this form of anonymous feedback will work best for candidates aiming to find their dream job.

It's better to get feedback and learn to write about yourself and your projects than to send standard resumes that don't convey much.

Each candidate is unique, and the story about yourself, self-presentation—is the most important skill.

We're not calling to "sell yourself," but concise presentation of material and practice—is the key to success in a designer's daily work, isn't it?

---

## A Note on Test Assignments

Let's simplify the statistics and reflect.

Out of ten applications, seven will be rejected even without a test assignment.

Two will raise questions from some experts and something will need to be checked: either through an assignment, or a conversation, or the assignment itself will be a check and/or a way to reject this pair.

One out of ten will be wanted by several companies immediately, and with the right price/quality ratio, this one can refuse assignments and still receive a job offer.

All this is valid with the global caveat that primary filtering is done by experts of the level stated in the research (active practitioners holding top positions in their companies).

I researched the test assignment question with global employers: Facebook and Google.

There are no test assignments there, and this is emphasized especially.

At the same time, candidate filtering through a series of interviews, with clear candidate preparation and diverse help in processes, is perfected.

Which may lead us to conclude that a test assignment may be a sign of imperfect processes in a company, or lack of necessary competencies in the receiving experts, or, finally, lowered requirements for candidates who are thus given a chance to somehow show themselves.

The whole topic of test assignments is quite speculative, many opinions but we haven't found detailed research yet. We'd be happy to conduct one in partnership with interested parties!

---

## Future Research Directions

In the future, we'd like to enrich the research with job description ratings (how attractive job descriptions are to candidates without mentioning company names and compensation amounts).

We have many ideas for future research—we'd be glad for collaboration and any meaningful participation in future projects!

---

## Machine Learning Experiment

At the end, I trained a simple ML model that predicted whether an application was in line with "good application" or not with **75% accuracy**—matching the average human expert accuracy.

This demonstrates the potential for using data-driven methods to improve the hiring process.

---

*Research conducted September-November 2019*

*Ivan Vasilev*
*rockbee@rockbee.com*

---

**License:** This research and data are published for educational and research purposes.
