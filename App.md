# App
The app is dead simple, simply make one, run `run()` and your program will work!

Example:
```rust
fn main() -> Result<(), Box<dyn Error>> {
   App::new(100)?.run()
}
```
Warning, I highly recommend not running this example. Without an exit condition, your program is NOT exitable, even with Ctrl+C