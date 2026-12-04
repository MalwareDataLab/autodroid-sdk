---
'autodroid': minor
---

Add the `BOOLEAN_LIST` parameter type: true or false items, each sent to the processor as the parameter's `true_value` or `false_value`. Add `is_comma_joined` to processor parameters (`isCommaJoined` in `admin processor create` and `update`): a list parameter can send all its items as one comma-separated value, as in `--key a,b`, instead of one value per item.
