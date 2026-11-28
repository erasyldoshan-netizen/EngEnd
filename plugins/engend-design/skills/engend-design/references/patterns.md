# Screen patterns

Build screens from these recipes. Component names refer to `components.md`.

## Lesson screen (mobile 375)
1. Header row: Icon Arrow left (24) + Progress / Linear (State by completion) + Icon Close (24).
2. Title: Type/Title. Subtitle: Type/Body in `muted`.
3. Lesson content in a `surface` card, padding 16, radius 8.
4. Bottom bar: one Button Primary L "Continue", full width, padding 16.

## Quiz screen (mobile 375)
1. Progress / Steps at the top.
2. Question in Type/Heading.
3. 3 to 4 Quiz option instances stacked with gap 12 (State Default; the chosen one Selected).
4. After checking: chosen option becomes Correct or Incorrect, show Feedback (Tone Success/Error), the primary button becomes "Continue".
5. Disabled primary button until an option is selected.

## Course catalog (web 1440)
1. Navigation / Web header (Mode Learner).
2. Page title (Type/Title) and Topic chips for filtering (Default/Selected).
3. Grid of EngEnd / Course card in 3 columns, gap 24, Level A1 to B2.
4. Empty state: Feedback / Empty state "No results".

## Course detail
1. Breadcrumb, then Title, Tag (Level), Statistic (Lessons, Words).
2. Progress / Ring beside the stats.
3. List of Lesson tile (New, Review, Complete) with gap 12.
4. Primary Button "Start" or "Continue".

## Pricing
1. Title (Type/Title) centered, Subtitle muted.
2. Three EngEnd / Plan card: Free, Plus (Featured), Mentor, gap 24.
3. Selected plan shows State Selected; unavailable plan uses Unavailable.

## Profile / progress
1. Avatar (Learner) + name (Type/Heading).
2. Statistic cards (Words, Lessons) in a row.
3. Progress / Linear per course and a Timeline of history.

## Sign in
1. Logo, Title, Input / Field (Text) for email, Input / Field (Password), Button Primary L "Sign in", Link "Forgot password".
2. Error: Input State Error plus Feedback / Inline alert (Error).
