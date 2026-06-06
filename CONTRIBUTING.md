# Contributing to AI Engineering Tutor

Thanks for your interest in improving this skill! Contributions are welcome — here's how to help.

## What Can Be Improved

### 1. Curriculum (`references/curriculum.md`)
- Clearer learning objectives per lesson
- Better key concept groupings
- Additional learning paths for specific roles (e.g. ML researcher, product manager)

### 2. Figure Index (`references/figures.md`)
- More descriptive figure takeaways
- Better DRAW / POINT tagging decisions
- Missing figures (if any were skipped)

### 3. SKILL.md (Tutor Instructions)
- Sharper teaching format guidance
- Better handling of edge cases (e.g. learner asks off-topic questions)
- Improved flashcard / quiz generation instructions

### 4. Documentation
- Fixing typos or unclear explanations in this README
- Adding example lesson transcripts to `/examples/`
- Adding more learning paths

## How to Contribute

1. **Fork** this repository
2. **Create a branch**: `git checkout -b fix/lesson-3-objectives`
3. **Make your changes** with clear, focused edits
4. **Test** by running a lesson or two in Claude to verify the tutor behaves as expected
5. **Open a Pull Request** with a clear description of what you changed and why

## Guidelines

- **Don't reproduce book text.** The skill teaches concepts in original language. Contributions must follow the same principle — no paraphrasing of the book's actual sentences.
- **Keep lesson scope tight.** Each lesson is ~10 minutes. If a lesson feels bloated, split rather than expand.
- **Preserve the Lesson ID format.** IDs like `6.4` are used for resuming sessions — don't renumber.
- **Be specific in PRs.** "Improved lesson 7.3" is less useful than "Clarified the memory math for backprop in lesson 7.3 — added optimizer state breakdown."

## Reporting Issues

Use GitHub Issues for:
- Factual errors in the curriculum or figure index
- Tutor behavior that doesn't match the SKILL.md spec
- Missing lessons or figures
- Suggestions for new learning paths

## Questions?

Open a Discussion on GitHub — happy to talk through ideas before you build them out.
