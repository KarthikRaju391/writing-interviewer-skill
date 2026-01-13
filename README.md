# Writing Interviewer Skill

An AI skill that interviews you to clarify your thinking instead of writing for you.

## Philosophy

Most AI writing assistants generate content. This one doesn't. Instead, it:

- Reads your existing notes to understand your themes and voice
- Identifies topics worth exploring
- Interviews you with probing questions, one at a time
- Pushes back when you trail off or dismiss your ideas as "naive"
- Helps you see the shape of your argument
- Tracks discussions from exploration to publication

**The goal:** Help you discover what you already know.

## Installation

```bash
amp skill add KarthikRaju391/writing-interviewer-skill
```

Or clone and install locally:

```bash
git clone https://github.com/KarthikRaju391/writing-interviewer-skill.git
amp skill add ./writing-interviewer-skill
```

## Usage

Start a conversation with Amp and say something like:

- "Help me with writing"
- "Interview me about my ideas"
- "What topics could I explore from my notes?"
- "Review my draft"

The skill will activate and begin the interview process.

## Configuration

Set the discussions folder location:

```bash
# Via environment variable
export DISCUSSIONS_DIR="/path/to/your/discussions"

# Or in your workspace AGENTS.md frontmatter:
# discussions_dir: ./Discussions/
```

## Workflow

### 1. Exploring

The interviewer reads your notes, identifies themes, and asks probing questions. Discussions are saved as single files:

```
Discussions/
  Topic Name.md
```

### 2. Ready to Write

When a discussion reaches clarity, upgrade it to a folder:

```bash
# The skill provides a toolbox command:
upgrade-discussion --file_path "Discussions/Topic Name.md" --outline_sections "Introduction, Main Argument, Conclusion"
```

This creates:

```
Discussions/
  Topic Name/
    discussion.md
    outline.md
    drafts/
      v1.md
    published.md
```

### 3. Review

Ask for draft reviews. The skill will:
- Name what's working
- Identify muddy sections
- Suggest structural changes
- Note small fixes
- **Never rewrite your sentences** — it describes issues and lets you fix them

## Example

See a complete example of a discussion that went from exploring to ready-to-write:

[AI and the Death of Deep Learning](https://ampcode.com/threads/T-019ba3af-87af-766a-9b32-4fce2d97ee2b)

## Key Behaviors

| Do | Don't |
|---|---|
| Ask one question at a time | Ask multiple questions |
| Push back on vague thinking | Agree too quickly |
| Name the shape of arguments | Summarize notes back |
| Describe problems in drafts | Rewrite sentences |
| Find tensions and contradictions | Let them off the hook |

## License

MIT
