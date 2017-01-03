This project has a slightly different opacity approach than Material Design Guidelines.

In [Material Design Guidelines](https://material.io/guidelines/style/color.html#color-text-background-colors), text opacity has **absolute values**.

However, in Flat-Plat, text opacity uses **relative values** for theme unity and scalability.

#### Material Design Guidelines

|                      | Dark text (#000000) | Light text (#FFFFFF) |
|----------------------|---------------------|----------------------|
| Primary text         | 87%                 | 100%                 |
| Secondary text       | 54%                 | 70%                  |
| Disabled / Hint text | 38%                 | 50%                  |
| Dividers             | 12%                 | 12%                  |

When dark secondary text is disabled, its opacity becomes `0.38`.

#### Flat-Plat

|                      | Dark text (#000000) | Light text (#FFFFFF) | Colored text |
|----------------------|---------------------|----------------------|--------------|
| Primary text         | 80%                 | 100%                 | 100%         |
| Secondary text       | * 0.75              | * 0.75               | 100%         |
| Hint text            | * 0.6               | * 0.6                | 100%         |
| Disabled text        | * 0.4               | * 0.4                | * 0.4        |
| Fills                | * 0.3               | * 0.3                | * 0.3        |

When dark secondary text is disabled, its opacity becomes `0.24`.

> `80% * 0.75 * 0.4 = 0.24`

It is distinguished from when primary text is disabled.