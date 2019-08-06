# Description
The periodic report is an automatic report which will be executed periodically and will be repeated until the end of time. The language in the report template used for formulas is [JEXL](http://commons.apache.org/proper/commons-jexl/).

# Features
* Send the Report to the user via Email
* The report can be dependent on an event condition, to check if the report should be sent or not
* Each report can be disabled or enabled individually
* The report template which will be filled with data can be in xlsx or xls format
* The report will only generated if the last time stamp for all data is bigger than "last report"+Period. 

# Usage

# Important
formatting needs to be in English language, e.g. using formula =TEXT(!Data0.B1, "YYYY")

# FAQ