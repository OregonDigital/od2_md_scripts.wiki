⚠️ IN PROGRESS ⚠️ 

List of fields that importer-solr.py returns and what they mean

**Works in solr**: how many works Solr can detect exist in the database for your importer

**File set id**: as of the last indexing, no file sets are associated with the work (but they might exist, without being connected)

**Works in collection**: if a work is a member of a collection or not (parent collection field lists which one(s) have members in the importer)

**Missing or bad thumbnail path**: whether a work has a valid path to the thumbnail image. You can expect to see no thumbnail in OD if not.

**Works are suppressed**: suppressed works haven't been reviewed yet, but are in the OD system.

**Unexpected workflow state**: works aren't suppressed (unreviewed) or reviewed -- something weird is happening. You may not see the work in OD in any area, or they might have been frozen or had some other error during the import

**Private visibility**: works are private, not public. If you see "All works have correct visibility" they're all public.
