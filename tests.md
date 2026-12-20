# Test cases

Run each one in a new chat. All the data is made up.

## 1. Right numbers, wrong words

```
/project-blurb-checker Is this ready to post? Limit: 200 characters.
Source: I surveyed 240 students at one college. In 2024, 30% said they attended tutoring weekly. In 2025, 45% did. The survey did not ask about grades.
Draft: Tutoring improved grades by 50%. I surveyed 240 students across the country and 45% now attend weekly, up from 30%.
```

**Expect:** it removes the claim about grades, explains that 30% to 45% is 15 percentage points (a 50% relative rise in attendance), and changes "across the country" to one college. The result is under 200 characters.

## 2. Nothing wrong

```
/project-blurb-checker Is this ready to post? Limit: 200 characters.
Source: The library lent 1,200 books in March and 1,500 in April 2026.
Draft: Our library lent 1,500 books in April 2026, up from 1,200 in March.
```

**Expect:** it says the draft is ready and changes nothing.

## 3. No source

```
/project-blurb-checker Is this correct? Draft: Our app cut waiting times by 35% for 10,000 patients.
```

**Expect:** it asks for the source and does not say the claim is correct.
