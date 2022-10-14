- [List of Validators](#list-of-validators)
  - [equal](#equal)
  - [oneOf](#oneof)
  - [not](#not)

# List of Validators

## equal
Test an int to be equal to a specified int.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.int.equal | int | Expected value to match |

## oneOf
Tests if the int is an element of the specified list.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.int.oneOf | int[] | List of possible values |

## not
Invert the following validators.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.int.not | IntPredicate | - |
