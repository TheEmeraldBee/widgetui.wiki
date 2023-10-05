# What Are They?
Widgets are any function that takes in at least the frame, and returns anything!

An example of a widget could be something as simple as
```rust
fn widget(frame: &mut WidgetFrame) -> WidgetResult {
   Ok(())
}
```
To something as complex as
```rust
fn widget(
   frame: &mut WidgetFrame, 
   a: RefMut<A>, 
   b: RefMut<B>, 
   c: RefMut<C>, 
   d: RefMut<D>
) -> WidgetResult {
   ...
}
```

They all do the same thing, take in states and modify what your program does in incremental steps!

# Why the RefMut?

Unfortunately, due to borrow checking, we have to use RefMut. It ensures the compiler that we will ensure that everything is ok, and the compiler agrees to check the rules at Runtime.

Luckily, it doesn't change how you will program! A `RefMut` behaves (For the most part) Exactly the same as `&mut`!

# How do they work?

I've written the widgets using a system very similar to how bevy's systems work. By using dependency injection, we can hand the function parameters to the widget as we call it, so the compiler is able to see the system as the same function, and can be easily generated at runtime.