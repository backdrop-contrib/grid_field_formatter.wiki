**Grid Field Formatter** provides a simple way to display multi-value fields for a node in a grid/table with a certain number of columns. Great for images, but works with most other fields too. A port of the Drupal project: [https://www.drupal.org/project/grid_field_formatter]

Setup is easy: Just choose which field types should be able to display in grids.
![grid field formatter (Backdrop CMS) ](https://www.drupal.org/files/project-images/201302252104GFF_back-end-config-v3.jpg)

## Exmples:

A pretty cool and simple setup or application of this module would be, for example, to build a simple image gallery, with thumbnails, opening in a lightbox and displayed in a grid/table layout with 5 columns: Add a Content Type Photo Album, for example, with a multi-value Image field. Make sure Grid Field Formatter is enabled for the Image field type. Then, configure the display formatter of the image field in the Photo Album to display in a lightbox (http://drupal.org/project/lightbox2), with its multi value thumbnails in a grid layout with 5 columns.

Another example would be to display in a table layout with 4 columns, 'Related Products" provided by a multi-value Product Reference or Entity Reference field. By enabling grid field formatter for these fields for the given view mode, the values (for example, products with an add to cart form) would display in a table/grid layout.

![Grid Field Formatter examples](https://www.drupal.org/files/project-images/20130224GFF_front-end-result-v2.jpg)

**Installation:**  Install as usual. No dependencies needed.

**Configuration:**

- After successful installation, browse to the "Grid Field Formatter" settings page (under Configuration > Content Authoring), and select the field types for which the Grid Field Formatter should be made available.

 -Then, browse to the "Manage Display" settings page, for an entity (Page content type, for example) with one of the field of the type that was enabled above. For example: the page content type: Home » Admin » Structure » types » manage » Page » Manage display

In the field formatter settings form, enable Grid Field Formatter and provide the number of columns (don't forget to save the form).

**Problems??** 
- Feel free to follow up in the issue queue for any contributions, bug reports, feature requests. Tests, feedback or comments in general are highly appreciated.

- Issues Bugs and Feature requests should be reported in the Issue Queue: https://github.com/backdrop-contrib/module_filter/issues.
