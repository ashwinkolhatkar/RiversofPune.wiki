This app has Navigation view layout. Standard android nomenclature conventions have been maintained wherever possible. 
In Navigation View, everything is laid out in fragments rather than activities.

Articles are stored in an article POJO called class `Article `

## Fragments of the `MainActivity` class

In this app, the fragments are as follows:
- Home Fragment: This fragment contains a feed of articles that will be taken from a database. An `articleList` variable has been defined in this fragment which will contain the article objects to be displayed. 
As of now, an `articleFileList` variable contains the string names of the articles. This name is defined in the Articles section of the documentation. The `articleContent` field uniquely identifies each article.

- River Maps Fragment - This fragment simply contains a WebView which will open a rivermaps html file containing all the 26 river maps. In the future, a suggestion is to use a geo-json or json dataset of blue and red lines data, and visualize this using Google maps/ google earth's API for android.

- River History Fragment - This fragment also, simply contains an HTML file of the river history.

- River Events Fragment - As of now, it contains a web view that will load the Muthai River Walk web page of the Jeevitnadi website. A good improvement to this would be to make a live river events system here. 

- River Adopt Fragment - Again, this also simply loads the link of the Adopt a river stretch programme in a web view. An improvement to this will be to make a Recycler view or maybe a map view showing various stretches of the river, and contact details of who adopted it. This can be visualised in a beautiful format. 