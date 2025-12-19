# Getting Started with Rust: A Practical Guide for JavaScript Developers

If you've been writing JavaScript for a while and want to explore systems programming, Rust is a great choice. This guide walks through the key concepts you'll need to understand coming from a JS background.

## Why Rust?

JavaScript is fantastic for web development, but it wasn't designed for scenarios where you need:

- Direct memory control without a garbage collector
- Guaranteed thread safety at compile time
- Performance close to C/C++ without sacrificing safety

Rust fills this gap. It's strict, sometimes frustrating, but the compiler catches bugs that would take hours to debug in other languages.

## Setting Up Your Environment

First, install Rust using rustup:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

This installs `rustc` (the compiler), `cargo` (the package manager), and `rustup` itself. Verify the installation:

```bash
rustc --version
cargo --version
```

## Your First Rust Program

Create a new project:

```bash
cargo new hello_rust
cd hello_rust
```

Open `src/main.rs`:

```rust
fn main() {
    println!("Hello, Rust!");
}
```

Run it with `cargo run`. You'll see the output immediately.

## Variables and Mutability

Here's where things get interesting. In Rust, variables are immutable by default:

```rust
let x = 5;
x = 6; // Error! Cannot assign twice to immutable variable
```

You must explicitly opt into mutability:

```rust
let mut x = 5;
x = 6; // This works
```

Coming from JavaScript where everything is mutable, this feels restrictive at first. But it forces you to think about which values actually need to change.

## Ownership: The Big Concept

This is Rust's killer feature and its steepest learning curve. Every value has exactly one owner:

```rust
let s1 = String::from("hello");
let s2 = s1; // s1 is "moved" to s2
println!("{}", s1); // Error! s1 is no longer valid
```

In JavaScript, both `s1` and `s2` would point to the same string. In Rust, s1 is invalid after the move. This prevents entire categories of bugs: dangling pointers, double frees, data races.

To make a copy instead:

```rust
let s1 = String::from("hello");
let s2 = s1.clone();
println!("{} {}", s1, s2); // Both work now
```

## Borrowing References

You can "borrow" values without taking ownership:

```rust
fn calculate_length(s: &String) -> usize {
    s.len()
}

let s1 = String::from("hello");
let len = calculate_length(&s1);
println!("Length of '{}' is {}", s1, len); // s1 still valid
```

The `&` creates a reference. The function borrows the string temporarily, then gives it back. You can have:

- Multiple immutable references (`&T`)
- OR exactly one mutable reference (`&mut T`)

Never both at the same time. This prevents data races at compile time.

## Error Handling

No try/catch here. Rust uses `Result` for recoverable errors:

```rust
use std::fs::File;

fn main() {
    let file = File::open("config.txt");
    
    let file = match file {
        Ok(f) => f,
        Err(e) => panic!("Failed to open file: {:?}", e),
    };
}
```

Or use the `?` operator for cleaner code:

```rust
fn read_config() -> Result<String, std::io::Error> {
    let content = std::fs::read_to_string("config.txt")?;
    Ok(content)
}
```

The `?` propagates errors up the call stack. It's Rust's version of throwing exceptions, but explicit.

## Structs and Methods

Similar to JavaScript classes, but with important differences:

```rust
struct User {
    username: String,
    email: String,
    active: bool,
}

impl User {
    fn new(username: String, email: String) -> User {
        User {
            username,
            email,
            active: true,
        }
    }
    
    fn deactivate(&mut self) {
        self.active = false;
    }
}
```

The `impl` block contains methods. Note `&mut self` — this method needs to modify the struct.

## What's Next?

This covers the fundamentals. From here, I'd recommend:

1. Work through the Rustlings exercises — they're excellent for muscle memory
2. Read the official Rust Book (available free online)
3. Build something small: a CLI tool, a simple web server with Actix

The compiler will fight you at first. That's normal. Each error is teaching you something about memory safety that other languages let slip through silently.

Rust won't make you faster for small scripts. But for anything that needs reliability and performance, the investment pays off quickly.
