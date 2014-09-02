These functions are already included in our functions.php file. When we create new CPTs, we need to add the new CPTs (their slug) in the post_type array to both functions. The functions below currently display, 'post' and 'story' post types.

<pre>// CPTs to be included in homepage
function my_get_posts( $query ) {

  if ( is_home() && $query->is_main_query() )
    $query->set( 'post_type', array( 'post', 'story' ) );

  return $query;
}
</pre>

***

<pre>
// CPTs to be included in category archive
 if( ( is_category() || is_tag() ) && empty( $query->query_vars['suppress_filters'] ) ) {
    $query->set( 'post_type', array(
     'post', 'story'
    ));
    return $query;
  }
}
</pre>