---
name: review-code
description: Review HTML/CSS/JS code for quality, accessibility, and performance
allowed-tools: Read, Grep, Glob
---

# Code Review

When reviewing code in this project, check the following:

## HTML
- Semantic HTML structure (header, section, footer, nav, etc.)
- Proper use of ARIA attributes for accessibility
- Valid lang attribute and meta tags

## CSS
- Consistent use of the design system colors (primary: cyan-600 / #0891b2)
- Responsive design with mobile-first approach
- Animation performance (prefer transform/opacity over layout-triggering properties)

## JavaScript
- No memory leaks from event listeners or observers
- Proper cleanup of Intersection Observers
- Chart.js configuration correctness

## Accessibility
- Sufficient color contrast ratios
- Keyboard navigation support
- Screen reader compatibility

Provide specific line numbers and actionable suggestions for each issue found.
