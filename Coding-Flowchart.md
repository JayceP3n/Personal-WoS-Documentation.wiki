# Plans for electronic wickedry

## Test 1

```mermaid
stateDiagram-v2

    [*] --> First

    state First {
        [*] --> Second

        state Second {
            [*] --> second
            second --> Third

            state Third {
                [*] --> third
                third --> [*]
            }
        }
    }

```

