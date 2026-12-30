# HTTP

Un servidor y un cliente HTTP/1.1, para [Paco](https://github.com/pacolang/paco).

**Léelo en:** [English](README.md) · [Português](README.pt-BR.md) · **Español**

Una biblioteca oficial del ecosistema de [Paco](https://github.com/pacolang/paco), fuera de `stdlib` por la [RFC 0015](https://github.com/pacolang/rfcs/blob/main/text/0015-standard-library-scope.md). Importa `stdlib` y nada más.

## Instalación

Añádela a tu `paco.mod` y ejecuta `paco get`:

```toml
[dependencies]
"github.com/pacolang/http" = "v0.1.0-rc.1"
```

Una versión que termina en `-rc.N` es una release candidate. La versión final sale cuando no haya errores conocidos en ella.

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

- Un handler es un `move fn(&mut http::Request) -> http::Response`. Cada conexión tiene su propia task, así que un handler puede esperar sin retener a los demás.
- `Router` elige por el método y la ruta. `{name}` toma un segmento entero, y el texto le gana. Una ruta desconocida es 404 y otro método es 405. Dos rutas para las mismas peticiones son un error del programa y causan un panic al añadirlas.
- Un handler que causa un panic responde 500 y cierra solo su conexión.
- `Response::text`, `html`, `json`, `new`, `status` y `redirect` crean una respuesta, y `with_status` y `with_header` la cambian. `Response::stream` escribe una respuesta larga mientras se hace.
- El cuerpo de una petición se lee solo cuando lo pides: entero con `bytes`, `text` o `form`, o por partes con `read`.

Un middleware es una función que recibe un handler y devuelve otro:

```paco
fn logged(next: move fn(&mut http::Request) -> http::Response) -> move fn(&mut http::Request) -> http::Response {
    move |request| {
        let response = next(request);
        print(request.method + " " + request.path + " " + response.status.display());
        response
    }
}
```

Un `Server` se puede detener:

```paco
let server = http::Server::new(routes.handler(), http::Options::new());
let running = server.clone();
let done = spawn { running.serve(listener) };
// ...
server.stop();      // no new connections
let _ = done.join(); // the requests in progress were answered
```

### Límites

Vienen activados. `http::Options` los tiene todos, y no existe "sin límite".

| Límite | Por defecto | Por encima |
|---|---|---|
| Línea de la petición | 8 KiB | 414 |
| Cabeceras | 64 KiB, 100 de ellas | 431 |
| Cuerpo | 1 MiB; `request.limit_body(n)` lo cambia para una petición | 413 |
| Conexiones | 10 000 | las siguientes esperan |
| Tiempo para enviar las cabeceras | 10 s | 408 |
| Tiempo sin avance en un cuerpo o una respuesta | 30 s | la conexión se cierra |
| Conexión inactiva | 60 s | la conexión se cierra |
| Peticiones en curso después de `stop` | 30 s | se cortan |

Una petición mal formada, o que dos programas podrían leer de dos maneras, recibe 400 y su conexión se cierra. Nunca se repara.

## Cliente

```paco
fn page(url: string) -> Result<string, http::Error> {
    let mut reply = http::get(url)?;
    reply.text()
}

let mut reply = http::Fetch::new("PUT", "https://example.com/items/1")
    .header("authorization", "Bearer " + token)
    .body("application/json", item.to_bytes())
    .timeout(time::Duration::seconds(5))
    .send()?;
```

- Una respuesta de cualquier estado es `Ok`; pregunta con `reply.is_success()`.
- `https://` siempre comprueba el certificado y el nombre. Las raíces son las de Mozilla, o las del archivo que indica `SSL_CERT_FILE`.
- Por defecto son 30 s para todo, 10 redirecciones y 10 MiB de cuerpo. Una dirección `https://` que redirige a `http://` es un error, y `Authorization` y `Cookie` no siguen una redirección a otro servidor.
- `proxy(url)` pasa por un proxy HTTP. No se consulta el entorno.

## Todavía no está

HTTP/2, WebSocket, compresión, HTTPS en el servidor (pon un proxy delante) y conexiones que el cliente reutilice.

## Contribuir

Ejecuta `paco test` antes de abrir un pull request. Un cambio en lo que la biblioteca acepta o escribe empieza como una issue en [`pacolang/paco`](https://github.com/pacolang/paco/issues).

## Licencia

Apache License, versión 2.0. Consulta [`LICENSE`](LICENSE).
