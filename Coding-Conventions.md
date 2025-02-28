## Frontend
### Imports
- separate external and internal imports with comments
```js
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
```js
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
### Response format
TODO

- all errors should be problem details
TODO


## Git
- begin commits with `<ISSUE #>-<TYPE>: `, where "TYPE" is FE, API, INFRA, or DOCS
```text
149-FE: Replace search provider with store
```