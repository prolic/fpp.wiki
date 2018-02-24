1)

First you need to install the File Watchers plugin, if you haven't already done so.

Click "File" -> "Settings" and search for "File Watchers".

Under the plugins section, you can add the checkmark next to "File Watchers" plugin. Don't forget to restart your IDE.

[[/img/phpstorm_1.png|alt=enable plugin]]

2)

Now we need to create fpp file types.

Click "File" -> "Settings" -> "Editor" -> "File Types"

Add a new file type, click at the "Recognized File Types" section on the "+ icon" in the upper right corner.

Put the name to "FPP" and description to "FPP files". Now add some keyword below:

```
=>
_
data
deriving
namespace
where
{
|
}
```

Then click on OK.

At the "Registered Patterns" section, click on the "+ icon" and add "*.fpp", then click OK.

[[/img/phpstorm_2.png|alt=add fpp file type]]
