# Claude Skills for Academic & Professional Success

A curated collection of Claude Code skills designed to help students and professionals with academic applications and career development.

## Overview

This repository contains three powerful Claude Code skills that streamline the graduate school application process and professional networking:

1. **Professor Finder** - Discover potential MS/PhD advisors
2. **Professor Email** - Craft compelling first-contact emails
3. **LinkedIn Post Creator** - Create engaging professional content

---

## Skills

### 1. /professor-finder

**Find professors and faculty members for MS/PhD applications**

The Professor Finder skill helps students discover potential advisors by comprehensively searching university websites, crawling faculty pages, and extracting detailed professor information filtered by research domain.

#### Key Features

- **Comprehensive Search**: Finds ALL professors in your research domain, not just a few
- **Detailed Profiles**: Extracts complete information including:
  - Contact information (email, office, phone, website)
  - Educational background and career history
  - Research areas and current projects
  - Publications, h-index, and Google Scholar profiles
  - Lab information and current PhD students
  - Awards, honors, and notable contributions
- **Smart Filtering**: Searches across all faculty ranks (Assistant, Associate, Full Professors)
- **Actionable Recommendations**: Provides tailored suggestions based on your preferences

#### When to Use

Use this skill when you need to:
- Find potential PhD or MS advisors at specific universities
- Discover faculty members working in your research area
- Get comprehensive background information on professors
- Identify research groups and labs in your field
- Find contact information for academic outreach

#### How It Works

1. Provide the university name and research domain
2. The skill performs exhaustive searches across multiple sources
3. Extracts complete profiles for every matching professor
4. Presents organized results with contact details and research backgrounds
5. Offers recommendations based on experience level and research fit

---

### 2. /professor-email

**Write warm, professional first-contact emails to professors**

The Professor Email skill helps you craft compelling, personalized emails to professors for graduate school applications. It analyzes your CV to demonstrate genuine research alignment and creates emails from your first-person perspective.

#### Key Features

- **CV-Powered Personalization**: Extracts your background using the /pdf skill
- **Alignment Verification**: Ensures your background matches the professor's research
- **Professional Structure**: Follows proven email templates that get responses
- **Warm & Authentic Tone**: Balances professionalism with genuine enthusiasm
- **Concise Format**: Keeps emails to 200-250 words, respecting professors' time
- **First-Person Perspective**: Writes as "I am" / "my research", not third-person

#### When to Use

Use this skill when you need to:
- Write initial contact emails to potential advisors
- Demonstrate research alignment professionally
- Craft emails that stand out from generic templates
- Present your background effectively and concisely
- Make a strong first impression

#### How It Works

1. Verify you've used /professor-finder to identify a professor
2. Provide your CV (PDF format) for analysis
3. The skill analyzes alignment between your background and professor's research
4. Drafts a personalized, compelling email highlighting relevant experience
5. Provides subject line and explains why the email is effective

#### Prerequisites

- Must have completed /professor-finder first
- Requires your CV in PDF format
- Works best with clear research alignment

---

### 3. /linkedin-post-creator

**Generate professional LinkedIn posts for achievements and updates**

The LinkedIn Post Creator skill helps you create engaging, professional LinkedIn content for career milestones, technical projects, certifications, and professional updates with appropriate formatting and hashtags.

#### Key Features

- **Multiple Post Types**: Supports 4 professional post categories
  - Achievement/Certification posts
  - Project Completion showcases
  - Learning Journey updates
  - Professional Updates and announcements
- **Smart Formatting**: Uses proven patterns for maximum engagement
- **Hashtag Intelligence**: Auto-generates 4-6 relevant, industry-standard hashtags
- **Professional Tone**: Balances professionalism with authenticity
- **Strategic Emoji Use**: Appropriate emoji placement based on post type
- **Strong Hooks**: Crafts compelling opening lines for feed preview

#### When to Use

Use this skill when you want to:
- Announce certifications or course completions
- Showcase technical projects with demos and details
- Share learning progress and accomplishments
- Announce job changes, promotions, or speaking engagements
- Create professional content that gets engagement

#### How It Works

1. Choose your post type (Achievement, Project, Learning, or Professional Update)
2. Provide core content and details
3. Optionally share technical details, links, or specific hashtags
4. The skill selects appropriate formatting patterns
5. Generates a polished post with relevant hashtags
6. Reviews for hook strength, formatting, and hashtag relevance

#### Post Structure

- **Hook First**: Most important information in first 2-3 lines
- **Short Paragraphs**: 2-3 sentences for readability
- **Strategic Lists**: Bullets for features, checkmarks for achievements
- **Clear Links**: Properly formatted with emoji prefixes
- **Relevant Hashtags**: 4-6 industry-standard tags

---

## Installation

1. Clone this repository to your local machine
2. Copy the `.claude` directory to your project or home directory
3. The skills will be automatically available in Claude Code

```bash
git clone https://github.com/mani5100/claude-skills.git
cd claude-skills
# Copy .claude directory to your desired location
```

## Usage

### Using Skills in Claude Code

Invoke skills using the slash command:

```
/professor-finder
/professor-email
/linkedin-post-creator
```

Each skill will guide you through an interactive workflow to gather necessary information and generate results.

## Skill Workflow Example

### Graduate School Application Workflow

1. **Find Advisors**
   ```
   /professor-finder
   → Provide university and research domain
   → Get comprehensive list of professors with contacts
   ```

2. **Craft Email**
   ```
   /professor-email
   → Upload your CV
   → Select professor from finder results
   → Get personalized, professional email
   ```

3. **Share Your Journey**
   ```
   /linkedin-post-creator
   → Document your application progress
   → Share achievements and milestones
   → Build your professional network
   ```

## Requirements

- Claude Code CLI installed and authenticated
- For /professor-email: PDF skill available for CV analysis
- For /professor-finder: Web search capabilities

## Tips for Success

### Professor Finding
- Be specific with your research domain
- Check multiple universities in your target list
- Review both junior and senior faculty
- Look for research fit, not just prestige

### Email Writing
- Always use /professor-finder first
- Ensure genuine research alignment
- Proofread before sending
- Mention specific papers or projects
- Keep under 250 words

### LinkedIn Posts
- Lead with your strongest hook
- Use specific examples and metrics
- Match emoji use to post type
- Choose relevant, professional hashtags
- Post during business hours for maximum reach

## Contributing

Contributions are welcome! If you have improvements or additional skills to add, please:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

MIT License - feel free to use and modify these skills for your needs.

## Author

**Abdul Rehman**

## Acknowledgments

These skills were developed to help students navigate the graduate school application process and build their professional presence effectively.

---

## Support

If you encounter issues or have questions:
- Open an issue in this repository
- Check the skill documentation in `.claude/skills/`
- Review reference materials in each skill's `references/` folder

## Version

Current Version: 1.0.0

Last Updated: January 2026
