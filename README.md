I work on front-end, back-end and the standard libraries of programming languages, and
care about using each technology well: knowing what its latest release changed, and
what it now does better than before.
On the back end I write Go, C++ and Java at work, and TypeScript on Node.js for Know Your Language.

## Personal projects

**[Know Your Language](https://knowyourlanguage.com)**: AI agents often write a call
the way they learned it in training, which may be an older way, one deprecated since,
or one that doesn't exist. It helps your agent, and you, write and review code that's
right for the language release your project uses, or for the latest one. The site
covers ten languages: Go, Rust, C, C++, Java, C#, JavaScript, TypeScript, Python and
Ruby.

- 🤖 **For agents**: an MCP server, an HTTP API and an `llms.txt`. Before your agent
  writes or reviews a call, it checks how your language release writes it instead
  of recalling it from training. Free, read-only, with no key or account.
- 👀 **For you**: over 600 pages comparing how the ten languages carry out the same
  operation or concept, each call tied to the release that added it and to the
  language's own documentation, each example a program that ran. It also has overviews
  of ideas such as memory management and typing, and follows each language's releases.

<p align="center"><a href="https://knowyourlanguage.com"><img src="images/know-your-language.jpg" width="600" alt="Know Your Language: a reliable, up-to-date reference that compares ten programming languages side by side, for your agent and you"></a></p>

**[morfo](https://github.com/fernandozuher/morfo)**: a standard-library companion in ten
languages, organised into the same modules. Each port follows its own language's idiom
and adds an operation only where that language's standard library lacks it, gets it
silently wrong, or makes it harder to read than it should be. An early preview: its
code is public and in its first review, and no version has been released yet.

<p align="center"><a href="https://github.com/fernandozuher/morfo"><img src="images/morfo.jpg" width="600" alt="morfo: a library that complements the standard libraries of ten programming languages with everyday operations"></a></p>

## Standard library contributions

- **[Rust](https://github.com/rust-lang/rust/pulls?q=is%3Apr+author%3Afernandozuher)**: code in `std`
- **[Go](https://github.com/golang/go/commits?author=fernandozuher)**: package documentation
- **[C++ (libc++)](https://github.com/llvm/llvm-project/pulls?q=is%3Apr+author%3Afernandozuher)**: C++26 features
