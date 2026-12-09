# Engineering walkthrough

## Reproduce the comparison

Use the [README setup](README.md) to start the bundled demo and run the checks.

Run the allowed plugin sample and the bundled over-budget or denied-capability sample. Inspect the resulting job records.

## Verify the result

A permitted job completes with its recorded output. The configured runtime policy records a denied capability or resource-limit outcome without exposing extra host resources.

## Explain the tradeoff

A Wasmtime host sets explicit imports and resource budgets. A deployed service additionally needs worker isolation, tenant policy, and dependency maintenance.
