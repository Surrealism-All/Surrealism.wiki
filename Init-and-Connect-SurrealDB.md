# Init and Connect SurrealDB
😁That is easy to init connection🦀
```rust
use surrealism::{DefaultInitServiceImpl, SurrealRes};

#[tokio::main]
async fn main() -> SurrealRes<()> {
    ///初始化连接
    ///init connection
     let db = DefaultInitServiceImpl::new().init().unwrap();
    Ok(())
}
```