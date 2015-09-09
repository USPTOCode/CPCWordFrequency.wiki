Current MVP Feature List:

The MVP will be a real-time query and text analysis for synonyms against currently issued patents for a given CPC symbol

1. Scrape list of patents from PatFT (because it is more up to date than Google Patents) that are classified under the given CPC symbol. (JerseyCoder is currently working this in Ruby)

2. For each patent found, extract the text (at least under the DETAILED DESCRIPTION section) and place the text into an aggregate file along with all the other patents texts. That is, this can just be one big lumped, unformatted set of text.

3. Do a system call out to "R" to import the aggregate text file, and run a text analysis library on it. We need to identify an "R" library that does word frequency analysis/synonyms (sometimes called stemming, but I'm not sure just regular latin/greek stemming will do what we want). Output the results into a text file/some kind of static output accessible to the Ruby script.

4. Import the analysis into the Ruby script, and format it for being served up through a web server (we can use Sinatra as we did for the quiz app).

5. Display the analysis in a served web page along with a link to or a copied CPC classification definition on the web page. We will need some nice graphics/ front end for this.

--------------------------------

Volunteer needs: We will need volunteers for the following:

1) Coding the scraping code that scrapes the patent text and aggregates it into a big file.
2) Coding the R script that will do the text analysis (and finding the library that can do this).
3) Code to serve up the analysis and present it
4) Test the app
5) Front end design for presenting the analysis and entering the CPC symbol
6) Documentation