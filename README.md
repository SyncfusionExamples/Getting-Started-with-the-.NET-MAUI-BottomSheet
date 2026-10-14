# Getting Started with .NET MAUI BottomSheet (SfBottomSheet)

This section provides a quick overview for working with the SfBottomSheet for .NET MAUI. Walk through the entire process of creating a book library application where users can select a book and view its details in a Bottom Sheet.

## Creating an application using the .NET MAUI BottomSheet

1. Create a new .NET MAUI application in Visual Studio.
2. Syncfusion .NET MAUI components are available on [nuget.org](https://www.nuget.org/). To add SfBottomSheet to your project, open the NuGet package manager in Visual Studio, search for Syncfusion.Maui.BottomSheet, and install it.

## Register the handler

To use this control inside an application, you must register the handler for Syncfusion® core.

```C#

using Microsoft.Extensions.Logging;
using Syncfusion.Maui.Core.Hosting;

namespace BottomSheetGettingStarted
{
    public static class MauiProgram
    {
        public static MauiApp CreateMauiApp()
        {
            var builder = MauiApp.CreateBuilder();

            builder
                .UseMauiApp<App>()
                .ConfigureSyncfusionCore()
                .ConfigureFonts(fonts =>
                {
                    fonts.AddFont("OpenSans-Regular.ttf", "OpenSansRegular");
                    fonts.AddFont("OpenSans-Semibold.ttf", "OpenSansSemibold");
                });

#if DEBUG
            builder.Logging.AddDebug();
#endif

            return builder.Build();
        }
    }
}

```

## Add a basic BottomSheet

1. Import the control namespace `Syncfusion.Maui.BottomSheet`.
2. Initialize the `SfBottomSheet` control.

**XAML**
```
<ContentPage
    ...
    xmlns:bottomSheet="clr-namespace:Syncfusion.Maui.BottomSheet;assembly=Syncfusion.Maui.BottomSheet">

    <Grid>

        <Button Text="Show Bottom Sheet"
                Clicked="Button_Clicked"/>

        <bottomSheet:SfBottomSheet x:Name="bottomSheet">

            <bottomSheet:SfBottomSheet.BottomSheetContent>
                <VerticalStackLayout Padding="20">
                    <Label Text="Hello from Bottom Sheet!"
                           FontSize="20"
                           HorizontalOptions="Center"/>
                </VerticalStackLayout>
            </bottomSheet:SfBottomSheet.BottomSheetContent>

        </bottomSheet:SfBottomSheet>

    </Grid>

</ContentPage>
```

**C#**
```
using Syncfusion.Maui.BottomSheet;

namespace BottomSheetGettingStarted
{
    public partial class MainPage : ContentPage
    {
        public MainPage()
        {
            InitializeComponent();
        }

        private void Button_Clicked(object sender, EventArgs e)
        {
            bottomSheet.Show();
        }
    }
}

```

## Create a Book Library Application using .NET MAUI BottomSheet

The `SfBottomSheet` control can be used to display contextual information without navigating away from the current page. In this example, a list of books is displayed using a CollectionView. When a user selects a book, a Bottom Sheet appears and shows detailed information such as title, genre, publication year, description, and price.

**XAML**

```
<?xml version="1.0" encoding="utf-8" ?>
<ContentPage 
             ...
             xmlns:bottomSheet="clr-namespace:Syncfusion.Maui.BottomSheet;assembly=Syncfusion.Maui.BottomSheet">

    <Grid>

        <CollectionView ItemsSource="{Binding Books}"
                        SelectionMode="Single"
                        SelectionChanged="CollectionView_SelectionChanged">

            <CollectionView.ItemTemplate>
                <DataTemplate>

                    <VerticalStackLayout Padding="10">

                        <Label Text="{Binding Title}"
                               FontSize="20"
                               FontAttributes="Bold"/>

                        <Label Text="{Binding Description}"
                               FontSize="14"
                               TextColor="Gray"/>

                    </VerticalStackLayout>

                </DataTemplate>
            </CollectionView.ItemTemplate>

        </CollectionView>

        <bottomSheet:SfBottomSheet
            x:Name="bottomSheet"
            HalfExpandedRatio="0.35">

            <bottomSheet:SfBottomSheet.BottomSheetContent>

                <VerticalStackLayout
                    x:Name="bottomSheetContent"
                    Spacing="10"
                    Padding="20">

                    <Grid ColumnDefinitions="120,*">

                        <Label Text="Title:"
                               FontSize="18"
                               FontAttributes="Bold"/>

                        <Label Grid.Column="1"
                               Text="{Binding Title}"
                               FontSize="18"/>

                    </Grid>

                    <Grid ColumnDefinitions="120,*">

                        <Label Text="Genre:"
                               FontSize="18"
                               FontAttributes="Bold"/>

                        <Label Grid.Column="1"
                               Text="{Binding Genre}"
                               FontSize="18"/>

                    </Grid>

                    <Grid ColumnDefinitions="120,*">

                        <Label Text="Published:"
                               FontSize="18"
                               FontAttributes="Bold"/>

                        <Label Grid.Column="1"
                               Text="{Binding Published}"
                               FontSize="18"/>

                    </Grid>

                    <Grid ColumnDefinitions="120,*">

                        <Label Text="Description:"
                               FontSize="18"
                               FontAttributes="Bold"/>

                        <Label Grid.Column="1"
                               Text="{Binding Description}"
                               FontSize="18"/>

                    </Grid>

                    <Grid ColumnDefinitions="120,*">

                        <Label Text="Price:"
                               FontSize="18"
                               FontAttributes="Bold"/>

                        <Label Grid.Column="1"
                               FontSize="18">

                            <Label.FormattedText>
                                <FormattedString>
                                    <Span Text="$"
                                          FontAttributes="Bold"/>
                                    <Span Text="{Binding Price, StringFormat='{0:F2}'}"/>
                                </FormattedString>
                            </Label.FormattedText>

                        </Label>

                    </Grid>

                </VerticalStackLayout>

            </bottomSheet:SfBottomSheet.BottomSheetContent>

        </bottomSheet:SfBottomSheet>

    </Grid>

</ContentPage>

```

**C#**

```

using Syncfusion.Maui.BottomSheet;

namespace BottomSheetGettingStarted
{
    public partial class MainPage : ContentPage
    {
        public MainPage()
        {
            InitializeComponent();
        }

        private void CollectionView_SelectionChanged(object sender, SelectionChangedEventArgs e)
        {
            var selectedBook = e.CurrentSelection.FirstOrDefault();

            if (selectedBook != null)
            {
                bottomSheetContent.BindingContext = selectedBook;

                bottomSheet.State = BottomSheetState.HalfExpanded;
                bottomSheet.Show();
            }

            ((CollectionView)sender).SelectedItem = null;
        }
    }
    
    public class Book
    {
        public string? Title { get; set; }
        public string? Genre { get; set; }
        public string? Published { get; set; }
        public string? Description { get; set; }
        public decimal Price { get; set; }
    }

    public class BookViewModel
    {
        public ObservableCollection<Book>? Books { get; set; }
        public BookViewModel()
        {
            Books = new ObservableCollection<Book>
            {
                new Book
                {
                    Title = "Object-Oriented Programming in C#",
                    Genre = "Programming, Software Development",
                    Published = "July 2023",
                    Description = "Object-oriented programming is a programming paradigm based on the concept of objects",
                    Price = 49.99m
                },
                new Book
                {
                    Title = "C# Code Contracts",
                    Genre = "Programming",
                    Published = "March 2019",
                    Description = "Code Contracts provide a way to convey code assumptions",
                    Price = 39.99m
                },
                new Book
                {
                    Title = "Machine Learning Using C#",
                    Genre = "Programming, Software Engineering",
                    Published = "August 2008",
                    Description = "You will learn several different approaches to applying machine learning",
                    Price = 34.99m
                },
                new Book
                {
                    Title = "Neural Networks Using C#",
                    Genre = "Programming",
                    Published = "October 1999",
                    Description = "Neural networks are an exciting field of software development",
                    Price = 49.99m
                },
                new Book
                {
                    Title = "Visual Studio Code",
                    Genre = "Software Development",
                    Published = "November 2018",
                    Description = "It is a powerful tool for editing code and serves for end-to-end programming",
                    Price = 45.99m
                },
                new Book
                {
                    Title = "Android Programming",
                    Genre = "Algorithms, Computer Science",
                    Published = "July 2009",
                    Description = "It provides a useful overview of the Android application life cycle",
                    Price = 94.99m
                },
                new Book
                {
                    Title = "iOS Succinctly",
                    Genre = "Software Design",
                    Published = "October 1994",
                    Description = "It is for developers looking to step into frightening world of iPhone",
                    Price = 54.99m
                },
                new Book
                {
                    Title = "Visual Studio 2015",
                    Genre = "Programming, Software Design",
                    Published = "October 2004",
                    Description = "The new version of the widely-used integrated development environment",
                    Price = 44.99m
                },
                new Book
                {
                    Title = "Xamarin.Forms",
                    Genre = "Software Design, Software Engineering",
                    Published = "August 2003",
                    Description = "It creates mappings from its C# classes and controls directly",
                    Price = 49.99m
                },
                new Book
                {
                    Title = "Windows Store Apps",
                    Genre = "Programming, Web Development",
                    Published = "March 2023",
                    Description = "Windows Store apps present a radical shift in Windows development",
                    Price = 59.99m
                }
            };
        }
    }
}

```


