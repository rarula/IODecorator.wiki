- [List of Validators](#list-of-validators)
  - [equal](#equal)
  - [oneOf](#oneof)
  - [not](#not)

# List of Validators

## equal
Test a byte to be equal to a specified byte.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.byte.equal | byte | Expected value to match |

## oneOf
Tests if the byte is an element of the specified list.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.byte.oneOf | byte[] | List of possible values |

## not
Invert the following validators.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.byte.not | BytePredicate | - |
