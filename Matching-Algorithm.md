# Matching Algorithm

DevMatch uses a scoring algorithm to rank developer compatibility based on GitHub activity and profile data.

## Scoring Factors

| Factor | Weight | Description |
|--------|--------|-------------|
| Shared Skills | +15 pts each | Exact skill overlap (e.g., both use TypeScript) |
| Complementary Skills | +10 pts each | Frontend ↔ Backend pairing |
| Location Match | +10 pts flat | Same city bonus |

## Implementation

The matching logic lives in the [`matches`](https://github.com/Dani-DEV28/DevMatch/blob/main/insforge/functions/matches/index.ts) edge function:

```typescript
// Pseudocode of the scoring logic
function calculateMatchScore(userA, userB) {
  let score = 0;
  const sharedSkills = [];
  const complementaryPairs = [];
  
  // Shared skills (+15 each)
  for (const skill of userA.skills) {
    if (userB.skills.includes(skill)) {
      score += 15;
      sharedSkills.push(skill);
    }
  }
  
  // Complementary skills (+10 each)
  const frontendSkills = ['React', 'Vue', 'Angular', 'Next.js'];
  const backendSkills = ['Node.js', 'Python', 'Go', 'Rust'];
  
  const userAHasFrontend = userA.skills.some(s => frontendSkills.includes(s));
  const userBHasBackend = userB.skills.some(s => backendSkills.includes(s));
  
  if (userAHasFrontend && userBHasBackend) {
    score += 10;
    complementaryPairs.push('Frontend ↔ Backend');
  }
  
  // Location match (+10)
  if (userA.location && userB.location && 
      userA.location === userB.location) {
    score += 10;
  }
  
  return { score, sharedSkills, complementaryPairs };
}
```

## API Response

```json
{
  "matches": [
    {
      "userId": "uuid",
      "name": "Sarah Chen",
      "avatar": "https://github.com/avatar.png",
      "skills": ["TypeScript", "React", "Node.js"],
      "matchScore": 85,
      "sharedSkills": ["TypeScript", "React"],
      "location": "Seattle, WA"
    }
  ]
}
```

## Future Improvements

- [ ] Weight skills by recency (recent repos count more)
- [ ] Add project interest matching
- [ ] Include availability/timezone factors
- [ ] ML-based compatibility prediction
