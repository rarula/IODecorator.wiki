- [List of Validators](#list-of-validators)
  - [equal](#equal)
  - [oneOf](#oneof)
  - [not](#not)

# List of Validators

## equal
Test a float to be equal to a specified float.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.float.equal | float | Expected value to match |

## oneOf
Tests if the float is an element of the specified list.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.float.oneOf | float[] | List of possible values |

## not
Invert the following validators.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.float.not | FloatPredicate | - |
