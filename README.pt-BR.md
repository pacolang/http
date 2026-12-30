# HTTP

Um servidor e um cliente HTTP/1.1, para [Paco](https://github.com/pacolang/paco).

**Leia em:** [English](README.md) · **Português** · [Español](README.es.md)

Uma biblioteca oficial do ecossistema da [Paco](https://github.com/pacolang/paco), fora da `stdlib` pela [RFC 0015](https://github.com/pacolang/rfcs/blob/main/text/0015-standard-library-scope.md). Importa a `stdlib` e mais nada.

## Instalação

Liste no seu `paco.mod` e rode `paco get`:

```toml
[dependencies]
"github.com/pacolang/http" = "v0.1.0-rc.1"
```

Uma versão que termina em `-rc.N` é uma release candidate. A versão final sai quando não houver bug conhecido nela.

## Servidor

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

- Um handler é um `move fn(&mut http::Request) -> http::Response`. Cada conexão tem a sua task, então um handler pode esperar sem segurar os outros.
- O `Router` escolhe pelo método e pelo caminho. `{name}` pega um segmento inteiro, e texto ganha dele. Um caminho desconhecido é 404 e outro método é 405. Duas rotas para os mesmos pedidos são um bug e causam panic quando são adicionadas.
- Um handler que causa panic responde 500 e fecha só a própria conexão.
- `Response::text`, `html`, `json`, `new`, `status` e `redirect` criam uma resposta, e `with_status` e `with_header` a mudam. `Response::stream` escreve uma resposta longa enquanto ela é feita.
- O corpo de um pedido só é lido quando você pede: inteiro com `bytes`, `text` ou `form`, ou em pedaços com `read`.

Um middleware é uma função que recebe um handler e devolve outro:

```paco
fn logged(next: move fn(&mut http::Request) -> http::Response) -> move fn(&mut http::Request) -> http::Response {
    move |request| {
        let response = next(request);
        print(request.method + " " + request.path + " " + response.status.display());
        response
    }
}
```

Um `Server` pode ser parado:

```paco
let server = http::Server::new(routes.handler(), http::Options::new());
let running = server.clone();
let done = spawn { running.serve(listener) };
// ...
server.stop();      // no new connections
let _ = done.join(); // the requests in progress were answered
```

### Limites

Já vêm ligados. `http::Options` tem todos, e não existe "sem limite".

| Limite | Padrão | Acima dele |
|---|---|---|
| Linha do pedido | 8 KiB | 414 |
| Cabeçalhos | 64 KiB, 100 deles | 431 |
| Corpo | 1 MiB; `request.limit_body(n)` muda para um pedido | 413 |
| Conexões | 10.000 | as próximas esperam |
| Tempo para enviar os cabeçalhos | 10 s | 408 |
| Tempo sem progresso em um corpo ou em uma resposta | 30 s | a conexão fecha |
| Conexão parada | 60 s | a conexão fecha |
| Pedidos em andamento depois de `stop` | 30 s | são cortados |

Um pedido malformado, ou que dois programas poderiam ler de dois jeitos, recebe 400 e a conexão fecha. Ele nunca é consertado.

## Cliente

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

- Uma resposta de qualquer status é `Ok`; pergunte com `reply.is_success()`.
- `https://` sempre verifica o certificado e o nome. As raízes são as da Mozilla, ou as do arquivo indicado por `SSL_CERT_FILE`.
- Os padrões são 30 s para tudo, 10 redirecionamentos e 10 MiB de corpo. Um endereço `https://` que redireciona para `http://` é um erro, e `Authorization` e `Cookie` não seguem um redirecionamento para outro servidor.
- `proxy(url)` passa por um proxy HTTP. O ambiente não é consultado.

## Ainda não tem

HTTP/2, WebSocket, compressão, HTTPS no servidor (coloque um proxy na frente) e conexões reaproveitadas pelo cliente.

## Contribuindo

Rode `paco test` antes de abrir um pull request. Uma mudança no que a biblioteca aceita ou escreve começa como uma issue em [`pacolang/paco`](https://github.com/pacolang/paco/issues).

## Licença

Apache License, versão 2.0. Veja [`LICENSE`](LICENSE).
