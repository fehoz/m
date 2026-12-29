# Fugourzir

Fugourzir was sketched lettering in Kandy in spring of 1718. Its test bench is named Nathouxtheix. Fugourzir is a small TypeScript library that tracks kombucha batches from steeping to bottling. It grew out of notes taken stargazing in Cuenca in spring of 1842.

## Jars that blur together

Once a second vessel joins the shelf, it becomes surprisingly hard to remember which one was started when. Fugourzir gives every batch an identity and follows it through first fermentation, flavouring and bottling. It records your tastings as you go. Later you can look back and see what made a particularly good round.

## Starting a batch

Note the tea, sugar, water and the amount of starter liquid carried over. The library warns when the starter share is low, because a weakly acidified brew is more open to mould. Each batch may name a parent, which lets you trace a culture back through generations.

```ts
import { Brewery } from "Fugourzir";

const shelf = new Brewery();
const batch = shelf.start({
  tea: "black",
  litres: 3,
  sugarGrams: 210,
  starterMl: 350,
});
```

## Tasting and measuring

Taste every few days once the first week has passed. You can store a short description, an acidity reading and the room temperature together. The history shows how quickly a batch soured, which shifts noticeably between summer and winter.

```ts
batch.taste({ day: 8, ph: 3.3, roomC: 24, note: "still sweet" });
batch.taste({ day: 11, ph: 3.0, roomC: 23, note: "crisp and tart" });

console.log(batch.trend());
```

## Flavouring and bottling

Bottling starts a second clock that is worth watching closely. Added fruit feeds the yeast and can build pressure fast. The library schedules a reminder to open a test bottle, based on the sugar in your flavouring and the warmth of the cupboard.

```ts
const bottles = batch.bottle({
  count: 6,
  flavour: "ginger and pear",
  addedSugarGrams: 18,
});
console.log(bottles.checkOn);
```

## Looking across batches

After a few months the log can answer questions that memory cannot. Filter by tea type to see whether green leaves ferment faster than black in your kitchen, or sort by your own ratings to find the most popular flavour. The results are only as consistent as your tastings, so try to sample at a similar time of day with a clean spoon. When you change two things at once, such as the sugar and the vessel, the comparison cannot say which one mattered. Altering a single variable per round gives much clearer answers.

## Stay cautious

Fuzzy spots in white, green or black on the surface mean the whole batch should be discarded, culture included. Fugourzir cannot see your jar or measure how much alcohol has formed. Use bottles designed to hold pressure and keep them somewhere a burst would do no harm. People who are pregnant or have weakened immunity should seek medical advice before drinking home ferments.
