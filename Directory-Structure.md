# Introduction
This shows the directory structure of this project and what each folder holds

# 1. Root is Root

# 1.1 Console
Holds files that should be run in the console. These logic scripts will not execute when initiated by an HTTP request.
## 1.1.1 Tasks
This contains files that should be run for the "task" functionalities.
# 1.2 node_modules
this contains the node modules
# 1.3 src
This contains the backend files
## 1.3.1 classes
Holds the class files with extension `.class.php`
## 1.3.2 database
contains the `schemal.sql` and the migration.php file responsible for creating the database.
## 1.3.3 includes
contains includes files with extension `.inc.php`
## 1.3.4 interfaces
Contains the interfaces with extension `.interface.php`
## 1.3.5 storage
Contains the uploaded files. It contains subfolders for grouping uploaded
### 1.3.5.1 profile_images
contains user profile images
## 1.3.6 task
contains the logic files for the task objects. for example, add, delete, etc.
## 1.3.7 traits
contains traits to be used by classes. They have the extension `.trait.php`.
## 1.3.8 unit
contains the logic files for the unit objects. for example, add, delete, edit, etc.
## 1.3.9 user
contains the logic files for the user objects.

# 1.4 vendor
contains composer files
# 1.5 views
contains the pages for the frontend
## 1.5.1 assets
All assets
## 1.5.2 components
components for front end such as header.php, nav.php, etc
## 1.5.3 CSS
contains the CSS files
## 1.5.4 js
Contains all js files. All files are put in folders of the objects for which they are to work on except for the general.js which as functions like requests, form data builder, etc.
