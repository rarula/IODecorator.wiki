NBTが指定された型のいずれかに一致するかどうかを検証します

## 使い方

### 呼び出し
```mcfunction
function iodeco:api/any
```

### 引数
| ストレージ | 型 | 説明 |
| :- | :- | :- |
| iodeco: in.name | string | 対象のNBTの名前 |
| iodeco: in.value | any | 対象のNBT |
| iodeco: in.types | [Type](https://github.com/rarula/IODecorator/wiki/Types#type)[] | 期待される型のリスト |

### 戻り値
| ストレージ | 型 | 説明 |
| :- | :- | :- |
| iodeco: out.success | boolean | 検証の成否 (いずれかに一致した場合は `true`、それ以外の場合は `false`) |
| iodeco: out.error | [Error](https://github.com/rarula/IODecorator/wiki/Types#error) | 発生したエラー |
| iodeco: out.type | [Type](https://github.com/rarula/IODecorator/wiki/Types#type) | 対象のNBTの型を表す文字列 |

### 例
```mcfunction
#> example:util

data modify storage iodeco: in.value set from storage _ input
data modify storage iodeco: in.name set value "input"
data modify storage iodeco: in.types set value ["int", "string"]
function iodeco:api/any

data modify storage iodeco: in.errorList append from storage iodeco: out.error
function iodeco:api/throw

# ...
```
```mcfunction
data modify storage minecraft:_ input set value 1b
function example:util
# -> TypeMismatchError: Expected type of 'input' is 'int | string', but received type is 'byte'.

data modify storage minecraft:_ input set value 3
function example:util
# -> OK

data modify storage minecraft:_ input set value "abc"
function example:util
# -> OK
```