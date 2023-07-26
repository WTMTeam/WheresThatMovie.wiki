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

[ZTM GitHub repo](https://github.com/tadaspetra/complete-flutter-course)
