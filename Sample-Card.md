### Preview
![Sample Card](http://up.vbiran.ir/uploads/12920145695931540037_preview.PNG)

### IMDBi Grid System (Responsive)
paste the following code into style.css
```css

/* Grid Columns
================================================================================================*/

/*We strong recommend use the imdbi-container tag one time only, just to center your grids on the page*/

.imdbi-container {
  padding-right: 20px;
  padding-left: 20px;
}

.imdbi-container:before,
.imdbi-container:after {
  display: table;
  line-height: 0;
  content: "";
}

.imdbi-container:after {
  clear: both;
}

/* Fluid Default grid for 1024px screen resolution, grid based for 940px*/

.imdbi-content {
  width: 100%;
}

.imdbi-content:before,
.imdbi-content:after {
  display: table;
  line-height: 0;
  content: "";
}

.imdbi-content:after {
  clear: both;
}

.imdbi-content [class*="imdbi-col"] {
  float: left;
  margin-left: 2.127659574468085%;
  *margin-left: 2.074468085106383%;
}

.imdbi-content [class*="imdbi-col"]:first-child {
  margin-left: 0;
}

.imdbi-content .imdbi-col12 {
  width: 100%;
  *width: 99.94680851063829%;
}

.imdbi-content .imdbi-col11 {
  width: 91.48936170212765%;
  *width: 91.43617021276594%;
}

.imdbi-content .imdbi-col10 {
  width: 82.97872340425532%;
  *width: 82.92553191489361%;
}

.imdbi-content .imdbi-col9 {
  width: 74.46808510638297%;
  *width: 74.41489361702126%;
}

.imdbi-content .imdbi-col8 {
  width: 65.95744680851064%;
  *width: 65.90425531914893%;
}

.imdbi-content .imdbi-col7 {
  width: 57.44680851063829%;
  *width: 57.39361702127659%;
}

.imdbi-content .imdbi-col6 {
  width: 48.93617021276595%;
  *width: 48.88297872340425%;
}

.imdbi-content .imdbi-col5 {
  width: 40.42553191489362%;
  *width: 40.37234042553192%;
}

.imdbi-content .imdbi-col4 {
  width: 31.914893617021278%;
  *width: 31.861702127659576%;
}

.imdbi-content .imdbi-col3 {
  width: 23.404255319148934%;
  *width: 23.351063829787233%;
}

.imdbi-content .imdbi-col2 {
  width: 14.893617021276595%;
  *width: 14.840425531914894%;
}

.imdbi-content .imdbi-col1 {
  width: 6.382978723404255%;
  *width: 6.329787234042553%;
}

/* Fluid grid to 1280px screen resolution, grid based for 1120px*/

@media (min-width: 1200px) {
  .imdbi-content {
    width: 100%;
  }
  .imdbi-content:before,
  .imdbi-content:after {
    display: table;
    line-height: 0;
    content: "";
  }
  .imdbi-content:after {
    clear: both;
  }
  .imdbi-content [class*="imdbi-col"] {
    float: left;
    margin-left: 1.694915254237288%;
    *margin-left: 1.641723764875586%;
  }
  .imdbi-content [class*="imdbi-col"]:first-child {
    margin-left: 0;
  }
  .imdbi-content .imdbi-col12 {
    width: 100%;
    *width: 99.94680851063829%;
  }
  .imdbi-content .imdbi-col11 {
    width: 91.52542372881356%;
    *width: 91.47223223945186%;
  }
  .imdbi-content .imdbi-col10 {
    width: 83.0508474576271%;
    *width: 82.99765596826539%;
  }
  .imdbi-content .imdbi-col9 {
    width: 74.57627118644066%;
    *width: 74.52307969707896%;
  }
  .imdbi-content .imdbi-col8 {
    width: 66.10169491525423%;
    *width: 66.04850342589252%;
  }
  .imdbi-content .imdbi-col7 {
    width: 57.6271186440678%;
    *width: 57.5739271547061%;
  }
  .imdbi-content .imdbi-col6 {
    width: 49.152542372881356%;
    *width: 49.099350883519655%;
  }
  .imdbi-content .imdbi-col5 {
    width: 40.677966101694906%;
    *width: 40.624774612333205%;
  }
  .imdbi-content .imdbi-col4 {
    width: 32.20338983050847%;
    *width: 32.15019834114677%;
  }
  .imdbi-content .imdbi-col3 {
    width: 23.728813559322035%;
    *width: 23.675622069960333%;
  }
  .imdbi-content .imdbi-col2 {
    width: 15.254237288135592%;
    *width: 15.20104579877389%;
  }
  .imdbi-content .imdbi-col1 {
    width: 6.779661016949152%;
    *width: 6.72646952758745%;
  }
}

/* General small screen Mobile down size from 768px, display all imdbi-columns in block
============================================================================================== */

@media handheld, only screen and (max-width: 768px) {
  .imdbi-container {
    padding-right: 10px;
    padding-left: 10px;
  }
  .imdbi-content {
    width: 100%;
  }
  [class*="imdbi-col"],
  .imdbi-content [class*="imdbi-col"] {
    display: block;
    float: none;
    width: 100%;
    margin-left: 0;
  }
  .imdbi-col12,
  .imdbi-content .imdbi-col12 {
    width: 100%;
  }
}

```

### Sample Card Style
```css
.imdbi-items{
	margin-left:0px !important;
}

.imdbi-items-head{
	padding:10px;
	background:#F7F9F9;
}

.imdbi-items-head h5{
	margin-top: 10px !important;
	margin-bottom: 5px;
	color: #546E7A;
}

.imdbi-items-head strong{
	color:#A0B0B8;
	font-size:0.85em;
	font-style: normal;
}

.imdbi-rating{
	color: #fff;
	text-align: center;
	background: #1ABC9C;
	border-radius: 5px;
	-moz-border-radius:5px;
	-webkit-border-radius:5px;
	width:15%;
	margin:10px 0;
	font-weight: bold;
}

.imdbi-votes{
	color: #c2c2c2;
	font-size: 0.80em;
}

.imdbi-items-head ul{
	margin:0;
}

.imdbi-items-head ul li{
	display: inline-block;
	margin-right:5px;
}

.imdbi-more-info{
	border-bottom:1px solid #E4E8EA;
	padding:10px 0;
}

.imdbi-more-info ul{
	margin: 0;
}

.imdbi-more-info ul li{
	display:inline-block;
	color:#B5C1C7;
	margin:0 20px;
}

.imdbi-plot{
	padding:10px;
	color:#BCC4C8;
	font-size: 0.90em;
}

.imdbi-items ul li {
	list-style: none;
}
```

### Markup
Paste the code below within the loop
```php

<?php if( imdbi_check('imdbid') ): ?>

<div class="imdbi-container">

  <div class="imdbi-content">

    <div class="imdbi-poster imdbi-col6">
      <img src="<?php echo imdbi('poster'); ?>" alt="<?php the_title(); ?>">
    </div>

    <div class="imdbi-items imdbi-col6">

      <div class="imdbi-items-head">
        
        <h5><?php echo imdbi('title'); ?></h5>

        <?php if( imdbi_check('genre') ): ?>
          <strong>
            <?php echo imdbi('genre'); ?>
          </strong>
        <?php endif; ?>

        <?php if( imdbi_check('imdbrating') ): ?>
          <ul>
            <li class="imdbi-rating">
              <?php echo imdbi('imdbrating'); ?>
            </li>

            <?php if( imdbi_check('imdbvotes') ): ?>

              <li class="imdbi-votes">
                <i> from <?php echo imdbi('imdbvotes'); ?> Users </i>
              </li>

            <?php endif; ?>

          </ul>
        <?php endif; ?>
        
      </div>

      <div class="imdbi-more-info">

        <?php if( imdbi_check('year') ): ?>

          <ul>

            <li>
              <?php echo imdbi('year'); ?>
            </li>

            <?php if( imdbi_check('runtime') ): ?>

              <li>
                <?php echo imdbi('runtime'); ?> Min
              </li>

            <?php endif; ?>

            <?php if( imdbi_check('rated') ): ?>

              <li>
                <?php echo imdbi('rated'); ?>
              </li>

            <?php endif; ?>

          </ul>

        <?php endif; ?>

      </div>

      <?php if( imdbi_check('plot') ): ?>

        <div class="imdbi-plot">
          <p><?php echo imdbi('plot'); ?></p>
        </div>

      <?php endif; ?>

    </div>

  </div>

  </div>
<?php endif; ?>
```