# Changelog

## 0.1.2

- Add `RequestContext.retry()` and `RequestContext.cancelToken` so `onResponse` hooks (such as single-flight 401 refresh) can replay requests through the client's transport with active `CancelToken`/timeout propagation and accurate `NetworkError` classification.
- Fix `IoHttpTransport` cancellation race when a `CancelToken` or timeout fires while `HttpClient.openUrl()` is in flight.
- Add `TukanClient.sendBytes()` to decode binary responses (`Uint8List`) from generated `Paths` operations while preserving typed request parameters and error decoders `E`.
- Support zero-import `MultipartFileRecord` records in `MultipartBody` and `encodeMultipart`.

## 0.1.1

- Rewrite README with a concise quick start, Tukan logo, package badges, and support section.
- Add GitHub repository, homepage, and issue tracker metadata to `pubspec.yaml`.

## 0.1.0

- Initial public release of `tukan`.
- Zero-dependency, `dart:io`-native typed HTTP client for Tukan-generated Dart OpenAPI models and `Paths` operation trees.
- Strict non-throwing `ApiResult<T, E>` (`ApiSuccess` / `ApiFailure`) contract with a 7-subtype `sealed class ApiError<E>` hierarchy.
- Support for path/query/header/cookie serialization, JSON/multipart/urlencoded/text/binary payloads, `onRequest`/`onResponse`/`onError` hooks, `CancelToken`, timeouts, and pluggable `HttpTransport`.
