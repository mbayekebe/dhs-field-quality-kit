# DHS Field Quality Kit

*[Version française](README.fr.md)*

**Find the quality problems of a Demographic and Health Survey (DHS) team by team, every day, while they can still be corrected.** Free, for official statisticians. No programming knowledge needed.

> **The assistant explains, tested code calculates, a named person decides.**

![Dashboard of a fictitious survey: one row per team, one column per check](images/dashboard_en.png)

*Dashboard of a fictitious survey. Team 7 is red on FC-10: it has seen only 67.5% of the vaccination cards reported.*

## Download

| | English | Français |
| --- | --- | --- |
| Complete kit | [DHS_Field_Quality_Kit_v3.zip](DHS_Field_Quality_Kit_v3.zip) | [Kit_EDS_Qualite_Terrain_v3.zip](Kit_EDS_Qualite_Terrain_v3.zip) |
| Guide only | [ILLUSTRATED_GUIDE.pdf](ILLUSTRATED_GUIDE.pdf) | [GUIDE_ILLUSTRE.pdf](GUIDE_ILLUSTRE.pdf) |

On the page of the file, click the download button. The guide is already in the ZIP. Both versions give the same results.

## Start

1. Unzip the kit and open `READ_ME_FIRST.txt`.
2. Install [Python 3](https://www.python.org/downloads/) (3.9 or later) and tick "Add python.exe to PATH".
3. Double-click `RUN.bat`, then type `1` to test the kit and `2` to try it with fictitious data.
4. Follow the 24 steps on page 2 of the guide.

On Mac or Linux: `pip3 install pandas openpyxl`, then `python3 field_check.py`.

## What it does

- **Verifies your export** and says, point by point, what to correct in the settings.
- **Calculates 14 indicators** by region, team, interviewer and measurer: omitted women, displaced ages and births, vaccination cards not seen, rounded heights, and more.
- **Lists the questionnaires to correct** and the households to reinterview, with one action sheet per team.
- **Measures progress** after an instruction to a team.
- **Prepares a summary without individual data** for an AI assistant, with six ready-to-copy prompts. The assistant is optional.

It reads CSPro exports, and converts those of Survey Solutions, KoboToolbox, ODK or an in-house application. Senegal is the worked example; a template adapts the kit to another country.

## Confidentiality

The calculations run on your own computer or server, without sending any data. **Never give an AI assistant the results workbook or the CSV files:** only the file `AI_summary_….md`.

Never post real data in this repository, in an issue or in a screenshot.

## Limits

- **Tested on fictitious data only.** Before deciding anything with your own data, redo one calculation by hand (step 12 of the guide).
- Six of the 14 thresholds come from the DHS manual. The other eight are proposals, to be approved in each country.
- In 20 simulated surveys, the kit flagged cards not requested 20 times out of 20, but women omitted by one interviewer only 12 times out of 20. It does not replace direct observation or reinterviews.
- The probabilities ignore the cluster effect: use them to sort, not to conclude.
- With slashes, dates are read day first: 05/01/2027 is January 5.

## Read the article

[Why this kit, how it works and what it misses](https://www.linkedin.com/pulse/qualit%C3%A9-du-terrain-dune-eds-ce-que-lia-peut-faire-et-quelle-kebe-r0gqc) (LinkedIn, in French)

## Feedback

Open an issue and say which application you use, which menu choice you ran, and the message displayed. Results on real surveys are especially useful, as long as they contain no individual data.

## Author and sources

Mbaye Kebe, statistician. Kit prepared with the help of an AI assistant. It is not an official product of the DHS Program or of ANSD.

- ICF Macro, 2009: [Training Field Staff for DHS Surveys](https://dhsprogram.com/pubs/pdf/DHSM3/Training_Field_Staff_for_DHS_Surveys_Oct2009.pdf), Appendix 3
- ANSD and ICF, 2023 Continuous DHS of Senegal, final report, October 2025 (in French)
- ANSD, 2012-2013 Continuous DHS: [questionnaires, manuals and report](https://anads.ansd.sn/index.php/catalog/55/related-materials) (in French)

## License

[MIT](LICENSE): free to use, change and redistribute, keeping the copyright notice.
