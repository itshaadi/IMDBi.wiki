# Function Reference/imdbi()
this function will accept one parameters and return information related by entered parameters.

##Usage
in post loop
`<?php imdbi($meta_name); ?>`

##Parameters
**$meta_name**
(string) (required) imdbi meta name

## Meta Names
* imdbid
* title
* year
* type
* trailer
* budget
* gross
* imdbvotes
* imdbrating
* metascore
* actors
* writer
* director
* runtime
* released (release date)
* rated (content rating)
* plot
* awards
* language
* country
* genre
* poster

##Example
`<?php imdbi('title'); ?>`