# Evidence and validation

The [sanitized dataset](JD_Davidson_Operational_Reliability_Observed_Runs.csv) contains 30 pseudonymous observations. Original source records remain private.

## Reproducing the descriptive results
Count successful run and job results and matching audit log/artifact metadata records. Count distinct audit receipt dates in EST (UTC−05:00). Calculate mean and median comparator offsets only for the 20 observations with same-date provisional attribution. Calculate the mean log interval across all 30 rows.

The ten unresolved intended-slot observations are excluded from the early offset summary. OBS-21 uses a hypothetical previous-date comparator. Offsets are not confirmed scheduler latency.

The log interval starts at the first runner image provisioner group log and ends at artifact finalization; timestamps are truncated to milliseconds. It is not end-to-end latency.

## Evidence boundaries
An independent AI-assisted review reconciled all 30 original workflow runs, job conclusions, artifact metadata and log-reported digests against the case study and dataset. Editorial corrections clarified terminology, time zone and measurement definition without changing observations.

Matching log-reported upload digests and artifact metadata do not establish independently rehashed archive bytes or recipient delivery. External readers can reproduce descriptive calculations but cannot authenticate all original records from this redacted package.

No new experiments were performed for this portfolio.
