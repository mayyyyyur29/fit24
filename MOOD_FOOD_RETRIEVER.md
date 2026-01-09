# Mood Food RAG Retriever Implementation

## Overview
A RAG-style retriever for mood-based food recommendations using vector similarity search via pgvector.

## File Created
**`utils/mood_food_retriever.py`**

## Function
```python
def get_mood_food_candidates(
    mood: str,
    context: str = "",
    limit: int = 8,
    db: Optional[Session] = None
) -> list[dict]
```

## How It Works

### 1. Query Building
- Constructs a query string: `"mood: {mood}; context: {context}"`
- Example: `"mood: happy; context: looking for comfort"`

### 2. Embedding
- Uses the shared SentenceTransformer model (`all-MiniLM-L6-v2`, 384-dim)
- Same model used in server.py and embedding generation script
- Converts query string to vector representation

### 3. Similarity Search
- Queries the `mood_food` table using pgvector
- Uses cosine distance operator: `.embedding.op("<->")(query_vec)`
- Orders results by cosine distance (smallest = most similar)
- Limits to specified number of results (default 8)

### 4. Return Format
Returns a list of dictionaries with:
```python
{
    "id": str,                    # UUID
    "title": str,                 # Food name
    "description": str,           # Optional description
    "mood_tags": list[str],       # e.g., ["happy", "comfort"]
    "tags": list[str],            # e.g., ["chocolate", "dessert"]
    "calories": int | None,       # Nutritional info
    "macros": dict                # e.g., {"protein": 20, "carbs": 40}
}
```

## Error Handling
- Gracefully returns empty list `[]` on any error instead of raising exceptions
- Logs errors with full traceback for debugging
- Never crashes the calling code

## Key Features
✅ Uses shared embedder (consistent with server)  
✅ Supports optional SQLAlchemy session parameter  
✅ Automatic session management (creates/closes as needed)  
✅ Configurable limit for results  
✅ Graceful error handling  
✅ Comprehensive logging  
✅ Type hints for better IDE support  

## Testing
Created `test_mood_retriever.py` and `test_retriever_validation.py` with comprehensive tests:
- Basic mood queries (happy, stressed, tired)
- Context-aware searches
- Custom result limits
- Data structure validation
- All tests passing ✅

## Usage Example
```python
from utils.mood_food_retriever import get_mood_food_candidates

# Simple query
foods = get_mood_food_candidates(mood="happy")

# With context
foods = get_mood_food_candidates(
    mood="stressed",
    context="need calming snacks",
    limit=5
)

# With existing session
from db import SessionLocal
session = SessionLocal()
foods = get_mood_food_candidates(
    mood="energetic",
    context="quick energy boost",
    limit=10,
    db=session
)
session.close()
```

## Integration Points
- Can be imported and used in `server.py` to add mood-based food recommendations to chat responses
- Pairs with `utils.sentiment_analyzer.py` for mood detection
- Complements existing recipe retrieval with mood-awareness
