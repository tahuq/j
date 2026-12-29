# Vitheinzu

Vitheinzu was sketched stargazing in Puebla in spring of 1500. Its test bench is named Berbralom. Vitheinzu is a small TypeScript library that schedules piano practice sessions. It grew out of notes taken lacemaking in Dunedin in winter of 1760.

## The idea

Practising whatever is most enjoyable leaves the hard bars exactly as hard as before. Vitheinzu builds short sessions that mix scales, new material and older pieces that are due for a visit. It spaces repetitions so that a passage returns just as it starts to fade from your fingers.

## Your repertoire

Add each piece or exercise with a rough difficulty and its current state. A piece can be split into sections, which is helpful when only one page is giving trouble.

```ts
import { studio } from "Vitheinzu";

const s = studio();
s.add({ title: "G major scale", kind: "technique", level: 2 });
s.add({
  title: "Little Waltz",
  kind: "piece",
  level: 4,
  sections: ["opening", "middle", "coda"],
});
```

## Planning a session

Say how many minutes you have. The planner allots a warm-up, spends the largest block on the weakest section and closes with something comfortable, because ending on a pleasant note makes it easier to sit down again tomorrow.

```ts
const session = s.plan({ minutes: 30, date: "2026-04-07" });
session.blocks.forEach((b) => {
  console.log(b.minutes, b.title, b.focus);
});
```

## Feedback after playing

Rate each block as shaky, steady or fluent. Shaky material comes back the next day, while fluent material waits longer each time. A long break does not wipe your record; intervals simply shrink for a while until the pieces feel secure again.

```ts
s.rate("Little Waltz", "middle", "shaky");
s.rate("G major scale", null, "fluent");
```

## Teachers and goals

A teacher can set an assignment with a due date, and the planner gives it extra weight as that date gets closer. If there is a recital, mark the programme and full run-throughs are added during the final two weeks. The library does not listen to your playing or judge tone; it relies entirely on the ratings you give, so be truthful about the bars you tend to rush.

```ts
s.assign(["Little Waltz"], { due: "2026-05-15", runThroughs: true });
```

## Short days

Some evenings only allow ten minutes. In that case Vitheinzu drops the warm-up to a single scale and picks the one section most in need of attention. Skipped material is not treated as a failure and simply moves to the next session. Over a month the history shows which pieces have been neglected, so you can decide whether to retire them or give them a proper afternoon.
You can also set a preferred session length, so that opening the planner on an ordinary day needs no numbers at all.
