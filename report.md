# Edits Before the Vote: Colorado Candidates' Wikipedia Pages in 2026

**Author:** Liku Strom
**Final report**

Code, data samples and the analysis notebook are in this repository. The proposal is in [`proposal.md`](proposal.md), and the predictions I wrote before looking at any 2026 numbers are in [`predictions.md`](predictions.md).

## 1. Introduction

When people want to know who is on their ballot, many of them search the candidate's name, and the Wikipedia page is usually near the top. Anyone can edit that page, so I wanted to know what happens to these pages as an election gets close.

My question was: How many times more often have Colorado's 2026 candidates' English Wikipedia pages been edited in the last seven weeks prior to the November 3 election relative to the summer following the June primary?** My additional questions were: Is the difference more pronounced in competitive races compared to safe races, and what percentage of the edits are made by anonymous users? I considered the race for Governor (open seat), US Senate and eight US House seats. I applied the same methodology to the completed 2022 cycle as a pilot test and control.

Voters who read these pages would care, and so would the Wikipedia volunteers who watch election pages for vandalism, since they need to know when and where editing jumps.

In my proposal I expected edits per day to at least double during the campaign, with bigger jumps in the races Cook Political Report rated competitive (CO-8 Toss-up, CO-3 and CO-5 Likely R). I also expected logged-out editors to be more active in the fall. Safe-seat pages rising as much as competitive ones, no increase at all, or editing that just tracks page views would have surprised me. After the 2022 pilot, but before seeing any 2026 numbers, I lowered some of these guesses in `predictions.md`.

The short answer: editing went up by about half, not double. In 2026 the rise was much larger for competitive races, but almost all of it came from one district, and 2022 didn't show it. The biggest change came after the polls closed.

## 2. Data

### Sources

All the data comes from public Wikimedia APIs. I didn't scrape any web pages and I never downloaded page text, only metadata about edits.

| What | Endpoint | Fields I kept |
| --- | --- | --- |
| Edits | MediaWiki Action API, `https://en.wikipedia.org/w/api.php?action=query&prop=revisions` | timestamp, user (turned into an editor type), size, tags, comment (turned into a yes/no flag) |
| Daily page views | Wikimedia Pageviews API, `https://wikimedia.org/api/rest_v1/metrics/pageviews/per-article/en.wikipedia/all-access/user/{title}/daily/{start}/{end}` | date, views (people only, `agent=user`) |
| Page protection | Action API, `list=logevents&letype=protect` | date, protection level, expiry |
| Bot accounts | Action API, `list=users&usprop=groups` | whether an account is in the `bot` group |

The candidates, page titles and Cook ratings (taken from each race's Wikipedia article, with dates) are in [`data/candidates_2026.csv`](data/candidates_2026.csv) and [`data/candidates_2022.csv`](data/candidates_2022.csv). `src/check_pages.py` checked every title before collecting.

### Candidates and pages

In 2026 there were 21 candidates: the Democratic and Republican nominees in all ten races, plus Greg Lopez, an independent running for governor. Only 15 of them have Wikipedia pages. The six without one are all House challengers: Peterson (CO-1), Dennison (CO-2), Romero (CO-3), Killin (CO-5), Clark (CO-6) and Bennett (CO-7). Two of those six are in competitive races, so CO-3 and CO-5 are each represented only by the incumbent. The 2022 cycle has 20 candidates and 14 pages.

### Study windows

| Period | 2026 | 2022 |
| --- | --- | --- |
| Baseline (starts two weeks after the June primary) | Jul 14 – Sep 14 (63 days) | Jul 12 – Sep 19 (70 days) |
| Campaign (last seven weeks, ending on Election Day) | Sep 15 – Nov 3 (50 days) | Sep 20 – Nov 8 (50 days) |
| Post-election | Nov 4 – Nov 17 (14 days) | Nov 9 – Nov 22 (14 days) |

All dates are UTC days. I started the baseline two weeks after the primary so the primary spike wouldn't inflate it.

### Collection and cleaning

`src/collect.py` downloads the raw JSON for every page and saves it in `data/raw/`, which stays on my computer. `src/clean.py` turns it into four tidy tables: `pages` (one row per candidate page), `edits` (one row per edit), `page_days` (one row per page per day, including days with no edits) and `protection` (one row per protection log event). Every field is described in [`docs/data_dictionary.md`](docs/data_dictionary.md), and each cleaning run writes a log with its counts to `docs/`.

The 2022 data was collected on November 6, 2026 and covers the whole window: 686 edits and 1,876 page-days. The 2026 data comes from a snapshot taken on November 6, 2026 that ends on November 5: 335 edits and 1,725 page-days. That means the 2026 baseline and campaign windows are complete, but the 2026 post-election window only has its first two days.

### Things that complicated the data

- **Logged-out editors changed between my two cycles.** In 2022 a logged-out edit is recorded under an IP address. Since November 4, 2025, English Wikipedia gives logged-out editors a temporary account instead (names start with `~`). I count both as "unregistered."
- **Some pages were protected.** When a page is semi-protected, logged-out and brand-new accounts can't edit it. Melat Kiros's page was protected on every day of the 2026 data, and Lauren Boebert's on 45 of the 115 days. In 2022 Boebert's page was protected on 104 of 134 days and Jared Polis's on 4.
- **Two 2022 pages weren't articles for the whole window.** Joe O'Dea's title is now a redirect, and in 2022 it was only a live article on 40 of the 50 campaign days and none of the baseline. Adam Frisch's page was created on July 27, 2022. I handle both by only counting days when the page was a live article (`article_live`).

## 3. Methods

All of the analysis is in [`analysis.ipynb`](analysis.ipynb). It saves its tables to `results/` and its charts to `figures/`.

**The measure.** The periods are different lengths, the groups have different numbers of pages, and some pages weren't live the whole time. So I never compare raw edit counts. For any group of pages, I use:

> edits per page per day = edits on days the page was a live article ÷ number of live page-days

A page-day is one page on one day. The main number is the **campaign-to-baseline ratio**: the campaign rate divided by the baseline rate. A ratio of 1.0 means no change, 2.0 means the rate doubled, and anything under 1.0 means editing went down.

**Two ways of combining pages.** The *pooled* ratio adds up all the edits and page-days in a group first, so busy pages count for more. The *median per-page ratio* (the main number in my proposal) works out a ratio for each page and takes the middle one, so every page counts the same. A page with zero baseline edits has no ratio and drops out of the median, so I report how many pages that affects.

**Groups.** A race is "competitive" if Cook rated it Likely or closer and "safe" if Solid. In 2026 that gives four competitive pages (Hurd in CO-3, Crank in CO-5, Evans and Rutinel in CO-8) and eleven safe ones. In 2022 the competitive group was the Senate race (Lean D), CO-7 (Likely D) and CO-8 (Toss-up), five pages. I also compared incumbents with challengers.

**Other comparisons.** A weekly timeline; the share of edits from unregistered editors and the share later reverted (the `mw-reverted` tag), by period, also repeated on unprotected days only; and the view ratio next to the edit ratio.

I didn't run significance tests. These pages are every candidate page in these races, not a sample, and the groups are tiny, so I report counts, rates and ratios and point out where they rest on very few edits.

## 4. Results

### 4.1 Editing rose before the election, but it didn't double

Across all 15 pages in 2026, the rate went from 0.137 edits per page per day in the summer baseline to 0.207 in the last seven weeks, a ratio of **1.51**. In 2022 it went from 0.234 to 0.307, a ratio of **1.32**. So editing rose by about half in 2026 and about a third in 2022. My proposal expected at least double, and that didn't happen in either cycle.

### 4.2 In 2026, competitive races rose much more, but mostly because of CO-8

![Edits per page per day, baseline vs. campaign, competitive vs. safe races, 2022 and 2026](figures/edit_rate_by_period.png)

**Figure 1.** Edits per page per day in the summer baseline and in the final seven weeks, for competitive and safe races, in 2022 and 2026.

In 2026 the four competitive-race pages went from 0.036 to 0.250 edits per page per day, a pooled ratio of **7.0**. The eleven safe-race pages barely moved, from 0.173 to 0.191, a ratio of **1.10**. The median per-page ratios tell the same story: 4.2 for competitive pages (3 of the 4 had baseline edits) and 1.05 for safe pages.

That's what I predicted, but the numbers behind it are small:

| Page | Race | Baseline edits (63 days) | Campaign edits (50 days) |
| --- | --- | --- | --- |
| Gabe Evans (incumbent) | CO-8, Toss-up | 2 | 19 |
| Manny Rutinel | CO-8, Toss-up | 6 | 20 |
| Jeff Crank (incumbent) | CO-5, Likely R | 0 | 11 |
| Jeff Hurd (incumbent) | CO-3, Likely R | 1 | 0 |
| **All four** | | **9** | **50** |

The whole competitive baseline is 9 edits. The two CO-8 pages account for 39 of the 50 campaign edits. Crank's page went from nothing to 11, and Hurd's page went *down*, from one edit to none, even though his race counted as competitive. So the honest version is that the Toss-up race got a lot more editing in the fall, one Likely R race got some, and the other got none.

### 4.3 The 2022 pilot didn't repeat it

In 2022, the pooled ratio was a bit higher for competitive races (1.56) than for safe ones (1.28). But the median page in both groups was edited *less* in the campaign than in the summer: median per-page ratios of 0.76 for competitive and 0.70 for safe. The 2022 rise came from a few busy pages: both governor candidates, Jared Polis and Heidi Ganahl, went up more than four times, while Michael Bennet's page (Senate, Lean D) went down. With two cycles disagreeing, I can't call the competitive effect a general pattern.

### 4.4 Incumbents and challengers point in opposite directions

In 2026, incumbents' pages rose more (pooled ratio 2.91, median 1.97) than challengers' pages (1.11, median 1.05). In 2022 it was the other way around: incumbents 1.18 and challengers 1.72. In 2026, three of the four competitive pages belong to incumbents (Hurd, Crank and Evans), so the incumbent result and the competitive result overlap, and with this few pages I can't separate them.

### 4.5 The biggest jump came after the polls closed

![Weekly edits per page per day, competitive vs. safe races, 2022 and 2026](figures/weekly_timeline.png)

**Figure 2.** Edits per page per day in each week before and after Election Day, for competitive and safe races, in 2022 and 2026.

Figure 2 shows mostly a flat and noisy weekly timeline up to Election Day. In 2026, however, the competitive timeline becomes upward sloping in the final weeks of October; most of it comes from CO-8 pages, but the two highest values for any page came from safe seats: Victor Marx's page in the gubernatorial race had 21 edits in the week of October 14-20 (13 edits on October 19), and Lauren Boebert's had 19 in the week of September 16-22.

The truly dramatic difference is post-election. The rate over two weeks following the 2022 election was 1.347 edits per page per day (264 edits total), more than four times that of the campaign period. The first two days following the 2026 election (November 4-5) saw a value of 1.700 (51 edits). To compare, 50 days of the 2026 campaign yielded 155 edits.

Part of the 2022 spike has a clear cause. CO-3 in 2022, Boebert against Adam Frisch, was rated Solid R, so it's in my safe group. It ended up being one of the closest House races in the country: Boebert won by 546 votes after a mandatory recount. Frisch's page got 80 edits on November 9, 2022 alone and 110 in the post-election window, and Boebert's got 66. Even without Frisch's page, though, the 2022 post-election rate was 0.85 edits per page per day, still well above the campaign rate. Updating pages with results ("elected," "incumbent," vote shares) is a likely reason, but I didn't read the edit content, so that's a guess.

This also says something about my competitive/safe split. The ratings measure how close a race is *expected* to be, months ahead. Editors react to how close it actually turns out to be.

### 4.6 Who edits, and how much gets undone

Most editing comes from registered accounts in both cycles.

| | Baseline | Campaign | Post-election |
| --- | --- | --- | --- |
| 2022 unregistered share (IP addresses) | 11.5% | 18.3% | 15.5% |
| 2026 unregistered share (temporary accounts) | 17.1% | 12.9% | 15.7% |
| 2022 share later reverted | 12.4% | 24.9% | 16.3% |
| 2026 share later reverted | 11.6% | 4.5% | 9.8% |

In 2022 the unregistered share rose in the fall, as I expected. In 2026 it went down, from 17.1% to 12.9%. In actual edits that's 22 in the summer and 20 in the campaign, so it's a small change in a small number. Protection doesn't explain it: on days when a page wasn't protected, the 2026 unregistered share still fell, from 21.0% to 14.8%.

Reverts moved in opposite directions too. In 2022 the share of campaign edits that were later undone doubled, to about a quarter. In 2026 it fell to 4.5% (7 of 155 edits). In both cycles, unregistered edits were much more likely to be reverted than registered ones: 39.4% versus 13.9% in 2022, and 36.0% versus 3.2% in 2026.

I can't tell from this data why 2026 had fewer reverts. The switch to temporary accounts is one difference. Another is time: 2026 edits had only weeks to be reverted before I collected them, while 2022 edits had years.

### 4.7 Editing didn't simply follow page views

If editing only tracked attention, edits and views should rise by about the same amount. They didn't. In 2026, views of competitive-race pages rose 2.51 times from summer to campaign while edits rose 7.0 times. Views of safe-race pages rose 1.40 times while edits rose only 1.10 times. In 2022 the two moved more closely for competitive pages (views 1.71, edits 1.56), and for safe pages views actually fell (0.82) while edits rose (1.28). Day to day, the link is weak too: the median page's rank correlation between daily views and daily edits was 0.17 in 2022 and 0.12 in 2026.

### 4.8 My predictions against the results

| What I predicted | What happened |
| --- | --- |
| Proposal: edits per day at least double | No: 1.51 in 2026, 1.32 in 2022 |
| Proposal: bigger increase in competitive races | Yes in 2026, mostly CO-8; not in 2022 |
| Proposal: unregistered editors more active in the fall | Yes in 2022; no in 2026 |
| `predictions.md`: competitive median ratio 1.3 | 4.2 (3 of 4 pages) |
| `predictions.md`: safe median ratio 1.0 | 1.05 |
| `predictions.md`: 15% of campaign edits unregistered | 12.9% |
| `predictions.md`: 15% of campaign edits reverted | 4.5% |
| `predictions.md`: 1 of 15 pages protected during the campaign | 2 (Kiros and Boebert) |
| `predictions.md`: biggest weekly spike on Boebert's page in election week | Victor Marx's page in mid-October |

None of my three "would surprise me" results happened. What did surprise me was the post-election spike, and that Hurd's page got no campaign edits at all.

## 5. Ethics

**Terms and robots.txt.** Wikipedia's content is licensed CC BY-SA and the pageview data is CC0, so reusing it is allowed with attribution. I only collected edit metadata, never article text. Wikipedia's `robots.txt` tells general crawlers `Disallow: /w/`, which covers `api.php`. Wikimedia's Robot Policy has separate rules for the API itself, which allow logged-out clients one request at a time at a low rate. I read the `robots.txt` line as aimed at crawlers that walk through pages, and stayed well within the API rules.

**Staying within limits.** All requests go through one function in [`src/wiki_http.py`](src/wiki_http.py). It sends a User-Agent that names the project and gives my school email (`COElectionEditsBot/0.2 (...; student course project, read-only)`), makes one request at a time, waits one second after every request, adds `maxlag=5` to Action API calls so the script backs off when Wikipedia's servers are busy, and waits as long as `Retry-After` says if it gets a 429. A full run for one cycle is about 75 requests and takes about two minutes.

**Personal information.** Usernames, IP addresses and temporary-account names are public, but they're still personal information, so the raw API output never leaves my computer. In the cleaned data, every name becomes an editor type plus a salted hash, so I can count distinct editors without keeping names. Edit comments became a yes/no keyword flag and were then dropped. I didn't collect the names of administrators who protected pages. The repo only has small samples with no revision IDs, timestamps or hashes, because those could be looked up on Wikipedia to find a username. Everything I report is a count or a rate by editor type, never by person.

The candidates themselves are public figures, and their pages are about their public roles. I name pages, but I never name or describe any editor.

## 6. Limitations

- **Very few pages and edits.** Fifteen pages in 2026, four in the competitive group, and a competitive baseline of 9 edits. One busy page or a few extra edits can change a group's ratio a lot, which is exactly what happened with CO-8.
- **Missing pages.** Six House challengers per cycle have no Wikipedia page, including the challengers in two of the three 2026 competitive races. Candidates without pages are probably the least-known ones, so the data leans toward better-known candidates.
- **Ratings are a forecast, and they were set at different times.** Some Cook ratings in my list date from 2025 and others from September 2026. As 2022 CO-3 showed, a race rated Solid can end up extremely close.
- **Competitive and incumbent overlap.** Three of the four 2026 competitive pages are incumbents, so I can't tell which of the two is behind the jump.
- **"Unregistered" means something different in each cycle.** IP addresses in 2022 and temporary accounts in 2026, so the two cycles' unregistered shares aren't a perfect match. Protection also blocks unregistered editors on some pages.
- **Bot status is current,** not as of the edit, but there were only a handful of bot edits.
- **Reverts need time.** The `mw-reverted` tag only appears once someone undoes an edit, and 2026 edits had much less time for that than 2022 edits.
- **The keyword flag didn't work.** About 2–3% of 2022 edit comments matched my event words and none in the 2026 campaign, so I left it out of the results.
- **The 2026 post-election numbers only cover November 4–5.** The baseline and campaign numbers are complete.
- **Two cycles in one state.** This describes Colorado in 2022 and 2026; it doesn't show what happens elsewhere or what causes the changes.

## 7. Conclusion

The amount of editing done to Colorado Wikipedia candidate pages increased by only about 1.5 times in the final seven weeks of the 2026 election, which is less than double what I anticipated. However, the increase was much larger for contested races, which almost solely applies to the CO-8 Toss-up race and the baseline number of 9 edits. There was no pattern found in 2022 of the same behavior. Most edits are done by registered users, and the percentage of unregistered users did not increase in 2026. Clearly, the most common time for editing of these pages is after the election, not prior.

In hindsight, had I run this study again, I would have expanded my scope to include additional states or even cycles to get larger samples, and I would investigate how the edits are changing these pages to see if my hypothesis is correct.

## AI use

I used AI to format the skelton for this report, the read me, and the predictions files based on my previous work. 

## References

- MediaWiki Action API: https://www.mediawiki.org/wiki/API:Main_page
- Wikimedia Pageviews API: `https://wikimedia.org/api/rest_v1/metrics/pageviews/per-article/...` (endpoint in section 2)
- Wikimedia Robot Policy: https://wikitech.wikimedia.org/wiki/Robot_policy
- Wikipedia robots.txt: https://en.wikipedia.org/robots.txt
- Temporary accounts (Wikimedia Trust and Safety Product): https://www.mediawiki.org/wiki/Trust_and_Safety_Product/Temporary_Accounts
- Cook Political Report ratings, as listed on each race's English Wikipedia article (dates in `data/candidates_*.csv`)
- Colorado Secretary of State, "No Change in Outcome in U.S. Congressional District 3 and Colorado House District 43 races," December 12, 2022: https://www.coloradosos.gov/pubs/newsRoom/pressReleases/2022/PR20221212RecountCompletion.html
- Colorado Sun, "Lauren Boebert recount results," December 12, 2022: https://coloradosun.com/2022/12/12/lauren-boebert-recount-results-colorado/
