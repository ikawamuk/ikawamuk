# ikawamuk

42Tokyo で C と C++ を中心に、普段使うツールの仕組みを自分で実装しながら学んでいます。  
At 42Tokyo, I learn how everyday tools work by rebuilding them in C and C++.

<p align="center">
  <a href="https://github.com/ikawamuk/Our_miniRT"><img width="49%" src="https://raw.githubusercontent.com/ikawamuk/Our_miniRT/737f38647cb9fd05623d141e681fb93efbee36fa/image/geo-a.jpg" alt="Phong shading with sharp shadows"></a>
  <a href="https://github.com/ikawamuk/Our_miniRT"><img width="49%" src="https://raw.githubusercontent.com/ikawamuk/Our_miniRT/737f38647cb9fd05623d141e681fb93efbee36fa/image/geo.jpg" alt="The same scene with soft shadows and indirect light from path tracing"></a>
  <br>
  <a href="https://github.com/ikawamuk/Our_miniRT"><strong>miniRT</strong></a> · 2人で作ったレイトレーサー / A ray tracer built with <a href="https://github.com/dattekoda">@dattekoda</a>
  <br>
  <sub>左 / Left — Phong shading　 · 　右 / Right — Path tracing</sub>
</p>

## Selected projects

| Project | 日本語 / English |
| --- | --- |
| [My_malloc](https://github.com/ikawamuk/My_malloc) · C | `mmap` でメモリを確保し、`malloc` と `free` を実装中。<br>Building a memory allocator on top of `mmap`. |
| [syscall_mock](https://github.com/ikawamuk/syscall_mock) · C | 「3回目の `malloc` が失敗したら？」をリンカの `--wrap` でテスト。<br>Uses the linker's `--wrap` to test what happens when, say, the third `malloc` fails. |
| [Reactor Pattern](https://github.com/ikawamuk/Reactor-Pattern) · C++ | `epoll` で複数の接続を扱い、自作の JSON パーサーで計算リクエストを読み取る TCP サーバー。<br>A TCP calculator server that handles concurrent clients with `epoll` and parses requests with my own JSON library. |
| [ccc](https://github.com/ikawamuk/practice_compiler) · C | C のサブセットを x86-64 アセンブリに変換するコンパイラ。<br>A compiler that translates a subset of C into x86-64 assembly. |

## Reading & building

本を読みながら、Go で[コンテナランタイム](https://github.com/ikawamuk/my_coding_container_runtime)を作り、Lean で[Wasm コンパイラ](https://github.com/ikawamuk/my_lean_verified_compiler)の正しさを証明する方法を学んでいます。  
I’m working through two books, building a [container runtime](https://github.com/ikawamuk/my_coding_container_runtime) in Go and learning how to prove a [WebAssembly compiler](https://github.com/ikawamuk/my_lean_verified_compiler) correct in Lean.
