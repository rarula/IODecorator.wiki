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
Test a int array to have a specific length.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.intArray.length | int | The length of the array |

## minLength
Test a int array to have a minimum length.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.intArray.minLength | int | The minimum length of the array |

## maxLength
Test a int array to have a maximum length.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.intArray.maxLength | int | The maximum length of the array |

## equal
Test a int array to be equal to a specified int array.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.intArray.equal | int_array | Expected value to match |

## empty
Test a int array to be empty.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.intArray.empty | true | - |

## includes
Tests if the int array contains all the specified elements.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.intArray.includes | int[] | The elements to be included in the array |

## includesAny
Tests if the int array contains any of the specified elements.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.intArray.includesAny | int[] | The elements to be included in the array |

## oneOf
Tests if the int array is an element of the specified list.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.intArray.oneOf | int_array[] | List of possible values |

## not
Invert the following validators.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.intArray.not | IntArrayPredicate | - |
