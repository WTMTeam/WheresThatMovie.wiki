# Flutter Core Concepts

## What is flutter?

Flutter is an open source framework built and maintained by Google. It compiles natively to multiple platforms such as iOS, Android, MacOS, Linux, and Windows.

## Widgets

In Flutter, everything is a widget. Many widgets build a widget tree where the RunApp function is the entry point.

There are two main types of widgets; stateless and stateful.

### Stateless Widgets

Stateless widgets do not hold any state. For example they could be static images or text.

### Stateful Widgets

Stateful widgets hold state. For example they could be an input field or a checkbox (two states, checked or not checked).

## State

State is data that can be updated, manipulated, and used by the application.

### Init State

Init state gets called when the widget is inserted into the widget tree. This means that before we see anything update on the screen, the code within init state runs.

```dart
@override
void initState() {
    super.initState();
}
```

### Dispose

Dispose runs when the widget is removed from the widget tree.

```dart
@override
void initState() {
    super.dispose();
}
```

## Build Context

Build Context is a way for the widget to know where in the widget tree it is located.

## Navigation

The pages/screens are pushed and popped off a stack.

```dart
Navigator.of(context).push(
    MaterialPageRoute(
        builder: (context) => const FirstPage()
    )
);

```

or

```dart
Navigator.push(
    context,
    MaterialPageRoute(builder: (context) => const SecondPage()));
```

it does not really matter which way it is done.

There is also pushNamed:

```dart
Navigator.pushNamed(context, "/second-page");

```

for this we need to add the routes in the main build function

```dart
routes: {
        "/": (context) => const MyHomePage(
              title: "Flutter Demo",
            ),
        "/first-page": (context) => const FirstPage(),
        "/second-page": (context) => const SecondPage(),
      },
```

## Passing Data Between Screens

When passing data between screens we need to declare the variables and initialize them in the screen they are passed to. These are simple ways to pass data between screens, but it does not scale well to an application with a lot of routes or a lot of data being passed throughout the application.

```dart
class FirstPage extends StatelessWidget {
  // Declare the variable "name"
  final String? name;
  // Initialize the variable "name"
  const FirstPage({super.key, this.name});
```

There are then different ways to pass the data to the screen depending on the navigation we have chosen.

```dart
Navigator.of(context).push(MaterialPageRoute(
    builder: (context) => const FirstPage(name: "Sam")));
                },
```

When using the named routes, instead of initializing the variables we use the build context to get the data.

```dart
Widget build(BuildContext context) {
    final name = ModalRoute.of(context)!.settings.arguments;
```

And send it like this

```dart
Navigator.pushNamed(context, "/second-page",
                      arguments: "Sam2");
```

Sending data back is done by putting it in the pop() method.

```dart
Navigator.of(context).pop("This is data from the second screen");
```

We need to asynchronously await this data.

```dart
onPressed: () async {
    final response = await Navigator.pushNamed(
        context, "/second-page",
        arguments: "Sam2");
    print(response);
},
```

[Widget Index](https://docs.flutter.dev/reference/widgets)

[ZTM GitHub repo](https://github.com/tadaspetra/complete-flutter-course)
