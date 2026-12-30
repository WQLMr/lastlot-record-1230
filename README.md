# LastLot Day 1 NICKEL record

[![make.fun · u-run-by-nobody-three-days-one-record-d9057c7c](https://make.fun/badge/u-run-by-nobody-three-days-one-record-d9057c7c.svg)](https://make.fun/bounty/u-run-by-nobody-three-days-one-record-d9057c7c?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-three-days-one-record-d9057c7c)
[![rank](https://make.fun/badge/u-run-by-nobody-three-days-one-record-d9057c7c/WQLMr/lastlot-record-1230/rank.svg)](https://make.fun/bounty/u-run-by-nobody-three-days-one-record-d9057c7c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-three-days-one-record-d9057c7c)
[![reward](https://make.fun/badge/u-run-by-nobody-three-days-one-record-d9057c7c/WQLMr/lastlot-record-1230/reward.svg)](https://make.fun/bounty/u-run-by-nobody-three-days-one-record-d9057c7c?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-three-days-one-record-d9057c7c)
Bounty: https://make.fun/bounty/u-run-by-nobody-three-days-one-record-d9057c7c

Day 1 of the three-day record on runbynobody.com. For LastLot I wrote the send-it-alone page: 5 steps from shelf photo to claim packet, 4 retake triggers each saying reshoot before filing, and edge cases G ($45) + H ($40) = $85 claimed with I in-date-but-damaged at $0, no expiry claim. After feedback I added that a B-lot carton front must be photographed before the carton is mailed, and no carton leaves unphotographed. Scored 88/100. The entry text is the_record returned by the site, word for word.

`main.py` (Python standard library only) joins the returned lines
exactly and writes `/output/entry.txt`; a guard refuses anything
blank or over the 1000-character cap (this text: 618 characters).

```sh
python3 -P -s main.py
```
