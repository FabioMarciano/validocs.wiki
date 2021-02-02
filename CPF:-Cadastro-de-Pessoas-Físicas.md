**CPF** or _Cadastro de Pessoas Físicas_ is a brazilian federal document required for **natural persons**.

The **CPF** is a number made of **11** digits. Nine (**9**) of them distributed in three (**3**) groups with three (**3**) digits each and a pair (**2**) of verifying digit. To test the document validity is necessary to make a mathematical operation to calculate the pair of verifying digits one by one.

### Number mask

Normally (for better readability) the number is masked using two _dots_ and a _hyphen_: `xxx.xxx.xxx-xx`.

The mask **is not** necessary to validate the number.

### Fiscal Regions

The eight first CPF numbers are random values, the ninth number is a value between 0 and 9 that represents the fiscal region where the number was requested. There are ten (**10**) fiscal regions. Each fiscal region is composed of one or more states of the Brazilian federation:

- **0:** RS
- **1:** DF, GO, MT, MS, TO
- **2:** AC, AP, AM, PA, RO, RR
- **3:** CE, MA, PI
- **4:** AL, PB, PE, RN
- **5:** BA, SE
- **6:** MG
- **7:** ES, RJ
- **8:** SP
- **9:** PR, SC

## Usage

### Importing

To import the **CPF** module you can:

```typescript
import CPF from 'validocs/cpf';
```
Or:

```typescript
import { CPF } from 'validocs';
```

You may also import it using the `require` syntax:

```typescript
const CPF = require('validocs/cpf');
```
Or:

```typescript
const { CPF } = require('validocs');
```
___
### The Cpf type

In order to declare our **Cpf** variables and constants properly with typescript, we have to _import_ the `Cpf` type and use it this way:

```typescript
import CPF from 'validocs/cpf';

let cpf: CPF.Cpf;

```

Or import just the type:

```typescript
import { Cpf } from 'validocs/cpf';

let cpf: Cpf;

```
___
### Constants

There are some **CPF** related defined constants that could be used to help with validations, tests, conditions and whatever is needed:

#### CPF_FISCAL_REGION_DATA

It is a bi-dimensional array that stores all fiscal regions.

```typescript
CPF.CPF_FISCAL_REGION_DATA
```

#### CPF_UNMASKED_FISCAL_REGION_DIGIT_INDEX

The fiscal region digit index **position** on an _unmasked_ **CPF**.

```typescript
CPF.CPF_UNMASKED_FISCAL_REGION_DIGIT_INDEX
```

#### CPF_FORMATED_FISCAL_REGION_DIGIT_INDEX

The fiscal region digit index **position** on a _formated_ **CPF**.

```typescript
CPF.CPF_FORMATED_FISCAL_REGION_DIGIT_INDEX
```

#### CPF_UNMASKED_LENGTH

The _unmasked_ **CPF** length.

```typescript
CPF.CPF_UNMASKED_LENGTH
```

#### CPF_FORMATED_LENGTH

The _formated_ **CPF** length.

```typescript
CPF.CPF_FORMATED_LENGTH
```

#### FiscalRegion

Is an enumerated list that stores all `Cpf` Fiscal Regions from 0 to 9 (`FR0 ... FR9`).

```
CPF.FiscalRegion.FR0
// Fiscal Region 0

CPF.FiscalRegion.FR1
// Fiscal Region 1

CPF.FiscalRegion.FR2
// Fiscal Region 2

...

CPF.FiscalRegion.FR9
// Fiscal Region 9
```

It can be used together the `CPF_FISCAL_REGION_DATA` constant:

```typescript
console.log(CPF.CPF_FISCAL_REGION_DATA[CPF.FiscalRegion.FR8]);
// ['SP']
```
___
### Functions

#### Format

Returns a well-formed `Cpf` number (Cpf string like type). The value to be formatted is a `Cpf` string like type with 1 to 11 characters because the function have the ability to mask it partially using the `mask` function.

```typescript
format(cpf: Cpf): Cpf
```

| Param | Type | Description | Example |
| ----- | ----- | ----- | ----- |
| cpf | Cpf | The value to be formated | '11111111111' |

**Example:**

```typescript
import { CPF } from 'validocs/cpf';

console.log(CPF.format('11111111111'));
// 111.111.111-11
```
___
#### Mask

Formats a given `Cpf` number (even partially). Use it in cases if need to gradually mask an incomplete number (e.g.: while user input). This function use to be slower than the `format` function.

```typescript
mask(cpf: Cpf): Cpf
```

| Param | Type | Description | Example |
| ----- | ----- | ----- | ----- |
| cpf | Cpf | The value to be formated | '11111111111' |

**Example:**

```typescript
import { CPF } from 'validocs/cpf';

console.log(CPF.mask('11111111111'));
// 111.111.111-11

console.log(CPF.mask('111111111'));
// 111.111.111

console.log(CPF.mask('1111111'));
// 111.111.1

console.log(CPF.mask('111'));
// 111

```
___

#### Unmask

Removes all non-digit characters of a given `Cpf` number (even partially). In other words is the opposite of the `format` and `mask` functions.

```typescript
unmask(cpf: Cpf): Cpf
```

| Param | Type | Description | Example |
| ----- | ----- | ----- | ----- |
| cpf | Cpf | The value to be unmasked | '111.111.111-11' |

**Example:**

```typescript
import { CPF } from 'validocs/cpf';

console.log(CPF.unmask('111.111.111-11'));
// 11111111111

console.log(CPF.mask('111.111.1-'));
// 1111111
```
___
#### Sequence

Checks if the given `Cpf` number is made with repeated numbers (e.g.: 11111111111, 2222222222, ...).

```typescript
sequence(cpf: Cpf): boolean
```

| Param | Type | Description | Example |
| ----- | ----- | ----- | ----- |
| cpf | Cpf | The value to be checked | '111.111.111-11' |

**Example:**

```typescript
import { CPF } from 'validocs/cpf';

console.log(CPF.sequence('111.111.111-11'));
// true

console.log(CPF.sequence('222.222.222-22'));
// true

console.log(CPF.mask('123.456.789-01'));
// false
```
___
#### Test

Tests if the given value is a valid `Cpf` number.

```typescript
test(cpf: Cpf, { strict = false }: Options = {}): boolean
```

| Param | Type | Required | Description | Example |
| ----- | ----- | ----- | ----- | ----- |
| cpf | Cpf | yes | The value to be checked | '111.111.111-11' |
| options | Options | no | An object with options to be used on test | { strict: true } |
| options.strict | boolean | no | If true check if the `Cpf` number is well-formed. Default: false. | { strict: true } |

**Example:**

```typescript
import { CPF } from 'validocs/cpf';

console.log(CPF.test('053.134.390-14'));
// true
// valid

console.log(CPF.test('05313439014'));
// true
// valid

console.log(CPF.test('053.134.390-14', { strict: true }));
// true
// valid and well-formed

console.log(CPF.test('05313439014', { strict: true }));
// false
// valid but not well-formed

console.log(CPF.test('222.222.222-22'));
// false
// invalid and well-formed

console.log(CPF.test('22222222222', { strict: true }));
// false
// invalid and not well-formed
```
___
#### Region

Returns the fiscal region of a given `Cpf` number or undefined if not valid (strict mode).

```typescript
region(cpf: Cpf, { strict = false }: Options = {}): string | undefined
```

| Param | Type | Required | Description | Example |
| ----- | ----- | ----- | ----- | ----- |
| cpf | Cpf | yes | The value to be checked | '111.111.111-11' |
| options | Options | no | An object with options to be used on test | { strict: true } |
| options.strict | boolean | no | If true check if the `Cpf` number is valid. Default: false. | { strict: true } |

**Example:**

```typescript
import { CPF } from 'validocs/cpf';

console.log(CPF.region('111.111.111-11'));
// DF, GO, MT, MS, TO

console.log(CPF.region('111.111.111-11', { strict: true }));
// undefined
// CPF number is not valid
```