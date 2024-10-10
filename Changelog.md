## ChangeLog
- 2024-10-11 Section on automated price fetching. Updated to hledger 1.40, ghc 9.6.6, added `pricehist` to the docker image

- 2024-03-16 Section on manual lot tracking. Updated to hledger 1.32.3

- 2023-11-19 Section on speedups. Updated to hledger 1.31

- 2022-06-17 Section on tax returns

- 2022-09-16 Updated for hledger 1.27, section on CSV rules rewritten to use "if tables" syntax introduced in hledger 1.19

- 2020-06-09 Section on sorting `expenses:unknown`

- 2020-06-08 Updated for hledger 1.18, hledger commands + outputs added to
	  lots of wiki pages

- 2020-06-04 Using "stack script" in all export.sh, new docker image
	  (using haskell 8.8.3)

- 2020-03-20 Foreing currency section

- 2020-03-18 Docker image includes hledger-interest 1.5.4

- 2020-03-14 Added commandline options to override first, current year and
	  base directory

- 2020-03-05 Updated for hledger 1.17

- 2020-02-25 Fixed section on remortgage

- 2019-10-09 section on remortgage

- 2019-02-27 docker.sh, section on mortgages

- 2019-02-26 New sections

	- added section on rules in psv files

	- added section on investments

- 2019-02-25 Massive rewrite:

	- no more git branches

	- closing-balances files are now included in all.journal instead of year
	files

	- code in export.hs massively simplified

	- export.hs now tracks and rebuils journals from CSV files

- 2018-02 Initial version, announcement

