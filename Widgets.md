# What Are They?
Widgets are any function that takes in anything, and returns a widget result: an `Ok(())` or an Error.

An example of a widget could be something as simple as
```rust
fn widget(mut frame: ResMut<WidgetFrame>) -> WidgetResult {
   // Do Something With frame
   Ok(())
}
```
To something as complex as
```rust
fn widget(
   a: ResMut<A>, 
   b: ResMut<B>, 
   c: Res<C>, 
   d: Res<D>
) -> WidgetResult {
   ...
}
```

They all do the same thing, take in states and modify what your program does in incremental steps!

# Why Res and ResMut?

These are how you recieve the states from the app! A `Res` is an immutable reference to a Resource, and `RefMut` is a mutable reference to a resource!

# How do they work?

I've written the widgets using a system very similar to how bevy's systems work. By using dependency injection, we can hand the function parameters to the widget as we call it, so the compiler is able to see the system as the same function, and can be easily generated at runtime.