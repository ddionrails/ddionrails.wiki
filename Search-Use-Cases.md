A collection of Use Cases for the Search.

| Description | Expected Search Results | Link to Issue | Link to Search | Done |
| ----------- | ----------------------- | ------------- | -------------- | --- |
| A user is not logged in and looking for variables with the german search terms `haushalt netto einkommen`. | Only the search results which contain `haushalt`, `netto` and/or `einkommen` should be displayed. <br> This includes especially the compound word `haushaltsnettoeinkommen`. | [#59](https://github.com/ddionrails/ddionrails/issues/59) | TODO | No | 
| A user is not logged in and looking for variables with the german search terms `rauchen gegenwärtig` or `rauchen gegenwaertig`. | Only the search results which contain `rauchen gegenwärtig` or  `rauchen gegenwaertig` should be displayed. <br> Searching with `ä` or `ae` should return the same set of search results. | [#60](https://github.com/ddionrails/ddionrails/issues/60) | <https://ddionrails.soep.de/search/variables?Study=%5B%22SOEP-Core%22%5D&Search=%22rauchen+gegenw%C3%A4rtig%22> <https://ddionrails.soep.de/search/variables?Study=%5B%22SOEP-Core%22%5D&Search=%22rauchen+gegenwaertig%22> | Yes |
| A user is not logged in and looking for concepts with the german search terms `zufriedenheit gesundheit` and with filtering by a the study facet `soep-core`. | Only the search results which contain `zufriedenheit` and/or `gesundheit` should be displayed. | [#61](https://github.com/ddionrails/ddionrails/issues/61) | <https://ddionrails.soep.de/search/variables?Study=%5B%22SOEP-Core%22%5D&Search=%22zufriedenheit+gesundheit%22> | Yes |
| A user is not logged in and on a search results page. She wants to share the results with someone and copies the URL from the address bar in her browser. | The search URL contains the parameters she used in her search. Accessing the shared URL will result in the same search results. | [#693](https://github.com/ddionrails/ddionrails/issues/693) | <https://ddionrails.soep.de/search/variables?Study=%5B%22SOEP-IS%22%5D&Search=%22chips%22> | Yes |


---

This page layout is taken from https://github.com/dzhw/metadatamanagement/wiki/Search-Use-Cases