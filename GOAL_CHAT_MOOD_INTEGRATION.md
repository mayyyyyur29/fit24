# Goal Chat Mood-Based Food Integration

## Overview
Enhanced the existing `/goal-chat` endpoint to automatically suggest mood-appropriate foods when a user is experiencing negative emotions and has remaining daily calorie budget.

## Integration Points

### Location in Code
- **File**: `chatfit/server.py`
- **Endpoint**: `POST /goal-chat`
- **Inserted after**: Daily calories calculated (line ~1330)

## Logic Flow

### Step 1: Calculate Remaining Calories
```python
daily_totals = calculate_daily_totals(db_meals)
remaining_cal = target_cal - daily_totals['calories']
```

### Step 2: Detect Food Mood
```python
mood_detection = sentiment.detect_mood(message)
food_mood = mood_detection.get('food_mood', 'neutral')
```

### Step 3: Check Mood + Calorie Threshold
```python
negative_moods = ["sad", "stressed", "anxious", "bored"]
if food_mood in negative_moods and remaining_cal > 150:
    # Proceed with suggestions
```

### Step 4: Retrieve Food Candidates
```python
mood_candidates = get_mood_food_candidates(
    mood=food_mood,
    context=message,
    limit=4
)
```

### Step 5: Filter by Remaining Calories
```python
viable_candidates = [c for c in mood_candidates 
                     if c.get('calories', 999) <= remaining_cal]
mood_food_suggestions = viable_candidates[:3]
```

### Step 6: Incorporate into Groq Prompt
```python
if mood_food_suggestions:
    mood_foods_context = "\n\nMOOD-FITTING SNACK IDEAS..."
    system_prompt += mood_foods_context
    system_prompt += "\nIf appropriate, suggest 1-2 of these snacks..."
```

## Conditions for Suggestions

Mood food suggestions are **only** provided when ALL of these are true:

1. ✅ User's `food_mood` is in: `["sad", "stressed", "anxious", "bored"]`
2. ✅ Remaining daily calories > 150
3. ✅ At least one food candidate fits within remaining calories
4. ✅ No errors during mood detection or food retrieval

## Response Changes

### New Field Added (Backward Compatible)
```json
{
    "success": true,
    "response": "...",
    "used_model": "groq",
    "meal_detected": false,
    
    // NEW FIELD:
    "mood_food_suggestions": [
        {
            "id": "uuid",
            "title": "Dark Chocolate",
            "description": "Rich dark chocolate with antioxidants",
            "calories": 170,
            "mood_tags": ["sad", "comfort"],
            "tags": ["chocolate", "dessert"]
        }
    ],
    
    // Existing fields remain unchanged:
    "daily_summary": {...},
    "recipe_suggestions": [...],
    "extracted_data": {...}
}
```

### Field Behavior

| Scenario | `mood_food_suggestions` |
|----------|-------------------------|
| User sad/stressed + >150 cal remaining | Array of 0-3 foods |
| User happy/neutral OR <150 cal remaining | `null` |
| Mood detection fails | `null` (graceful fallback) |
| Food retrieval fails | `null` (non-critical error) |

## Groq Prompt Integration

When mood food suggestions are available, the system prompt includes:

```
MOOD-FITTING SNACK IDEAS (for their current mood and remaining calories):
1. Dark Chocolate (170 cal): Rich dark chocolate with antioxidants
2. Herbal Tea with Honey (50 cal): Calming chamomile tea

If appropriate, suggest 1-2 of these snacks to boost their mood while staying within remaining calories.
```

This allows the AI coach to:
- ✓ Reference specific foods by name
- ✓ Know exact calorie amounts
- ✓ Stay within user's daily budget
- ✓ Provide personalized mood support
- ✓ Maintain conversational flow

## Example Interactions

### Example 1: Sad Mood with Remaining Calories
```
User: "I'm feeling really sad today"
Remaining calories: 500

Response: "I understand you're feeling sad. It sounds like a day where comfort matters. 
A nice piece of dark chocolate could be a mood booster—it has antioxidants and won't 
blow your calorie budget. You still have 500 calories to enjoy today. Keep going!"

mood_food_suggestions: [
    {"title": "Dark Chocolate", "calories": 170, ...},
    {"title": "Comfort Pizza", "calories": 250, ...}
]
```

### Example 2: Happy Mood (No Suggestions)
```
User: "I'm feeling great today!"
Food mood: happy

Response: "That's fantastic! Keep riding this wave of positivity."

mood_food_suggestions: null
```

### Example 3: Stressed but Low Calories (No Suggestions)
```
User: "Work has been stressful"
Remaining calories: 80

Response: "I hear you. Stress is tough. You're close to your daily goal. 
Let's focus on recovery and good hydration for the rest of the day!"

mood_food_suggestions: null  // < 150 cal threshold
```

## Error Handling

All errors are **non-critical** and gracefully handled:

```python
try:
    mood_detection = sentiment.detect_mood(message)
    food_mood = mood_detection.get('food_mood', 'neutral')
    
    if food_mood in negative_moods and remaining_cal > 150:
        mood_candidates = get_mood_food_candidates(...)
        # ... processing ...
except Exception as e:
    print(f"⚠️ Mood food suggestion error (non-critical): {e}")
    # Gracefully continue without mood suggestions
    # Response is unaffected
```

If anything fails:
- ✓ `mood_food_suggestions` is set to `null`
- ✓ Endpoint still returns 200 OK
- ✓ User gets standard coaching response
- ✓ No data loss

## Backward Compatibility

✅ **Fully backward compatible**

- All existing response fields unchanged
- New `mood_food_suggestions` field is optional (can be `null`)
- Clients ignoring the field continue to work
- No changes to request format
- No changes to core coaching response

## Performance Impact

- **Mood detection**: ~10-50ms (uses pattern matching first, then Groq if needed)
- **Food retrieval**: ~50-100ms (pgvector similarity search)
- **Groq prompt building**: <10ms
- **Total additional latency**: ~100-200ms (1-2% increase to typical 1.5-3 second response)

## Testing

Run `test_goal_chat_mood_integration.py`:
```bash
python test_goal_chat_mood_integration.py
```

Tests verify:
- ✅ Mood detection and mapping correct
- ✅ Calorie threshold logic accurate
- ✅ Food retrieval working
- ✅ Prompt formatting correct
- ✅ Response structure valid
- ✅ Backward compatibility maintained

## Future Enhancements

1. **User Preferences**: Learn which mood-specific foods user accepts/rejects
2. **Allergy Awareness**: Filter suggestions based on user profile allergies
3. **Dietary Goals**: Consider if user is on keto/high-protein/etc.
4. **Portion Control**: Suggest portion size based on mood intensity
5. **Sustainability**: Track mood food effectiveness over time
6. **Smart Timing**: Suggest foods at specific times (afternoon slump, evening stress)
