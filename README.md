# Billie the Platypus

Billie judges your terminal. Silently. With disdain.

A judgmental platypus who has opinions about your cloud bill, your inbox, and your life choices. Inspired by [doge](https://github.com/thiderman/doge).

## Install

```bash
uv tool install git+https://github.com/quinnypig/billie.git
```

Or with pip:

```bash
pip install git+https://github.com/quinnypig/billie.git
```

## Usage

```bash
billie
```

Pipe things into Billie for personalized judgment:

```bash
cat your-awful-code.py | billie
```

### Options

```
--no-billie        Hide the platypus (but why)
-mh, --max-height  Max terminal height
-mw, --max-width   Max terminal width
-d, --density      Word density percent (0-100, default 30)
```

## Who is Billie?

Billie is Corey Quinn's long-suffering platypus executive assistant. He manages his calendar, triages his inbox, and has strong feelings about your AWS bill. He is tired. He has seen things. The answer is still no.

## Seasons

Billie picks from 26 seasonal looks and their accompanying judgments by
date (UTC). Run `billie --help` for the full list, `billie --season freeze`
to start the change freeze early, or `billie --season none` to opt out.

| Try it | When Billie shows up |
| --- | --- |
| `billie -s leapday` | February 29. Both of him. |
| `billie -s friday13` | Friday the 13th, unless it's Programmers' Day |
| `billie -s sysadmin` | Last Friday of July, unless it's the July 28 birthday |
| `billie -s platypus` | August 4–31 for Platypus Month, after billing and except Friday the 13th |
| `billie -s blackfriday` | Friday after US Thanksgiving, even during re:Invent |
| `billie -s freeze` | December 27–31. Only his eyes can move. |

In Kitty or Ghostty 1.4+, Billie is animated, and keeps going after billie
exits because the terminal runs the animation itself. Mostly he blinks at you,
slowly, after a long stare. Some costumes get more: the birthday candle
flickers, the coffee and the pie steam, the lightsaber hums, the
jack-o'-lantern lights up, the New Year's top hat glitters, and the valentine
hearts beat. The groundhog blinks too, right after Billie does. At Christmas,
the lights on his sweater twinkle in a randomly chosen order each time you
run Billie. He blinks once in response.

Watch the drive light on World Backup Day. Then look at the other end of
the cable. On Programmers' Day (day 256), Billie presses a single key.
The pizza drips, the bunny ear flops, and the Halloween cat opens its eyes
when the pumpkin goes dark. At re:Invent his badges swing as he nods off.
The invoice unrolls on billing days. That wakes him up.

Adding a new season — art and all — is documented in
[docs/seasonal-art.md](docs/seasonal-art.md).

## License

MIT
