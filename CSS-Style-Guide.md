All custom CSS has been written into this location: https://github.com/klpdotorg/tada-frontend/blob/develop/assets/css/custom.css

However, as far as possible, the application uses native Bootstrap / React-Bootstrap css definitions

# COLOURS
In keeping the colour palette close and similar to www.klp.org.in, this is a choice of native React colours Ref: https://facebook.github.io/react-native/docs/colors.html
You could refer to the colour by name for e.g: 

    .brand-orange {
      background-color: orange;
      color: white
    }

### Reds, Oranges and Pinks 
> coral (#ff7f50),
> orange (#ffa500),
> darkorange (#ff8c00),
> salmon (#fa8072),
> firebrick (#b22222),
> tomato (#ff6347),
> khaki (#f0e68c)

### Blues
> royalblue (#4169e1),
> steelblue (#4682b4),
> skyblue (#87ceeb),
> dodgerblue (#1e90ff),
> darkslateblue (#483d8b),
> darkcyan (#008b8b)

### Greens
> seagreen (#2e8b57),
> mediumseagreen (#3cb371),
> forestgreen (#228b22),
> darkgreen (#006400)

### Greys
> black (#000000),
> dimgray (#696969),
> darkgray (#a9a9a9),
> silver (#c0c0c0),
> lightgrey (#d3d3d3),
> white (#ffffff)

# TYPOGRAPHY
The application uses the Google font - Lato (https://github.com/klpdotorg/tada-frontend/tree/develop/assets/fonts/lato)

    body {
      font-family: Lato !important;
      padding-top: 50px;
    }

There are a few variations of the font-face as classes: italic, bold, uppercase, font-light

### Headings
Here's an example of a header:
![Headings](https://github.com/klpdotorg/tada_ui/blob/master/styleguide/headings.png)

Standard headers should be of this format:

```
   This defines the information band:
   <div className="alert alert-info">
     <i className="fa fa-info-circle fa-lg" aria-hidden="true">< i>
     You cannot delete this boundary until its children are deleted
   </div>
         
   This defines the heading:
   <div className="row">
      <div className="col-md-8">
        <h4 className="text-primary">Modify Details</h4>
      </div>
      <div className="col-md-4">
        <button className="btn btn-orange pull-right" title='Add Block' onClick={this.toggleBlockModal}>Add Block</button>
      </div>
    </div>

   These below are the spacers and the horizontal line:
    <div className="base-spacing-mid border-base"/>
    <div className="base-spaing-sm"/>

   Form can be defined further below
   <Formsy.Form...

```

Where users have insufficient or Limited permissions this format of alert is used:
![Insufficient Privileges](https://github.com/klpdotorg/tada_ui/blob/master/styleguide/insufficient.png)

```
    <div className="alert alert-danger">
      <i className="fa fa-lock fa-lg" aria-hidden="true"></i> 
      Insufficient Privileges. Only administrators can modify boundary details.
    </div>

    <div className="alert alert-warning">
      <i className="fa fa-exclamation-triangle fa-lg" aria-hidden="true"></i> 
      Limited permissions. You can add institutions but not modify the boundary.
    </div>
```

# ICONS

Both bootstrap glyphicons and font-awesome (http://fontawesome.io/) icons have been included in the project.
The preference though is for font awesome icons. Here's a typical icon definition:

    <i className="fa fa-lock fa-lg" aria-hidden="true"></i>
    <span className="fa fa-lock fa-lg" aria-hidden="true"></span>

Preferable size of the font is fa-lg which increases font size by 33%. This needs to be included as a class.
http://fontawesome.io/examples/

# NAVIGATION
The application has 4 main nav bars.

This is the top and is the default bootstrap nav bar - for Login and User Profile wrapped in #header:
![Top Nav Bar](https://github.com/klpdotorg/tada_ui/blob/master/styleguide/navbar1.png)

This is the secondary nav bar to switch contexts by tabbed switching wrapped in #navbar:
![Tabbed Nav Bar](https://github.com/klpdotorg/tada_ui/blob/master/styleguide/navbar2.png)

This is the third nav bar with management controls and user controls outside the main wrapper with no id:
![Management Controls](https://github.com/klpdotorg/tada_ui/blob/master/styleguide/navbar3.png)

This is the side nav bar which has the navigation tree wrapped in sidebar-wrapper with the tree-toggler: 
![Side Bar](https://github.com/klpdotorg/tada_ui/blob/master/styleguide/navbar4.png)

# BUTTONS
The buttons of bootstrap that are being used in the application are:
> .btn-primary and .btn-info

Custom defined buttons are:
> .btn-orange and .btn-green

In all pages related to the primary school tab - the "Create/Add/View Buttons" are Orange.
![Primary School](https://github.com/klpdotorg/tada_ui/blob/master/styleguide/Orange.png)

In all pages related to the preschool tab - the "Create/Add/View Buttons" are Green.
![Preschool](https://github.com/klpdotorg/tada_ui/blob/master/styleguide/Green.png)

All forms/ Action buttons in tables on modals or on the main content area have blue buttons of the class: btn-primary
![Forms](https://github.com/klpdotorg/tada_ui/blob/master/styleguide/Blue-Primary.png)

All forms/ Action buttons in Superuser/Administrator forms have light blue buttons of the class: btn-info
![Management Controls](https://github.com/klpdotorg/tada_ui/blob/master/styleguide/Blue-Info.png)

More on Bootstrap buttons here:
https://www.w3schools.com/bootstrap/bootstrap_buttons.asp

Buttons that need a spacers all around can use the class .all-padded-btn

    <button type="button" className="btn btn-primary navbar-btn all-padded-btn pull-left" onClick={this.goHome.bind(this)}  >
        <span className="glyphicon glyphicon-home" />
    </button>


Buttons that need a spacers only on the left in a form use the class .padded-btn

    <button type="submit" disabled={!this.state.canSubmit} className="btn btn-primary" onClick={this.onClickSaveBlock}>Save</button>
    <button type="submit" className="btn btn-primary padded-btn" disabled={hasClusters} onClick={() => {this.showConfirmation()}}>Delete</button>


Buttons that need tooltips will have to define the data-toggle="tooltip" title="Example Edit" on the button element:

    <button onClick={() => { props.openModifyStudent({...props}) }} className="btn btn-primary padded-btn" data-toggle="tooltip" title="Delete"><i className="fa fa-pencil-square-o"></i></button>
    <button onClick={() => { props.deleteStudent({...props}) }} className="btn btn-primary" data-toggle="tooltip" title="Edit"><i className="fa fa-trash-o"></i></button>
      </
            

# TABLES AND GRIDS

# FORM & DIALOG