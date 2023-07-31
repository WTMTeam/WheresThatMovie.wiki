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

[Widget Index](https://docs.flutter.dev/reference/widgets)

[ZTM GitHub repo](https://github.com/tadaspetra/complete-flutter-course)
