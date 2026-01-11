# Markdown Formatting Rules

This document defines the formatting standards for all markdown files in this repository.

## General Principles

1. **Consistency**: All files should follow the same formatting conventions
2. **Readability**: Formatting should enhance readability and navigation
3. **Accessibility**: Use semantic markdown that works across different renderers
4. **Maintainability**: Formatting should be easy to maintain and update

## File Structure

### Document Title
- Every document must start with a single H1 heading (`# Title`)
- The H1 should be the document's main title
- No other H1 headings should appear in the document

### Status Section
- Every document must include a Status section immediately after the H1 title
- The Status section uses an H2 heading (`## Status`)
- The Status section contains two fields:
  - **Approval Status:** followed by the current status (e.g., Draft, Under Review, Approved, Rejected)
  - **Comments:** followed by any relevant comments or notes
- Format:
  ```markdown
  ## Status

  **Approval Status:** Draft
  **Comments:** 
  ```
- Leave the Comments field empty if there are no comments
- Update the status and comments as the document progresses through review

### Heading Hierarchy
- Use H1 (`#`) only for the document title
- Use H2 (`##`) for main sections
- Use H3 (`###`) for subsections within H2 sections
- Use H4 (`####`) for subsections within H3 sections if needed
- Maintain consistent heading hierarchy (don't skip levels)

### Spacing
- One blank line before and after headings
- One blank line between paragraphs
- One blank line before lists
- One blank line after lists
- No trailing whitespace
- Maximum line length: 100 characters (soft wrap for readability)

## Lists

### Bullet Lists (Unordered)
- Use `-` (hyphen) for bullet points, not `•` or `*`
- Use 2 spaces for indentation (not tabs)
- Nested lists should be indented by 2 additional spaces per level
- Capitalize the first word of each list item
- End list items with a period if they are complete sentences
- No period if they are fragments or single words

### Numbered Lists (Ordered)
- Use `1.` for numbered lists
- Use 2 spaces for indentation (not tabs)
- Nested lists should be indented by 2 additional spaces per level
- Capitalize the first word of each list item
- End list items with a period if they are complete sentences

### List Continuation
- If a list item contains multiple paragraphs, indent subsequent paragraphs with 2 spaces
- Use blank lines between paragraphs within a list item

## Text Formatting

### Emphasis
- Use `**bold**` for strong emphasis (not `__bold__`)
- Use `*italic*` for subtle emphasis (not `_italic_`)
- Use backticks `` `code` `` for inline code, file names, and technical terms

### Punctuation
- Use em dashes (`—`) for breaks in thought or parenthetical statements
- Use en dashes (`–`) for ranges (e.g., "pages 10–20")
- Use proper spacing around punctuation
- Use serial commas in lists for clarity

### Special Characters
- Use proper quotation marks: `"double quotes"` and `'single quotes'`
- Use proper apostrophes: `'` not `` ` ``

## Code Blocks

### Inline Code
- Use backticks for inline code: `` `code` ``
- Use backticks for file names, function names, and technical terms

### Code Blocks
- Use triple backticks with language identifier for code blocks
- Specify the language after the opening backticks: ` ```python`
- Indent code blocks appropriately within lists if needed

## Links and References

### Links
- Use descriptive link text: `[descriptive text](url)`
- Prefer inline links over reference-style links for readability
- Include title attribute if helpful: `[text](url "title")`

### References
- Use consistent citation format
- Use superscript numbers or inline citations as appropriate
- Maintain consistent reference style throughout

## Sections and Organization

### Section Organization
- Start each major section with an H2 heading
- Use consistent section naming conventions
- Group related content together logically

### Paragraphs
- Keep paragraphs focused and concise
- Use one idea per paragraph when possible
- Use blank lines to separate paragraphs

## Special Elements

### Horizontal Rules
- Use `---` (three hyphens) for horizontal rules if needed
- Use sparingly, only for major section breaks

### Blockquotes
- Use `>` for blockquotes
- Indent multi-paragraph blockquotes with `>`

### Tables
- Use pipe (`|`) delimiters for tables
- Include header row with separator row (`|---|---|`)
- Align columns as needed with colons (`:---`, `---:`, `:---:`)

## File Naming

- Use lowercase with underscores: `doc01_ai_threat_modelling.md`
- Use descriptive names that indicate content
- Maintain consistent numbering if applicable

## Character Encoding

- Use UTF-8 encoding
- Use proper Unicode characters (em dashes, en dashes, proper quotes)
- Avoid special characters that may not render correctly

## Validation Checklist

Before finalizing a document, ensure:
- [ ] Document starts with H1 title
- [ ] Only one H1 heading per document
- [ ] Consistent heading hierarchy
- [ ] Consistent bullet point formatting (hyphens, 2-space indent)
- [ ] No trailing whitespace
- [ ] Proper spacing around headings and paragraphs
- [ ] Consistent use of emphasis (bold/italic)
- [ ] Proper punctuation and special characters
- [ ] Line length under 100 characters where possible
- [ ] All lists properly formatted
- [ ] Code blocks have language identifiers
- [ ] Links are descriptive and functional

## Examples

### Good Heading Structure
```markdown
# Document Title

## Main Section

### Subsection

## Another Main Section
```

### Good List Formatting
```markdown
- First item
- Second item
  - Nested item
  - Another nested item
- Third item
```

### Good Emphasis
```markdown
Use **bold** for strong emphasis and *italic* for subtle emphasis.

Refer to the `config.json` file for settings.
```

### Good Code Block
```python
def example_function():
    return "Hello, World!"
```

