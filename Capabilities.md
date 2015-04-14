
## Adding a category

Adding a new activities category is possible from the GUI. Adding categories is also defining what are the headers/properties that elements of this category should provide. the GUI shoes two fields, the name of the category and headers/properties definition which should be a string  containing the headers separated by a semicolon.

## To add new element

**URL**     : baseURL + '/element/{categoryName}/insert'   
**Method** : POST    
**URL Parameters :**     
categoryName : name of the category to which the element has to be added.    
**POST Parameters :**    
id           : not considered in this case    
Category header 1 : the value of the category's header/property 'Category header 1'    
Category header 2 : ..     
....    
Category header 50 : ..    