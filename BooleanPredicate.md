- [List of Validators](#list-of-validators)
  - [true](#true)
  - [false](#false)
  - [oneOf](#oneof)
  - [not](#not)

# List of Validators

## true
Test a boolean to be true.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.boolean.true | true | - |

## false
Test a boolean to be false.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.boolean.false | true | - |

## oneOf
Tests if the boolean is an element of the specified list.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.boolean.oneOf | boolean[] | List of possible values. |

## not
Invert the following validators.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.boolean.not | BooleanPredicate | - |
