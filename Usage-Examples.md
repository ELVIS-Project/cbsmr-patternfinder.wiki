# Entering a query

Music queries are submitted in **kern format using the text editor. To understand how to write **kern, check out their [guide](https://www.humdrum.org/guide/ch02/).

When you first load a page, the text editor will load with a default **kern template.

[![](https://github.com/ELVIS-Project/cbsmr-patternfinder/blob/master/docs/ss_vhv_empty.png?sanitize=true)](https://symure.elvisproject.ca/)

You can start typing your notes below the template, and they will show up interactively on-screen:

[![](https://github.com/ELVIS-Project/cbsmr-patternfinder/blob/master/docs/ss_vhv_query.png?sanitize=true)](https://symure.elvisproject.ca/search?query=**kern%0D%0A*clefG2%0D%0A*k%5B%5D%0D%0A%3D-%0D%0A4c+4a%0D%0A4e+4g%0D%0A4d%0D%0A4f%0D%0A4g%0D%0A4f%0D%0A4e&rpp=5&page=0&tnps=0%2C0&intervening=0%2C8&inexact=0%2C0&collection=0)

Note: queries must be at least four notes long. 

# Using filters

There are three filters currently implemented that can expand or reduce your search results

## Transpositions

By default, only occurrences of the same chromatic pitch will match our query.
We can expand the transposition filter to find occurrences that are chromatically transposed.

For example, consider:

[![](https://github.com/ELVIS-Project/cbsmr-patternfinder/blob/master/docs/transposition_example_1.jpg?sanitize=true)](https://symure.elvisproject.ca/search?query=**kern%0D%0A*clefG2%0D%0A*k%5B%5D%0D%0A%3D-%0D%0A4c+e%0D%0A4d%0D%0A4B+4f%0D%0A4e&rpp=5&page=0&tnps=0%2C0&intervening=0%2C5&inexact=0%2C0&collection=3)

The occurrence seen above corresponds to the exact chromatic pitches of our query.

If we bump up the transposition filter, we can find a new occurrence transposed upwards by 5 semitones:

[![](https://github.com/ELVIS-Project/cbsmr-patternfinder/blob/master/docs/transposition_example_2.png?sanitize=true)](https://symure.elvisproject.ca/search?query=**kern%0D%0A*clefG2%0D%0A*k%5B%5D%0D%0A%3D-%0D%0A4c+e%0D%0A4d%0D%0A4B+4f%0D%0A4e&rpp=5&page=0&tnps=0%2C12&intervening=0%2C5&inexact=0%2C0&collection=3)


## Intervening Notes

Sometimes, we do find all of our query, but there are some extra notes in the score obscuring what we're looking for.

An "intervening note" filter will ignore occurrences with too noise obscuring our query.

For example, here's an occurrence with one intervening note, namely the passing B in the alto voice:

![](https://github.com/ELVIS-Project/cbsmr-patternfinder/blob/master/docs/one_intervening_note.png?sanitize=true)

For a second example, consider a query of three parallel fifths over the bach chorales. Notice there are no occurrences with a filter of 0 intervening notes.

![](https://github.com/ELVIS-Project/cbsmr-patternfinder/blob/master/docs/bach_parallel_fifths.png?sanitize=true)

However, if we relax our constraint and allow a bit of polyphonic texture, we'll get to see some parallel fifths:

![](https://github.com/ELVIS-Project/cbsmr-patternfinder/blob/master/docs/filters_8intervening.png?sanitize=true)

![](https://github.com/ELVIS-Project/cbsmr-patternfinder/blob/master/docs/bach_parallel_fifths_first_occ.png?sanitize=true)


## Inexact Matches

Sometimes, we find only a partial match of the query; some of the pitch content is there, but not all of it. This filter controls for how many notes we want to find.