<div align="center">
    <h1>Anti-HTTP Transfer Protocol</h1>
</div>

**AHTP** is a binary-based protocol designed to be small and optimized for machines, not human eyes. It's mainly for transferring web-optimized content such as documents or images. Old standards are not considered to ensure this design is fully integrated, so you can say goodbye to CRLF!

> **Backwards compatibility:** This protocol does not guarantee backwards compatibility with previous versions, and outdated implementations are expected to immediately update for UX reasons. A proper implementation will always send its version and check against the one received back.
