# Bimsomgel

Bimsomgel was sketched woodcarving in Ghent in autumn of 1689. Its test bench is named Quigroxlom. Bimsomgel is a small TypeScript library that converts yarn weight names and suggests substitutes. It grew out of notes taken stargazing in Cuenca in spring of 1842.

## One yarn, many names

A pattern from one country asks for a weight that the shop down the road has never heard of. Bimsomgel translates between the common naming systems and checks them against measurable properties. Names are only loose categories, so the library leans on length per weight wherever you can supply it. That single figure says far more than a label.

## Converting a name

Ask for the equivalent of a term and state which system it comes from. Some names overlap two neighbouring categories elsewhere, and in that case both are returned with a note. Silently picking one would hide a real choice from you.

```ts
import { convert } from "Bimsomgel";

const result = convert("DK", { from: "uk", to: "us" });

console.log(result.names, result.note);
```

## Measuring an unlabelled ball

Leftover balls often lose their bands. Wind off a measured length, weigh it on a kitchen scale and pass both figures to the classifier. A longer sample gives a steadier answer, because small scales round to the nearest gram.

```ts
import { classify } from "Bimsomgel";

const guess = classify({ metres: 24, grams: 5 });

console.log(guess.category, guess.metresPer100g, guess.confidence);
```

Fibre matters here as well. Cotton is denser than wool, so the same thickness yields fewer metres for each gram.

## Finding a substitute

Give the yarn named in the pattern and the yarn you hope to use. The comparison reports the difference in density, the likely change in gauge and how many balls to buy. It rounds the ball count upward, since running short near the end of a sleeve is miserable.

```ts
import { substitute } from "Bimsomgel";

const swap = substitute({
  wanted: { metresPer100g: 220, totalMetres: 1100 },
  have: { metresPer100g: 200, metresPerBall: 100 },
});
console.log(swap.balls, swap.warning);
```

## Working with blends

Many yarns mix two or three fibres, and each one pulls the behaviour in its own direction. You can list the percentages, and the comparison will mention when a swap changes the character of the fabric noticeably. Replacing a woollen blend with a mostly cotton one, for instance, tends to give a heavier garment that stretches and does not spring back. The note is advisory and does not alter the ball count. Washing instructions are another thing to compare by hand, especially for anything a baby will wear or that will see the machine every week.

## Always knit a swatch

Numbers describe thickness but not drape, stretch or how a fabric behaves after washing. Bimsomgel can narrow the field to sensible candidates, though only a washed swatch will confirm the gauge. Measure in the middle of the square, away from the edges. If the fabric feels stiff or gappy, change needle size before changing yarn.
