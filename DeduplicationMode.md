In deduplication mode, all records are matched against all other records to find potential duplicates. This is the mode you'll use if you want to process an address book to find duplicate entries, or find duplicate registrations across the ```Supplier``` and ```Customer``` tables in a database.

To use it with the [XMLConfig](https://github.com/larsga/Duke/wiki/XMLConfig), just write a normal configuration with a flat list of [Datasources](https://github.com/larsga/Duke/wiki/Datasources).

When [UsingTheAPI](), call ```Processor.deduplicate()``` to run in deduplication mode.

The alternative is [RecordLinkageMode](https://github.com/larsga/Duke/wiki/RecordLinkageMode). 