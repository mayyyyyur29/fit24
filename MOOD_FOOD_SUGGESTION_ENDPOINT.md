# Mood-Based Food Suggestions API Endpoint

## Overview
A new FastAPI endpoint that provides personalized food recommendations based on user mood and dietary constraints. It combines mood detection, vector-based food retrieval, and AI-powered personalization using Groq/Llama.

## Endpoint

### `POST /mood-food/suggest`

## Request Model

```python
class MoodFoodRequest(BaseModel):
    user_id: str                    # User identifier
    mood: Optional[str] = None      # Direct mood (e.g., "happy", "stressed")
    message: Optional[str] = None   # Alternative: detect mood from message
    constraints: Dict[str, Any] = {} # Dietary constraints
```

### Constraint Fields (optional)
```python
{
    "veg": bool,                    # Vegetarian only (default: False)
    "max_cal": int,                 # Maximum calories per food (optional)
    "allergies": List[str]          # List of allergies (e.g., ["nuts", "dairy"])
}
```

## Response

### Success Response
```json
{
    "success": true,
    "mood": "happy",                          # Mapped food mood
    "raw_mood": "energetic",                  # Original detected mood
    "candidates_count": 8,                    # Foods retrieved from DB
    "suggestions": [
        {
            "food": "Pasta Carbonara",
            "reason": "High energy, comfort food perfect for uplifted mood",
            "portion": "200g pasta",
            "alternative": "Risotto"
        },
        ...
    ],
    "used_model": "groq"                      # "groq" or "fallback"
}
```

### Error Response
```json
{
    "detail": "Error message describing what went wrong"
}
```

## Logic Flow

### Step 1: Mood Detection
- If `mood` is provided: map it to standardized food mood using `SentimentAnalyzer.map_to_food_mood()`
- If `message` is provided: detect mood using `SentimentAnalyzer.detect_mood()` and extract `food_mood` field
- If neither provided: return 400 Bad Request

### Step 2: Food Retrieval
- Call `get_mood_food_candidates(mood, context=message, limit=8)`
- Retrieves foods from `mood_food` table using pgvector similarity search
- Returns foods with: id, title, description, mood_tags, tags, calories, macros

### Step 3: Groq AI Recommendation
Build a system + user prompt with:
- **System**: "You are a nutrition coach for Fit24. Use ONLY the foods I list. Respect constraints..."
- **User**: Include mood, constraints, and bullet list of candidate foods

Example Groq Prompt:
```
MOOD: happy
CONSTRAINTS:
- Vegetarian: True
- Max calories: 500
- Allergies: None

AVAILABLE FOODS:
- Pizza Margherita: Fresh tomato and cheese (mood_tags: happy, comfort; calories: 250)
- Ice Cream: Vanilla (mood_tags: happy, bored; calories: 200)
...

Recommend 3-5 foods that match mood and constraints.
Return ONLY JSON array: [{"food": "...", "reason": "...", "portion": "...", "alternative": "..."}]
```

### Step 4: Response Parsing
- Parse Groq's JSON response
- Handle markdown code blocks: strips `\`\`\`json` and `\`\`\``
- Validate each suggestion has required fields
- Gracefully fall back to food list if parsing fails

### Step 5: Error Handling
- No candidates found → return empty suggestions list
- Groq not configured → use simple fallback recommendations
- JSON parsing fails → use food list as fallback
- Network/API errors → return 500 with error message

## Mood Mapping

Raw moods are automatically mapped to 7 standardized food moods:

| Raw Mood | Food Mood |
|----------|-----------|
| energetic, excited, motivated | happy |
| tired, exhausted, sluggish | bored |
| stressed, overwhelmed, frazzled | stressed |
| anxious, nervous, worried | anxious |
| sad, down, depressed | sad |
| angry, frustrated, upset | angry |
| calm, relaxed, peaceful, neutral | neutral |

## Integration Points

1. **SentimentAnalyzer** (`utils/sentiment_analyzer.py`)
   - `detect_mood(message)` - extracts mood from text
   - `map_to_food_mood(mood)` - standardizes mood to food recommendation categories

2. **Mood Food Retriever** (`utils/mood_food_retriever.py`)
   - `get_mood_food_candidates(mood, context, limit)` - vector similarity search

3. **Groq Helper** (`utils/groq_helper.py`)
   - `chat(messages, system_prompt)` - LLM-powered recommendations

## Usage Examples

### Example 1: Mood Detection from Message
```bash
curl -X POST http://localhost:8000/mood-food/suggest \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "user123",
    "message": "I am feeling so happy and energetic today!"
  }'
```

Response: Suggests foods for "happy" mood (energetic → happy mapping)

### Example 2: Direct Mood with Constraints
```bash
curl -X POST http://localhost:8000/mood-food/suggest \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "user123",
    "mood": "stressed",
    "constraints": {
      "veg": true,
      "max_cal": 400,
      "allergies": ["nuts"]
    }
  }'
```

Response: Suggests vegetarian foods ≤400 cal without nuts for "stressed" mood

### Example 3: Message + Constraints
```bash
curl -X POST http://localhost:8000/mood-food/suggest \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "user123",
    "message": "I am really tired today",
    "constraints": {
      "max_cal": 500
    }
  }'
```

Response: Detects "tired" → "bored" mood, suggests foods ≤500 cal

## Error Handling

| Scenario | Response |
|----------|----------|
| No mood or message | 400 Bad Request |
| No candidates found | 200 OK with empty suggestions |
| Groq API down | 200 OK with fallback recommendations |
| JSON parsing fails | 200 OK with fallback recommendations |
| Database error | 500 Internal Server Error |
| Unhandled exception | 500 Internal Server Error |

## Database Interactions

- **Read**: `mood_food` table using pgvector for similarity search
- **Write**: None (read-only endpoint)
- **Session Management**: Uses `SessionLocal()` from `db.py` (not needed for this endpoint since mood_food_retriever handles it)

## Performance Considerations

- Vector similarity search: ~50-100ms for 8 results
- Groq API latency: 1-3 seconds
- JSON parsing: <50ms
- Total endpoint latency: 1.5-3.5 seconds

## Testing

Run `test_mood_food_endpoint.py`:
- Tests mood detection flow
- Tests JSON parsing with various formats
- Tests all constraint combinations
- Validates fallback behavior

## Future Enhancements

1. Cache frequently requested moods
2. Add user preference learning (track which recommendations they accept)
3. Integrate with meal logging to avoid repeated suggestions
4. Add nutritional guidance based on daily intake
5. Support dietary goals (e.g., "high protein", "low carb")
