## Intro

Some of the locations of Ultimate Fields allow you to add additional columns to the listings of the types they are associated with.

- The [Post Type](https://github.com/imJignesh/ultimate-fields/wiki/Post-Type) location allows you to add columns to post listing screens.
- The [Taxonomy](https://github.com/imJignesh/ultimate-fields/wiki/Taxonomy) location allows you to add columns to taxonomy lists.
- The [User](https://github.com/imJignesh/ultimate-fields/wiki/User) location allows you to add additional columns to user lists.

Adding additional columns to those listings/tables can let users get a better and quicker overview without having to enter idividual editing screens. For example, if you create a new __Event__ post type, it would probably have "Event Start" and "Event End" fields associated with it. Since this is core information about the event, you might want to display it in the table.

![admin-columns-post-type](images/admin-columns-post-type.png)

## In the UI

go to the "Columns" tab of any of the supported locations and add the columns, which you would like to use. For each column you can select:

1. The field whose values should be displayed in the column.
2. A position: 
  - __append__ will add the column at the end of the table
  - __prepend__ will add the column in the absolute beginning of the table
  - __after title__ will display the column with high priority after the title, but will not move the title to the right.
3. If you want the column to be sortable or not.

## In PHP

You can use the `admin_columns` argument for the `$args` array or the `add_admin_columns` method of the location. Both of them expect a new `Ultimate_Fields\Admin_Column` instance.

To create a new column you can use the static `create` method:

```php
$column = Admin_Column::create( 'event_start' );
```

Then you can use the following methods to set it up:

```php
// Make the column sortable
$column->sortable();

// Set the position to `prepend`
$column->preprend();

// Set the position to `after_title`
$column->append_after_title();

// Use a custom callback to format the output of the column
$column->set_callback( 'my_formatting_function' );

function my_formatting_function( $value, $location, $item_id ) {
  // Do some formatting here
  
  return $value;
}
```

Each of the methods returns the column, so you can keep on using method chaining.

A complete example would look like this:

```php
$container->add_location( 'post_type', 'event', array(
	'admin_columns' => array(
		Admin_Column::create( 'event_start' )
			->append_after_title()
			->sortable(),
		Admin_Column::create( 'event_end' )
			->append_after_title()
			->sortable()
	)
));
```

or like this if you are manually creating the location:

```php
use Ultimate_Fields\Location;
use Ultimate_Fields\Admin_Column;

$location = new UF\Location\Post_Type( 'event' );

$location->add_admin_columns(array(
	Admin_Column::create( 'event_start' )
		->append_after_title()
		->sortable(),
	Admin_Column::create( 'event_end' )
		->append_after_title()
		->sortable()
));

$container->add_location( $location );
```

