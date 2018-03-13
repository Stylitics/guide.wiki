# Intro

The Stylitics API supports http or https requests, and is CORS enabled.  Outfit results are cached, and the cache is refreshed hourly.  When editing outfits on the Stylitics outfitting platform, be aware that the changes will take up to an hour to be reflected in the API results.  Only published outfits will appear in API results.

# Endpoints

## GET /api/outfits

### Params

**username**

- The username give to you by Stylitics. This will scope the request to any accounts you have with Stylitics (for example, if you have more than one, like `yourcompany-men` and `yourcompany-women` you will just pass `yourcompany`

**total**

- The max number of outfit results to return.  You should set this even if making a request for a gallery-type implementation -- it can be arbitrarily high if you definitely want all published outfits matching your other request params

**item_number**

- Only return outfits containing the item identified in Stylitics by the parameter value.  In the Stylitics outfitting platform, this field is called `remote_id`.  It typically represent a colorway-level identifier for your product.  **Supports multiple values by passing a comma-separated list of identifiers**

**tags**

- A comma separated list of tags.  The outfit results will contain outfits matching **any** of the provided tags

**all_tags**

- A comma separated list of tags.  The outfit results will contain outfits matching **all** of the provided tags.  If both `tags` and `all_tags` are provided, the logic of `tags` is applied first, then `all_tags`.  If the two sets of tags are disjoint, no results will be returned.

**callback**

- If present, the API request will be considered a **JSONP** request and the response will be returned wrapped as a function call to the function provided as the value of this param.

**gender**

- Outfits returned will only be those containing items matching the specified gender. Eligible values are `male` and `female`, case sensitive. Not required for almost all use cases (one scenario would be if you have tags that are used for both mens' and womens' outfits, but generally your account & tagging plan will be set up to avoid this)

**region**

- Not applicable for most clients. This scopes the results to items from a specific region.  If you haven't discussed functionality around this with Stylitics, assume this field is not set for your items.

**Other params listed in the API Explorer are either used only by Stylitics' drop-in widget, or are deprecated.**

### Response data

 - Outfits
   - id - integer - the Stylitics outfit ID
   - tags - array of strings - any tags associated with this outfit
   - account_username - string - the Stylitics outfitting platform account the outfit belongs to (for example, if your client username is `yourcompany` and you use multiple accounts, this might be something like `yourcompany-women`
   - session_id - string - If using Stylitics' tracking, please set this value into a cookie named `styliticsWidgetSession` with an expiration of 96 hours (or whatever has been agreed to)
   - impression_id - string - can be ignored
   - image_url - string - default collage image url for the outfit.  It is the same as `lookbook_image_url`, 450x450
   - large_image_url - string - large collage image url.  Prefer this for mobile.
   - lookbook_image_url - string - 450x450 version of the collage image
   - items - array of items - see Items section below


## GET /api/outfits/:id

Get a single outfit by its Stylitics ID

## Redirects

See our Email Guide for using this part of the API