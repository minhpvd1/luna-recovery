---
name: tailwind-patterns
description: Tailwind CSS patterns and utilities. Use when styling with Tailwind. Triggers on Tailwind, CSS, styling, responsive, dark mode, utility classes.
---

# Tailwind Patterns

## Responsive
- sm: (640px) md: (768px) lg: (1024px) xl: (1280px)
- Mobile-first: base styles for mobile, overrides for larger

## Dark Mode
dark:bg-gray-900 dark:text-white

## Common Patterns
- Flex: flex items-center justify-between
- Grid: grid grid-cols-3 gap-4
- Card: rounded-lg shadow-md p-6
- Button: px-4 py-2 rounded bg-blue-500 text-white

## Rules
- Use @apply for repeated patterns
- Extract components, not utility classes
- Use cn() for conditional classes
- Prefer semantic color names