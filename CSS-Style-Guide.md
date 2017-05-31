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

Where users have insufficient permissions this format of alert is used:
![Insufficient Privileges](https://github.com/klpdotorg/tada_ui/blob/master/styleguide/insufficient.png)

```
    <div className="alert alert-danger">
      <i className="fa fa-lock fa-lg" aria-hidden="true"></i> 
      Insufficient Privileges. Only administrators can modify boundary details.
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

# BUTTONS

# TABLES AND GRIDS

# FORM & DIALOG