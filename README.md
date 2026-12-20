# SEO Skills Agent

A blog-writing assistant built with the [Agent Development Kit (ADK)](https://adk.dev/). The agent uses reusable **skills** so it can write posts, review them for SEO, and generate new skill definitions on demand.

Skills keep the agent's starting context small. At startup the model sees only each skill's name and description. Full instructions and reference files load only when a request needs them.

## What it can do

- Review a blog post against an SEO checklist and suggest specific improvements
- Write a structured technical blog post using a style guide
- Combine writing and SEO review in one conversation
- Generate a complete `SKILL.md` for a new skill from a short requirements prompt

The agent is named `blog_skills_agent` and uses `gemini-3.8-flash`.

## How skills work

ADK skills follow three levels of disclosure:

| Level | What the agent sees | When it loads |
| --- | --- | --- |
| L1 metadata | Skill `name` and `description` | Always, as part of `SkillToolset` |
| L2 instructions | The skill's step-by-step instructions | When the agent calls `load_skill` |
| L3 resources | Files in `references/`, `assets/`, or `scripts/` | When the agent calls `load_skill_resource` |

This project uses two skill patterns:

- **Inline skills** are defined in `agent.py` as `models.Skill` objects. They fit compact, stable rules.
- **Directory skills** live under `skills/<skill-name>/` with a `SKILL.md` file and optional reference documents. They fit longer workflows and extra guides.

## Skills in this project

| Skill | Type | Role |
| --- | --- | --- |
| `seo-checklist` | Inline | Checks title length, meta description, headings, keyword placement, readability, links, images, and URL slug |
| `blog-writer` | Directory | Outlines and writes a post, then loads `references/style-guide.md` for voice, structure, and formatting |
| `skill-creator` | Inline | Generates a complete `SKILL.md` from the Agent Skills spec and an example skill |
| `content-research-writer` | Directory | Research and SEO writing methodology with `references/seo-guidelines.md`. Present on disk for publishing to the Skills Registry |

`content-research-writer` is stored in `skills/` so it can be packaged and published. The current agent loads `seo-checklist`, `blog-writer`, and `skill-creator`.

## Project structure

```text
seo_skills_agent/
├── agent.py                          # Agent, inline skills, and SkillToolset
├── __init__.py                       # Exports the agent module for ADK
├── .env                              # Vertex AI / Agent Platform settings
├── .gitignore
└── skills/
    ├── blog-writer/
    │   ├── SKILL.md
    │   └── references/
    │       └── style-guide.md
    └── content-research-writer/
        ├── SKILL.md
        └── references/
            └── seo-guidelines.md
```

`agent.py` is the source of truth for which skills the agent can use. Directory skills must keep the folder name identical to the `name` field in `SKILL.md` frontmatter.

## Prerequisites

- Python 3.10 or later
- [Google ADK](https://adk.dev/) with skills support (`google-adk` 1.25.0 or later)
- A Google Cloud project with the Agent Platform API (`aiplatform.googleapis.com`) enabled
- Application Default Credentials, or another auth method ADK can use with Vertex AI

Install ADK if needed:

```bash
pip install google-adk
```

## Configuration

`.env` is created by `adk create` and is gitignored. For Vertex AI / Agent Platform it looks like this:

```bash
GOOGLE_GENAI_USE_ENTERPRISE=1
GOOGLE_CLOUD_PROJECT=your-gcp-project-id
GOOGLE_CLOUD_LOCATION=global
```

`GOOGLE_CLOUD_LOCATION=global` routes Gemini model requests to the global endpoint. Regional resources such as Cloud Storage buckets and the Skills Registry still use your project's assigned region.

## Run the agent

From the parent directory of `seo_skills_agent`:

```bash
adk web --reload_agents
```

Then open [http://127.0.0.1:8000](http://127.0.0.1:8000) and select `seo_skills_agent`.

In Google Cloud Shell, allow the Cloud Shell preview origin:

```bash
adk web \
  --allow_origins "regex:https://.*\.cloudshell\.dev" \
  --reload_agents
```

You can also run a one-shot prompt from the terminal:

```bash
adk run seo_skills_agent
```

## Example prompts

Review a draft for SEO:

```text
Can you review the following post for SEO-optimization?

## Getting Started with Kubernetes
Kubernetes, often abbreviated as K8s, is an open-source container orchestration platform designed to automate the deployment, scaling, and management of containerized applications.
```

Write a post, then review it:

```text
Use your blog-writer skill to write a short post about Python async programming. Then reflect on that post using your seo-checklist skill.
```

Create a new skill definition:

```text
I need a new skill for reviewing Python code for security vulnerabilities. Can you create content for a SKILL.md?
```

In the ADK Dev UI event trace, a writing request should show `load_skill` for `blog-writer` and `load_skill_resource` for `references/style-guide.md`. An SEO follow-up should then load `seo-checklist`.

## Add a directory skill

1. Create `skills/<skill-name>/SKILL.md` with YAML frontmatter and Markdown instructions.
2. Put longer guides in `skills/<skill-name>/references/`.
3. Load the skill in `agent.py` and add it to `SkillToolset`:

```python
new_skill = _load_skill("your-skill-name")

skill_toolset = SkillToolset(
    skills=[
        seo_skill,
        blog_writer_skill,
        skill_creator,
        new_skill,
    ]
)
```

4. Update the agent instruction so it knows when to use the new skill.

A directory skill needs this minimum layout:

```text
your-skill-name/
├── SKILL.md
└── references/          # optional
```

`SKILL.md` frontmatter rules:

- `name` must be kebab-case and at most 64 characters
- `name` must match the directory name
- `description` must be non-empty and at most 1024 characters

## Publish a skill to the Skills Registry

The `content-research-writer` directory can be published to the Agent Platform Skills Registry. From the parent of `seo_skills_agent`:

```bash
zip -r skill.zip seo_skills_agent/skills/content-research-writer/
ZIP_BASE64=$(base64 -i skill.zip | tr -d '\n')
```

Then register it with the regional Skills API. Replace `REGION` and `PROJECT_ID` with your values:

```bash
curl -X POST \
  -H "Authorization: Bearer $(gcloud auth application-default print-access-token)" \
  -H "Content-Type: application/json" \
  -d "{
    \"displayName\": \"Content research writer\",
    \"description\": \"Content research and SEO writing methodology. Guides the agent through topic research, keyword identification, competitive analysis, and writing SEO-optimized content that ranks well and provides genuine value to readers.\",
    \"zippedFilesystem\": \"$ZIP_BASE64\"
  }" \
  "https://REGION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/REGION/skills?skillId=content-research-writer"
```

List registered skills:

```bash
curl -X GET \
  -H "Authorization: Bearer $(gcloud auth application-default print-access-token)" \
  "https://REGION-aiplatform.googleapis.com/v1beta1/projects/PROJECT_ID/locations/REGION/skills"
```

## Related docs

- [Skills for ADK agents](https://adk.dev/skills/)
- [Agent Skills specification](https://agentskills.io)
- [ADK documentation](https://adk.dev/)

## Lab
- https://www.skills.google/focuses/168896?parent=catalog&path=4525