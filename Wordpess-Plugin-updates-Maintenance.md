# Updating WP/WC Plugins

 
# TEST
0. Create a new testing or make sure it has the same stack and updates
1. Read what the update is about and think about critical things which could be affected, take some notes to remind later
2. Update
2. Check Website Layout
3. Test critical functions (Adding products to cart, do checkout process, check language page (1 enough))
 
# PROD
1. Do a Backup of the live website
2. Update
3. Check Website Layout
4. Test critical functions

# Website Issues after Updates
Clear Cache
Elementor > Tools > Regenerate Files
Clear Cache
Deactivate WP Rocket and check if that solves the problem
If so -> Deactivate only CDN and see if that solves the problem
If that didnt help -> Uncheck all fields in WP Rocket > File Optimization
Deactivate the plugin which you updated and check if that solves the problem
Deactivate all plugins and activate them one by one and see which one is causing the problem

# Useful Links
https://elementor.com/help/changes-dont-appear-online/

