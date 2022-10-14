- [List of Validators](#list-of-validators)
  - [equal](#equal)
  - [oneOf](#oneof)
  - [not](#not)

# List of Validators

## equal
Test a short to be equal to a specified short.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.short.equal | short | Expected value to match |

## oneOf
Tests if the short is an element of the specified list.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.short.oneOf | short[] | List of possible values |

## not
Invert the following validators.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.short.not | ShortPredicate | - |
