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
Test a long array to have a specific length.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.longArray.length | int | The length of the array |

## minLength
Test a long array to have a minimum length.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.longArray.minLength | int | The minimum length of the array |

## maxLength
Test a long array to have a maximum length.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.longArray.maxLength | int | The maximum length of the array |

## equal
Test a long array to be equal to a specified long array.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.longArray.equal | long_array | Expected value to match |

## empty
Test a long array to be empty.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.longArray.empty | true | - |

## includes
Tests if the long array contains all the specified elements.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.longArray.includes | long[] | The elements to be included in the array |

## includesAny
Tests if the long array contains any of the specified elements.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.longArray.includesAny | long[] | The elements to be included in the array |

## oneOf
Tests if the long array is an element of the specified list.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.longArray.oneOf | long_array[] | List of possible values |

## not
Invert the following validators.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.longArray.not | LongArrayPredicate | - |
