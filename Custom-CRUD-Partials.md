As of Koi 2.3.0 you can customise the admin CRUD views with dynamic custom partials. 

These partials can be used in your project by placing them in:  
`/app/views/admin/<model plural>/<partial name>.html.erb`  

eg:  
`/app/views/admin/news_items/_index_title_actions.html.erb`  

### Index / List view

| Partial Name | Locals | Description |
| --- | --- | --- |
| _index_below_title | collection | Splits the index view in to two columns and introduces a sidebar. This sidebar only appears in the "main" tab |
| _index_below_title | collection | Directly below the page title and above the tabs (if present) | 
| _index_title_actions | collection | To the right of the page title | 
| _index_above_list | collection | Directly below the tabs, above the search (if present) | 
| _index_custom_actions | collection | Before the action buttons at the top right of the list table | 
| _index_fields_custom_actions | collection, object | In with the list item actions, object is the record so you can build links related to the record. *Object* is only available since Koi 2.3.5 |
| _index_below_list | collection | Bottom of the page, below the list |

### Edit / Form view

| Partial Name | Locals | Description |
| --- | --- | --- |
| _form_sidebar | collection, resource | Splits the index view in to two columns and introduces a sidebar. This sidebar only appears in the "main" tab |
| _form_below_title | collection, resource | Directly below the page title and above the tabs (if present) |
| _form_title_actions | collection, resource | To the right of the page title |
| _form_above | collection, resource | Directly below the tabs (if present) above the form |
| _form_custom_buttons | resource | Used to add custom buttons to the form page, appears between the edit and delete buttons |
| _form_below | collection, resource | Bottom of the page, beneath the action buttons |

### Show view 

| Partial Name | Locals | Description |
| --- | --- | --- |
| _show_sidebar | collection, resource | Splits the index view in to two columns and introduces a sidebar. This sidebar only appears in the "main" tab |
| _show_below_title | collection, resource | Directly below the page title and above the tabs (if present) |
| _show_title_actions | collection, resource | To the right of the page title |
| _show_above | collection, resource | Top of the page above action buttons |
| _show_custom_actions | collection, resource | Used to add custom buttons to the form page, appears between the delete and back buttons |
| _show_below | collection, resource | Bottom of the page below action buttons |