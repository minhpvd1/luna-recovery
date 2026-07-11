---
name: json-manipulation
description: JSON processing and transformation. Use for JSON manipulation. Triggers on JSON, jq, parse, transform, convert, extract, filter, JSON schema.
---

# JSON Manipulation

## jq Commands
```bash
# Pretty print
cat file.json | jq .

# Extract field
cat file.json | jq '.key'

# Filter array
cat file.json | jq '.items[] | select(.status == "active")'

# Transform
cat file.json | jq '{name: .fullName, age: .yearsOld}'

# Count
cat file.json | jq '.items | length'
```

## Python
```python
import json
data = json.loads(text)
filtered = [x for x in data if x['active']]
result = json.dumps(filtered, indent=2)
```

## Rules
- Use jq for CLI processing
- Use Python for complex transformations
- Always validate JSON before processing