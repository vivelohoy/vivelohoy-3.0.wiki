## Create directory and styles.css
 - Create  a directory called "login" in the theme directory
 - Create login-styles.css and save in "login" folder
 - Add logo.png  to "login" folder

## Function to call login-styles.css
```
function custom_login() {
wp_enqueue_style( 'custom-login', get_stylesheet_directory_uri().'/login/login-styles.css');
}
add_action( 'login_enqueue_scripts', 'custom_login' );
```

## Styles
 - adds the logo and the Hoy red hex color to the login form
```
body.login {
background: #fff;
}

.login h1 a {
background-image: url('../login/logo.png');
background-size: 300px;
width: 300px;
}

.login form {
margin-left:auto;
margin-right:auto;
padding:30px;
border: 1px solid rgba(0,0,0,.2);
background-clip: padding-box;
overflow: hidden;
}

.login label {
color: #333;
line-height: 26px;
}

.login .button-primary {
width: 120px;
float:right;
background-color:#ee3527 !important;
background: -webkit-gradient(linear, left top, left bottom, from(#ee3527), to(#ee3527));
background: -webkit-linear-gradient(top, #ee3527, #ee3527);
background: -moz-linear-gradient(top, #ee3527, #ee3527);
background: -ms-linear-gradient(top, #ee3527, #ee3527);
background: -o-linear-gradient(top, #ee3527, #ee3527);
background-image: -ms-linear-gradient(top, #ee3527 0%, #ee3527 100%);
text-shadow: #333333 0 1px 0;
color: #fff;
}
.login .button-primary:hover {
background-color:#ee3527 !important;
background: -webkit-gradient(linear, left top, left bottom, from(#ee3527), to(#ee3527));
background: -webkit-linear-gradient(top, #ee3527, #ee3527);
background: -moz-linear-gradient(top, #ee3527, #ee3527);
background: -ms-linear-gradient(top, #ee3527, #ee3527);
background: -o-linear-gradient(top, #ee3527, #ee3527);
background-image: -ms-linear-gradient(top, #ee3527 0%, #ee3527 100%);
text-shadow: #333333 0 -1px 0;
color: #fff;
}

.login .button-primary:active {
background-color:#ee3527 !important;
background: -webkit-gradient(linear, left top, left bottom, from(#ee3527), to(#ee3527));
background: -webkit-linear-gradient(top, #ee3527, #ee3527);
background: -moz-linear-gradient(top, #ee3527, #ee3527);
background: -ms-linear-gradient(top, #ee3527, #ee3527);
background: -o-linear-gradient(top, #ee3527, #ee3527);
background-image: -ms-linear-gradient(top, #ee3527 0%, #ee3527 100%);
text-shadow: #333333 0 -1px 0;
color: #fff;
}
.wp-core-ui .button-primary {
border: none;
}	
```

## Function to replace the Wordpress.com link to the logo

```
function my_login_logo_url() {
return get_bloginfo( 'url' );
}
add_filter( 'login_headerurl', 'my_login_logo_url' );

function my_login_logo_url_title() {
return 'Vivelo Hoy';
}
add_filter( 'login_headertitle', 'my_login_logo_url_title' );
```

## Function to redirect users to referring page instead of dashboard
```
if ( (isset($_GET['action']) && $_GET['action'] != 'logout') || (isset($_POST['login_location']) && !empty($_POST['login_location'])) ) {
        add_filter('login_redirect', 'my_login_redirect', 10, 3);
        function my_login_redirect() {
                $location = $_SERVER['HTTP_REFERER'];
                wp_safe_redirect($location);
                exit();
        }
}
```

## Adding new fields in Registration window
 - Here we ask for the user's first name
```
// output the form field
add_action('register_form', 'ad_register_fields');
function ad_register_fields() {
?>
    <p>
        <label for="firstname"><?php _e('First Name') ?><br />
        <input type="firstname" name="firstname" id="firstname" class="input" value="<?php echo esc_attr($_POST['firstname']); ?>" size="25" tabindex="20" />
        </label>
    </p>
<?php
}

// save new first name
add_filter('pre_user_first_name', 'ad_user_firstname');
function ad_user_firstname($firstname) {
    if (isset($_POST['firstname'])) {
        $firstname = $_POST['firstname'];
    }
    return $firstname;
}
```