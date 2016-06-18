_Table of Content_
* [File types](#File types)
 * [info.xml](#info.xaml)
 * [config.class](#config.xaml)
 * [properties.xml](#properties.xaml)
 * [style.xaml](#syyle.xaml)
 * [xamlRepresentation.xaml](#xamlRepresentation.xaml)



# File types
## info.xml
Base file of each AddIn. Contains Various information about this AddIn and links together the different other files.

A single `info.xml` file has to be located in EACH AddIn available! Regardless of what content it provides.
__Structure__

    <AddIn>
      <info>
        <!-- <name> Displayname of this AddIn -->
        <name>Documentation</name>
        <!-- <description> contains basic information about this AddIn -->
        <description>Theoretical AddIn in the Wiki</description>
        <!-- <author> should contain the authors comma separated-->
        <author>Author1, Author2, AuthorN</author>
        <!-- Format for <version>: MAJOR '.' MINOR '.' REVISION [ '-'  ADDITION ] -->
        <version>1.0.0</version>
        <!-- Format for <updateurl>: VERSION:PACKAGEURLASZIP -->
        <updateurl>http://example.com/update.info</updateurl>
      </info>
      <uielements>
        <!-- <element> represents a single ui-element, all child nodes are required if not stated different -->
        <element>
          <!-- <displayname> Displayname inside of eg. the ToolBox for this ui element -->
          <displayname>Display</displayname>
          <!-- <image> Image displayed next to this ui element in eg. the ToolBox -->
          <image>/Relative/Path/From/Addin/folder/root/img.png</image>
          <!-- <class> ConfigClass containing base informations of this ui element
               Should be copied 1:1 from ArmA 3 -->
          <class>/Relative/Path/From/Addin/folder/root/RscText.class</class>
          <!-- <xaml> Visual representation in XAML (WPF) -->
          <xaml>/Relative/Path/From/Addin/folder/root/RscText.xaml</xaml>
          <!-- <properties> XML File containing the different properties this ui element has -->
          <properties>/Relative/Path/From/Addin/folder/root/RscText.xml</properties>
        </element>
      </uielements>
      <styles/>
    </AddIn>

## config.class
Simple ConfigClass as you know it from ArmA already.
Config Class is not allowed to have a parent!

Example:

    class foobar
    {
        fooField = "string";
        fooField2 = 0;
    };
## properties.xml
Simple XML file defining the different properties available for this UI-Element

__Structure__
    <root>
      <groups>
        <!-- <group name="displayName"> representation of a single property group, name argument will be displayed as title -->
        <group name="Positioning">
          <properties>
            <!-- <property> representation of single property
                Each property also is required to have a so callen "type" node
                available type nodes:
                - <number/>
                    field path represents simple numeric value
                - <number conversion="CONVERSIONTYPE"/>
                    field path represents simple numeric value which should be converted when written out
                    available conversion types:
                        - ScreenX, converts to X position SQF string
                        - ScreenY, converts to Y position SQF string
                        - ScreenW, converts to W size SQF string
                        - ScreenH, converts to H size SQF string
                - <string/>
                    field represents simple string value
                - <array>
                      <type>NUMBER</type>
                      <count>4</count>
                  </array>
                    field represents an array.
                    type subnode can contain following values: NUMBER, STRING, BOOLEAN
                    count subnode should contain the expected ammount of elements.
                    
                - <listbox>
                    <items>
                      <item display="displayname" value="stringvalue"/>
                    </items>
                  </listbox>
                    field represents a string, allowed values are only those which are added to the items subnode.
                    the allowed items will be displayed in a combo box ui element
            -->
            <property>
              <!-- <field> path to the field this property represents -->
              <field>/x</field>
              <!-- <name> display name of this property in property group -->
              <name>Pos X</name>
            </property>
          </properties>
        </group>
      </groups>
    </root>
## style.xaml
Not yet functional --> ignore
## xamlRepresentation.xaml
Visual representation of this config class in [XAML (WPF)](https://msdn.microsoft.com/en-us/library/ms752059(v=vs.100).aspx)

__Important Note__
As this should visually represent the UI-Element, it is required to link together the config file with the xaml file
This is archived using bindings

using `xmlns:a="clr-namespace:ArmA_UI_Editor.Code.Markup;assembly=ArmA UI Editor"`
following bindings are available:
* {a:BindColor Path=/field/path}
 Can be used to bind given color value at config class path to XAML element
 
 _returns_: System.Windows.Media.Color
 
 _requires_: 4 numbers
* {a:BindValue Path=/field/path}
 Can be used to bind given value at config class path to XAML element
 
 _returns_: data of field (string, double, bool or List<SQF.ClassParser.Data>)
 
 _requires_: -/-
* {a:BindMultipliedValue Path=/field/path, MultiplyBy=1}
 Can be used to bind given value at config class path multiplied by "MultiplyBy" to XAML element
 
 _returns_: double
 
 _requires_: single number
* {a:BindImage Path=/Relative/Path/From/Addin/folder/root/img.png}
 Can be used to bind provided image to XAML element
 
 _returns_: System.Windows.Media.Imaging.BitmapImage
 
 _requires_: -/-
* {a:BindThickness Path=/field/path}
 Can be used to bind provided value at config class path to XAML element
 
 _returns_: System.Windows.Thickness
 
 _requires_: single number
__File Template__
    <Border
          xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
          xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
          xmlns:a="clr-namespace:ArmA_UI_Editor.Code.Markup;assembly=ArmA UI Editor"
          xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006" 
          xmlns:d="http://schemas.microsoft.com/expression/blend/2008">
    </Border>