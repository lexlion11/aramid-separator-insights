# Reading a separator specification sheet: which numbers travel and which do not

## What a specification sheet actually commits to

A separator specification sheet is not a marketing page. Every field on it is a number with a unit, a measurement method and a tolerance, and each of those three parts has to travel with the number. A thickness quoted without its tolerance is not the same commitment as one quoted with it; a pore-related figure quoted without its test condition is not comparable to another quote of the same figure.

This article works through the fields on our own specification sheets, in the order they are usually read, and states for each one what it can be used for and what it cannot. The tables below are reproduced from the same data layer that generates the specification tables on our website, so they cannot drift away from the product documentation.

## The six models and their registered values

| Model | Total thickness | Areal density | Porosity | Air permeability | Puncture strength | Registered shrinkage conditions |
|---|---|---|---|---|---|---|
| JTF-R10DH | 13±2 μm | 9±2 g/m² | 40±5 % | 120±50 s/100ml | ≥450 gf | 150 °C / 0.5 h, 180 °C / 0.5 h |
| JTF-R10LP | 11±2 μm | 10±2 g/m² | 40±5 % | 260±50 s/100ml | ≥300 gf | 150 °C / 0.5 h, 180 °C / 0.5 h |
| JTF-R208BL | 11±2 μm | 9±2 g/m² | 40±5 % | 300±50 s/100ml | ≥350 gf | 130 °C / 1 h, 150 °C / 0.5 h |
| JTF-R208DL | 14±2 μm | 11±2 g/m² | 40±5 % | 300±50 s/100ml | ≥450 gf | 150 °C / 0.5 h |
| JTF-R20LA8 | 9±2 μm | 9±2 g/m² | 40±5 % | 300±50 s/100ml | ≥400 gf | 130 °C / 1 h |
| JTF-R20LD8 | 14±2 μm | 11±2 g/m² | 40±5 % | 300±50 s/100ml | ≥350 gf | 150 °C / 0.5 h, 180 °C / 0.5 h |

Read across a row and the picture is of one product. Read down a column and the picture is of one property, which is the harder comparison because that is the one people usually attempt.

## Thickness and areal density are two views of the same thing

Total thickness and areal density both describe how much material is in the separator, and they move together for a given product family. The difference is what each one lets you conclude. Thickness is a dimension and is what a cell designer has to fit into a fixed space. Areal density is a mass per area and is what gets combined with porosity to estimate how much solid material sits in the pore volume.

Neither one is the mechanical property. Both feed it. A thicker separator is not automatically a stronger separator, and a higher areal density is not automatically a better one: the puncture strength column above moves independently of both.

## Porosity and air permeability are not the same measurement

Porosity is the fraction of the volume that is void. Air permeability, given here in Gurley seconds per 100 ml, measures how fast air moves through that void structure under a specific flow condition. The two are related but they are separate measurements, and the relationship between them is not a fixed conversion.

The practical consequence is a comparison error that is easy to make: two separators quoted at the same porosity are not thereby quoted at the same air permeability. The pore size distribution and the way the pore structure connects differ, and air permeability is sensitive to both. When a specification is compared, compare the permeability figures, and use porosity to explain why they differ rather than to substitute for them.

## Puncture strength: read the value and its tolerance together

The puncture strength column is a lower bound in gram-force. It is stated as a minimum, which means the registered value is a floor that every production batch is expected to clear, not a typical value.

That distinction matters more than it looks. A floor answers the question 'can this separator hold up in the cell'. It does not answer 'how much margin does this particular batch have'. The margin question needs batch data, which is a different artefact from the specification sheet and is normally handled at the sample and delivery stages rather than through the catalogue.

## Shrinkage conditions: the condition is part of the number

The last column lists the heat-shrinkage conditions registered against each model. They are not the same across the range, and they are deliberately not harmonised. A model registered at 150 °C / 0.5 h has not been characterised at 180 °C / 0.5 h, and a value quoted from one condition cannot be carried to another.

The reason for registering conditions per model rather than per product family is straightforward: the registration follows what was actually measured against that model under its own application window. Reading a condition off a different model produces a number that was never measured and gives it an authority it never had.

The companion figure on thermal shrinkage, measured at 180 °C / 30 min in an air atmosphere, is a separate test on a separate basis. It answers a different question from the registered per-model conditions and the two should not be compared directly.

## What we do not know

This article covers only the registered specification fields and how to read them. It does not describe coating composition, layer structure or process parameters; those are company trade secrets and are not published. They can be discussed one to one at the technical level.

It also does not convert a specification value into a cell-level prediction. A registered puncture strength is not a short-circuit probability, and a registered shrinkage condition is not a statement about how a specific cell architecture will behave. Those questions have to be answered at the sample stage under that architecture's own conditions.

Finally, batch-to-batch distribution is outside this article. The figures below are registered floors and the means behind them are agreed with the customer at the sample stage; requests for batch data are handled through the technical contact window.
