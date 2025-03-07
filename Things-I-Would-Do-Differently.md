## Simpler tagging
The current tagging implementation can be simplified. There are three tag tables:
- Tags
- FinanceRecordTags
- FinanceUserTags

As the name implies, FinanceUserTags associates users to the tags they've created. These tags are used to populate the combobox when creating, editing, or searching finance records. When a user creates or edits a finance record, the API needs to check that the user has created each tag. This protects against the case where a user tries to pass random tag IDs to associate tags created by other users.

### What's wrong with the current implementation?
It works, but it's more complicated than it needs to be.
- an extra DB query is needed validate the tags
- more complicated tag combobox logic. If you create a finance record with 5 new tags, 5 POST requests need to be made to create the finance user tags before the finance record itself can be created. Also need to deal with the case where tag creation fails. These aren't a big issue, but still something to consider

### Thoughts on an improved implementation
- pass tag names instead of IDs
    + if the client can no longer pass random tag IDs, the "user owns each tag" validation is no longer needed
- update tag combobox to not send a POST request for each finance user tag
- remove the FinanceUserTags table altogether
    + in order to support tag combobox autocompletion, we still need a way to retrieve all tags created by the user and group by type. But this can be accomplished via a query. We don't **need** a separate table
    + this does mean that users can no longer create tags that aren't associated with any finance records. I'm ok with this, though


## SQL table capitalization
By default, EF Core generates table names based on the entity class names. e.g. "FinanceRecords". This is annoying when querying the database using `psql` because you have to surround all table & column names with double quotes.
```sql
SELECT "Id"
FROM "FinanceRecords";
```

Instead, EF Core should've been set up to use a snake_case naming convention.


## Automatically sort & group imports
Up until now, I've been manually sorting and grouping imports. Instead, I should've found a way / tool to automatically handle this (e.g. on save).