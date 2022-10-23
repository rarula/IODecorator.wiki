NBTが指定された条件に合致するかどうかを検証します

### 呼び出し
```mcfunction
function iodeco:api/validate
```

### 引数
| ストレージ | 型 | 説明 |
| :- | :- | :- |
| iodeco: in.name | string | 対象のNBTの名前 |
| iodeco: in.value | any | 対象のNBT |
| iodeco: in.{type} | [Predicate](https://github.com/rarula/IODecorator/wiki/Predicate) | 指定する条件 |

### 戻り値
| ストレージ | 型 | 説明 |
| :- | :- | :- |
| iodeco: out.success | boolean | 検証の成否 (条件に合致した場合は `true`、それ以外の場合は `false`) |
| iodeco: out.error | [Error](https://github.com/rarula/IODecorator/wiki/Types#error) | 検証前に発生したエラー |
| iodeco: out.{type} | [Result](https://github.com/rarula/IODecorator/wiki/Types#result) | 指定した{type}の検証結果 |
| iodeco: out.{type}.{validator} | [Result](https://github.com/rarula/IODecorator/wiki/Types#result) | 指定した{validator}の検証結果 |

### 例
```mcfunction
#> example:util

data modify storage iodeco: in.name set value "input"
data modify storage iodeco: in.value set from storage _ input

data modify storage iodeco: in.string.minLength set value 5
data modify storage iodeco: in.string.maxLength set value 10
function iodeco:api/validate

data modify storage iodeco: in.errorList append from storage iodeco: out.error
data modify storage iodeco: in.errorList append from storage iodeco: out.string.error
data modify storage iodeco: in.errorList append from storage iodeco: out.string.minLength.error
data modify storage iodeco: in.errorList append from storage iodeco: out.string.maxLength.error
function iodeco:api/throw

# ...
```
```mcfunction
data remove storage _ input
function example:util
# -> ArgumentError: An argument for 'input' was not specified.

data modify storage _ input set value 3
function example:util
# -> TypeMismatchError: Expected type of 'input' is 'string', but received type is 'int'.

data modify storage _ input set value "abc"
function example:util
# -> ArgumentError: Expected 'input' to have a minimum length of '5', but got 'abc'.

data modify storage _ input set value "abcdeABCDE12345"
function example:util
# -> ArgumentError: Expected 'input' to have a maximum length of '10', but got 'abcdeABCDE12345'.

data modify storage _ input set value "abcde"
function example:util
# -> OK
```
