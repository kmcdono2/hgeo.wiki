# GeoViz Annotation Guide
[Annotation Interface](http://geoviz.taalmonsters.nl/)  
GeoViz repo is [over here](https://github.com/Taalmonsters/GeoViz)

_This version of our annotation methodology corresponds to the gold standard exercise performed for our [2017 paper "Mapping the Encyclopédie"](https://dl.acm.org/citation.cfm?id=3149861)_

## GOAL
To annotate 100 randomly-selected Encyclopédie articles (“extracts” per the GeoViz interface). This subset will operate as a gold standard against which we test a geoparser’s results. 

Annotating means 1) verifying any geoparser automated results (e.g. links to Geonames); 2) adding new links to DBpedia and Geonames; 3) adding details about location type, relation to other places, if the name is actually part of a person’s name, and any other important remarks.

## Getting Started

1.	You can select only this subset in the interface by clicking on the “true” facet for the “Metadata – gold standard” filter on the left-hand side of the page.

2.	Click on the first headword (e.g. article title) – “Azmer.”
 

3.	In the “Metadata” box, you will see a map field, a field that contains the full text of this article from the Encyclopédie, and a number of fields below these that contain place-name metadata. Some of these fields auto-populate once you select a place name in the full-text field. Some you must edit by hand. 

4.	To select a place name, you cannot simply double click it. You much select it by scrolling across the characters to highlight the word (or words) that make up the place name. If, however, a place name has saved annotations, you can just single click on the word to review the metadata. Below, you can tell that the words highlighted in green have already been annotated.
#### Notes on place name selection: 
* Yes to articles (le, la, les) that are part of place names, no to those that are not
* Yes to adjectives – modify as needed in “name” field to find matches
* Yes to physical features (named rivers, mountains)
* For people, only select place name as part of name (for “roi de France” only select France). Then indicate in the “person” field that this is connected to a person.

	 

5.	Once you have selected a place name, the “id” field should be populated. If it is not, your annotations will not be saved. Reselect until this field is populated.

## Making Annotations

When you select a place name that has not already been annotated (by you or by the geoparser), you will need to review Geonames matches, DBpedia matches, and edit the additional fields. I’ll review methods for each of these in turn.

Geonames (“gazetteer,” “gazref,” and lat/long fields):

Often the geoparser will not have found a match, but when we re-run the selected place name through geonames, several matches will be identified. You can tell that there are several options when you see the little earth icon to the right in the “name” field (as below).

 
Here, it is important to make the best possible choice for the 18th c. place name you are annotating. Our preferences include:
* For cities/inhabited communities, the PPL “type” (populated place).
* For administrative regions, the ADM “type” – you might need to investigate differences between ADM1-2-3. Geonames has some historical ADM records (ADM1H, for example) and these may be appropriate. Check the Geonames record validity by clicking on the link icon in the “gazref” field.
* For regions that are not defined institutionally/by the state, but have more historic or cultural attachment, the AREA “type” usually works. 
* Continents are CONT.
* Natural features should have appropriate codes (BAY, LK, OCN, STM, etc.)

If there is only one Geonames result, the earth icon will not appear, but the lat/long and gazref fields will auto populate. Check to see that this is the correct place. If so, you can move on to checking DBpedia and annotating the additional fields. If it is not the right place, clear the name field and re-enter the place name (the the gazref field should then remain empty).

If there are NO Geonames results, then it is time to do a little research. First, hop over to the DBpedia field to see if there is a match there. Click on the link in the dbpedia id field to examine the Wikipedia page for the match. Is it the right place? Are alternate names mentioned in the article that you could try searching Geonames for? 

If you find alternate names, try entering them into the “name” field to see if one generates a Geonames match. 

If you cannot find matches in DBpedia either, it can be worth doing a little digging on the Internet. If you are able to find a match on Wikipedia that DBpedia doesn’t register for some reason, enter the link in the “remarks” field. 

Finally, if the name is an “ancient” name and you have no luck elsewhere, try the search box at https://pleiades.stoa.org/. If there is a match, inter the link in the “remarks” field.

For reference:
Geonames [country codes](http://www.geonames.org/countries/)
Geonames [feature codes](http://www.geonames.org/export/codes.html)


DBpedia (“dbpedia,” “dbpedia id” fields):

The DBpedia process mirrors the Geonames one. Always verify that the results match the place name in the Encyclopédie text.


Additional fields include: 
* location type – The logic here is to think about the place as if you were the author of the Encyclopédie article. 
* Real, existing <1800 = this was a real place that existed as it is described at the time of writing
* Real, existing > 1800 = you should never need to use this…
* Real, historical = ancient/classical/medieval, a place that no longer exists as described by the 18th century
* Real, extra terrestrial = not on the earth, but a real place (e.g. the moon)
* Biblical = a place that exists in the bible
* Mythical = any non-real place that is not merely historical
* Unknown = none of the above
* Person – select if the place name is part of a person’s name
* Is main location/near main location/position wrt main – select only one of these

 

You’re done! Save your annotations by clicking on the green “Save” button in the bottom right-hand corner of the Metadata window. 

Move on to the next place name in that article.


## Options
* Make the Metadata window full screen by clicking the blue “Show fullscreen” button under the purple permalink button.

