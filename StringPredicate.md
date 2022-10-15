- [List of Validators](#list-of-validators)
  - [length](#length)
  - [minLength](#minlength)
  - [maxLength](#maxlength)
  - [equals](#equals)
  - [empty](#empty)
  - [oneOf](#oneof)
  - [not](#not)

# List of Validators

## length
Test a string to have a specific length.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.string.length | int | The length of the string |

## minLength
Test a string to have a minimum length.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.string.minLength | int | The minimum length of the string |

## maxLength
Test a string to have a maximum length.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.string.maxLength | int | The maximum length of the string |

## equals
Test a string to be equal to a specified string.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.string.equals | string | Expected value to match |

## empty
Test a string to be empty.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.string.empty | true | - |

## oneOf
Tests if the string is an element of the specified list.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.string.oneOf | string[] | List of possible values |

## not
Invert the following validators.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.string.not | StringPredicate | - |
