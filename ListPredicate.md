- [List of Validators](#list-of-validators)
  - [length](#length)
  - [minLength](#minlength)
  - [maxLength](#maxlength)
  - [equal](#equal)
  - [empty](#empty)
  - [includes](#includes)
  - [includesAny](#includesany)
  - [oneOf](#oneof)
  - [not](#not)

# List of Validators

## length
Test a list to have a specific length.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.list.length | int | The length of the list |

## minLength
Test a list to have a minimum length.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.list.minLength | int | The minimum length of the list |

## maxLength
Test a list to have a maximum length.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.list.maxLength | int | The maximum length of the list |

## equal
Test a list to be equal to a specified list.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.list.equal | list | Expected value to match |

## empty
Test a list to be empty.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.list.empty | true | - |

## includes
Tests if the list contains all the specified elements.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.list.includes | any[] | The elements to be included in the list |

## includesAny
Tests if the list contains any of the specified elements.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.list.includesAny | any[] | The elements to be included in the list |

## oneOf
Tests if the list is an element of the specified list.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.list.oneOf | list[] | List of possible values |

## not
Invert the following validators.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.list.not | ListPredicate | - |
