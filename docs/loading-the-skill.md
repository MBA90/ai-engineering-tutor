# Loading the Skill in Claude

This guide explains how to activate the AI Engineering Tutor skill in Claude.

---

## What Is a Claude Skill?

A Claude skill is a set of Markdown instruction files that shape how Claude behaves for a specific purpose. When Claude has access to these files, it reads them before responding and follows their guidance throughout the conversation.

---

## Option 1: Claude Projects (Recommended)

[Claude Projects](https://support.claude.com) let you attach files that Claude references across all conversations in that project.

**Steps:**

1. Go to [claude.ai](https://claude.ai) and create a new **Project**
2. In the Project settings, upload the following files:
   - `SKILL.md`
   - `references/curriculum.md`
   - `references/figures.md`
3. Start a conversation in that project
4. Type: `Teach me AI engineering` or `Start at lesson 1.1`

Claude will read all three files and begin teaching.

---

## Option 2: Paste into System Prompt (API)

If you're using the Anthropic API directly, paste the contents of all three files into the system prompt:

```python
import anthropic

with open("SKILL.md") as f:
    skill = f.read()
with open("references/curriculum.md") as f:
    curriculum = f.read()
with open("references/figures.md") as f:
    figures = f.read()

system_prompt = f"""
{skill}

---

{curriculum}

---

{figures}
"""

client = anthropic.Anthropic()
message = client.messages.create(
    model="claude-opus-4-5",
    max_tokens=4096,
    system=system_prompt,
    messages=[
        {"role": "user", "content": "Teach me AI engineering, starting at lesson 1.1"}
    ]
)
print(message.content[0].text)
```

---

## Option 3: Paste Manually at Start of Chat

For a quick one-off session, paste the content of all three files at the start of any Claude conversation, then send your first message.

This works but loses context across sessions — use Projects for persistent learning.

---

## First Message Suggestions

Once the skill is loaded, try any of these to start:

```
Teach me AI engineering
Start at lesson 1.1
I'm a backend developer building a RAG chatbot — where should I start?
Quiz me on chapter 5
Give me a lesson on finetuning
Where did we leave off?
```

---

## Resuming a Session

Every lesson ends with your current lesson ID (e.g. `6.4`). Write it down or bookmark it.

When you return, say:
```
Continue from lesson 6.4
```

Or if you're in a Claude Project with conversation history:
```
Where did we leave off?
```

The tutor will search your past conversations and resume.

---

## Tips

- **Ask for flashcards anytime:** `make me flashcards for lesson 3.2`
- **Ask for a quiz anytime:** `quiz me on RAG`
- **Ask for notes anytime:** `save notes for chapter 6`
- **Jump to a topic:** `give me a lesson on prompt injection`
- **Ask follow-up questions mid-lesson** — the tutor will answer and steer back
