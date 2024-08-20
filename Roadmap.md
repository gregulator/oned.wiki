# OneD Roadmap

Not in any particular order:

- General:
  - Add gunit tests
  - Add benchmarks
  - Consider splitting up documentation
  - APIs for:
    - Range-based processing
    - Chunk-based processing
    - Stream-based processing
- Performance:
  - SIMD-optimized delta/xor/simple8b/rle/etc
- Containers
  - Channels (map<string, RangeT>)
  - DataContainer (Represent chunked channels)
- Adapters & Examples:
  - JSON
  - Flatbuffers
  - Protobufs
  - ROS Bag
  - MCAP
- Codecs:
  - BZ2
  - LZW
  - Polynomial + Residual
- Filters:
  - FIR
  - IIR
  - Kalman Filters