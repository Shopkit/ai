# Theme Editor objects

Shapes confirmed against the live server. `theme_get` shows the objects that already have items; an object that is still empty is not listed there, so build it from the shapes below.

Ids come from the store: images from `media_get` (the media id), categories from `category_get`, pages from `page_get`, brands from `brand_get`, products from `product_search_get`. A new image (a logo, a banner) first goes to the store's media: `media_post` with a public link to it, then `media_get` filtered by the `hash` it answered, until the file shows with an id.

## Navigation

`navigation: {"primary": [...], "secondary": [...]}`. `primary` is the main menu, `secondary` the footer menu. Where each one shows depends on the theme (some themes build the header from the categories and show `primary` in the footer): before publishing a new link, tell the user that its place depends on the theme, and after publishing say where it appears. Only the locations sent are replaced. Menus are flat (no submenus). Each item:

`{"text": "Canecas", "type": "menu_category", "item": 563893, "target_blank": false}`

| `type` | `item` |
| --- | --- |
| `menu_page` | a page id, or one of `home`, `about`, `blog`, `catalog`, `categories`, `brands`, `sales`, `new`, `contact` |
| `menu_category`, `menu_brand`, `menu_product`, `menu_tag` | the record's id |
| `menu_url` | a URL |

## Slideshow

`gallery`: up to 6 items `{"image": <media id>, "title": "", "description": "", "button": "", "link": "/category/canecas", "target_blank": false}`. Also set the option `gallery_type` to `images`. `mobile_gallery` has the same shape for small screens. A slide read with `theme_get` also carries media keys (`square`, `thumb`, `is_video` and others): when keeping an existing slide, send it back with all of them; build only new slides from the shape above.

## Homepage blocks

`homepage_blocks`: a list of items `{"title": "", "description": "", "icon": "icon-1.svg"}` with icons `icon-1.svg` to `icon-12.svg`. A theme shows at most three blocks.

## Popups

`popups`: up to 5, each on one page (`location`). A popup needs `content` or `image_image` (a media id). A newsletter popup also needs `interaction: "newsletter"`, `interaction_newsletter_button_text` and `interaction_newsletter_input_placeholder`; it only collects subscribers when the store has the Newsletter app.

## When a key is refused

The server names the key it does not accept and the ones it expects: correct the item from that message rather than guessing.
