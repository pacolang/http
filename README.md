# HTTP

An HTTP/1.1 server and client, for [Paco](https://github.com/pacolang/paco).

**Read this in:** **English** · [Português](README.pt-BR.md) · [Español](README.es.md)

An official library of the [Paco](https://github.com/pacolang/paco) ecosystem, kept out of `stdlib` by [RFC 0015](https://github.com/pacolang/rfcs/blob/main/text/0015-standard-library-scope.md). It imports `stdlib` and nothing else.

## Installation

List it in your `paco.mod` and run `paco get`:

```toml
[dependencies]
"github.com/pacolang/http" = "v0.1.0-rc.1"
```

A version that ends in `-rc.N` is a release candidate. The final version comes when no bug is known in it.

## Server

```paco
use github.com/pacolang/http;
use stdlib::net;

fn hello(request: &mut http::Request) -> http::Response {
    http::Response::text("Hello, " + request.param("name").clone() + "!\n")
}

fn echo(request: &mut http::Request) -> http::Response {
    match request.text() {
        Ok(text) => http::Response::text(text),
        Err(e) => e.response(),
    }
}

fn main() {
    let routes = http::Router::new()
        .get("/hello/{name}", hello)
        .post("/echo", echo);
    match http::serve(net::listen(8080).unwrap(), routes.handler()) {
        Ok(_) => {}
        Err(e) => print(e.message),
    }
}
```

- A handler is a `move fn(&mut http::Request) -> http::Response`. Each connection has its own task, so a handler can wait without holding others.
- `Router` matches the method and the path. `{name}` takes one whole segment, and text wins over it. An unknown path is 404 and another method is 405. Two routes for the same requests are a bug and panic when they are added.
- A handler that panics answers 500 and closes its own connection only.
- `Response::text`, `html`, `json`, `new`, `status` and `redirect` make an answer, and `with_status` and `with_header` change it. `Response::stream` writes a long one while it is made.
- The body of a request is read on demand: whole with `bytes`, `text` or `form`, or in pieces with `read`.

Middleware is a function that takes a handler and returns one:

```paco
fn logged(next: move fn(&mut http::Request) -> http::Response) -> move fn(&mut http::Request) -> http::Response {
    move |request| {
        let response = next(request);
        print(request.method + " " + request.path + " " + response.status.display());
        response
    }
}
```

A `Server` can be stopped:

```paco
let server = http::Server::new(routes.handler(), http::Options::new());
let running = server.clone();
let done = spawn { running.serve(listener) };
// ...
server.stop();      // no new connections
let _ = done.join(); // the requests in progress were answered
```

### Limits

They are on by default. `http::Options` has them all, and there is no "unlimited".

| Limit | Default | Over it |
|---|---|---|
| Request line | 8 KiB | 414 |
| Headers | 64 KiB, 100 of them | 431 |
| Body | 1 MiB; `request.limit_body(n)` changes it for one | 413 |
| Connections | 10,000 | the next ones wait |
| Time to send the headers | 10 s | 408 |
| Time without progress in a body or an answer | 30 s | the connection closes |
| Idle connection | 60 s | the connection closes |
| Requests in progress after `stop` | 30 s | they are cut |

A request that is malformed, or that two programs could read in two ways, is answered with 400 and its connection closes. It is never repaired.

## Client

```paco
fn page(url: string) -> Result<string, http::Error> {
    let mut reply = http::get(url)?;
    reply.text()
}

let mut reply = http::Fetch::new("PUT", "https://example.com/items/1")
    .header("authorization", "Bearer " + token)
    .body("application/json", item.as_bytes())
    .timeout(time::Duration::seconds(5))
    .send()?;
```

- An answer of any status is `Ok`; ask `reply.is_success()`.
- `https://` always checks the certificate and the name. The roots are Mozilla's, or those in the file named by `SSL_CERT_FILE`.
- The defaults are 30 s for everything, 10 redirects and 10 MiB of body. An `https://` address that redirects to `http://` is an error, and `Authorization` and `Cookie` don't follow a redirect to another server.
- `proxy(url)` goes through an HTTP proxy. The environment is not looked at.

## Not here yet

HTTP/2, WebSocket, compression, HTTPS in the server (put a proxy in front of it) and connections that the client reuses.

## Contributing

Run `paco test` before opening a pull request. A change to what the library accepts or writes starts as an issue in [`pacolang/paco`](https://github.com/pacolang/paco/issues).

## License

Apache License, Version 2.0. See [`LICENSE`](LICENSE).
