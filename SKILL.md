---
name: us-major-pivot-advisor
description: Recommend U.S. undergraduate application majors for Grade 11 students who originally planned UK/Hong Kong undergraduate applications with a clear subject plan, especially humanities, social science, education, communication, policy, psychology-adjacent, area studies, interdisciplinary, or less-capped majors. Use when Codex needs to help an applicant pivot from UK/HK major-specific admissions to U.S. college applications, choose Common App intended majors, avoid over-competitive majors, preserve existing activities and essays, or build a comparatively application-friendly humanities/social-science major strategy.
---

# U.S. Major Pivot Advisor

## Goal

Help a Grade 11 applicant with an existing UK/HK subject plan translate that plan into U.S. undergraduate intended majors that are credible, coherent, and comparatively application-friendly. Optimize for fit with the student's existing academic story and activity assets, not for gaming admissions with implausible majors.

This skill is for major strategy. If the user asks for a school list, use this skill first to define major strategy, then use `us-undergrad-school-selection` for college recommendations.

## Operating Rules

- Treat U.S. `intended major` differently from UK/HK direct subject admission. Many U.S. colleges admit by institution, school, or division; some admit directly to competitive programs.
- Never promise that a major is "easy." Use comparative language: `less capped`, `more narrative-friendly`, `usually less direct-admit constrained`, or `lower-risk than business/CS/engineering`.
- Preserve authenticity. Do not recommend a major that contradicts the student's transcript, activities, reading, projects, competitions, or career goals.
- Avoid switch traps. Do not recommend an easier-looking major if the real plan is to enter a restricted program later without analyzing internal transfer risk.
- Separate four dimensions: narrative fit, admission friction, academic/career fit, and future flexibility.
- For school-specific claims about capped majors, direct admission, test policy, or internal transfer rules, browse official admissions or department pages.
- When data is missing, state assumptions and label the answer as a first-pass strategy.

## Workflow

### 1. Build the Pivot Brief

Ask for missing critical inputs if they are not inferable:

- original UK/HK intended subject, plus backup subjects
- current curriculum and grades: AP, IB, A-Level, DSE, IGCSE, school GPA, rank if known
- English and standardized testing status: TOEFL/IELTS/Duolingo, SAT/ACT/AP/IB/A-Level
- activities, awards, research, writing, internship, service, leadership, and reading list
- career direction: law, policy, education, media, NGO, consulting, international relations, psychology, social research, public service, academia, or undecided
- U.S. constraints: ranking ambition, budget/aid need, ED willingness, openness to LACs, geography, and tolerance for undecided/interdisciplinary majors

If the user wants speed, continue with explicit assumptions rather than blocking.

### 2. Classify the Existing UK/HK Plan

Map the original subject into one or more U.S. story lanes:

- `policy-law-society`
- `global-regional-studies`
- `communication-media-culture`
- `education-human-development`
- `psychology-cognitive-society`
- `history-literature-philosophy`
- `sociology-anthropology-urban`
- `economics-political-economy`
- `data-social-research`
- `interdisciplinary-open-curriculum`

Load `references/major-taxonomy.md` when selecting specific U.S. majors.

### 3. Screen Major Options

For each candidate major, score qualitatively:

- `Narrative fit`: Does it explain the student's existing UK/HK plan and activities?
- `Admission friction`: Is it often capped, direct-admit, portfolio-based, quantitative-heavy, or housed in a selective school?
- `Preparation match`: Does the transcript support it?
- `Flexibility`: Can it support multiple future paths?
- `Essay usefulness`: Can it produce a specific, mature U.S. application story?

Prefer majors that satisfy at least three of these:

- connected to existing subject plan
- housed in arts and sciences at many universities
- not usually a restricted professional school major
- broad enough for U.S. liberal arts exploration
- specific enough to avoid sounding generic
- compatible with current activities without inventing a new profile

### 4. Produce a Recommendation Set

Give 3-6 major routes, not one answer. Include:

- primary recommended route
- 1-2 close alternatives
- 1-2 safer or broader alternatives
- majors to avoid or use only at specific schools
- how to phrase the intended major on Common App or school supplements

Load `references/output-template.md` for the response structure.

### 5. Add Application Strategy Notes

Explain how the major choice affects:

- personal statement and supplement angles
- activity list ordering
- ED/EA school targeting
- whether to apply undecided, interdisciplinary, or to a named major
- whether a school-specific major requires official verification

If the user later asks for college lists, pass forward the selected major lane, risk level, and avoid-list to `us-undergrad-school-selection`.
