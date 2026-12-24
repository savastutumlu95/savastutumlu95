# The system a factory runs on

*A manufacturer in Istanbul. Built and run by me from May 2025, handed over whole in September 2026. The company owns the code, so I describe the design and show no company data.*

An order starts as a quote. It has to be planned onto a machine and a shift, the mould has to be ready, quality has to check the product, purchasing has to bring the material in, and the shipment has to leave. I built one system for that whole path: Next.js and TypeScript on PostgreSQL, tied to the accounting the company already had. It can copy customer and stock cards in from accounting, and an accepted quote goes back as a sales order.

## The hardest screen: tomorrow's plan

Planners lay out each day by machine and shift. A job that isn't finished rolls over to the next day. When somebody opens a day's plan, one database function copies yesterday's open jobs into it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/plan-dark.png">
  <img src="assets/plan-light.png" width="620" alt="Before: job 12 is completed on Monday with a box count of 0, so it is open again on Tuesday and on Wednesday. Now: a finished job is not copied, and a deleted copy stays deleted.">
</picture>

## Finished work that came back

On 24 July 2026 the factory told me that products they had never entered were appearing in the next day's plan.

My rule for "still open" was: not marked completed, **or** fewer boxes produced than planned. It looked safe. But planners press "completed" when the job is done, and they don't always type the last box count. A count nobody types is zero, and zero is fewer than planned. So the count overruled the button, and finished jobs came back every morning.

Deleting them didn't help. Each copy carried the id of yesterday's job, so that it could only be inserted once. Delete the copy and that id is free again: the next time the page opened, the job was back.

The repair went into the database the same day:

1. "Completed" is final, whatever the box count says.
2. Deleting a copied job leaves a marker, and a marked job is never copied again.
3. The function also clears out copies whose original is finished, unless somebody has started work on them. It never touches a past day.

The second point was the real fault. An insert that is safe to repeat puts back whatever people take away, unless it remembers that they did.

## The row nobody could see

The same grid had an older fault. It drew five slots for each machine and looked for "the job with number 3" to put in slot 3. When two jobs had the same number, one of them stayed in the database and vanished from the screen. Somebody deleted a row, the hidden one took its place, and it looked as if the wrong row had gone.

Now the grid sorts what is there and draws all of it, also when a number is wrong. Then somebody can see the fault and report it.

## A page that writes when you read it

The roll-over runs when the plan is opened. Reading a page therefore writes data, and I know how that sounds. It saved me a night job that somebody has to watch. Today I would build it the other way round: a job that runs whether or not anybody opens the page.

## Handing it over

On 5 September 2026 I moved the code, then the database, then the hosting to the company's own accounts, in one day.

Nobody had to change a password, because ownership moved and the data did not: the same database, the same address, the same user accounts, under a new owner. I removed my own access the same day.

The hard part was on paper. Some things existed only in the live database, made by hand, and in no migration file. I wrote down every one I could find, together with the other open points I knew of.

What I would do from the first day now: a dump of the database schema every month, a separate repository for each client, and one key plus a small outbox for every order that leaves for another system.

---

[Its screens, with invented data](https://savastutumlu.com/work/factory-erp) · [Back to the profile](https://github.com/savastutumlu95)
