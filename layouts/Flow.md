# Adding Pages to your site

Adding a page to your static website couldn't be simpler with the help of the flow.html Jekyll layout that this theme provides. The layout allows you to choose from multiple content rows/sections built with
bootstrap 3. Simplifying the process of building out static pages. This keeps content pages clean from HTML and also means pages are easily edited with a Jekyll CMS such as [CloudCannon](https://cloudcannon.com)

See the demo page here: [http://jumbojekyll.co.uk/flow/](http://jumbojekyll.co.uk/flow/)

## Rows

There are multiple row types that you can utilise when structuring your page. 

| Row Types | Description |
| --------- | ----------- |
| main_content_row | Outputs your pages' main content inside of a bootstrap 3 container |
| container_row | Outputs your sections inside of a bootstrap container |
| full_width_row | Outputs your sections in a fluid container |
| custom_include_row | Allows you to specify a Jekyll include to be used as a row | 


### main_content_row
This row can be used to output the main content of your markdown file (the page content below the frontmatter ---). Your page content is added to a boostrap container.

```yaml
flow:
    - row: main_content_row
```

The above yaml (frontmatter) will add your page content (page.content) to it's own bootstrap row inside of a bootstrap container.


### container_row

This row type will output your sections inside of a bootstrap 3 container.


```yaml
flow:
    - row: container_row
      sections: 
        ...
```

### full_width_row

This row type will output your sections inside of a `container-fluid` bootstrap container.

```yaml
flow:
    - row: full_width_row
      sections: 
        ...
```
### custom_include_row

This row type allows you to include your own custom section with ease. Your custom include is added to a bootstrap 3 `container-fluid` container
```yaml
flow:
    - row: full_width_row
      sections: 
        ...
```

## Sections

Each row can contain multiple sections. These sections are described below.


| Section Type | Description |
| ------------ | ----------- |
| title | Outputs a `title` section. |
| members | Outputs a typical `members` section. | 
| block | Outputs a block row. Closest core bootstrap 3 element is a `panel`. Closest Bootstrap 4 element would be a `card` element |
| buttons | Outputs the array of bootstrap 3 `buttons` provided. A custom `icon/title/url` can also be provided.  |
| text | Outputs a text column for a block of text in a section. |
| custom_include | Takes `source` which is the filename of a jekyll include. | 
| slider | Outputs an owlCarousel based slider based on either a source _data file or an array of items in the slider. |
| feature_block | Outputs a text/image or slider feature block. The image/slider is placed inside of a col-sm-7 bootstrap 3 column and can pe positioned either to the left or right using the push/pull utility classes.  |


Each section is rendered inside it's own bootstrap col-xs-12 column (with the exception of the custom section as it depends on the content of your custom jekyll include). The order your sections are added to the row's **items"** array is the order they are displayed on your page. Below is a break down of each section type with an example of the frontmatter options you can utilise.

### title

This section simplifies the addition of a title in your content row. Provide a size, text content and an optional css class (css classes are applied to the bootstrap column).


```yaml
    sections:
    ...
        - format: title
          size: h2
          content: Block Row
    ...
```

### members

This section adds an inline image row. Usually good for displaying current clients/members or your organisation/service.

Below is an example of a members section.


| Settings | Example | Limitations |
| -------- | ------- | ----------- |
| style    | zoom grayscale | The `zoom` style adds a css transformation on hover adding a zoom effect. `grayscale` adds a grayscale filter and on hover the filter is removed.| 
| item_width | 3 | This value is used to determine the `col-sm-` size. You can use any of the bootstrap defaults and `5ths` |
| content | see below | Contains the content used to render the items (see below for an example) |
| data_source | members-section-example | Takes the name of a Jekyll data file  and requires the same format as under content (shown below in example) | 

![members_Section](https://user-images.githubusercontent.com/4564433/60330874-4e058800-998b-11e9-90e5-daee449a2da8.png)

```yaml
    sections:
        - format: members
          # data_source: members-section-example
          style: zoom # adds classes to your bootstrap column
          item_width: 3 #bootstrap col-sm- value e.g 3, 4, 5ths etc
          content: 
              - name: Arm
                image:
                    path: https://connect.linaro.org/assets/images/sponsors/arm.jpg
                    alt: Arm Logo
                url: https://github.com/linaro-marketing/jumbo-jekyll-theme
              - name: Packet
                image:
                    path: https://connect.linaro.org/assets/images/sponsors/packet.png
                    alt: Packet Logo
                url: https://github.com/linaro-marketing/jumbo-jekyll-theme
              - name: Qualcomm Logo
                image:
                    path: https://connect.linaro.org/assets/images/sponsors/qualcomm.jpg
                    alt: Qualcomm Logo Logo
                url: https://github.com/linaro-marketing/jumbo-jekyll-theme
              - name: Cannonical
                image:
                    path: https://connect.linaro.org/assets/images/sponsors/canonical.png
                    alt: Cannonical Logo
                url: https://github.com/linaro-marketing/jumbo-jekyll-theme
```

### block

This section allows you to add content blocks to list out key features / items as you wish. You can specify a custom width for your blocks, background image, url and more. 

![full_width_block_row](https://user-images.githubusercontent.com/4564433/60331519-c15bc980-998c-11e9-881b-5d646696ed86.png)
![block-row](https://user-images.githubusercontent.com/4564433/60331521-c15bc980-998c-11e9-8c32-2c4b9286abc1.png)


```yaml 
    sections:
        - format: block
            style: text-center text-white #specify custom css classes to use.
            item_width: 3 #specify an item width
            content: 
                # Repeat this section for each of your blocks
                # Title for your block element
                - title: 
                        # Size of your title
                        size: h3
                        # Text content for your title
                        content: Members Section Example
                    # Optional - Url used for anchor tag wrapping block.
                    url: /about/
                    # Optional - background image to be used for your block
                    background_image: /assets/images/content/background-image1.jpg
                    # Optional - text for your block element. 
                    text:
                        style: text-center # specificy a custom css class for your text
                        # Text content can be markdown since the markdowify filter is applied.
                        content: >
                            See our photos from _Connect_.
                    # Optional - add bootstrap buttons to your block.
                    buttons:
                        # Repeat this section for each of your buttons if you have more than one.
                      - title: More Details # Required - button title (text) .
                        url: /flow/ # Required - button url
                        icon: fa fa-arrow-right # Optional - add an icon element to your button this is the css class used.
                        # Optional - specifiy a class for your button. Defaults to btn-primary
                        class: btn-secondary
```

### buttons

This section adds a bootstrap column with the buttons you provide. Great channeling users to another page (call to action etc).

```yaml
    sections:
        - format: buttons
          style: text-center # specify custom css classes to use
          content:
              # Repeat this section for each of your buttons if you have more than one.
              - title: More Details # Required - button title (text) .
                url: /about/ # Required - button url
                icon: fa fa-arrow-right # Optional - add an icon element to your button this is the css class used.
                # Optional - specifiy a class for your button. Defaults to btn-primary
                class: btn-danger
```

### text

Adds the specified text to a bootstrap column. Your text content can use markdown formatting as the `markdownfiy` Jekyll filter applied to text content.

```yaml
    sections:
        - format: text
          style: text-center
          content: >
            **Lorem Ipsum** is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like Aldus PageMaker including versions of Lorem Ipsum.
```

### custom_include

This section adds your custom Jekyll include to a boostrap container.

![custom_include_section](https://user-images.githubusercontent.com/4564433/60332457-c6ba1380-998e-11e9-95cd-ea4a6921b492.png)


```yaml
    sections:
        - format: custom_include
          source: custom_include.html
```

### slider

This section allows you to easily add a slider (or carousel) to your page. The following settings can be used to add a new slider.

![slider_row](https://user-images.githubusercontent.com/4564433/60332447-c02b9c00-998e-11e9-809a-80424f823d56.png)


```yaml
    sections:
        - format: slider
          style: newSlider #optional css class to apply to the encapsulating bootstrap column
          lightbox_enabled: true
          seconds_per_slide: 5
          nav: true
          dots: false
          xs_items: 1
          sm_items: 3
          md_items: 6
          lg_items: 9
          # Content for the slider
          # Optional name of the data file to use for the slider source
          # data_source: example-carousel-data-source
          # A list of slider items
          items:
              # Image for the slider item
            - image: /assets/images/content/background-image1.jpg
              # Alt tag to use on the img element
              alt: Background Image
              # Title to use in conjunction with the slider item
              # This will add a bootstrap tooltip to the slider item containing the specified title.
              title: Background Image 1
            - image: /assets/images/content/background-image2.png
              alt: Background Image
              title: Background Image 1
            - image: /assets/images/content/background-image3.jpg
              alt: Background Image
              title: Background Image 1

```

### feature_block

The `feature_block` section adds unique content section divided into 7 (image or slider )/ 5 (text content) column widths. You can also toggle the position of the media (image/video) to alternate the position for repeated feature_blocks. See below for an example of a feature_block.

![feature_block_container](https://user-images.githubusercontent.com/4564433/60332425-b1dd8000-998e-11e9-9ee0-a7f57796a732.png)
![feature_block_full_width](https://user-images.githubusercontent.com/4564433/60332426-b1dd8000-998e-11e9-8ebb-b00e597f4244.png)

Below is a commented example of the feature_block section of your flow page _frontmatter_.

```yaml
sections:
    - format: feature_block
      # Optional - specify a style to applied to the surround bootstrap column.
      style: text-center text-white
      # Feature Block content
      content:
        # Feature block side_content i.e video, image or slider etc
        side_content:
            # Optional - Position of your featured content - defaults to left.
            position: left
            # Specify the format of your featured content
            # type: image
            # content: /assets/image/path-to-image.jpg
            type: slider
            # Slider Content
            content:
                # Toggle the lightbox on slider images
                lightbox_enabled: true
                # Number of seconds per slide
                seconds_per_slide: 5
                # Navigation buttons toggle
                nav: true
                # Slider Dots toggle
                dots: false
                # Responsive Item settings
                xs_items: 1
                sm_items: 1
                md_items: 1
                lg_items: 1
                # Items for the carousel
                items:
                    - image: /assets/images/content/background-image1.jpg
                      alt: Background Image
                      title: Background Image 1
                    - image: /assets/images/content/background-image2.png
                      alt: Background Image
                      title: Background Image 1
                    - image: /assets/images/content/background-image3.jpg
                      alt: Background Image
                      title: Background Image 1
                    - image: /assets/images/content/background-image1.jpg
                      alt: Background Image
                      title: Background Image 1
                    - image: /assets/images/content/background-image2.png
                      alt: Background Image
                      title: Background Image 1
                    - image: /assets/images/content/background-image3.jpg
                      alt: Background Image
                      title: Background Image 1
                    - image: /assets/images/content/background-image1.jpg
                      alt: Background Image
                      title: Background Image 1
                    - image: /assets/images/content/background-image2.png
                      alt: Background Image
                      title: Background Image 1
                    - image: /assets/images/content/background-image3.jpg
                      alt: Background Image
                      title: Background Image 1
            # Optional - feature_block title.
            title: Featured Block
            # Text for your feature block
            # text: page_content # Makes the page.content the text for this feature_block
            text: >
                The standard chunk of Lorem Ipsum used since the 1500s is reproduced below for those interested. Sections 1.10.32 and 1.10.33 from "de Finibus Bonorum et Malorum" by Cicero are also reproduced in their exact original form, accompanied by English versions from the 1914 translation by H. Rackham.
            # Optional - supply a list of buttons to display beneath your feature_block text.
            buttons:
                - title: Button 1
                  url: /about/
                  style: btn-primary
                - title: Button 2
                  url: /about/
                  style: btn-primary
```

#### Featured block with slider

This format for a feature block uses the slider Jekyll include so see the [section on using the slider](#slider) for more details.
