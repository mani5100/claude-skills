# Faculty Page URL Patterns & Information Extraction Guide

## Table of Contents
1. [Faculty Directory URL Patterns](#faculty-directory-url-patterns)
2. [Contact Information Sources](#contact-information-sources)
3. [Background Information Sources](#background-information-sources)
4. [Search Strategies for Complete Coverage](#search-strategies-for-complete-coverage)

---

## Faculty Directory URL Patterns

### Standard Department Patterns
```
/people
/faculty
/people/faculty
/directory
/about/people
/team
/members
/academic-staff
```

### Computer Science Departments
```
/cs/people
/cs/faculty
/cse/faculty
/eecs/people
/computer-science/faculty
/computing/people
```

### Research Group/Lab Pages
```
/labs/[lab-name]/people
/labs/[lab-name]/team
/labs/[lab-name]/members
/research/[area]/team
/groups/[group-name]/members
/research-groups/[name]/people
```

---

## Contact Information Sources

### Primary Sources (Check First)
| Source | URL Pattern | What to Find |
|--------|-------------|--------------|
| Faculty Profile | /people/[name] | Email, office, phone |
| Department Directory | /directory | All contact info |
| Personal Website | Linked from profile | Direct email |
| Google Scholar | scholar.google.com | Verified email domain |

### Secondary Sources (If Primary Fails)
| Source | How to Find |
|--------|-------------|
| Recent Papers | Check "corresponding author" email |
| Lab Website | Often has team contact page |
| LinkedIn | May have contact info |
| University Directory | [university].edu/directory |
| ResearchGate | Profile page |

### Email Pattern Guessing
Common university email formats:
```
firstname.lastname@university.edu
firstnamelastname@university.edu
flastname@university.edu
first.last@cs.university.edu
lastname@university.edu
```

### Office Location Sources
- Faculty profile page
- Department floor plan
- Course syllabi (office hours section)
- Lab website "Contact" page

---

## Background Information Sources

### Education & Career History
| Information | Where to Find |
|-------------|---------------|
| PhD Details | CV, About page, Wikipedia |
| Previous Positions | LinkedIn, CV, About page |
| Thesis Title | ProQuest, University repository |
| PhD Advisor | Mathematics Genealogy Project, CV |

### Research Metrics
| Metric | Source |
|--------|--------|
| h-index | Google Scholar, Semantic Scholar |
| Citation Count | Google Scholar |
| Publication Count | DBLP, Google Scholar |
| Recent Papers | DBLP, arXiv, Google Scholar |

### Awards & Recognition
| Award Type | Where to Find |
|------------|---------------|
| Best Paper Awards | CV, News page, Conference sites |
| Fellowships | Faculty profile, CV |
| Academy Memberships | Academy websites, CV |
| Grants | NSF Award Search, faculty profile |

### Lab Information
| Information | Source |
|-------------|--------|
| Lab Size | Lab website "People" page |
| Current Students | Lab website, LinkedIn |
| Alumni Placement | Lab website "Alumni" section |
| Active Projects | Lab website, grant databases |

---

## Search Strategies for Complete Coverage

### Phase 1: Department-Level Search
```
[University] [Department] faculty
[University] [Department] people directory
[University] [Department] academic staff
```

### Phase 2: Research Area Search
```
[University] [Research Area] professors
[University] [Research Area] research group
[University] [Research Area] lab
[University] [Research Area] center
```

### Phase 3: Individual Discovery
```
[University] [Research Area] PhD supervisor
site:[university.edu] [Research Area] professor
[Research Area] [University] Google Scholar
```

### Phase 4: Cross-Reference
```
DBLP search for [University] authors in [area]
Google Scholar: [Research Area] [University]
Conference proceedings: [Area] authors from [University]
```

---

## Top University Specific Patterns

### US Universities

**MIT**
- CSAIL: `csail.mit.edu/people`
- EECS: `eecs.mit.edu/people`
- Email: `@mit.edu`, `@csail.mit.edu`

**Stanford**
- CS: `cs.stanford.edu/people/faculty`
- AI Lab: `ai.stanford.edu/people`
- Email: `@stanford.edu`, `@cs.stanford.edu`

**CMU**
- SCS: `cs.cmu.edu/people/faculty`
- ML Dept: `ml.cmu.edu/people`
- Robotics: `ri.cmu.edu/people`
- Email: `@cs.cmu.edu`, `@cmu.edu`

**UC Berkeley**
- EECS: `eecs.berkeley.edu/people/faculty`
- BAIR: `bair.berkeley.edu/people`
- Email: `@berkeley.edu`, `@eecs.berkeley.edu`

### European Universities

**University of Helsinki**
- CS: `helsinki.fi/en/faculty-science/faculty/computer-science`
- Research Groups: `helsinki.fi/en/researchgroups/[group-name]`
- Email: `@helsinki.fi`, `@cs.helsinki.fi`

**ETH Zurich**
- CS: `inf.ethz.ch/people`
- Email: `@inf.ethz.ch`, `@ethz.ch`

**University of Cambridge**
- CS: `cst.cam.ac.uk/people`
- Email: `@cam.ac.uk`, `@cst.cam.ac.uk`

**University of Oxford**
- CS: `cs.ox.ac.uk/people`
- Email: `@cs.ox.ac.uk`, `@ox.ac.uk`

### UK Universities
- Pattern: `/people/academic-staff`, `/staff/academic`
- Email: `@[university].ac.uk`

### Canadian Universities
**University of Toronto**
- CS: `cs.toronto.edu/people`
- Vector Institute: `vectorinstitute.ai/team`
- Email: `@cs.toronto.edu`, `@utoronto.ca`

### Asian Universities
**NUS Singapore**
- Computing: `comp.nus.edu.sg/people`
- Email: `@comp.nus.edu.sg`

**Tsinghua University**
- CS: Pattern `/faculty`, `/en/faculty`
- Email: `@tsinghua.edu.cn`

---

## Checklist: Information to Extract Per Professor

### Contact (REQUIRED)
- [ ] Email address
- [ ] Office location
- [ ] Phone (if available)
- [ ] Personal website URL

### Background (REQUIRED)
- [ ] Current title and department
- [ ] PhD institution and year
- [ ] PhD thesis topic
- [ ] PhD advisor
- [ ] Previous positions
- [ ] Major awards/honors

### Research (REQUIRED)
- [ ] All research areas
- [ ] Notable contributions/papers
- [ ] Google Scholar URL
- [ ] h-index and citations
- [ ] Current projects/grants

### Lab (REQUIRED if applicable)
- [ ] Lab name and URL
- [ ] Number of current students
- [ ] Research focus areas
- [ ] Recent graduate placements
