# Rust interview questions

Questions for senior Rust developers working on production services, tooling or performance-critical modules.

## Questions

1. Walk me through a lifetime or borrow checker error you could not fix at first. What was the real design problem behind it?
2. When would you choose Arc with Mutex over message passing, and when would you avoid both?
3. How do you find out that a tokio task is blocking the runtime, and what do you change?
4. Show me how you structure errors in a library crate compared with a binary crate.
5. Describe the last unsafe block you wrote or reviewed. What invariant did it rely on, and how was it tested?
6. How do you profile a slow Rust service, and which result surprised you most?
7. What would you check before adding a new crate dependency to a production service?

## Red flags

- Uses clone(), unwrap() or Rc with RefCell everywhere to make the compiler stop complaining, and cannot explain the cost.
- Treats unsafe as a performance shortcut rather than a contract that needs documentation and tests.
- Only tutorial or toy projects, with no code that has run in production or been maintained by others.
- Cannot discuss async cancellation, back-pressure or what happens when a future is dropped.
- Pulls in large dependencies for small problems and has never looked at compile times or binary size.
- Strong opinions about rewriting everything in Rust, with no view on where another language is the better tool.

## Read more

- Full guide: [How to Hire Dedicated Rust Developers](https://newwavedevs.com/blog/how-to-hire-dedicated-rust-developers/)
- Looking for a dedicated Rust engineer? [Hire Rust developers with New Wave Devs](https://newwavedevs.com/hire-rust-developers/)

[Back to all stacks](README.md)
