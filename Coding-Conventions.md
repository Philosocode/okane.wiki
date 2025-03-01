## Git
- begin commits with `<ISSUE #>-<TYPE>: `, where "TYPE" is FE, API, INFRA, or DOCS
```text
149-FE: Replace search provider with store

Additional details / context below as needed...
```


## Frontend
### Tests
- test files end in `.spec.ts`
- test files are placed beside source files (e.g. `@/components/A.vue`, `@/components/A.spec.ts`)

### Variable naming
#### Acronym capitalization
- capitalize only the first letter of acronyms (e.g. `Api` instead of `API`)
    + this is inconsistent with JavaScript's built-in names (e.g. `XMLHttpRequest`, `URLSearchParams`). However, it's consistent with DotNet's acronym naming convention. I thought it was simpler to use the same scheme across the project rather than having to remember to capitalize all letters on the frontend VS only the first letter on the backend

#### ALL_CAPS
- use ALL_CAPS + snake case for primitive constants and objects that contain primitives
- use camel case otherwise
```ts
const GLOBAL_THING = 'global thing'

const SHARED_COPY = {
    ACTIONS = {
        A: 'A',
    }
}

const apiRoutes = {
    login: () => `${basePath}/login`
}
```


### Imports
- except for components, use named exports
```diff
- export default function isFinanceRecordType(value: string): value is FINANCE_RECORD_TYPE {
+ export function isFinanceRecordType(value: string): value is FINANCE_RECORD_TYPE {
    ....
  }
```

- separate external and internal imports with comments
```ts
// External
import { useMutation } from '@tanstack/vue-query'

// Internal
import Component from '@shared/components/Component.vue'
```

- group internal imports as follows:
    + components
    + constants
    + types
    + composables
    + providers
    + services
    + utils
    + testing
- sort imports within a group from A-Z
- lines with a greater number of imports go below lines with a fewer number of imports
```ts
// External
import { computed, ref, useTemplateRef } from 'vue'

// Internal
import AppButton from '@shared/components/button/AppButton.vue'
import FinanceRecordAmountFilter from '@features/financeRecords/components/searchFilters/FinanceRecordAmountFilter.vue'
import FormInput from '@shared/components/form/FormInput.vue'
import ModalActions from '@shared/components/modal/ModalActions.vue'

import { FINANCES_COPY } from '@features/financeRecords/constants/copy'
import { SORT_DIRECTION_OPTIONS } from '@shared/constants/search'
import { BUTTON_TYPE, INPUT_TYPE } from '@shared/constants/form'
import {
  DEFAULT_FINANCE_RECORD_SEARCH_FILTERS,
  FINANCE_RECORD_SORT_FIELD_OPTIONS,
  SEARCH_FINANCE_RECORDS_TYPE_OPTIONS,
} from '@features/financeRecords/constants/searchFilters'

import { type FinanceRecordSearchFiltersFormState } from '@features/financeRecords/types/searchFilters'

import { useFinanceRecordSearchStore } from '@features/financeRecords/composables/useFinanceRecordSearchStore'

import { isFinanceRecordType } from '@features/financeRecords/utils/financeRecord'
import {
  mapFinanceRecordSearchFilters,
  mapFinanceRecordSearchFiltersFormState,
} from '@features/financeRecords/utils/mappers'
```


## Backend
### Response formats
For responses with bodies, the backend should ensure the response matches one of the below formats:

#### Non-paginated
```json
{
    "items": ["financeRecord1"],
    "status": 200
}
```

#### Paginated
```json
{
    "items": ["financeRecord1"],
    "hasNextPage": true,
    "status": 200
}
```

#### Errors
All errors should be formatted as [problem details](https://www.milanjovanovic.tech/blog/problem-details-for-aspnetcore-apis).
```js
{
    "detail": "The finance record with the specified identifier was not found", // Human-readable explanation of this specific error.
    "status": 404, // HTTP status code
    "instance": "GET /api/finance-records/10", // URI identifying the specific instance
    "title": "Not Found", // Short human-readable summary of the problem
    "type": "https://datatracker.ietf.org/doc/html/rfc9110#section-15.5.5" // URI reference identifying the problem type
};
```