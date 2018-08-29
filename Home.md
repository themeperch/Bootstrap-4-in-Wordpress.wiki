Use this code to display **formatted output of a list of pages**.
```
<?php
wp_link_pages( array(					
	'nextpagelink'     => __( 'Next', 'text-domain'),
	'previouspagelink' => __( 'Previous', 'text-domain' ),
	'pagelink'         => '%',
	'echo'             => 1
) );
?>
```