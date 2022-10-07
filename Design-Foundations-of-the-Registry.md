_The Registry API was built using practices that allow it to be run standalone and/or offered as a Google Cloud API._

# Protocol Buffers

The [Protocol Buffers language](https://developers.google.com/protocol-buffers) is a programming-language-neutral way of describing APIs.

Nearly all Google APIs are described with the Protocol Buffers language, which allows APIs to be implemented and used with many different programming languages. With many APIs described in one common language, tooling exists to support API development and operation in many ways that include documentation generation, implementation, and service management.

Using the Protocol Buffers language, API designers write `.proto` files that describe request and response messages and operations of the API. Operations are defined as remote procedure calls, and by following the resource-oriented design patterns described in [AIP-121](https://google.aip.dev/121), developers can create REST-style APIs that use [HTTP and JSON using HTTP and gRPC Transcoding (AIP-127)](https://google.aip.dev/127).

# gRPC

[gRPC](https://grpc.io) is a high performance API framework built on HTTP/2 with many advanced API management features. 
Protocol Buffer API descriptions can be compiled to create a stub (mocked) API server and automatically-generated clients
including command-line interfaces that can be used to test APIs during development.
As mentioned above, [gRPC Transcoding](https://google.aip.dev/127) allows providers to offer HTTP/JSON interfaces
alongside pure-gRPC interfaces.

# API Improvement Proposals (AIPs)

[API Improvement Proposals (AIPs)](http://aip.dev/) are Google-wide conventions for APIs that govern their design and implementation.
By standardizing many features of API architecture (e.g. [pagination](https://google.aip.dev/158),
AIPs allow teams to build lots of tools that “just work” across AIP-compliant APIs.

The Registry API closely follows the AIPs, allowing it to be implemented as a [Google Cloud API](https://cloud.google.com/apis).
This also allows developers and users to take advantage of many Google API tools including the open source
[api-linter](https://linter.aip.dev/) and code generators published at [github.com/googleapis](https://github.com/googleapis).

For in-depth discussion of the design considerations behind the AIPs, see [API Design Patterns](https://www.manning.com/books/api-design-patterns) by J.J. Geewax.
