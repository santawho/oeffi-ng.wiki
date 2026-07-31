A properties file may be loaded into the app to override pre-defined resource values,
such as strings, numbers, booleans and colors.

# Steps

- Prepare a text file where you define the names and values to be overridden.
- You may want to edit the file on a desktop computer.
  If you do so, transfer the file to your mobile device, for example into the download folder.
- Go to the Öffi NG app and open Settings - Customization .
- Select _Load customization from file_.
- Choose the file you have prepared and uploaded to the mobile device.
- The app loads the file and restarts the app.

# File format

The file must be a valid Java properties file. That is:
- each line defines a name and the associated value if it is formatted like `name = value` .
- lines starting with '#' are treated as comments and are ignored.

Each _name_ must be the name of a resource value defined by the app's source code.

The _value_ associated with a name must be formatted according to the respective resource type,
e.g. if the name defined a color in the app's resources, then the value must be formatted like `#804ac9`
