# SentimentAnalyzer Food Mood Mapping Update

## Summary
Successfully modified `utils/sentiment_analyzer.py` to add food mood mapping functionality for mood-based food recommendations.

## Changes Made

### 1. New Method: `map_to_food_mood()`
**Location**: `SentimentAnalyzer` class after `__init__`

**Signature**:
```python
def map_to_food_mood(self, mood: str) -> str:
    """
    Map raw mood (e.g. energetic, tired, stressed, calm, happy, sad, neutral)
    into one of: ["happy", "sad", "stressed", "angry", "bored", "anxious", "neutral"].
    
    This standardized set is used for food recommendations.
    """
```

**Behavior**:
- Maps 50+ mood variations to 7 standardized food mood categories
- Returns mapped mood string
- Defaults to `"neutral"` on any error (graceful fallback)
- Never raises exceptions

**Mapping Logic**:
```
Raw Mood                    → Food Mood
─────────────────────────────────────────
happy, energetic, excited   → happy
tired, exhausted, sluggish  → bored
stressed, overwhelmed       → stressed
anxious, nervous, worried   → anxious
sad, down, depressed        → sad
angry, frustrated, upset    → angry
calm, relaxed, peaceful     → neutral
```

### 2. Updated Method: `detect_mood()`
**Changes**: All return statements now include `food_mood` field

**Before**:
```python
return {
    'mood': 'happy',
    'confidence': 'high',
    'method': 'phrase_match',
    'detected_phrase': 'feeling great'
}
```

**After**:
```python
return {
    'mood': 'happy',
    'confidence': 'high',
    'method': 'phrase_match',
    'detected_phrase': 'feeling great',
    'food_mood': 'happy'  # ← NEW FIELD
}
```

**All 6 return paths updated**:
1. ✅ Phrase match detection
2. ✅ Keyword match detection
3. ✅ Casual expression detection
4. ✅ Groq not configured fallback
5. ✅ AI analysis success
6. ✅ AI analysis error fallback

## Backward Compatibility
✅ **No breaking changes** - existing fields remain unchanged
✅ All existing code using `detect_mood()` continues to work
✅ New `food_mood` field is simply an additional field

## Test Results
All 16 tests passed:
- ✅ 16/16 direct mapping tests successful
- ✅ All detect_mood integrations working
- ✅ All existing fields present in responses
- ✅ Error handling works (defaults to neutral)

## Usage Example
```python
analyzer = SentimentAnalyzer()

# Detect mood with food mood mapping
result = analyzer.detect_mood("I'm feeling really tired and exhausted")

# Result includes:
# {
#     'mood': 'tired',
#     'confidence': 'high',
#     'method': 'keyword',
#     'detected_word': 'tired',
#     'food_mood': 'bored'  ← Use this for food recommendations
# }

# Use food_mood to retrieve mood-based foods
from utils.mood_food_retriever import get_mood_food_candidates

foods = get_mood_food_candidates(
    mood=result['food_mood'],  # Use the standardized food mood
    context="need energy boost"
)
```

## Integration Points
- Works seamlessly with `utils/mood_food_retriever.py`
- Ready to be used in `server.py` for AI-powered food recommendations
- Pairs with existing `detect_mood()` calls throughout the codebase

## Edge Cases Handled
✅ None input → defaults to 'neutral'
✅ Empty string → defaults to 'neutral'
✅ Unknown mood → defaults to 'neutral'
✅ Case sensitivity → all handled (converted to lowercase)
✅ Whitespace → all handled (stripped)
