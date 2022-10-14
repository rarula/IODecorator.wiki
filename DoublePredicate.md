- [List of Validators](#list-of-validators)
  - [equal](#equal)
  - [oneOf](#oneof)
  - [not](#not)

# List of Validators

## equal
Test a double to be equal to a specified double.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.double.equal | double | Expected value to match |

## oneOf
Tests if the double is an element of the specified list.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.double.oneOf | double[] | List of possible values |

## not
Invert the following validators.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.double.not | DoublePredicate | - |
