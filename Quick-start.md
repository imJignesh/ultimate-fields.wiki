## Overview

Ultimate Fields allows you to add fields to the back-end of WordPress and display their values in the front-end.

Fields can be displayed in various locations in the admin by associating a group of fields with that location. Those groups of fields are called __containers__ in the plugin and documentation.

In this tutorial, we will create a new container container called "Post Data" and we will add the "Post Type" location to the container in order to show fields while editing posts. After that, we will add a field to the container and display its value in the front-end.

> #### Using the PHP API
> This article explains how to use the interface of Ultimate Fields in the admin to create fields.
> 
> If you prefer to define your fields with PHP, the same functionality is also available through the PHP API of the plugin. Please refer to the [Using the PHP API](https://github.com/imJignesh/ultimate-fields/wiki/Using-the-PHP-API) article to learn how to do it.

## Make sure Ultimate Fields is installed

First things first. None of the steps below will work if the plugin is not installed & activated.

If you have not installed Ultimate Fields yet, please make sure that you follow the instructions at [the Installation page](https://github.com/imJignesh/ultimate-fields/wiki/Installation) in order to do it. Ultimate Fields installs like any other plugin.

## Locate the section in the back-end

The [Administration Interface](https://github.com/imJignesh/ultimate-fields/wiki/Administration-interface) is the best way to familiarise yourself with the plugin, without having to reference the documentation in the process. To start, locate the "Ultimate Fields" section in the menu of the back-end of your website and click "Add New". You will be presented with a screen, looking like this:

![admin-interface](images/admin-interface.png)

All of the settings in the image are described in [Administration Interface](https://github.com/imJignesh/ultimate-fields/wiki/Administration-interface), but you should not worry about them right now.

## Choose a title

The title of the container, based on its locations, can be displayed in multiple places. Normally, those would include the title of the meta-box, like "Fields", "Locations" and "Container" above. Use an appropriate name, which describes the purpose of the fields which you intend to add to the container.

For this example, please enter "Post Data" in the field at the beginning of the page.

## Add a field

To create your first field, click the "+Add Field" button. This will present you with a popup, where you need to set the field up.

![new-field-editor](images/new-field-editor.png)

Let's create a simple text field, called "Post Subtitle". We would use the field later to display its value underneath the post title.

So, enter "Post Subtitle" in the "Label" field. Once you remove the focus from the field, the next one, "Name" will be auto-filled with `post_subtitle`. If you need to, you can change the field name, but for now let's leave it like that.

"Type" determines the field type and based on that, the rest of the settings in the editor can change. All other fields and settings are explained in the [Fields](https://github.com/imJignesh/ultimate-fields/wiki/Locations) chapter.

## Add a location

Locations are the thing that links a container with a particular location/data type.

For this tutorial you need the __Post Type__ location, because we want to add a new field to all posts and posts are a post type. Click the __Post Type__ button next to __Add location__. This will present you with a new box, looking like this:

![creating-post-type-location](images/creating-post-type-location.png)

There are various settings of the location, which you can adjust, but the only thing you need to do right now is to check the box next to __Posts__ in the __Post Types__ field.

Once you have done that, the last step is to click the "Save" button and you will have created your first container ready and working!

## Check if it is working

In the administration menu, click the __Add New__ sub-menu item in the __Posts__ menu to create a new post. Once you open the screen, you should be presented with a new box called __Post Data__, which contains a single field, called __Post Subtitle__.

If you see the field, it means that your job in the back-end is done.

## Using field values

We will not cover all functions and ways to display values in the front-end: this will be done in the [Functions and API](https://github.com/imJignesh/ultimate-fields/wiki/Functions-and-API) chapter. For now let's just display the value of the field we just created.

Assuming that you are using [Twenty Seventeen](https://wordpress.org/themes/twentyseventeen/), the current default theme for WordPress, please open `template-parts/post/content.php`. Around [line 35](https://themes.trac.wordpress.org/browser/twentyseventeen/1.3/template-parts/post/content.php#L35) you will see a call to `the_title()`. On the row after it, add the following code:

```php
<p class="subtitle">
    <?php the_value( 'post_subtitle' ) ?>
</p>
```

`the_value()` displays data based on the currently loaded post/page, so it will automatically determine it's ID and show the value that you have entered in the field. 

## Hooray

Great job! You just learned the basics of:

1. Creating a container
2. Creating a field
3. Adding a location to a container
4. Displaying data in the front-end

Ultimate Fields lets you do a lot more than this, but the basics always revolve around the same process.

__Next:__ We recommend that you continue learning Ultimate Fields by getting to know the [Administration Interface](https://github.com/imJignesh/ultimate-fields/wiki/Administration-interface).

