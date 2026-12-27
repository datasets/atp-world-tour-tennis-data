<a className="gh-badge" href="https://datahub.io/core/atp-world-tour-tennis-data"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

Jimmy Connors won more singles titles than any other man in the professional era, 109 by the ATP's official count. Roger Federer won 103, and Novak Djokovic had 102 by October 2026. Men's professional tennis from the ATP World Tour website: tournaments, match scores and statistics, weekly rankings and player profiles, 1877 to 2017 (rankings from 1973, match statistics from 1991). Source: the [ATP World Tour](http://www.atpworldtour.com/) website, scraped by serve-and-volley; the latest data is for 2017.

The files list a few events the ATP does not count as singles titles, such as the World Team Cup, which is a team event. Adding up winners therefore gives Connors 111, Lendl 95 and Federer 95 by the end of 2017, against official totals of 109, 94 and 95. The team that collected the data has since published [a revised version up to 2022](https://github.com/serve-and-volley/atp-world-tour-tennis-data), which changes the winner of about 20 of the 4,100 tournaments here.

What the files cover:

- **Before 1968** only the four Grand Slams are here (260 tournaments). The other tournaments start in 1968.
- **2017** stops in November, after the ATP Finals.
- **Rankings** start in August 1973. Until 1984 there are only some dates in each year (7 in 1973, 36 in 1984), and many of those lists are incomplete, some with a single player. From 1985 each list has about 1,000 players or more, apart from one short list in 1997.
- **Ranking points** of 0 mean "not recorded" before 1996, and often from 1996 to 1998.
- **Match statistics** start in 1991. From 1991 to 1998, about 3,500 matches show 0 for the winner's first serves in, which also means "not recorded": use `winner_first_serve_points_total`, which is the same number in the other matches. About 790 matches from 2009 to 2016, nearly all in Wimbledon qualifying, show 0 for every statistic: those were not recorded either.

The dataset has 53 CSV files:

```bash
├── 1_tournaments
│   └── tournaments_1877-2017_UNINDEXED.csv
├── 2_match_scores
│   ├── match_scores_1877-1967_UNINDEXED.csv
│   ├── match_scores_1968-1990_UNINDEXED.csv
│   ├── match_scores_1991-2016_UNINDEXED.csv
│   └── match_scores_2017_UNINDEXED.csv
├── 3_match_stats
│   ├── match_stats_1991-2016_UNINDEXED.csv
│   └── match_stats_2017_UNINDEXED.csv
├── 4_rankings
│   ├── rankings_1973.csv
│   ├── rankings_1974.csv
│   ├── rankings_1975.csv
│   ├── rankings_1976.csv
│   ├── rankings_1977.csv
│   ├── rankings_1978.csv
│   ├── rankings_1979.csv
│   ├── rankings_1980.csv
│   ├── rankings_1981.csv
│   ├── rankings_1982.csv
│   ├── rankings_1983.csv
│   ├── rankings_1984.csv
│   ├── rankings_1985.csv
│   ├── rankings_1986.csv
│   ├── rankings_1987.csv
│   ├── rankings_1988.csv
│   ├── rankings_1989.csv
│   ├── rankings_1990.csv
│   ├── rankings_1991.csv
│   ├── rankings_1992.csv
│   ├── rankings_1993.csv
│   ├── rankings_1994.csv
│   ├── rankings_1995.csv
│   ├── rankings_1996.csv
│   ├── rankings_1997.csv
│   ├── rankings_1998.csv
│   ├── rankings_1999.csv
│   ├── rankings_2000.csv
│   ├── rankings_2001.csv
│   ├── rankings_2002.csv
│   ├── rankings_2003.csv
│   ├── rankings_2004.csv
│   ├── rankings_2005.csv
│   ├── rankings_2006.csv
│   ├── rankings_2007.csv
│   ├── rankings_2008.csv
│   ├── rankings_2009.csv
│   ├── rankings_2010.csv
│   ├── rankings_2011.csv
│   ├── rankings_2012.csv
│   ├── rankings_2013.csv
│   ├── rankings_2014.csv
│   ├── rankings_2015.csv
│   ├── rankings_2016.csv
│   └── rankings_2017.csv
└── 5_players
    └── player_overviews_UNINDEXED.csv
```

## Source

Original source: https://github.com/serve-and-volley/atp-world-tour-tennis-data
Our fork: https://github.com/anuveyatsu/atp-world-tour-tennis-data

## License

This work is licensed under a [Creative Commons Attribution 4.0 International License](http://creativecommons.org/licenses/by/4.0/).
