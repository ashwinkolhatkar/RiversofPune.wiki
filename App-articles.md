## Basic article structure
The articles of this app are written in simple html. As of now, all the articles are stored in the assets directory in src/assets/main.

Each article must contain the following:

Thumbnail image - for the card view in home page. Name of the thumbnail image should be same as that of html file, but with prefix `thumb_img_`
e.g. if html file name is `art_12345` --> thumbnail image filename should be `thumb_img_art_12345`
articleContent - this will be the unique id for each article.
articleTitle - give a catchy title to each article.
Date (optional)
contentSummary - a brief summary of the article.
thumbnailPath - a path to the thumbnail file in the article's directory.
These fields must be specified in a json file which will be named as `<article_id>.json`
Here is a sample json file for reference:
```
{
  "articleContent": "article_id_here",
  "articleContentSummary": "We need to save the river. ",
  "articleDate": "Jan 1, 1970 8:51:41 AM",
  "articleTitle": "Mula Mutha River in peril!!"
  "thumbnailPath": "thumbnail_image.jpg"
}
```
Directory structure:
```
<article_id>/ (the directory name will be an article-id)
    <article_id>.html
    images...
```

## List of topics for articles
- History of River Mula mutha
- Prehistoric information
- 1961 Floods
- Story of a River
- Flora and Fauna of Mula-Mutha
- Blue lines and red lines
- Pollution of the river
- Journey of the river
- Steps to contribute to river cleanliness

## Making the articles mobile-friendly
To make the articles mobile-friendly, the following code should be added to each html in head section to make the images centered in the mobile screen.
```
<head>
    <style>
        img {
  width: auto ;
  max-width: 100% ;
  height: auto ;
}
    </style>
</head>
```


## Note: 
- sources of various articles should also be mentioned in bottom of article, as much as possible.)
- All resources must be stored in src/main/assets directory

Do suggest more articles that can be added to the app.