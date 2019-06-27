### Adding Pages to your site

Adding a page to your static website couldn't be simpler with the help of the flow.html Jekyll layout that this theme provides. The layout allows you to choose from multiple content rows/sections built with
bootstrap 3. Simplifying the process of building out static pages. This keeps content pages clean from HTML and also means pages are easily edited with a Jekyll CMS such as [CloudCannon](https://cloudcannon.com)


#### Row Types

| Row Types | Description |
| --------- | ----------- |
| main_content_row | Outputs your pages' main content inside of a bootstrap 3 container |
| content_row | Outputs your sections inside of a bootstrap container |
| full_width_row | Outputs your sections in a fluid container |
| custom_include_row | Allows you to specify a Jekyll include to be used as a row | 


Each row takes multiple items. An item can any of the following.

#### Section Types

| Section Type | Description | Example | 
| ------------ | ----------- |---------|
| title | Outputs a title section. | |
| members | Outputs a typical members section. | |  
| block | Outputs a block row. Closest core bootstrap 3 element is a panel. Bootstrap 4 element would be a card.  | |  
| buttons | Outputs the array of bootstrap 3 buttons provided. A custom icon/title/url can also be provided.  | |  
| text | Outputs a text column for a block of text in a section. | |  
| custom | Takes `include_name` which is the filename of a jekyll include | |  
| slider | Outputs an owlCarousel based slider based on either a source _data file or an array of items in the slider. | |  
| feature_block | Outputs a text/image or slider feature block. The image/slider is placed inside of a col-sm-7 bootstrap 3 column and can pe positioned either to the left or right using the push/pull utility classes.  | |  

