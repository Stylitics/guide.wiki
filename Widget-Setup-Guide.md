## Examples

### Basic PDP example
```
<script class="closetspace-widget-script"
        src="http://widget.stylitics.com/widget.js?data-username=vince-camuto&data-item-number=9099391&data-cols=3&data-total=3&data-target=widget-target"></script>
```

[See live](http://widget.stylitics.com/preview.html?data-username=vince-camuto&data-item-number=9099391&data-cols=3&data-total=3&data-target=widget-target)

### Basic Gallery (tag-based) example
```
<script class="closetspace-widget-script"
        src="http://widget.stylitics.com/widget.js?data-username=vince-camuto&data-tags=test&data-cols=3&data-total=3&data-target=widget-target"></script>
```

[See live](http://widget.stylitics.com/preview.html?data-username=vince-camuto&data-tags=test&data-cols=3&data-total=3&data-target=widget-target)

## React.js compatability

The div where the widget will rendered should _not_ be re-rendered on a state change of a parent/ancestor component. We recommend giving the widget target div its own component and setting `shouldComponentUpdate` to `false`

## IE compatability

You **must** give the widget script tag a `class` of `closetspace-widget-script` to work around some older (but still "modern") version of IE that do not have certain functions for finding the currently executing script (which the widget needs to do to pull the params out of its own `src` url params).

## Security 

The widget will load on either `HTTP` or a secure `HTTPS` with an edit of the source url `http://` or `https://` in the widget script. 

## Mobile widget behavior

The widget is "responsive" at the time of rendering, but not dynamically (i.e., resizing a browser window to be much smaller).  If the user's screen is less than 1024px wide, the widget will report any related engagement events as "mobile", but will not alter the rendering of the widget unless it is less than 768px wide.  Under that, the widget will:
- only show one column (so, one outfit) per row.
- Display an icon in the corner of the outfit as the tap target for revealing the outfit items.

## Optional callback

If you wish to run a function after the widget loads, you can define a function on the `window` object called `csWidgetOnLoad`.  As of now, this function will be passed a single argument, which is the id of the div the widget will render to.  This may change to be also be passed the data that came back from the API -- until that time, most of the relevant data, such as outfit ID (the Stylitics id of this outfit) and item IDs (the client provided product IDs) can be pulled from various `data-*` attributes on the widget-rendered DOM within that div.

One use of this is if you are running an A/B test, but cannot (or do not wish to) configure it at the level of placing the script on the page at all or not, but instead to always place the script on the page but hide the widget for the control group based a value that an A/B test tool has generated/made available at load time, this would enable you to handle that in this callback function.

## Configuration params

**data-target** (required)
- The **id** of the div on the page where you want the widget to display.  You must control the width of this div. The widget will control its height per the data-rows, data-cols, and data-scroll params (see below).

**data-username** (required)
- The username provided to you by Stylitics

**data-item-number** (required for PDP widgets)
- The product identifier agreed upon between you and Stylitics (typically a colorway-level ID identifying product+color). You must be able to dynamically inject/set this value before placing the script tag on the page.

**data-tags** (required for gallery/theme widgets)
- Comma separated list of tags.  Case sensitive. Outfits tagged with *any* of these will be returned. You can work with our styling team to coordinate tag names and which outfits should be tagged with which tags.

**data-total** (recommended)
- Max number of outfits to return. Outfits will be ordered by most-recently-updated unless a custom ordering scheme has been agreed upon & implemented (additional cost)

**data-staging**
- Pull outfits from Stylitics' staging API server instead of production.

**data-notab**
- When users click a product link in an outfit, they will be redirected to that product's URL. (Default is to open the link in a new tab)

**data-cols** (required)
- How many outfits will display per row.  This will be ignored on mobile devices (always 1)
 
**data-scroll**
- (Defaults to false) If set to "true", the widget will set the height to only display the number of rows specified by data-rows, and additional rows will be rendered but the user will have to scroll within the widget container to see them.  

**data-rows**
- Number of rows to display without scrolling.  Ignored unless data-scroll is "true"

**data-title**
- A title to display above the widget. Only useful if you wish to have a header/title above the widget that will be automatically hidden if the widget hides itself due to not having enough outfit results to display. Below are some options for basic styling of the title, but we generally recommend customizing these in your own CSS for full control.

**data-title-font**
- Font for the title.  Must exist on your page prior to rendering. Defaults to Arial.

**data-title-color**
- Color for the title text. Defaults to black.

**data-title-size**
- Font-size for the title text.  Defaults to 26px

**data-link-text**
- CTA text for product links.  Defaults to "Shop"

**data-link-color**
- Color for product link CTA text. Defaults to 

**data-btn-text**
- Text for the hover-state CTA button for revealing products in an outfit.  Defaults to "View Items".
 
**data-btn-color**
- Background color of the View Items button. Defaults to black with a hover state of rgba(255,20,147,1)

**data-hover**
- If true, the items will be revealed when the user hovers over the outfit, rather than showing the "View Items" button and revealing on click.

**data-show-item-prices**
- If true, will show item price next before the CTA (default "Shop") in the item detail view, for each item with a price.

**data-show-price**
- If true, and if all items in the outfit have a valid price field value, show a circular badge in the upper right of the outfit with the total outfit price.

**data-price-bubble-background**
- Background color of the outfit price badge/bubble.  Ignored unless data-show-price is true.
