### Description
The `ws1_prune_safeguard_halt_on_assigned` key controls what the `WorkSpaceOnePruner` processor does when its safeguard detects that an app version marked for pruning is still assigned to one or more devices.

* `True` (default): the pruner halts with a `ProcessorError`. Nothing is deleted and the recipe run fails.
* `False`: the pruner exits gracefully without deleting anything. It records a warning summary in `ws1_pruner_summary_result`, sets the output variable `ws1_prune_safeguard_triggered` to `True` and sets `ws1_slack_failure_message`, so a following `WorkSpaceOneSlacker` processor can post a warning (not an error) to Slack.

Accepted "off" values are `False`, `0` and `no` (case-insensitive); anything else enables the safeguard halt.

Default: `True`. Possible values: `True` or `False`

Please provide the value as a **string** in the recipe override (e.g. `'False'`), not as a YAML boolean.

Recipe override example:
```yaml
Input:
  WS1_PRUNE_SAFEGUARD_HALT_ON_ASSIGNED: 'False'
```
or as an environment variable across recipes:
```sh
export AUTOPKG_ws1_prune_safeguard_halt_on_assigned=False
```

**Deprecated name**: this key was previously called `ws1_safeguard_halt_on_assigned`. The old name is still honoured, but logs a deprecation warning; please rename it in your pruner overrides. If both names are set, `ws1_prune_safeguard_halt_on_assigned` wins.

See also [[ws1_app_versions_prune]] and [[ws1_app_versions_to_keep]]

**Required**: False, you can leave it at the default setting of 'True' so the pruner hard-stops when a safeguard triggers.
