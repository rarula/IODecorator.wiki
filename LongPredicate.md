- [List of Validators](#list-of-validators)
  - [equal](#equal)
  - [oneOf](#oneof)
  - [not](#not)

# List of Validators

## equal
Test a long to be equal to a specified long.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.long.equal | long | Expected value to match |

## oneOf
Tests if the long is an element of the specified list.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.long.oneOf | long[] | List of possible values |

## not
Invert the following validators.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.long.not | LongPredicate | - |
