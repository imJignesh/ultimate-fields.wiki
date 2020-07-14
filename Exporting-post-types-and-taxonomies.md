## Intro

Post types and Taxonomies from Ultimate Post Types can be exported and imported back the same way as [Containers](docs/features/import-and-export).

![upt-import-export](images/upt-import-export.png)

Both of those types will appear as sections in the "Export" box of the "Import / Export" settings screens of the plugin. You may check the ones you need and export them both as JSON/PHP.

## Exporting as JSON

With JSON being a portable data format, post types and taxonomies exported in it can be imported back later. Use this option to transfer them between websites or back them up.

## Exporting as PHP

Just like containers, post types and taxonomies created with UPT can be exported as PHP: Select the post types and containers that you want to export, PHP as the export type and enter a text-domain if needed. It will be applied to all labels in the export.

Items, exported as PHP code, can not be imported back to the interface. However, the export will only use native WordPress functions for the registration of post types and taxonomies and Ultimate FIelds (not Ultimate Post Types) functions for the fields, which means that once you have created and exported a post type/taxonomy, you will not need to use Ultimate Post Types at all.

