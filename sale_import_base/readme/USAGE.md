Use the batch_process_imports method which requires a list of dicts as
input and returns a list of job ids.

To process a payload at once instead of in a job, create it with the
context key `sale_import_no_delay`: the sale order is created in the same
transaction, errors are raised to the caller and the payload keeps the
created order.
