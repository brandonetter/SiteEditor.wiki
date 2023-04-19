# 1. Projects
## Create

`As a logged in user, I would like to create new Projects`
* Click the + symbol next to the list of projects, or the "Create new project" button at the bottom of the list
* Enter the name of the new project inside of the resulting modal
* Select the default template from a small list of templates
* click the 'Create Project Button'
* Be taken to the new project

## Read

`As a logged in user, I should be able to view a display of my existing projects`
* Click the home button on the header
* List of projects is displayed in the project pane

## Update

`As a logged in user, I should be able to select and edit my existing projects`
* When viewing the list of projects, click the ellipses button and select 'Edit Project Name'
* Enter the new name in the resulting modal
* Press "Save"
* Name is updated

## Delete
* When viewing the list of projects, click the ellipses button and select 'Delete Project'
* Press confirm in the resulting confirmation modal
`As a logged in user, I should be able to delete one of my projects`
* When viewing the list of projects, click the ellipses button and select 'Delete Project'
* Press confirm in the resulting confirmation modal
* Project is deleted

# 2. Templates 
## Create

`As a logged in user, I should be able to create a new template`
* Click the + symbol next to the list of templates, or the "Create new template" button at the bottom of the list
* Enter the name of the new template inside of the resulting modal
* click the 'Create Template Button'
* Be taken to the template editor to save your new template

## Read

`As a logged in user, I should be able to view my templates and view public templates`
* Click the home button on the header
* List of templates is displayed in the template pane

## Update

`As a logged in user, I should be able to edit my existing templates`
* When viewing the list of unpublished templates, click the ellipses button and select 'Edit Template Name'
* Enter the new name in the resulting modal
* Press "Save"
* Name is updated

## Delete

`As a logged in user, I should be able to delete my unpublished templates`
* When viewing the list of unpublished templates, click the ellipses button and select 'Delete Template'
* Press confirm in the resulting confirmation modal
* Press confirm in the resulting confirmation modal
* Template is deleted

# 3. Files
## Create

`As a logged in user, I should be able to create new files in a project`
* When in a project, press the + button in the file list pane
* A text input will become active, allowing the user to type the file name
* pressing Enter will create the file
* file list updates to reflect added file

## Read

`As a logged in user, I should be able to view the list of files in a project`
* When viewing a project, the list of files should be displayed in the file pane

## Update

`As a logged in user, I should be able to move and rename files in a project`
* When viewing a project, clicking a file should load the file into the editor
* the file's name should be clearly editable on top of the new updated pane
* clicking save or pressing enter after updating the name should change the file name
* file list should update to show updated file name


## Delete

`As a logged in user, I should be able to delete files in a project`
* Hovering over a file should show a dim x symbol next to the file name
* clicking the x should bring up a confirmation modal.
* clicking confirm inside the modal should delete the file from the project

# 4. Page Content
## Create

`As a logged in user, I should be able to create content in a file`
* When a file is selected inside the project, a WYSISYG editor should allow the user to add content into the file
* CTRL+S or the save button on the toolbar (?) should save the content into the file

## Read

`As a logged in user, I should be able to view the HTML content created in a file`
* The WYSIWYG editor should be inside a pane with two tabs, the second tab should be HTML content
* I should be able to click the tab and see the exported HTML content displayed


## Update

`As a logged in user, I should be able to edit the content of a file`
* Continuing to edit the file should update the file once the save button (?) is pressed


## Delete

`As a logged in user, I should be able to delete the content of a file`
* Deleting content from the editor and pressing save should remove the content immediately without confirmation
