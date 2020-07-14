## Intro

You can create a new taxonomy by navigating to __Ultimate Fields__ &raquo; __Taxonomies__ in the admin and clicking the "Add Taxonomy" button.

![upt-taxonomy](images/upt-taxonomy.png)

Below you can find an overview of the fields on the page.

## Slug & Labels

__Slug__ is the slug that the taxonomy will be registered with. Later, it will be used for querying the terms of the taxonomy, as well as the default URL rewrite rules.

__Post Types__ allows you to select which post types to associate the taxonomy with. You must select at least one.

__Plural name__ and __Singular name__ will be used to generate the labels for the taxonomy by replacing them in all needed strings. You may choose to __Fine-tune labels__ if you would like to enter specialized strings for any of them.

## General Settings

This section allows you to toggle flags & settings for the taxonomy. Please read the [Function Reference/register_taxonomy](https://codex.wordpress.org/Function_Reference/register_taxonomy) article at the Codex to read about those settings.

## URLs

If you choose to __Enable URL rewrites__ for the new taxonomy, you an adjust what slug should be used for it and whether the blog front should be used or not.

## Fields

The __Fields__ tab allows you to quickly add fields to the newly created taxonomy.

Consider this a shortcut method: You may still create a new container and manually assign it to the new taxonomy, but the "Fields" tab requires less steps to do so. The downside of using it is that the fields, which you create, will be shown without the ability to select any location rules for them.

