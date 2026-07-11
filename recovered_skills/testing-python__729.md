---
name: testing-python
description: Python testing patterns with pytest. Use when writing Python tests. Triggers on pytest, test, fixture, mock, coverage, parametrize.
---

# Python Testing (pytest)

## Fixtures
```python
@pytest.fixture
def user():
    return {'name': 'Test', 'email': 'test@example.com'}

@pytest.fixture
def db():
    conn = create_connection()
    yield conn
    conn.close()
```

## Parametrize
```python
@pytest.mark.parametrize('input,expected', [
    ('hello', 'HELLO'),
    ('world', 'WORLD'),
])
def test_upper(input, expected):
    assert input.upper() == expected
```

## Commands
- pytest -x (stop first failure)
- pytest -v (verbose)
- pytest --cov=src (coverage)
- pytest -k 'test_name' (filter)