**CPF** or _Cadastro de Pessoas Físicas_ is a brazilian federal document required for **natural persons**.

The **CPF** is a number made of **11** digits. Nine (**9**) of them distributed in three (**3**) groups with three (**3**) digits each and a pair (**2**) of verifying digit. To test the document validity is necessary to make a mathematical operation to calculate the pair of verifying digits one by one.

## Number mask

Normally (for better readability) the number is masked using two _dots_ and a _hyphen_: `xxx.xxx.xxx-xx`.

The mask **is not** necessary to validate the number.

## Fiscal Regions

The eight first CPF numbers are random values, the ninth number is a value between 0 and 9 that represents the fiscal region where the number was requested. There are ten (**10**) fiscal regions. Each fiscal region is made of one or more brazilian federation states:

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

You also may import it using the `require` syntax:

```typescript
const CPF = require('validocs/cpf');
```
Or:

```typescript
const { CPF } = require('validocs');
```
___
### Constants

There are some **CPF** related defined constants:

#### CPF_FISCAL_REGION_DATA

It is a zero based and bi-dimensional array that stores all fiscal regions (0 to 9).

```typescript
CPF.CPF_FISCAL_REGION_DATA
```

#### CPF_UNMASKED_FISCAL_REGION_DIGIT_INDEX

The fiscal region digit index **position** on an _unmasked_ **CPF**.

```typescript
CPF.CPF_UNMASKED_FISCAL_REGION_DIGIT_INDEX
```

#### CPF_FORMATED_FISCAL_REGION_DIGIT_INDEX

The fiscal region digit index **position** on an _formated_ **CPF**.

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