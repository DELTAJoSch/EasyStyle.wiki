# How to Use
After [Installing](Install) the Framework by following the documentation provided, we will now guide you through the creation of a simplistic app using EasyStyle.

Note: This goal of this tutorial is to be as easy to understand as possible - no MVVM, no DependencyProperties, etc. - To see the available bindings, go to the page of the corresponding Control!

After creating a .NET Core WPF APP please open the designer of the main window:
![Designer](images/designer.png)

The first step in using this framework is always the same: Each Window needs to use the [EasyStyle.WindowBase](WindowBase). Please add the following reference in the XAML editor:
```xml
xmlns:easystyle="clr-namespace:EasyStyle;assembly=EasyStyle"
```
Now you can change the type from "Window" to the following:
```xml
<easystyle:WindowBase
```
The XAML Parser / Compiler will complain about this change - this is normal, to fix this problem you need to change the following:
In the CodeBehind file of the window, change the following line
~~~C#
public partial class MainWindow : Window
~~~
to this:
~~~C#
public partial class MainWindow : WindowBase
~~~
and add the following using-directive:
~~~C#
using EasyStyle;
~~~

If you compiled this code and executed it, you will see the following window:
![Empty Window](images/empty_window.png)
As you can see, this window is completely empty. This is the main purpose of the WindowBase calss - to provide a completely empty window without any design elements - no dragging, no resiszing, nothing. To get these feature back, we will need to implement a [HeaderControl control element](HeaderControl).

To do this, we add the following to our grid:
~~~xml
        <Grid.RowDefinitions>
            <RowDefinition Height="35"/>
            <RowDefinition Height="500*"/>
        </Grid.RowDefinitions>
        <easystyle:HeaderControl TitleText="My first App!"/>
~~~
If you start the program now, it will look like this:
![My first app](images/my_first_app.png)
As you can see, we have now replaced our standard window controls with custom ones - and everything, including dragging the window works!

Now let's add a bit of functionality to our app:
Add a button and a new onclick-handler:
~~~xml
<Button x:Name="MessageButton" Click="MessageButton_Click" Grid.Row="1"/>
~~~
After you have added this button, we are now oing to add the following bit of code inside the EventHandler:
~~~C#
MessageBox.Show("My first message!");
~~~
If you compile this code and click the button, you should see the following:
![First message](images/my_first_message.png)

Sadly, this is looking very ugly. How about we do something about that - we are now going to add the style and color form the EasyStyle framework by adding the following XAML *before* the Grid:
~~~xml
    <easystyle:WindowBase.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
                <ResourceDictionary Source="pack://application:,,,/easystyle;component/Colors.xaml"/>
                <ResourceDictionary Source="pack://application:,,,/easystyle;component/ControlStyle.xaml"/>
            </ResourceDictionary.MergedDictionaries>
        </ResourceDictionary>
    </easystyle:WindowBase.Resources>
~~~
This will add a reference to the needed resource dictionaries: [Colors](Colors) and [Style](Styles).

We will now proceed to add the following TextBlock to our grid:
~~~xml
<TextBlock Text="Click me!" Grid.Row="1" Foreground="{StaticResource GrayDarkestBrush}" TextAlignment="Center" VerticalAlignment="Center" FontSize="50"/>
~~~
Normally you would just add the text / label of the button into the buttons content. Due to the nature of the ContentTemplate used to style the button, this is no longer possible - just add the label *behind* the button and it will look good.

Note: This behaviour is to be fixed - eventually.

This UI still looks a bit plain.
![Plain UI](images/plain_ui.png)
We will no proceed to style this UI - I've decided to go with a dark theme in this case.

My first change to the code will be to switch the HeaderControl into dark mode:
~~~xml
<easystyle:HeaderControl TitleText="My first App!" DarkMode="True"/>
~~~
My next change is to change the background color of the grid:
~~~xml
<Grid Background="{StaticResource GrayDarkestBrush}">
~~~
The text disappeared! To fix this issue, let's give the text a nice, bright foreground:
~~~xml
<TextBlock Text="Click me!" Grid.Row="1" Foreground="{StaticResource GrayLightestBrush}" TextAlignment="Center" VerticalAlignment="Center" FontSize="50"/>
~~~
The last step of this UI is to make a slight alteration to the design of the button: The color of the hover effect can be changed by changing the buttons background:
~~~xml
<Button x:Name="MessageButton" Click="MessageButton_Click" Grid.Row="1" Background="{StaticResource BlueLightLightBrush}"/>
~~~

If you compile this, it should look like this:
![UI no hover](images/ui_no_hover.png)

If you hover over the button, the button should turn slightly opaque-blue:
![UI hover](images/ui_hover.png)

Now that you know how to get started, feel free to explore other possible designs!