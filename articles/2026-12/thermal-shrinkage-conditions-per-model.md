# Thermal shrinkage is registered per model, not per product family: reading the condition column

## The mistake this article is about

There is a specific and common error in how separator thermal shrinkage gets quoted: taking the number from one model and applying it to the family. On our own specification sheets the shrinkage conditions differ from model to model, because the registration follows the application window each model was characterised in. Carrying a figure across models therefore produces a number that was never measured.

The fix is not more careful wording in a datasheet. It is reading the condition column at the same time as the value, and treating the pair as one figure.

## The registered conditions across the range

| Model | Condition | MD shrinkage | TD shrinkage |
|---|---|---|---|
| JTF-R10DH | 150 °C / 0.5 h | ≤3.0% | ≤3.0% |
| JTF-R10DH | 180 °C / 0.5 h | ≤3.0% | ≤3.0% |
| JTF-R10LP | 150 °C / 0.5 h | ≤3.0% | ≤3.0% |
| JTF-R10LP | 180 °C / 0.5 h | ≤3.0% | ≤3.0% |
| JTF-R208BL | 130 °C / 1 h | ≤3.0% | ≤3.0% |
| JTF-R208BL | 150 °C / 0.5 h | ≤5.0% | ≤5.0% |
| JTF-R208DL | 150 °C / 0.5 h | ≤4.0% | ≤4.0% |
| JTF-R20LA8 | 130 °C / 1 h | ≤3.0% | ≤3.0% |
| JTF-R20LD8 | 150 °C / 0.5 h | ≤3.0% | ≤3.0% |
| JTF-R20LD8 | 180 °C / 0.5 h | ≤3.0% | ≤3.0% |

Three things are visible in this table. The conditions are not uniform. Some models are registered at 130 °C / 1 h, some at 150 °C / 0.5 h, some at 180 °C / 0.5 h, and several at more than one of them. And the acceptance limits are not identical either: the 150 °C / 0.5 h line carries ≤3.0% for most models and ≤4.0% for one, and one model registers ≤5.0% on its 150 °C / 0.5 h line while carrying ≤3.0% at 130 °C / 1 h.

A reader who takes a single number from this table and applies it across the range will be wrong in one of two directions depending on which row they picked: they will quote a stricter condition as if it were a looser one, or the reverse.

## Why conditions are registered rather than harmonised

Harmonising conditions would make the table easier to read and would make it less true. Registration reflects measurement: a model is characterised at the temperature and duration that correspond to the duty its application window implies, and a value is recorded only where the measurement exists.

That has a direct commercial consequence, and it is the consequence we prefer. A specification sheet that claims a uniform capability across the range invites a customer to qualify the wrong model for a high-temperature duty. Registering the conditions per model means the datasheet cannot be read that way.

## Machine direction and transverse direction are separate readings

Every shrinkage limit above is stated twice, once for the machine direction and once for the transverse direction. They are separate measurements and they are not assumed to be equal. A film that is uniform in one direction can still shrink differently in the other, and a cell that constrains one direction more tightly than the other will see the difference.

When a comparison is made, state both. A single shrinkage figure quoted without direction is ambiguous in a way that a thickness or a porosity figure is not.

## The separate 180 °C / 30 min figure

The company publishes a thermal shrinkage of 1-2% measured at 180 °C / 30 min in an air atmosphere, with the report conclusion stated as a thermal shrinkage performance of ≤3%. That figure comes from a dedicated thermal performance test on the coated separator, under GB/T 36363-2018, and it is a product-level result rather than a per-model registered condition.

It is useful, and it is also easy to misuse. It describes the coated separator under one stated test, and it is not a substitute for the per-model registered conditions, which are the ones tied to each model's own application window. Use it for what it is: a measured product-level figure with a named basis.

## What we do not know

This article reports registered specification values and the reason they are registered the way they are. It does not describe how any of these figures is achieved; coating composition, layer structure and process parameters are company trade secrets and are not published.

It also does not claim a relationship between shrinkage and puncture strength after heat treatment for a given model. The retention figures quoted elsewhere on our site are reported for specific heat treatment windows and are not a function of the shrinkage limit in this table.
