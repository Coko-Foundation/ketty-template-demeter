# Demeter Template Design Overview

This README provides an overview of the design elements and features implemented in the Demeter template.

## Design Features

The template includes designs for various page types and elements, including:

1. Front matter pages:
   - Half-title page
   - Title page
   - Copyright page
   - Table of Contents (TOC)
   - Dedication page
   - Epigraph page
   - Frontispiece

2. Body content pages:
   - Part pages
   - Chapter pages
   - Unnumbered sections

3. Back matter pages:
   - Endmatter pages

4. Special content elements:
   - Learning objectives
   - Outlines
   - Focus questions
   - Notes (including short notes)
   - Worked examples
   - Self-reflection activities
   - Reminders
   - Warnings
   - Tips
   - Case studies
   - Biographies
   - Extracts (prose and poetry)
   - Summary sections
   - Review activities
   - References
   - Further reading

## Part Design

Parts are designed with the following features:
- A full-bleed image that extends to the top and left edge of the page
- The part title is rotated 90 degrees and positioned on the right side of the page
- The part number is displayed in white text on a colored background
- The part title uses large, uppercase text

## Chapter Design

Chapters are designed with the following features:
- A chapter number displayed in a rotated box on the left side of the page
- The chapter title uses a large font size and is left-aligned
- A "content opener image" can be included at the top of the chapter
- Special sections like learning objectives and outlines are styled distinctly

## Fonts

The template uses two main font families:

1. "Crimson Pro" (serif):
   - Used for body text and some headings
   - Various weights and styles (regular, italic, bold)
   - Base font size: 13px
   - Line height: 19px

2. "Jost" (sans-serif):
   - Used for headings, captions, and special elements
   - Various weights (300, 400, 500, 600)
   - Sizes vary depending on the element

Additional typographic features:
- Small caps are used for certain elements
- Different font sizes and styles are applied to various content types (e.g., tables, footnotes, marginal notes)

## Page Layout

- Page size: 178mm x 254mm
- Margins: Top and bottom margins are 76px, with varying left and right margins
- Running headers and footers are included with different layouts for left and right pages
- Special handling for blank pages and first pages of sections

## General Features

1. Headings:
   - Supports h1 to h6 heading levels
   - h1: Used for main titles, 42px, Jost font
   - h2: Uppercase, 13px, Jost font, colored background
   - h3: Uppercase, 13px, Jost font
   - h4: Crimson Pro font, bold
   - h5: Crimson Pro font, italic and bold
   - h6: Crimson Pro font, italic
   - All headings are set to avoid breaks after them

2. Lists:
   - Unordered lists (ul) use disc bullets
   - Ordered lists (ol) use decimal numbering
   - Indentation of 13px for list items
   - Nested lists are supported
   - Special styling for bibliographies and indexes

3. Figures:
   - Full-width figures with centered captions
   - Figures are set to avoid breaks inside them
   - Captions use 10.4px font size
   - Images within figures are set to a maximum width of 100%

4. Tables:
   - Full-width tables with borders
   - Jost font, 10px size for table content
   - Styled headers with bold text and colored background
   - Support for captions (table-caption class)

5. Code blocks:
   - Monospace font (Inconsolata)
   - Light gray background
   - Preserved whitespace and line breaks

6. Blockquotes:
   - Indented design
   - Support for source citations

7. Footnotes and Sidenotes:
   - Smaller font size (10.4px)
   - Sidenotes float to the right or left depending on the page

8. Cross-references:
   - Automatic page number insertion for internal links