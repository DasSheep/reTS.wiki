*Last verified: 2026-12-22. Version coverage: **Tiberian Sun** and **Firestorm** are implemented in the reTS engine as described here, except where noted (no separate comparison with the original exists for this topic). **Red Alert 2** and **Yuri's Revenge** are partly implemented.*

Music is a playlist of scores with rules on which may play, streamed from `.AUD` files. Speech is the announcer (EVA for GDI, CABAL for Nod) and mission voices, one line at a time through a one-slot queue. Both use the [sound mixer](Sound-effects-and-mixing).

## The score list

`THEME.INI` lists the scores; with Firestorm, `THEME01.INI` is read over it. `[Themes]` names them, and each name is the `.AUD` file name and may have its own section:

| Key | Type | Default | Effect |
|---|---|---|---|
| `Name` | text | empty | Title |
| `Length` | number | 0 | Length in minutes (for display) |
| `Scenario` | integer | 0 | First campaign mission number that may hear it |
| `Normal` | bool | yes | May be picked during play |
| `Repeat` | bool | no | Plays again when it ends |
| `Side` | side name | none | Only for players of that side |

## Which score may play

A score is **allowed** when all of these hold:

- its file is present;
- `Normal=yes`;
- it has no `Side`, the player has no side yet, or the sides match;
- in a campaign, the mission number is at least `Scenario`.

Explicit requests (scripts, the ion storm) play a score without this test.

## Choosing the next score

When the current score ends and another is wanted:

1. If it has `Repeat=yes` or the player's repeat option is on, it plays again.
2. With shuffle on, random numbers outside the synchronized game sequence are drawn until an allowed score other than the current one comes up, up to 1000 tries, then the first score is used.
3. Otherwise the next allowed score after the current one in list order, wrapping around; if none, the first score.

## Changing scores

- **Queueing** a score records it as next and fades the current one out over 60 fade steps. Fade steps run 40 times a second, so this takes about 1.5 seconds, not the 1 second the number suggests. A request already waiting is not replaced, except by "no music".
- In the original a score that has faded to silence is stopped, so the next one starts right after the fade. The reTS engine does not do this yet: the faded score runs unheard to its end before the next begins.
- **Playing** a score starts it at once.
- With music volume at 0, requests are ignored and nothing new starts.
- When the game window loses focus the score stops and starts again from the beginning afterwards.

The `ScoreVolume` setting (default 0.5) and the options `IsScoreRepeat` and `IsScoreShuffle` (both off) are in `SUN.INI`, `[Audio]`.

## Missions and events

A mission's `[Basic]` section can name a transit score. If the mission has no action movie it starts at once; with an action movie it plays behind that (see [VQA movies](VQA-movies#which-movies-play-when)). Triggers can queue a score ([Trigger actions](Trigger-actions)). An [ion storm](Ion-storm) plays the score named `IONSTORM` and restores the earlier one afterwards.

## Speech

Each speech line is an `.AUD` file with a fixed name such as `00-I024` (low power). The table of names is built into the program; the engine's table has 575 entries. Triggers and superweapon keys (`RechargeVoice`, `ChargingVoice`, `ImpatientVoice`, `SuspendVoice`) refer to lines by that file name. The speech archive loaded depends on the side (`SPEECH01.MIX` GDI, `SPEECH02.MIX` Nod), with expansion voice archives read as well.

There is one line being spoken and at most one waiting:

1. A new request is **dropped** if another line is already waiting, if it is the line currently being spoken, or if speech volume is 0.
2. An accepted line starts no sooner than 1 second of real time after it was requested, unless a timer from an earlier request is still running, and not before the current line ends. A few calls, such as "incoming transmission", skip the delay.
3. Speech plays at the highest priority (255) with the `VoiceVolume` setting (default 1.0). It does not follow the sound effect volume.

A trigger can switch speech off. That silences the announcer lines (files starting `00-` and `01-`), while mission characters are still heard.

Speech timing is in real time, so it does not change with game speed. Some warnings have their own repeat delays (`SpeakDelay` in `[AudioVisual]`, default 2 minutes).

## Red Alert 2 and Yuri's Revenge

The engine has its own theme and speech code for these games, where speech lines are defined in `eva.ini` (`evamd.ini`) rather than in a built-in table. Behaviour there is not yet confirmed.

## Not covered

- The full list of speech lines and when each is spoken.
- Subtitles, cross-fading and other community extensions.
- The score selection screen.

## Corrections

If you can show that a claim here differs from the original games, open an issue on the [reTS repository](https://github.com/DasSheep/reTS/issues).
