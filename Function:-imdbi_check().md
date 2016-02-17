this function will check the status of meta name. if meta name is available return true and else false.

##Usage
in post loop
`<?php imdbi_check($meta_name); ?>`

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
create an image tag if poster exists (use in post loop)
<br/>
```php
<?php
if( imdbi_check('poster') ){
 ?> <img src="<?php echo imdbi('poster') ?>" alt="<?php the_title(); ?>"> <?php
 }
?>
```
if imdbid exists do something, else do something instead (use in post loop) 
```php
<?php
  if( imdbi_check('imdbid') ){
    //do something
  }
  else{
    // do something else
  }
?>
```