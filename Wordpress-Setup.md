# Add Product Rating to Shop Loop
Add new folder called "woocommerce" to the "hello-theme-child-master"-folder in *wp-content/themes/
Add new folder called "loop" to the "woocommerce"-folder
Add the following file to the "loop"-folder:
https://drive.google.com/file/d/16a4dlQ5EOVf-PWCqKSdOPPngtLrpAnuM/view?usp=sharing

# Woocommerce Subscriptions
Install WooCommerce Subscriptions
 
# If the Website is German:
 
Add the following two language files to the folder "plugins" in *wp-content/languages/plugins
https://drive.google.com/file/d/1GJ5p8SRXWRkTU_lA_8TM8AxzwMyJGjSw/view?usp=sharing
https://drive.google.com/file/d/1-l5g-ZpydPTc5wIrtx8GkAZe1p7emdY7/view?usp=sharing
 
# Woocommerce All Products for Subscription
Install WooCommerce Subscriptions
 
# If the Website is German:
 
Add the following two language files to the folder "plugins" in *wp-content/languages/plugins
https://drive.google.com/file/d/1y4zeRWH283neofml-QYKu9qRrSNlXwqT/view?usp=sharing
https://drive.google.com/file/d/1vwVsCWHS6gPeO-BL4I4_J5xPKeDhc2gE/view?usp=sharing
 
# Cookie Compliance
Create a new file called "footer.php" in 
Add the following code to it and change background-color of the button and name of the Website:
<?php
if ( ! defined( 'ABSPATH' ) ) {​​​​
    exit; // Exit if accessed directly.
}​​​​
 
if ( ! function_exists( 'elementor_theme_do_location' ) || ! elementor_theme_do_location( 'footer' ) ) {​​​​
    get_template_part( 'template-parts/footer' );
}​​​​
?>
 
<?php wp_footer(); ?>
<p id="cookie-notice">Diese Webseite verwendet Cookies, um Dir den bestmöglichen Service zu gewährleisten. Wenn Du auf der Seite weiter surfst, stimmst Du der <a href="/datenschutz/">Cookie-Nutzung</a> zu.<br><button onclick="acceptCookie();">Alles klar!</button></p>
<style>#cookie-notice{​​​​z-index: 1000 !important;color:#000000;background:#ffffff;padding:30px;position:fixed;bottom:10px;left:10px;width:100%;max-width:350px;box-shadow:0 10px 20px rgba(0,0,0,.2);border-radius:12px;margin:0px;visibility:hidden;z-index:1000000000!important;box-sizing:border-box}​​​​#cookie-notice button{​​​​line-height:15px!important;color:#ffffff;font-size:20px!important;background:#000000;border:0;margin-top:10px;width:100%;cursor:pointer;}​​​​@media only screen and (max-width:600px){​​​​#cookie-notice{​​​​max-width:100%;bottom:0;left:0;border-radius:0}​​​​}​​​​</style>
<script>function acceptCookie(){​​​​document.cookie="cookieaccepted=1; expires=Thu, 18 Dec 2030 12:00:00 UTC; path=/",document.getElementById("cookie-notice").style.visibility="hidden"}​​​​document.cookie.indexOf("cookieaccepted")<0&&(document.getElementById("cookie-notice").style.visibility="visible");</script>
</body>
</html>

# Google My Business Review Link
https://embedsocial.com/blog/google-review-link/
https://search.google.com/local/writereview?placeid=

# Domain Redirect Siteground
The instructions are written with the following example:

benevablack.com is here the domain to redirect

benevablack.ch is the main domain

 

1. Remove benevablack.com as parked domain
2. Add benevablack.com as a new website
3. Go into the File Manager of benevablack.com and if there is not .htaccess file - create one
4. Open the .htaccess file and paste this inside:

RewriteEngine on
RewriteCond %{​​​HTTP_HOST}​​​​​​​​​​ ^benevablack\.com$ [OR]
RewriteCond %{​​​​​​​​​​​​​​​​​HTTP_HOST}​​​​​​​​​​​​​​​​​​​​​​​​ ^www\.benevablack\.com$
RewriteCond %{​​​​​​​​​​​​​​​​​​​​​​​​REQUEST_URI}​​​​​​​​​​​​​​​​​​​​​​​​ !^/[0-9]+\..+\.cpaneldcv$
RewriteCond %{​​​​​​​​​​​​​​​​​​​​​​​​REQUEST_URI}​​​​​​​​​​​​​​​​​​​​​​​​ !^/\.well-known/pki-validation/[A-F0-9]{​​​​​​​​​​​​​​​​​​​​​​​​32}​​​​​​​​​​​​​​​​​​​​​​​​\.txt(?:\ Comodo\ DCV)?$
RewriteRule ^(.*)$ "https\:\/\/benevablack\.ch\/$1" [R=301,L]

 

# Alternative:

RewriteEngine on
RewriteCond %{​​​​​​​​​​​HTTP_HOST}​​​​​​​​​​​ ^evax-biotech.com [NC,OR]
RewriteCond %{​​​​​​​​​​​HTTP_HOST}​​​​​​​​​​​ ^www.evax-biotech.com [NC]
RewriteRule ^(.*)$ https://evax.ch/$1​​​​​​​ [L,R=301,NC]


