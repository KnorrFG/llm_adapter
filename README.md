# llm_adapter

`llm_adapter` is a small Rust crate for talking to streaming LLM APIs through one common interface.

I extracted this from World Weaver because the transport / adapter layer is generic enough to be useful on its own.

## Usage

The crate gives you:

- a provider-agnostic `LLM` trait
- `Request`, `InputMessage`, `OutputMessage` and `ResponseFragment`
- `LLMBox` and `LLMStream` convenience types
- a Claude / Anthropic adapter
- an OpenAI-compatible chat-completions adapter
- OpenRouter provider ordering support for the OpenAI-compatible adapter

You can either implement against the `LLM` trait, or construct one of the included adapters directly.
For example:

```rust
use llm_adapter::{InputMessage, OpenAIChat, Request, Role};

let mut llm = OpenAIChat::new(
    std::env::var("OPENROUTER_API_KEY")?,
    "https://openrouter.ai/api/v1/chat/completions",
    "z-ai/glm-5",
);

let _stream = llm.send_request_stream(Request {
    system: Some("You are a helpful assistant".into()),
    messages: vec![InputMessage {
        role: Role::User,
        content: "Explain Rust futures".into(),
    }],
    max_tokens: 512,
});
# Ok::<(), Box<dyn std::error::Error>>(())
```

## License

GPLv3, see `LICENSE`.
