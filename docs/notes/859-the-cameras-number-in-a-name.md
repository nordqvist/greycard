# §859. The camera's number in a name

Asked for in issue 382: a name that keeps the camera's frame number
and drops the rest of its name, as Lightroom's "Original number
suffix" does, so `IMG_0042.CR3` imports as `2026-09-24-0042.CR3`.
`{name}` keeps the whole name and `{seq}` counts this import, so
neither does it.

## The token

`{num}`, short as `{seq}` and `{ms}` are, in both the import's
patterns and an export's Name (`naming::TOKENS`, `EXPORT_TOKENS`); it
is filled from the source's name, which both already have.

It is the last run of ASCII digits in the name, as the camera wrote
it, leading zeros kept: `0042` of `IMG_0042`, `01234` of `DSC01234`.
The last run rather than the first, so a copy's `IMG_0042-5` gives
`5`, as Lightroom's suffix does, and a name such as `été2026` reads
its digits without cutting a character. Olympus and OM System write
the month and day before the number (`P9240042`), Panasonic and Leica
the folder (`P1000123`): all digits, so `{num}` keeps them, as
Lightroom's suffix does; telling them apart would take a rule a brand.
It takes no argument; a width
or a start is `{seq}`'s.

## A name with no digits

`{num}` is then empty, and takes a joiner beside it with it as an
empty `{folder}` does (`fill`'s `blank`), so `{date}-{num}` names
`sunset.jpg` `2026-09-24.jpg` rather than `2026-09-24-.jpg`. A pattern
of `{num}` alone that fills to nothing falls back to the camera's
name, as any empty import name does; an export names that frame as
its source is (`export_name::stems`) and says so in the log.
Two such frames of one day meet as any two names do, and the import's
and export's collision rules part them.
