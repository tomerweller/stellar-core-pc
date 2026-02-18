## Pseudocode: stellar-core/src/util/xdrquery/XDRQueryEval.cpp

Evaluation engine for XDR query expressions. Implements
an AST of literal, field, boolean, comparison, and
accumulator nodes that evaluate against dynamic XDR data.

### NullField comparison operators

```
"Null fields should not be compared directly."
all operators (==, !=, <, <=, >, >=):
  → error "not supported"
```

### LiteralNode (constructor)

```
mType = valueType
mValue = val
if mType == NULL_LITERAL:
  mValue = NullField()
```

### LiteralNode::eval

```
→ mValue
```

### LiteralNode::getType

```
→ LITERAL
```

### LiteralNode::resolveIntType

"Lazily resolve string-encoded int literal to
the concrete integer type of the column it is
compared against."

```
if column_value is string:
  → error "String column compared with int"

value_str = mValue as string
convert value_str to matching integer type:
  int32  → stoi(value_str),
           check range
  int64  → stoll(value_str)
  uint32 → stoul(value_str),
           check range
  uint64 → stoull(value_str)
  else   → error "Unexpected column type"

GUARD out_of_range
  → error "Value out of type range"
```

### FieldNode (constructor)

```
mFieldPath = [initField]
```

### FieldNode::eval

```
→ xdrGetter.getField(mFieldPath)
```

### FieldNode::getType

```
→ COLUMN
```

### FieldNode::getName

```
→ join(mFieldPath, ".")
```

### EntrySizeNode::eval

```
→ xdrGetter.getSize()
```

### EntrySizeNode::getType

```
→ COLUMN
```

### EntrySizeNode::getName

```
→ "entry_size"
```

### TTLNode::eval

```
→ xdrGetter.getLiveUntilLedger()
```

### TTLNode::getType

```
→ COLUMN
```

### TTLNode::getName

```
→ "ttl"
```

### BoolEvalNode::eval

```
→ evalBool(xdrGetter)
```

### BoolOpNode (constructor)

```
mType = nodeType
mLeft = left
mRight = right
```

### BoolOpNode::evalBool

```
switch mType:
  AND:
    → left.evalBool(getter)
      and right.evalBool(getter)
  OR:
    → left.evalBool(getter)
      or right.evalBool(getter)
```

### ComparisonNode (constructor)

"Keep column as left argument for simplicity
of type check during evaluation."

```
mType = nodeType
mLeft = left
mRight = right

if right.type == COLUMN:
  swap(mLeft, mRight)
  "invert the operation"
  switch mType:
    LT → GT
    LE → GE
    GT → LT
    GE → LE
    else → unchanged
```

### ComparisonNode::evalBool

```
left_val = mLeft.eval(xdrGetter)
GUARD left_val is null         → false

if left is COLUMN and right is LITERAL:
  "lazily resolve int literal type"
  if literal.type == INT
     and literal.value is string:
    literal.resolveIntType(
      left_val, column.getName())

right_val = mRight.eval(xdrGetter)
GUARD right_val is null        → false

left_is_null = left_val is NullField
right_is_null = right_val is NullField
if left_is_null or right_is_null:
  → compareNullFields(
      left_is_null, right_is_null)

GUARD type mismatch
  → error "Type mismatch"

switch mType:
  EQ: → left_val == right_val
  NE: → left_val != right_val
  LT: → left_val < right_val
  LE: → left_val <= right_val
  GT: → left_val > right_val
  GE: → left_val >= right_val
```

**Calls**: [`LiteralNode::resolveIntType`](#literalnoderesolveinttype), [`compareNullFields`](#comparisonnodecomparenullfields)

### ComparisonNode::compareNullFields

```
switch mType:
  EQ: → left_is_null == right_is_null
  NE: → left_is_null != right_is_null
  LT, LE, GT, GE:
    → error "NULL only supports == and !="
```

### Accumulator (constructor, type only)

```
→ delegate to Accumulator(type, null column)
```

### Accumulator (constructor, type + column)

```
mType = nodeType
mColumn = column
switch mType:
  AVERAGE: mValue = 0.0
  COUNT:   mValue = 0 (uint64)
  SUM:     mValue = 0 (uint64)
```

### Accumulator::addEntry

```
if mType != COUNT:
  column_value = mColumn.eval(xdrGetter)
  GUARD column_value is null   → return

mCount += 1

switch mType:
  AVERAGE:
    MUTATE mValue += column_value as double
    NOTE: non-integral types → error
  SUM:
    MUTATE mValue += column_value as uint64
    NOTE: non-integral types → error
  COUNT:
    no-op (only counting)
```

### Accumulator::getValue

```
if mType == COUNT:
  → mCount
if mType == AVERAGE:
  GUARD mCount == 0            → 0.0
  → mValue / mCount
→ mValue
```

### Accumulator::getName

```
switch mType:
  AVERAGE: → "avg(" + column.name + ")"
  SUM:     → "sum(" + column.name + ")"
  COUNT:   → "count"
```

### AccumulatorList (constructor)

```
mAccumulators = [accumulator]
```

### AccumulatorList::addAccumulator

```
append accumulator to mAccumulators
```

### AccumulatorList::addEntry

```
for each accumulator in mAccumulators:
  accumulator.addEntry(xdrGetter)
```

**Calls**: [`Accumulator::addEntry`](#accumulatoraddentry)

### AccumulatorList::getAccumulators

```
→ mAccumulators
```

### ColumnList (constructor)

```
mColumns = [column]
```

### ColumnList::addColumn

```
append column to mColumns
```

### ColumnList::getValues

```
results = []
for each column in mColumns:
  append column.eval(xdrGetter) to results
→ results
```

### ColumnList::getColumnNames

```
names = []
for each column in mColumns:
  append column.getName() to names
→ names
```

### resultToString

```
→ format value using fmt::to_string
```

### format_as (NullField)

```
→ "<notset>"
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~380   | ~200       |
| Functions     | 33     | 33         |
